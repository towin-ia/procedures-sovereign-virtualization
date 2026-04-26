# AMD GPU Thermal Management on VMware ESXi Passthrough
## Native fan regulation works on AMD — unlike NVIDIA

> **Empirical finding documented during production operation in 2025–2026.
> Released as community reference; primary stack now on Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-8.0%20U2-green.svg)](https://www.vmware.com/products/esxi-and-esx.html)
[![AMD](https://img.shields.io/badge/AMD-W7800%20RDNA3-red.svg)](https://www.amd.com/)

---

## Status note

This document captures an empirical finding from a production deployment of
AMD Radeon Pro W7800 GPUs in VMware ESXi passthrough during 2025–2026. As of
April 2026 we have migrated our infrastructure to **Proxmox VE 9.1.1**, but
the finding remains valid and useful for ESXi operators.

---

## Key Finding

**AMD Radeon Pro W7800 GPUs in VMware ESXi passthrough retain native
automatic fan regulation.** Unlike NVIDIA — where ESXi blocks the I2C/PWM bus
and fans remain stuck at low speed — the open-source `amdgpu` driver preserves
full thermal control through the kernel `hwmon` interface.

**This was observed empirically:** under increased GPU load, fans accelerated
automatically. Under reduced load, they decelerated. No additional software was
required.

---

## Comparative Summary: NVIDIA vs AMD on ESXi Passthrough

| Aspect | NVIDIA RTX PRO 6000 | AMD Radeon PRO W7800 |
|---|---|---|
| Automatic fan regulation | NOT FUNCTIONAL ❌ | FUNCTIONAL ✅ |
| Idle fan speed in passthrough | ~30% fixed (passive VBIOS) | Variable by temperature |
| Response under load | Does not increase (blocked) | Increases automatically |
| Thermal risk | HIGH (85°C+ under load) | LOW (native regulation) |
| Additional software needed | NVML daemon mandatory | None |
| I2C/PWM bus | Blocked by ESXi | Accessible (`amdgpu` driver) |
| Driver architecture | Proprietary (`nvidia.ko`) | Open source (`amdgpu.ko`) |

---

## Technical Analysis: Why AMD Works

### Hypothesis

The `amdgpu` driver is open source and integrated into the Linux kernel. It
manages thermal control through `sysfs`/`hwmon`, a native kernel interface.
Unlike NVIDIA — which separates fan control into the display path
(X11/I2C) — AMD integrates it directly into the kernel module that handles
compute.

When ESXi passes through an AMD GPU, the entire PCIe device is delivered to
the VM. The Linux kernel inside the VM loads `amdgpu`, which immediately takes
control of all device aspects, including thermal management. The
display/compute separation that causes the NVIDIA problem does not exist here.

### Path comparison

| Layer | NVIDIA | AMD |
|---|---|---|
| Kernel driver | `nvidia.ko` (proprietary) | `amdgpu.ko` (open source) |
| Thermal control | Separate: I2C/PWM (display path) | Integrated: sysfs/hwmon (kernel) |
| ESXi intercepts | Yes (I2C blocked) | No (hwmon passes through) |
| Result | Fan stuck at 30% without NVML | Native automatic regulation |

---

## Verified Configuration

| Component | Specification |
|---|---|
| Host hypervisor | VMware ESXi 8.0 U2 |
| GPU | AMD Radeon PRO W7800 (32GB GDDR6, RDNA3, 260W TDP) |
| Driver | `amdgpu` (kernel integrated) |
| Guest OS | Ubuntu Server 22.04 / 24.04 LTS |
| Thermal control | Native automatic — no additional software |

---

## How to Verify (Inside the Guest VM)

All commands below run **inside the guest VM** with the GPU passed through.

### Verify automatic regulation is active

```bash
# Confirm hwmon is available
cat /sys/class/drm/card0/device/hwmon/hwmon0/name
# Expected: amdgpu

# Read current temperature (in millidegrees: 35000 = 35°C)
cat /sys/class/drm/card0/device/hwmon/hwmon0/temp1_input

# Read current fan speed (0-255)
cat /sys/class/drm/card0/device/hwmon/hwmon0/pwm1

# Read fan control mode (2 = automatic)
cat /sys/class/drm/card0/device/hwmon/hwmon0/pwm1_enable
# Expected: 2
```

### Test under load

```bash
# Generate GPU load (if you have ROCm/OpenCL workloads available)
# Then observe pwm1 climbing automatically

watch -n 2 'echo "Temp: $(cat /sys/class/drm/card0/device/hwmon/hwmon0/temp1_input) \
  Fan: $(cat /sys/class/drm/card0/device/hwmon/hwmon0/pwm1) \
  Mode: $(cat /sys/class/drm/card0/device/hwmon/hwmon0/pwm1_enable)"'
```

### Manual control (optional)

While automatic regulation works out of the box, you can force a more
aggressive fan curve via sysfs if you wish:

```bash
# Switch to manual mode
echo 1 | sudo tee /sys/class/drm/card0/device/hwmon/hwmon0/pwm1_enable

# Set to 90% (230 of 255)
echo 230 | sudo tee /sys/class/drm/card0/device/hwmon/hwmon0/pwm1

# Restore automatic mode
echo 2 | sudo tee /sys/class/drm/card0/device/hwmon/hwmon0/pwm1_enable
```

For RDNA3, if `pwm1` direct write fails with `Invalid argument`, use the
`fan_curve` interface (requires `amdgpu.ppfeaturemask=0xffffffff` in GRUB):

```bash
echo "0 30 80"  | sudo tee /sys/class/drm/card0/device/gpu_od/fan_ctrl/fan_curve
echo "1 40 85"  | sudo tee /sys/class/drm/card0/device/gpu_od/fan_ctrl/fan_curve
echo "2 50 90"  | sudo tee /sys/class/drm/card0/device/gpu_od/fan_ctrl/fan_curve
echo "3 60 95"  | sudo tee /sys/class/drm/card0/device/gpu_od/fan_ctrl/fan_curve
echo "4 70 100" | sudo tee /sys/class/drm/card0/device/gpu_od/fan_ctrl/fan_curve
echo "c"        | sudo tee /sys/class/drm/card0/device/gpu_od/fan_ctrl/fan_curve
```

---

## Strategic Implications for GPU Hosting

### AMD advantage in virtualization

The fact that AMD retains automatic thermal regulation in ESXi passthrough is
a significant operational advantage over NVIDIA for virtualized GPU hosting
environments:

- Reduces operational complexity (no daemon required)
- Eliminates a failure point (if a fan daemon fails, NVIDIA GPU overheats)
- Simplifies deployment

### AMD limitations

- GPU hosting marketplace ecosystem (e.g. VAST.ai) has limited AMD support
- ROCm is less mature than CUDA for AI/ML workloads
- W7800 is RDNA3 (gaming/prosumer), not CDNA (datacenter)

### Decision matrix

| Criterion | NVIDIA + NVML daemon | AMD native |
|---|---|---|
| Setup complexity | Medium (requires daemon) | None (works out of the box) |
| Thermal failure risk | High if daemon fails | None (kernel native) |
| Marketplace hosting | Mature (VAST/RunPod) | Limited (ROCm beta) |
| AI/ML ecosystem | CUDA (industry standard) | ROCm (growing) |
| Recommended use | Commercial rental | Internal workloads |
| Granular control | Yes (full NVML API) | Yes (sysfs/hwmon) |

---

## Conclusion

AMD's preservation of automatic thermal regulation in VMware ESXi passthrough,
combined with the NVML solution for NVIDIA (see companion document), provides
complete thermal management for both GPU platforms over virtualized
infrastructure.

NVIDIA requires active intervention (NVML daemon) but offers the best
commercial ecosystem. AMD works natively but has a limited rental marketplace.
Both have their place in a sovereign GPU infrastructure.

---

## Disclaimer

This finding was empirically observed in our production environment with the
specific hardware/software combination listed above. Results may vary with
different GPU models, driver versions, ESXi releases or motherboard firmware.

Always verify thermal behavior under load before deploying any GPU compute
workload to production.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
