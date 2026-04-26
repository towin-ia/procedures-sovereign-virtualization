# NVIDIA GPU Fan Control on VMware ESXi Passthrough
## NVML daemon for guest VMs

> **NVIDIA GPUs in ESXi passthrough cannot regulate fans natively.
> This daemon solves it with a hysteresis-based curve via the NVML API.
> Operated in production during 2025–2026.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-8.0%2B-green.svg)](https://www.vmware.com/products/esxi-and-esx.html)
[![NVIDIA](https://img.shields.io/badge/NVIDIA-RTX%20PRO%206000-76b900.svg)](https://www.nvidia.com/)

---

## The Problem

NVIDIA GPUs passed through to VMware ESXi guest VMs lose access to the
I2C/PWM bus that controls fan speed. As a result:

- Fans remain stuck at a low passive setpoint (~30%) defined by VBIOS
- Under sustained compute load, GPU temperatures climb to 85°C or higher
- The driver inside the guest cannot adjust fan speed via standard tools
- `nvidia-smi -ac` and similar utilities have no effect on fans

This is **not** a configuration error. It is the result of ESXi blocking the
display path through which NVIDIA exposes fan control. AMD GPUs do not have
this problem (see companion document on AMD thermal management).

---

## The Solution

NVIDIA exposes fan control through the **NVML API** (`nvidia-ml-py`), which
operates **independently** of the I2C/PWM bus blocked by ESXi.

By running a small Python daemon inside the guest VM that uses NVML to set fan
speed based on GPU temperature, full thermal regulation is restored.

This document provides:

1. The complete daemon code (`gpu-fan-daemon.py`)
2. systemd service definition for auto-start
3. Installation procedure
4. Verification steps

---

## Verified Configuration

| Component | Specification |
|---|---|
| Hypervisor | VMware ESXi 8.0+ |
| GPU | NVIDIA RTX PRO 6000 Blackwell (verified) |
| Compatibility | Any NVIDIA GPU with NVML support |
| Guest OS | Ubuntu Server 22.04 / 24.04 LTS |
| Python | 3.10+ |
| NVML library | `nvidia-ml-py` (Python bindings) |

---

## Fan Curve Logic

The daemon implements a 4-level fan curve with **5°C hysteresis** to avoid
oscillations:

| Level | Temperature rising threshold | Temperature falling threshold | Fan speed |
|---|---|---|---|
| 0 — idle | 0°C | 0°C | 20% |
| 1 — light load | 40°C | 35°C | 50% |
| 2 — medium load | 55°C | 50°C | 75% |
| 3 — heavy load | 70°C | 65°C | 95% |

**Hysteresis behavior:** the daemon only steps down a level when the
temperature has dropped 5°C below the level's rising threshold. This prevents
fan speed oscillating around boundary temperatures.

---

## The Daemon Code

Save as `/usr/local/bin/gpu-fan-daemon.py`:

```python
#!/usr/bin/env python3
"""
GPU Fan Control Daemon for NVIDIA GPUs in ESXi Passthrough
TOWIN-IA · Apache-2.0

Runs INSIDE the guest VM with NVIDIA GPU passed through.
Uses NVML to bypass the I2C/PWM bus blocked by ESXi.

Installation:
  sudo pip3 install nvidia-ml-py --break-system-packages
  sudo cp gpu-fan-daemon.py /usr/local/bin/
  sudo chmod +x /usr/local/bin/gpu-fan-daemon.py
"""

import pynvml as nvml
import time
import signal
import logging

# ============ CONFIGURATION ============
POLL_INTERVAL = 5  # Seconds between readings

# Curve: (rising_threshold, falling_threshold, fan%)
FAN_CURVE = [
    (0,   0,  20),   # Level 0: idle
    (40,  35, 50),   # Level 1: light load
    (55,  50, 75),   # Level 2: medium load
    (70,  65, 95),   # Level 3: heavy load
]
# =======================================

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [GPU-FAN] %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)

running = True


def handler(sig, frame):
    global running
    running = False


signal.signal(signal.SIGTERM, handler)
signal.signal(signal.SIGINT, handler)


def set_fans(speed):
    """Set all fans on all GPUs to a given speed."""
    for i in range(nvml.nvmlDeviceGetCount()):
        h = nvml.nvmlDeviceGetHandleByIndex(i)
        for f in range(nvml.nvmlDeviceGetNumFans(h)):
            try:
                nvml.nvmlDeviceSetFanSpeed_v2(h, f, speed)
            except Exception as e:
                logging.error(f"GPU {i} fan {f}: {e}")


def get_temps():
    """Return list of (gpu_index, temperature) tuples."""
    temps = []
    for i in range(nvml.nvmlDeviceGetCount()):
        h = nvml.nvmlDeviceGetHandleByIndex(i)
        t = nvml.nvmlDeviceGetTemperature(h, nvml.NVML_TEMPERATURE_GPU)
        temps.append((i, t))
    return temps


def get_level(temp, current):
    """Determine target curve level given current temp and current level."""
    # Step up if temperature exceeds a higher threshold
    for lv in range(len(FAN_CURVE) - 1, -1, -1):
        if temp >= FAN_CURVE[lv][0] and lv > current:
            return lv
    # Step down with hysteresis
    if current > 0 and temp < FAN_CURVE[current][1]:
        for lv in range(current - 1, -1, -1):
            if lv == 0 or temp >= FAN_CURVE[lv][0]:
                return lv
    return current


def main():
    nvml.nvmlInit()
    n = nvml.nvmlDeviceGetCount()

    logging.info("=== GPU Fan Daemon ===")
    logging.info(f"GPUs: {n} | Poll: {POLL_INTERVAL}s")
    logging.info(f"Curve: {[(c[0], c[2]) for c in FAN_CURVE]}")

    for i in range(n):
        h = nvml.nvmlDeviceGetHandleByIndex(i)
        name = nvml.nvmlDeviceGetName(h)
        fans = nvml.nvmlDeviceGetNumFans(h)
        logging.info(f"  GPU {i}: {name} ({fans} fans)")

    current = 0
    set_fans(FAN_CURVE[0][2])
    logging.info(f"Start: level 0 -> {FAN_CURVE[0][2]}%")

    try:
        while running:
            temps = get_temps()
            max_t = max(t[1] for t in temps)

            lv = get_level(max_t, current)

            if lv != current:
                arrow = "\u2191" if lv > current else "\u2193"
                t_str = " | ".join(f"GPU{t[0]}:{t[1]}\u00b0C" for t in temps)
                logging.info(
                    f"{arrow} {FAN_CURVE[current][2]}% -> {FAN_CURVE[lv][2]}% "
                    f"[{t_str}]"
                )
                set_fans(FAN_CURVE[lv][2])
                current = lv

            time.sleep(POLL_INTERVAL)

    finally:
        logging.info("Restoring fans to 20% baseline...")
        try:
            set_fans(20)
        except Exception:
            pass
        nvml.nvmlShutdown()
        logging.info("Daemon stopped.")


if __name__ == "__main__":
    main()
```

---

## systemd Service

Save as `/etc/systemd/system/gpu-fan.service`:

```ini
[Unit]
Description=GPU Fan Control Daemon (NVML)
After=network.target nvidia-persistenced.service

[Service]
Type=simple
ExecStart=/usr/bin/python3 /usr/local/bin/gpu-fan-daemon.py
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

---

## Installation Procedure

```bash
# 1. Install Python NVML bindings
sudo pip3 install nvidia-ml-py --break-system-packages

# 2. Place the daemon script
sudo cp gpu-fan-daemon.py /usr/local/bin/
sudo chmod +x /usr/local/bin/gpu-fan-daemon.py

# 3. Place the systemd service
sudo cp gpu-fan.service /etc/systemd/system/

# 4. Enable and start the service
sudo systemctl daemon-reload
sudo systemctl enable gpu-fan.service
sudo systemctl start gpu-fan.service

# 5. Verify operation
sudo systemctl status gpu-fan.service
journalctl -u gpu-fan.service -f
```

---

## Verification

### Service status

```bash
sudo systemctl status gpu-fan.service
```

Expected: `active (running)` with recent log entries.

### Live log

```bash
journalctl -u gpu-fan.service -f
```

You should see entries like:

```
2026-04-24 14:32:15 [GPU-FAN] === GPU Fan Daemon ===
2026-04-24 14:32:15 [GPU-FAN] GPUs: 2 | Poll: 5s
2026-04-24 14:32:15 [GPU-FAN] Curve: [(0, 20), (40, 50), (55, 75), (70, 95)]
2026-04-24 14:32:15 [GPU-FAN]   GPU 0: NVIDIA RTX PRO 6000 (1 fans)
2026-04-24 14:32:15 [GPU-FAN]   GPU 1: NVIDIA RTX PRO 6000 (1 fans)
2026-04-24 14:32:15 [GPU-FAN] Start: level 0 -> 20%
```

### Verify fan response under load

Run any GPU workload (training, inference, `gpu-burn`, etc.) and observe in the
log how the daemon steps fans up automatically as temperature rises.

---

## Customizing the Fan Curve

Edit `/usr/local/bin/gpu-fan-daemon.py` and modify the `FAN_CURVE` list:

```python
FAN_CURVE = [
    (rising_threshold, falling_threshold, fan_percent),
    ...
]
```

Always keep `falling_threshold` at least 5°C below `rising_threshold` to
maintain hysteresis. After editing, restart the service:

```bash
sudo systemctl restart gpu-fan.service
```

---

## Common Issues

### `pynvml.nvml.NVMLError_NotSupported`

The GPU model does not support fan control via NVML. This is rare on RTX PRO
and Tesla cards, but possible on consumer GeForce cards in some firmware
revisions.

**Resolution:** verify your GPU model is supported. Datacenter and workstation
cards (RTX PRO, Tesla, Quadro) typically support NVML fan control.

### Daemon starts but fans do not change

Check that `nvidia-persistenced` is running:

```bash
sudo systemctl status nvidia-persistenced
```

If not, enable and start it:

```bash
sudo systemctl enable nvidia-persistenced --now
sudo systemctl restart gpu-fan.service
```

### Fans oscillate between two levels

Increase hysteresis. Edit `FAN_CURVE` and increase the gap between rising and
falling thresholds for the affected level.

### Permission denied when setting fan speed

The daemon must run as root (which it does via systemd). If running manually
for testing, prepend `sudo`:

```bash
sudo python3 /usr/local/bin/gpu-fan-daemon.py
```

---

## Why This Approach Works

NVML communicates with the GPU through a separate API path that is **not**
intercepted by ESXi during PCI passthrough. While ESXi blocks the I2C/PWM bus
used by the display path, the NVML interface remains functional.

This is the same API used internally by `nvidia-smi` and the official
NVIDIA Container Toolkit. It is stable, documented and supported.

---

## Disclaimer

This daemon was developed and tested in our production environment with NVIDIA
RTX PRO 6000 Blackwell GPUs on VMware ESXi 8.0. Results may vary with different
GPU models, NVML driver versions or ESXi releases.

Always verify thermal behavior under sustained load before deploying to
production. Monitor logs after any driver update.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
