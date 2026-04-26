# Windows 11 Installation in a VM
## Bypassing TPM 2.0 and Secure Boot requirements

> **Procedure used during 2025–2026 for test and lab Windows 11 VMs.
> Released as community reference; primary stack now on Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-11-blue.svg)](https://www.microsoft.com/)

---

## Overview

Microsoft requires Windows 11 to be installed on systems that meet specific
hardware criteria, notably:

- **TPM 2.0** (Trusted Platform Module)
- **Secure Boot** capable firmware
- A list of supported CPUs

In production, you should always meet these requirements — they are there
for security reasons. But in **test environments, lab VMs and legacy VM
recovery scenarios**, you may need to install Windows 11 on a guest that
does not present a virtual TPM or Secure Boot.

This guide documents the well-known registry-based bypass that allows the
Windows 11 installer to proceed regardless of TPM/Secure Boot status.

---

## When to Use This

**Legitimate use cases:**

- Lab VMs for testing software compatibility
- Sandbox VMs for security research
- Development environments where you control the network
- Recovering existing Windows 11 VMs that lost their virtual TPM during a
  hypervisor migration
- Older hypervisors that do not provide vTPM emulation

**Do NOT use this in production.** Production Windows 11 deployments must
have TPM 2.0 and Secure Boot for proper Bitlocker support, Windows Hello,
and security baselines.

---

## When You Don't Need This

Modern hypervisors **do** provide a virtual TPM:

- **VMware ESXi 7.0 U2+**: vTPM via VM Options → Encryption (requires Key
  Provider configured)
- **VMware Workstation 16+**: TPM device available in VM settings
- **Proxmox VE 7.0+**: TPM v2.0 emulation available; enable in VM Hardware → Add → TPM State
- **Hyper-V Generation 2 VMs**: Enable Trusted Platform Module checkbox

If your hypervisor supports vTPM, **prefer that path** over the bypass.
This guide is for situations where vTPM is not available or not configured.

---

## Procedure

### Step 1 — Begin Windows 11 installation normally

1. Mount the Windows 11 ISO in the VM's virtual CD/DVD drive
2. Boot the VM and press a key when prompted to boot from the CD/DVD
3. Proceed through the initial installer screens (language, keyboard
   layout)
4. Continue until you reach the screen that would normally check
   compatibility — this is typically the screen titled **"This PC can't
   run Windows 11"**

### Step 2 — Open Command Prompt

At the installer screen, press:

```
SHIFT + F10
```

A Command Prompt (CMD) window will open over the installer.

### Step 3 — Open Registry Editor

In the CMD window, run:

```
regedit
```

The Registry Editor will open.

### Step 4 — Navigate to the Setup key

In the Registry Editor, navigate to:

```
HKEY_LOCAL_MACHINE\SYSTEM\Setup
```

### Step 5 — Create the LabConfig key

1. Right-click the **Setup** folder in the left pane
2. Select **New → Key**
3. Name the new key:

```
LabConfig
```

### Step 6 — Create bypass values

Inside the newly-created `LabConfig` key:

1. Right-click in the empty area on the right pane
2. Select **New → DWORD (32-bit) Value**
3. Name it:

```
BypassTPMCheck
```

4. Repeat to create a second DWORD named:

```
BypassSecureBootCheck
```

5. Optional but recommended for memory-constrained test VMs:

```
BypassRAMCheck
BypassStorageCheck
BypassCPUCheck
```

### Step 7 — Set the values to `1`

For each DWORD you created:

1. Double-click the value
2. In the dialog, enter `1` in the **Value data** field
3. Click **OK**

### Step 8 — Close everything and continue

1. Close the Registry Editor
2. Close the CMD window
3. Click the **Back** button in the Windows installer (back to the
   compatibility screen)
4. Click **Next** again — the installer will now skip the hardware checks

The installation proceeds normally from here.

---

## Quick Command-Line Alternative

If you prefer to skip the GUI Registry Editor, you can create all the
bypass values in one CMD batch:

```cmd
reg add "HKLM\SYSTEM\Setup\LabConfig" /v BypassTPMCheck /t REG_DWORD /d 1 /f
reg add "HKLM\SYSTEM\Setup\LabConfig" /v BypassSecureBootCheck /t REG_DWORD /d 1 /f
reg add "HKLM\SYSTEM\Setup\LabConfig" /v BypassRAMCheck /t REG_DWORD /d 1 /f
reg add "HKLM\SYSTEM\Setup\LabConfig" /v BypassStorageCheck /t REG_DWORD /d 1 /f
reg add "HKLM\SYSTEM\Setup\LabConfig" /v BypassCPUCheck /t REG_DWORD /d 1 /f
```

Run this from the SHIFT+F10 CMD window before going back to the installer.

---

## Implications

### Updates and security

Microsoft has stated that Windows 11 installations on unsupported hardware
**may not receive feature updates** in the long term. Security updates have
historically continued, but the policy can change. For production systems,
this is unacceptable; for lab VMs, it is rarely an issue.

### Bitlocker

Without TPM 2.0:

- Bitlocker can still be enabled, but requires a USB key or password at boot
- TPM-bound encryption keys are not available
- Some enterprise group policies will refuse to apply

### Windows Hello

- TPM-backed credentials (PIN, fingerprint) are unavailable
- Standard password authentication continues to work

### Group Policy / MDM

Some compliance baselines refuse to apply to VMs without TPM. Plan
accordingly for any test scenario that depends on full GPO/MDM
configuration.

---

## Common Issues

| Symptom | Cause | Resolution |
|---|---|---|
| SHIFT+F10 does not open CMD | Wrong installer screen | Wait until the language selection or compatibility check screen |
| Registry Editor does not open | Typed `regedit.exe` with extension confusion | Try `regedit32` or `regedt32` |
| `LabConfig` key creation fails | Created in wrong path | Verify path is `HKLM\SYSTEM\Setup\LabConfig` |
| Installer still rejects the VM | Some bypass value missing | Re-check that all DWORDs are present and equal to `1` |
| VM later refuses to boot Windows 11 | Hypervisor reset the registry hive | The bypass writes only to the in-memory installer registry; ensure values stick by performing the bypass *before* the partition phase |

---

## Production Alternative: Configure vTPM

If you want a clean, supported Windows 11 VM, configure the hypervisor's
virtual TPM instead.

### VMware ESXi (vSphere)

1. Configure a **Key Provider** in vCenter (Native or external KMS)
2. Edit the VM → **VM Options → Encryption**
3. Add a **TPM 2.0** device
4. Save and power on; Windows installer will accept the VM as compatible

### Proxmox VE

1. VM → Hardware → Add → **TPM State**
2. Set version to **v2.0**
3. Choose a storage location for the TPM state
4. Power on; Windows installer accepts the VM

### Hyper-V

1. Use a **Generation 2** VM (Generation 1 has no TPM)
2. VM Settings → Security → tick **Enable Trusted Platform Module**
3. Save and start; Windows installer accepts the VM

---

## Disclaimer

This bypass is documented by Microsoft community and works as of Windows 11
24H2 installer ISOs. Microsoft may change installer behavior in future
versions; if the bypass stops working, search the latest Windows 11
community forums for updated registry keys.

For production deployments, **always** use proper TPM 2.0 (physical or
virtual) and Secure Boot. The bypass is a tool for labs and test
environments only.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
