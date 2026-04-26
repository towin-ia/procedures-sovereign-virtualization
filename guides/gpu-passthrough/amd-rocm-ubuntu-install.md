# AMD ROCm Driver Installation on Ubuntu 22.04
## Step-by-step setup for Radeon Pro W7000 series

> **Procedure operated in production during 2025–2026 on Ubuntu 22.04.5 LTS
> guest VMs with AMD Radeon Pro W7800 GPUs in PCI passthrough. Released as
> community reference; primary stack now on Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04.5-orange.svg)](https://ubuntu.com/)
[![ROCm](https://img.shields.io/badge/ROCm-7.2-red.svg)](https://rocm.docs.amd.com/)

---

## Overview

This guide installs the AMD ROCm runtime and drivers on Ubuntu 22.04.5 LTS
for AMD Radeon Pro W7000 series GPUs. The installation works identically
on baremetal and on virtualized guests with the GPU in PCI passthrough.

**Tested with:**

- Ubuntu 22.04.5 LTS (Jammy Jellyfish)
- AMD Radeon Pro W7800 (48 GB VRAM, RDNA 3)
- ROCm 7.2

For a related guide covering thermal management of these GPUs in ESXi
passthrough, see the AMD Thermal Management document in this repository.

---

## Prerequisites

Before installing, verify the system meets these requirements:

- Ubuntu 22.04.5 LTS installed and updated
- AMD Radeon Pro W7800 (or equivalent RDNA 3 / RDNA 4 GPU) physically
  installed (or in PCI passthrough on a hypervisor guest)
- Internet access and `sudo` privileges
- At least 10 GB of free disk space
- Secure Boot **disabled** if running as a guest VM (otherwise modules will
  fail to load without MOK signing)

### Verify Ubuntu version

```bash
lsb_release -a
```

Expected fragment of output:

```
Distributor ID: Ubuntu
Description:    Ubuntu 22.04.5 LTS
Release:        22.04
Codename:       jammy
```

---

## Installation Procedure

### Step 1 — Install kernel headers

Install the headers and extra modules for the running kernel:

```bash
sudo apt update
sudo apt install -y \
    "linux-headers-$(uname -r)" \
    "linux-modules-extra-$(uname -r)"
```

### Step 2 — Download and install `amdgpu-install`

Download the official AMD installer package for Ubuntu 22.04 (Jammy):

```bash
sudo apt update

wget https://repo.radeon.com/amdgpu-install/7.2/ubuntu/jammy/amdgpu-install_7.2.70200-1_all.deb

sudo apt install -y ./amdgpu-install_7.2.70200-1_all.deb
```

This package installs the `amdgpu-install` script, which then orchestrates
the full ROCm installation.

### Step 3 — Install Python dependencies

The installer needs a couple of Python build tools:

```bash
sudo apt install -y python3-setuptools python3-wheel
```

### Step 4 — Add the user to the required groups

Add the current user to the `render` and `video` groups so they can access
the GPU without root privileges:

```bash
sudo usermod -a -G render,video $LOGNAME
```

> **Note:** the group change does not take effect until the user logs out
> and back in, or until the system reboots in step 6.

### Step 5 — Install ROCm

There are two equivalent methods:

**Method A — Direct install via `apt`:**

```bash
sudo apt install -y rocm
```

**Method B — Via the `amdgpu-install` script:**

```bash
sudo amdgpu-install -y --usecase=rocm
```

> **Workstation alternative:** for systems that need certified OpenGL
> support (CAD, 3D modeling), use `--usecase=workstation` instead of `rocm`.

### Step 6 — Reboot

```bash
sudo reboot
```

The reboot loads the new kernel modules and applies the group memberships.

---

## Verification

After the system boots, run the following commands to confirm the
installation worked.

### Verify GPU detection

```bash
/opt/rocm/bin/rocminfo
```

Expected output should include `Agent` entries for the CPU and one
`Agent` per AMD GPU. Look for a line like:

```
Name: gfx1100
Marketing Name: Radeon Pro W7800
```

### Verify OpenCL support

```bash
/opt/rocm/bin/clinfo
```

Should list at least one platform (`AMD Accelerated Parallel Processing`)
with the GPU as an OpenCL device.

### Verify ROCm version

```bash
cat /opt/rocm/.info/version
```

Should show `7.2.x`.

### Verify the user is in the right groups

```bash
groups
```

Should include `render` and `video`. If not, log out and back in.

---

## Environment Variables

To use ROCm tools comfortably from any shell, add these lines to the end
of `~/.bashrc`:

```bash
export PATH=/opt/rocm/bin:$PATH
export LD_LIBRARY_PATH=/opt/rocm/lib:$LD_LIBRARY_PATH
export ROCM_PATH=/opt/rocm
```

Reload the shell config:

```bash
source ~/.bashrc
```

After this, you can run `rocminfo`, `rocm-smi`, etc. without the full path.

---

## Optional: PyTorch with ROCm

If the system will run AI/ML workloads, install PyTorch with ROCm support:

```bash
pip3 install torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/rocm6.2
```

> Pin a specific ROCm wheel index that matches your installed ROCm version.
> The example above uses `rocm6.2`. For ROCm 7.2, check
> [pytorch.org](https://pytorch.org) for the current matching wheel index.

Verify PyTorch sees the GPU:

```bash
python3 -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0))"
```

> **Note:** PyTorch's ROCm backend reports itself through the `torch.cuda`
> API. `torch.cuda.is_available()` returning `True` on an AMD system is
> normal and means ROCm is functioning.

---

## Common Issues

| Symptom | Cause | Resolution |
|---|---|---|
| GPU does not appear in `rocminfo` | User not in `render` / `video` group | Run `groups`, log out and back in |
| Permission denied on `/dev/kfd` | Missing group membership | `sudo chmod 666 /dev/kfd`, then add user to groups |
| `amdgpu-install` not found | `.deb` did not install correctly | Repeat step 2, verify the `.deb` downloaded fully |
| ROCm does not detect the GPU architecture | ROCm version too old for the GPU | W7800 requires ROCm 5.6 or higher; check `cat /opt/rocm/.info/version` |
| `hipErrorNoDevice` from PyTorch | Driver/runtime mismatch | Ensure PyTorch wheel index matches installed ROCm version |
| Module signing errors at boot | Secure Boot enabled in VM | Disable Secure Boot in VM settings |

---

## Notes on ESXi Passthrough

When running this procedure on an Ubuntu guest with the GPU in PCI
passthrough on VMware ESXi:

- All steps are identical
- Ensure VM advanced parameters are set per the GPU passthrough guide:
  - `pciPassthru.use64bitMMIO = TRUE`
  - `pciPassthru.64bitMMIOSizeGB ≥ 2× VRAM`
  - Memory reservation enabled
- Secure Boot disabled in VM Options
- For AMD GPUs, fan regulation is **automatic** in ESXi passthrough — see
  the AMD Thermal Management document for details

---

## Notes on Proxmox Migration

When migrating to Proxmox VE for AMD GPU compute workloads:

- The procedure inside the guest is identical
- Proxmox uses `vfio-pci` for PCI passthrough; configure via the web UI's
  **VM → Hardware → Add → PCI Device**
- Enable **All Functions**, **PCI-Express** and **ROM-Bar** for the GPU
- The MMIO sizing concerns from ESXi do not apply in the same way to Proxmox

A separate `proxmox-procedures` repository will document these in detail.

---

## Disclaimer

This procedure was developed and tested in our environment with the exact
versions listed above. AMD ROCm releases change frequently; always check
the [official ROCm installation guide](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/)
for any version-specific differences before deploying to production.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
