# NVIDIA GPU Passthrough on VMware ESXi
## Required VM parameters for stable multi-GPU passthrough

> **Procedure operated in production during 2025–2026 across multiple ESXi
> hosts with NVIDIA GPUs ranging from RTX 2000 to RTX PRO 6000 Blackwell.
> Released as community reference; primary stack now on Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-8.0-green.svg)](https://www.vmware.com/)
[![NVIDIA](https://img.shields.io/badge/NVIDIA-RTX%20%2F%20Pro-76b900.svg)](https://www.nvidia.com/)

---

## The Problem

A VM configured with NVIDIA GPU passthrough fails to power on. Without the
GPU assigned, the VM boots normally. With the GPU added, power-on fails
without a clear error message.

**Cause:** ESXi requires specific VM parameters to pass NVIDIA GPUs to a
guest. Without those parameters, the hypervisor cannot map GPU memory
correctly and the VM fails to initialize the PCI device.

This guide gives you the exact parameters and the order in which to apply
them so the VM boots cleanly the first time.

---

## Host Prerequisites

### Enable passthrough on the host

1. vCenter → Host → **Configure → Hardware → PCI Devices**
2. Find the NVIDIA GPUs (listed as `3D controller` or `VGA compatible`)
3. Select each GPU → **Toggle Passthrough**
4. **Reboot the ESXi host** (mandatory to activate passthrough)
5. After reboot, verify each GPU shows **Active** in the Passthrough column

> **If the host has multiple GPUs and one drives the ESXi console output
> (uncommon), do NOT mark that one for passthrough.**

---

## VM Configuration

### 1. Firmware: EFI is mandatory

- Edit Settings → **VM Options → Boot Options → Firmware**
- Select **EFI** (not BIOS)

> **If the VM was created with BIOS and already has an OS installed,
> changing to EFI will not work without reinstalling. Create a new VM with
> EFI from the start.**

### 2. Virtual video adapter: REMOVE

- Edit Settings → **Video Card**
- Option A (preferred): remove the device entirely (**Remove**)
- Option B: set **Auto-detect settings** with **0 MB** video RAM

> **If the virtual video adapter remains active, it can conflict with the
> physical GPU in passthrough. The VM will use the NVIDIA GPU as its only
> video output.**

### 3. Memory reservation: MANDATORY

- Edit Settings → **Memory**
- Tick **Reserve all guest memory (All locked)**

> **Without this reservation, ESXi may swap parts of the VM's memory and
> the GPU loses access to regions it needs. Result: crash or failed power-on.**

### 4. Add the GPUs to the VM

- Edit Settings → **Add New Device → PCI Device**
- Select the first NVIDIA GPU from the list
- Repeat for each additional GPU
- Verify they all appear in the VM's hardware list
- Add the audio function (function `.1`) for each GPU as well

### 5. Advanced parameters: CRITICAL

These parameters are **mandatory** for passthrough to function:

- Edit Settings → **VM Options → Advanced → Edit Configuration**
- Add the following:

| Parameter | Value | Why |
|---|---|---|
| `pciPassthru.use64bitMMIO` | `TRUE` | Allows the GPU to use 64-bit memory addressing. Without this, GPUs with >4 GB VRAM do not work. |
| `pciPassthru.64bitMMIOSizeGB` | (see table below) | Reserves MMIO space for the GPUs. |
| `hypervisor.cpuid.v0` | `FALSE` | Hides the hypervisor signature from the VM. Some NVIDIA drivers refuse to function when they detect a virtualized environment. |

### MMIO size reference table

| Configuration | Total VRAM | MMIO needed | Recommended value |
|---|---|---|---|
| 1× GPU 16 GB | 16 GB | 32 GB | **32** |
| 1× GPU 24 GB | 24 GB | 32 GB | **32** |
| 2× GPU 24 GB | 48 GB | 64 GB | **64** |
| 1× GPU 48 GB | 48 GB | 64 GB | **64** |
| 2× GPU 48 GB | 96 GB | 128 GB | **128** |
| 1× GPU 96 GB | 96 GB | 128 GB | **128** |
| 3× GPU 96 GB | 288 GB | 512 GB | **512** |

> **Rule of thumb:** the value of `pciPassthru.64bitMMIOSizeGB` should be
> **at least 2× the total VRAM** of the GPUs assigned to the VM.

> **Important:** any change to `pciPassthru.64bitMMIOSizeGB` requires a
> **full ESXi host reboot** — a VM reboot alone is not enough.

---

## Pre-Power-On Checklist

Verify all six items before powering on:

| # | Check | OK? |
|---|---|---|
| 1 | Firmware = EFI | ☐ |
| 2 | Video Card = removed or Auto-detect 0 MB | ☐ |
| 3 | Memory = Reserve all guest memory (All locked) | ☐ |
| 4 | `pciPassthru.use64bitMMIO` = `TRUE` | ☐ |
| 5 | `pciPassthru.64bitMMIOSizeGB` = (≥ 2× total VRAM) | ☐ |
| 6 | `hypervisor.cpuid.v0` = `FALSE` | ☐ |

---

## In-Guest Verification

After the VM boots, verify the GPUs are visible.

### NVIDIA (CUDA)

```bash
nvidia-smi
```

Output should show all GPUs with model, VRAM and driver version. If the
command is not found or the GPU is not visible, install the driver:

```bash
sudo apt install -y nvidia-driver-570
sudo reboot
```

After reboot, run `nvidia-smi` again.

### AMD (ROCm) — equivalent procedure for AMD GPUs

```bash
rocm-smi
```

For AMD GPUs (e.g. W7800), the passthrough configuration is identical but
the driver stack is ROCm instead of CUDA. The advanced VM parameters
remain the same.

---

## Common Issues

| Symptom | Cause | Resolution |
|---|---|---|
| VM does not power on with GPU | Missing advanced parameters | Add the three parameters in section 5 |
| VM does not power on with GPU | Firmware is BIOS, not EFI | Change to EFI (may require OS reinstall) |
| VM does not power on with GPU | Memory not reserved | Tick **Reserve all guest memory** |
| VM boots but `nvidia-smi` not found | Driver not installed | `apt install nvidia-driver-XXX` + reboot |
| VM boots but `nvidia-smi` errors | `hypervisor.cpuid.v0` not set to FALSE | Add the parameter, power-cycle the VM |
| `MMIO space` error in logs | `64bitMMIOSizeGB` too low | Increase to ≥ 2× total VRAM and reboot the host |
| GPU visible but VRAM reported wrong | Virtual video card still active | Remove video card from VM settings |
| Host loses GPU after reboot | Passthrough flag was reset | Re-toggle passthrough + reboot host |

---

## Multi-GPU Sizing Examples

The table below shows MMIO sizing across realistic multi-GPU configurations:

| GPUs in VM | Per-GPU VRAM | Total VRAM | MMIO setting |
|---|---|---|---|
| 1× workstation low-end | 16 GB | 16 GB | 32 |
| 2× workstation mid-range | 24 GB | 48 GB | 64 |
| 3× workstation high-end | 48 GB | 144 GB | 256 |
| 3× datacenter top-end | 96 GB | 288 GB | 512 |

Always set MMIO ≥ 2× total VRAM. There is no penalty for oversizing it,
beyond using a slice of the host's PCI MMIO address space — practically
free on modern Threadripper/EPYC and Xeon platforms.

---

## Why These Parameters Matter

### `pciPassthru.use64bitMMIO`

Modern GPUs map their entire VRAM into the system's PCIe address space via
BARs (Base Address Registers). With more than 4 GB of VRAM, this requires
64-bit addressing. Without this parameter, the BAR is truncated to 32 bits,
the GPU appears partially mapped, and the driver fails initialization.

### `pciPassthru.64bitMMIOSizeGB`

This reserves a contiguous 64-bit MMIO window large enough to hold all the
GPUs' BARs. If the value is too low, the second/third GPU has no address
space to map into, and the VM may boot with only one GPU visible — or fail
entirely.

### `hypervisor.cpuid.v0 = FALSE`

NVIDIA consumer drivers historically refused to load in virtualized
environments (they checked the hypervisor CPUID leaf). This setting hides
the hypervisor flag, allowing the driver to load. On RTX PRO and Tesla
cards this is less of an issue, but it is harmless to set in all cases.

---

## Disclaimer

This procedure was developed and tested in our environment during 2025–2026
across NVIDIA RTX 2000, RTX 4000, RTX 5060, and RTX PRO 6000 Blackwell GPUs
on VMware ESXi 8.0. Behavior may vary with different GPU models, driver
versions, motherboard BIOS settings or ESXi releases.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
