# Recovering an ESXi-Locked NVMe Disk
## When ESXi installs OSDATA on the wrong drive and locks it out

> **Real-world recovery procedure executed during 2025–2026. Released as
> community reference; primary stack now on Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-8.x-green.svg)](https://www.vmware.com/)

---

## The Problem

A common but underdocumented scenario in ESXi installations:

1. You have multiple NVMe disks installed on a host
2. You install ESXi without explicitly selecting the destination disk
3. ESXi picks one of the NVMe disks and installs **its system partitions
   on it** (specifically, the OSDATA partition under VMFSL)
4. From that point on, the disk is **locked** — you cannot:
   - Format it
   - Use it as a regular VMFS datastore
   - Assign it as a Raw Device Mapping (RDM)
   - Repurpose it without breaking ESXi

The disk effectively becomes useless as a storage target while the host is
running, even though it has plenty of free capacity.

---

## Symptoms

ESXi shows the affected NVMe disk with this layout:

| Partition | Type | State |
|---|---|---|
| 7 | VMFSL | OSDATA — active ESXi system, in use permanently |
| 8 | VMFS-6 | UUID corrupted (typically all zeros) — unusable as datastore |

While the OSDATA partition is active in the running ESXi system, the
hypervisor refuses any operation on the device. Even though partition 8 has
multi-terabyte capacity, it cannot be mounted because of the corrupted UUID.

This is **not a hardware fault**. The disk is healthy. The issue is purely
that ESXi's system files live on it.

---

## Root Cause

ESXi's installer prefers the smallest available drive for system partitions
when not explicitly told otherwise. If your boot device options are not
properly prioritized in BIOS, or if multiple identical-capacity drives are
present, ESXi may install on a drive you intended to use as workload storage.

Once installed, ESXi mounts OSDATA from that drive on every boot. The drive
is "locked" until you boot ESXi from somewhere else.

---

## Diagnosis

### List storage filesystems

SSH to the ESXi host and run:

```bash
esxcli storage filesystem list
```

Look for the `OSDATA-` mount point and identify which physical device hosts
it.

### Identify the locked disk

```bash
esxcli storage core device list | grep -i nvme
```

Cross-reference the device identifier (usually starting with `t10.NVMe___`)
with the OSDATA mount above.

### Check partitions on the suspected disk

```bash
partedUtil getptbl /vmfs/devices/disks/<device-id>
```

A locked disk typically shows:

- Partition 7 active (`vmfsl` type)
- Partition 8 with corrupt VMFS volume

---

## Solution Overview

To free the locked disk, you need to **move ESXi's system installation off
that disk**. The cleanest method is to reinstall ESXi onto a separate boot
device — typically a **USB stick** dedicated to ESXi, leaving all NVMe
disks free for VMFS datastores.

This is, in fact, VMware's **recommended best practice** for production
deployments: ESXi on a low-power boot device, NVMe disks reserved entirely
for storage.

---

## Procedure

### Prerequisites

- Physical access to the host
- USB stick of at least 8 GB
- ESXi installation ISO matching your current version
- All VMs on the host's "active" datastore migrated or powered off
- A maintenance window of approximately 1–2 hours

### Step 1 — Migrate workloads off the host

The host's working datastores will be preserved during the reinstall, but
any running VMs must be safely powered off or migrated to another host.

From vCenter, migrate or power off:

- All VMs whose `.vmdk` files live on the active datastore (typically the
  "good" disk that is not locked)
- All VMs on shared datastores (NFS) running on this host

Note: the locked disk has no VMs because it cannot be used.

### Step 2 — Prepare the USB boot stick

On a workstation, write the ESXi ISO to the USB stick:

**Linux:**

```bash
# Identify the USB device first (be careful)
lsblk

# Then write the ISO
sudo dd if=VMware-ESXi-8.x.iso of=/dev/sdX bs=1M status=progress conv=fsync
```

> **WARNING:** double-check `/dev/sdX` is the USB stick, not your system
> disk. `dd` will silently overwrite anything.

**Windows:** use [Rufus](https://rufus.ie/) with the ISO and `dd` mode.

### Step 3 — Change boot order in BIOS

1. Reboot the host and enter BIOS (typically `DEL` or `F2`)
2. Navigate to **Boot → Boot Option Priorities**
3. Set the USB stick as the first boot option
4. Verify that all NVMe disks are below the USB
5. Save and exit

### Step 4 — Reinstall ESXi to the USB stick

1. Boot from the USB stick (the ISO installer will load)
2. In the installer:
   - Press **Enter** to start
   - Accept the EULA
3. **Select the USB stick as the installation target**
4. **DO NOT select any of the NVMe disks**
5. Set the root password (use a different one than before, or the same — your call)
6. Confirm and let the installation complete (~5–10 minutes)

### Step 5 — Verify ESXi now boots from the USB

After the host reboots and ESXi loads, SSH in and run:

```bash
esxcli storage filesystem list
```

The `OSDATA-` mount should now reside on the USB stick, **not** on the
previously-locked NVMe disk.

### Step 6 — Clean and format the recovered NVMe disk

Now that ESXi runs from the USB, the previously-locked NVMe disk is fully
free. Wipe and reformat it:

```bash
# Identify the recovered disk
esxcli storage core device list | grep -i <serial-fragment>

# Wipe partition table
partedUtil mklabel /vmfs/devices/disks/<device-id> gpt

# Verify it is empty
partedUtil getptbl /vmfs/devices/disks/<device-id>

# Format as VMFS-6 datastore
vmkfstools -C vmfs6 -S <new-datastore-name> /vmfs/devices/disks/<device-id>:1
```

> Replace `<device-id>` with your full ESXi device identifier
> (e.g., `t10.NVMe____<vendor>_<model>_<serial>`).
> Replace `<new-datastore-name>` with a meaningful name following your
> datastore naming convention (see Datastore Operations guide).

### Step 7 — Verify the result

```bash
esxcli storage filesystem list
```

You should now see two operational datastores:

- The "always good" datastore on the other NVMe disk
- The newly recovered datastore on the previously-locked disk

Both can now be used freely for VM storage.

### Step 8 — Reconnect the host to vCenter

After the reinstall:

1. The host may have lost its vCenter inventory association
2. From vCenter: right-click the datacenter → **Add Host**
3. Provide the host IP and root credentials
4. Confirm the certificate fingerprint
5. The host rejoins; existing VMs on the recovered datastores can be
   re-registered (see Datastore Operations guide)

---

## Pre-Reinstall Reference Sheet

Always document the following BEFORE reinstalling ESXi:

| Item | Why it matters |
|---|---|
| Host's primary MAC address | May be needed to re-validate the ESXi license |
| Static IP / netmask / gateway | Reapplied during reinstall |
| DNS servers | Reapplied during reinstall |
| Hostname / FQDN | Reapplied during reinstall |
| ESXi version & build | Match the new install to avoid version drift in the cluster |
| List of VMs on the host | Re-register after reinstall |
| Datastore names and contents | Verify after reinstall |
| Network configuration (vSwitches, VLANs) | Recreated post-reinstall |
| Advanced parameters | E.g., `pciPassthru.64bitMMIOSizeGB` — re-add to `/etc/vmware/config` |

---

## Warnings

- **Do NOT format the locked disk before moving ESXi to USB.** It would
  destroy the host's running operating system.
- **Do NOT power off the host abruptly** while OSDATA lives on the locked
  disk without an alternative boot configured.
- After reinstall, you may need to **reactivate the ESXi license** —
  having the host's MAC at hand speeds this up.
- After rejoining the host to vCenter, **reconfigure the network** (VLAN
  trunks, port groups) and **re-add the host to any DRS/HA cluster** if
  applicable.

---

## Bonus: Detecting Disks Not Visible to ESXi

A related issue: a third NVMe disk physically installed but **not detected**
by ESXi. Causes:

1. Disk not properly seated in its M.2 / U.2 / PCIe slot
2. PCIe bifurcation not enabled in BIOS for that slot
3. Disk firmware older than what the ESXi NVMe driver supports

### Verification steps

1. Verify the slot is occupied and the disk is fully seated
2. **BIOS → Advanced → PCIe / M.2 Configuration:** ensure bifurcation is
   enabled for the slot
3. Many workstation motherboards require PCIe slots to be configured as
   `x4x4` or `x4x4x4x4` to expose multiple NVMe devices on a single slot
4. If the disk appears in BIOS but not in ESXi: check the disk firmware
   and the ESXi NVMe driver version
5. Some controllers require a vendor-supplied ESXi VIB (driver bundle) —
   consult the disk vendor documentation

---

## Disclaimer

This procedure was executed in our environment during 2025–2026 to recover
an NVMe disk that ESXi had installed itself on. Specific BIOS menu paths
vary by motherboard manufacturer. Always test reinstall procedures in a
non-production environment first.

The general principle — install ESXi on a dedicated boot device (USB or
small SATA SSD) and reserve all high-performance NVMe storage for
datastores — is VMware's recommended best practice for production.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
