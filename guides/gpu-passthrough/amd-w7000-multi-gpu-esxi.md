# Multi-GPU AMD Radeon Pro W7000 on VMware ESXi
## Production-tested PCI passthrough configuration

> **Operated in production during 2025–2026. Primary infrastructure migrated to
> Proxmox VE 9.1.1; a reduced VMware footprint continues in parallel.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-8.0%20U2-green.svg)](https://www.vmware.com/products/esxi-and-esx.html)
[![AMD](https://img.shields.io/badge/AMD-W7000%20Series-red.svg)](https://www.amd.com/)
[![ROCm](https://img.shields.io/badge/ROCm-6.3.1-orange.svg)](https://rocm.docs.amd.com/)

---

## Status note

This guide documents a configuration operated in production during 2025–2026
on VMware ESXi. As of April 2026 our primary stack has migrated to
**Proxmox VE 9.1.1**, while a reduced VMware footprint (a dedicated vCenter
host plus select VMs) continues operating in parallel. The procedures below
remain valid for ESXi operators.

A separate `proxmox-procedures` repository will document our current Proxmox
stack once published.

---

## Table of Contents

- [Overview](#overview)
- [Hardware Requirements](#hardware-requirements)
- [BIOS Configuration](#bios-configuration)
- [ESXi Host Setup](#esxi-host-setup)
- [Virtual Machine Creation](#virtual-machine-creation)
- [GPU Passthrough Configuration](#gpu-passthrough-configuration)
- [Guest OS Installation](#guest-os-installation)
- [AMD ROCm Driver Installation](#amd-rocm-driver-installation)
- [Verification](#verification)
- [Common Issues](#common-issues)
- [Best Practices](#best-practices)

---

## Overview

This guide covers the complete process of configuring multiple AMD Radeon Pro
W7000 series GPUs (W7800, W7900) for PCI passthrough in VMware ESXi
environments. The configuration enables GPU compute capabilities for AI/ML
workloads, rendering, and general GPU computing.

**Tested configuration:**
- VMware ESXi 8.0 U2
- AMD Radeon Pro W7800 (48GB VRAM)
- AMD Threadripper 7960X · 128GB RAM host
- Ubuntu 22.04 LTS guest
- AMD ROCm 6.3.1

---

## Hardware Requirements

### Minimum specifications

| Component | Requirement |
|-----------|-------------|
| **CPU** | AMD EPYC/Threadripper or Intel Xeon with VT-d/IOMMU support |
| **RAM** | 64GB minimum · 128GB+ recommended for multi-GPU |
| **GPUs** | AMD Radeon Pro W7000 series (W7800, W7900) |
| **Motherboard** | Above 4G Decoding + Re-Size BAR support required |
| **PCIe slots** | x16 preferred, x8 minimum |
| **Storage** | NVMe SSD recommended for VM datastore |

### Compatibility notes

- AMD RDNA 3 architecture (Navi 3x)
- PCIe 4.0/5.0 compatible
- Nested virtualization NOT supported with GPU passthrough
- Secure Boot MUST be disabled in the VM

---

## BIOS Configuration

### Access BIOS

1. Restart the physical server
2. Press `DEL` or `F2` during POST

### Required settings

#### Virtualization (Advanced → CPU Configuration)

```
SVM Mode (AMD) / VT-x (Intel): ENABLED
IOMMU / VT-d:                  ENABLED
Global C-state Control:        DISABLED  (for ESXi stability)
```

#### PCI subsystem (Advanced → PCI Subsystem Settings)

```
Above 4G Decoding:    ENABLED   ← CRITICAL
Re-Size BAR Support:  ENABLED   ← CRITICAL
SR-IOV Support:       ENABLED
```

#### Chipset (Advanced → Chipset Configuration)

```
IOMMU:        ENABLED
ACS Enable:   AUTO or ENABLED
```

### Save and exit

- `F10` → Save Changes and Exit
- The system will reboot automatically

---

## ESXi Host Setup

### Enable GPU passthrough

**Via vSphere Client:**

```
Host → Configure → Hardware → PCI Devices
→ Select each AMD GPU
→ Toggle Passthrough: ENABLED
→ Reboot host (mandatory)
```

### Configure host parameters

**SSH into the ESXi host:**

```bash
vi /etc/vmware/config
```

**Add the following lines:**

```ini
pciPassthru.use64bitMMIO     = "TRUE"
pciPassthru.64bitMMIOSizeGB  = "256"
pciPassthru.RelaxACSforP2P   = "TRUE"
```

> **CRITICAL:** Reboot the ESXi host after adding these parameters.
> A VM reboot alone is insufficient — the change applies at hypervisor level.

```bash
reboot
```

---

## Virtual Machine Creation

### Create new VM

**vSphere Client → Create New Virtual Machine:**

```
Configuration:    Custom
Name:             gpu-vm
Guest OS family:  Linux
Guest OS version: Ubuntu Linux (64-bit)
Compatibility:    ESXi 8.0 U2 and later

Hardware:
  CPU:             16+ cores (adjust as needed)
  Memory:          32–64GB
  Hard disk:       500GB+ (NVMe recommended)
  Network:         VM Network
  SCSI controller: VMware Paravirtual
```

### Pre-boot configuration

**VM Options → Boot Options:**

```
Firmware:     EFI
Secure Boot:  DISABLED   ← REQUIRED
```

> Do not power on the VM yet.

---

## GPU Passthrough Configuration

### Add PCI devices

> The VM must be powered off.

**Edit Settings → Add New Device → PCI Device.**

For each GPU, add **two devices**:
- The GPU device (function 0)
- The HDMI/DisplayPort audio device (function 1)

**Example for 2 GPUs:**

```
PCI Device 0:  GPU #1
PCI Device 1:  GPU #1 Audio
PCI Device 2:  GPU #2
PCI Device 3:  GPU #2 Audio
```

### VM advanced parameters

**VM Options → Advanced → Configuration Parameters → Edit Configuration.**

**Add the following:**

```
pciPassthru.use64bitMMIO     = TRUE
pciPassthru.64bitMMIOSizeGB  = 256
pciPassthru.RelaxACSforP2P   = TRUE
svga.present                 = TRUE
```

### MMIO sizing guidelines

| GPUs | VRAM total | Recommended MMIO |
|------|-----------|------------------|
| 1 GPU | 32–48GB  | 64–128GB |
| 2 GPUs | 64–96GB | 128–256GB |
| 3+ GPUs | 96GB+ | 256–512GB |

**Rule of thumb:** `MMIO ≈ (Number_of_GPUs × VRAM_per_GPU × 1.5)`

> Any change to `pciPassthru.64bitMMIOSizeGB` requires a **full ESXi host
> reboot**. A VM reboot alone is insufficient.

---

## Guest OS Installation

### Install Ubuntu 22.04 LTS

Boot from the Ubuntu 22.04 ISO with standard installation:

```
Username:        admin (or your preference)
Hostname:        gpu-vm
Partitioning:    Guided — use entire disk (LVM)
Extra packages:  OpenSSH server
```

### Post-installation updates

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential dkms linux-headers-$(uname -r)
sudo apt install -y wget curl git vim net-tools
```

### Verify Secure Boot is disabled

```bash
mokutil --sb-state
```

Expected output: `SecureBoot disabled`.

If it shows `enabled`, power off the VM and disable Secure Boot in VM Options.

---

## AMD ROCm Driver Installation

### Verify GPU detection

```bash
lspci | grep -i vga
```

**Expected output (example):**

```
03:00.0 VGA compatible controller: Advanced Micro Devices [AMD/ATI] Device 7449
43:00.0 VGA compatible controller: Advanced Micro Devices [AMD/ATI] Device 7449
```

### Configure kernel parameters

```bash
sudo nano /etc/default/grub
```

**Modify the `GRUB_CMDLINE_LINUX_DEFAULT` line:**

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash amdgpu.si_support=1 radeon.si_support=0 amd_iommu=on"
```

**Apply changes and reboot:**

```bash
sudo update-grub
sudo reboot
```

### Install AMD ROCm 6.3.1

```bash
# Download the installer
wget https://repo.radeon.com/amdgpu-install/6.3.1/ubuntu/jammy/amdgpu-install_6.3.60301-1_all.deb

# Install the package
sudo apt install ./amdgpu-install_6.3.60301-1_all.deb

# Install ROCm stack
sudo amdgpu-install -y --usecase=rocm --opencl=rocr

# Add user to required groups
sudo usermod -aG render,video $USER

# Reboot to load drivers
sudo reboot
```

---

## Verification

### Check DRI devices

```bash
ls -la /dev/dri/
```

**Expected output:**

```
crw-rw---- 1 root video  226,  0 card0
crw-rw---- 1 root video  226,  1 card1
crw-rw---- 1 root render 226,128 renderD128
crw-rw---- 1 root render 226,129 renderD129
```

### ROCm system management

```bash
rocm-smi
```

**Expected output:**

```
================= ROCm System Management Interface =================
 Device  Temp    Power
 0       45°C    15W
 1       43°C    12W
====================================================================
```

### Verify ROCm runtime

```bash
rocminfo | grep "Agent"
```

**Expected output:**

```
Agent 1   (CPU)
Agent 2   (GPU 0)
Agent 3   (GPU 1)
```

---

## Common Issues

### VM fails to boot after adding GPUs

**Symptom:** VM hangs or fails to power on.

**Common causes:**
- MMIO size parameter not applied
- Insufficient host RAM
- Secure Boot still enabled in VM

**Resolution:**
1. Verify `pciPassthru.64bitMMIOSizeGB` is set correctly
2. Ensure the ESXi host was rebooted after parameter changes (not just the VM)
3. Confirm Secure Boot is disabled in VM Options

### Only one GPU detected

**Symptom:** `lspci` shows all GPUs but only `card0` appears under `/dev/dri/`.

**Likely cause:** Insufficient MMIO space or host reboot pending.

**Resolution:**
1. Increase `pciPassthru.64bitMMIOSizeGB`
2. Reboot the ESXi host (mandatory)
3. Power on the VM and verify

### AMD drivers not loading

**Symptom:** No `/dev/dri` devices, `lsmod | grep amdgpu` returns nothing.

**Diagnosis:**

```bash
dmesg | grep amdgpu
mokutil --sb-state
```

**Common causes:**
- Secure Boot still enabled
- Incorrect kernel parameters
- Missing kernel headers

**Resolution:**

```bash
# Disable Secure Boot in VM Options first, then:
sudo update-grub && sudo reboot
```

---

## Best Practices

### Snapshots before driver installation

```
VM → Snapshots → Take Snapshot
Name:        pre_amd_drivers
Description: Clean Ubuntu before GPU driver installation
```

This allows instant rollback if driver installation fails.

### MMIO configuration changes

> **Critical rule:** Any change to `pciPassthru.64bitMMIOSizeGB` requires a
> full ESXi host reboot. Plan changes during maintenance windows.

### Resource allocation

For latency-sensitive workloads consider CPU pinning:

```
VM → Edit → CPU → Advanced → Scheduling Affinity
```

For critical workloads consider memory reservation:

```
VM → Edit → Memory → Reserve all guest memory
```

> Only use memory reservation if the host has sufficient RAM headroom.

### Monitoring

```bash
watch -n 1 rocm-smi
rocm-smi --showtemp
rocm-smi --showpower
rocm-smi --showmeminfo
```

### Updates

- Always snapshot before updating AMD drivers
- Test in a development environment first
- Review the AMD ROCm release notes for breaking changes
- Verify GPU passthrough compatibility before ESXi updates

---

## Performance optimization

### Verify PCIe link status

```bash
sudo lspci -vv -s 03:00.0 | grep LnkSta
```

**Expected:** `LnkSta: Speed 16GT/s, Width x16`

If you see lower speeds or narrower widths, verify the slot specification on
your motherboard manual — some boards downgrade slot speed when other slots are
populated.

### ROCm performance tuning

```bash
sudo rocm-smi --setperflevel high
```

---

## Additional Resources

- [AMD ROCm documentation](https://rocm.docs.amd.com/)
- [VMware GPU passthrough guide (KB 2142307)](https://kb.vmware.com/s/article/2142307)
- [AMD ROCm GitHub](https://github.com/ROCm/ROCm)
- [Ubuntu Server documentation](https://ubuntu.com/server/docs)

---

## Disclaimer

This configuration was tested in production environments but results may vary
depending on specific hardware, firmware revisions and software versions.

GPU passthrough configuration can affect ESXi host stability if not configured
correctly. Always test in a development environment before deploying to
production. Maintain backups and plan maintenance windows accordingly.

---

## Changelog

### v1.0 — April 2026

- Initial public release
- Consolidated from internal documentation operated 2025–2026
- Sanitized for public distribution
- Migrated production stack to Proxmox VE 9.1.1 (separate repository pending)

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
