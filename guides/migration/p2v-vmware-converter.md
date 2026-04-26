# Physical to Virtual (P2V) Migration with VMware Converter
## Converting a running physical machine to an ESXi VM

> **Procedure used during 2025–2026 to migrate legacy physical servers
> into the ESXi cluster. Released as community reference; primary stack
> now on Proxmox VE 9.1.1 (where this conversion path is no longer
> available — VMware Converter does not target Proxmox).**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-7.x%20%7C%208.x-green.svg)](https://www.vmware.com/)
[![Converter](https://img.shields.io/badge/VMware%20Converter-6.4-blue.svg)](https://www.vmware.com/)

---

## Status note

VMware vCenter Converter Standalone has had a complicated history. Broadcom
revived it in 2023 (after a long hiatus) with version 6.4, which is the
last version covered by this guide. The tool **only targets VMware ESXi /
vCenter** — it does not migrate to Proxmox VE, KVM or other hypervisors.

If you are planning a P2V to a non-VMware destination, consider:

- **CloneZilla / Clonezilla SE** for image-based clones, then attach
  to the destination hypervisor
- **`virt-v2v`** (Red Hat / Linux) for KVM-based targets including Proxmox
- **`qemu-img convert`** for offline `.vmdk` to `.qcow2` conversion

This guide covers the VMware-to-VMware path, which remains the cleanest
when the destination is ESXi/vCenter.

---

## Overview

This guide walks through converting a running physical machine into a
virtual machine hosted on a vCenter-managed ESXi cluster, using VMware
Converter 6.4.

The process is **online** — the source machine continues running during
the conversion. The tool quiesces filesystems via VSS (Windows) or
filesystem freeze (Linux) for consistency.

---

## Prerequisites

| Component | Requirement |
|---|---|
| Source machine | Windows Server 2012+ or Windows 10/11; Linux supported via best-effort |
| Source admin access | Local administrator credentials |
| Target hypervisor | vCenter Server with at least one ESXi host |
| Target credentials | vCenter `administrator@vsphere.local` or equivalent |
| Network connectivity | Source must reach vCenter and the target ESXi host |
| Storage on target | Datastore with at least the source disk capacity free |
| Maintenance window | Conversion can take hours; plan accordingly |

> **Important:** if the source machine is running antivirus, the AV
> scanner can block VSS or interfere with the Converter agent. Schedule
> the conversion during a maintenance window when AV is paused, or
> exclude the Converter installation directory from real-time scanning.

---

## Procedure

### Step 1 — Install VMware Converter on the source

1. Download VMware Converter 6.4 from the official VMware download portal.
   The installer is named similar to:

   ```
   VMware-converter-en-6.4.0-XXXXXXXX.exe
   ```

2. Copy the installer to the source machine
3. Run the installer with administrator privileges
4. Accept defaults: **Next → Next → Finish**

### Step 2 — Launch Converter and start a new conversion

1. Open VMware Converter
2. Click **Convert machine** (top left)
3. In the **Source System** screen:
   - **Select source type:** `Powered-on machine`
   - **Specify the powered-on machine:** `This local machine`
4. Click **Next**

> **Why "this local machine":** running Converter on the source itself
> is the most reliable mode. The "remote machine" mode requires opening
> RPC ports between the Converter workstation and the source, which
> often fails on hardened or firewalled hosts.

### Step 3 — Specify the target vCenter

You will be prompted for vCenter connection details:

| Field | Value |
|---|---|
| Server | `<vcenter-fqdn-or-ip>` |
| User name | `administrator@vsphere.local` (or your vCenter admin account) |
| Password | (your vCenter admin password) |

Click **Next**. You may see a certificate warning — this is normal if
vCenter uses a self-signed certificate. Click **Ignore** to continue.

### Step 4 — Choose the VM name

The wizard suggests a name based on the source machine's hostname. You
can:

- Keep the default
- Append a suffix like `-vm` or `-virtualized` to distinguish it from
  the original physical machine
- Use a completely different name (the guest OS hostname is unaffected)

Click **Next**.

### Step 5 — Select destination ESXi host and datastore

1. **ESXi host:** if your vCenter manages multiple ESXi hosts, select
   the one that should host the new VM. Consider:
   - Available capacity (CPU, memory, storage)
   - Network connectivity to the source for transfer speed
   - Maintenance windows on the host
2. **Datastore:** select the storage location for the new VM. Verify
   free space is at least 1.2× the source machine's used disk space
   (allows for thin-provisioning growth and snapshots)

Click **Next**.

### Step 6 — Review and customize options (advanced)

The wizard shows a summary screen. Before clicking **Finish**, review and
optionally customize:

#### Disk options

- **Thin provisioning:** recommended for most workloads (saves space,
  grows on demand)
- **Thick provisioning lazy zeroed:** for performance-sensitive workloads
- **Thick provisioning eager zeroed:** for workloads with strict
  performance + security needs (zeroes blocks at creation)

#### Networks

- Map source NICs to target port groups
- Default mapping is usually fine if your target ESXi has the same VLAN
  layout

#### Services

- Optionally stop services on the source before conversion to ensure
  consistency (typically not needed for online conversion via VSS)

#### Advanced options

- **Synchronize source and destination after final block-level
  copy** (recommended): performs a last-pass sync of changes that
  occurred during the long block-level copy
- **Power off source after conversion:** dangerous; do this only if you
  are confident the destination VM is fully working. Default: leave the
  source running

### Step 7 — Start the conversion

1. Click **Finish**
2. The Converter dashboard shows the running task with:
   - Progress percentage
   - Estimated time remaining
   - Current operation (snapshotting, copying, syncing)

> **Be patient.** Conversion time depends on:
> - Source disk size
> - Network bandwidth between source and target
> - Source disk read speed (HDD vs SSD)
> - Target datastore write speed
>
> Typical times: 30–60 minutes for a 100 GB used data SSD over 1 Gbps;
> 4–8 hours for 1 TB over the same network.

### Step 8 — First boot of the converted VM

When the conversion completes:

1. The new VM is registered in vCenter, **powered off**
2. **DO NOT** power it on yet if the source is still running and bound
   to the same hostname/IP — you will create a network conflict
3. Decide on the cutover plan:

#### Cutover Plan A — Replace the physical (cold cutover)

- Power off the physical machine
- Power on the new VM
- The VM boots with the same hostname and IP
- Verify services come back, then decommission the physical

#### Cutover Plan B — Run side-by-side (test first)

- Edit the VM Settings → Network adapter → change to an isolated test
  port group OR
- Boot the VM and immediately change its IP to a temporary one
- Verify everything works in isolation
- Plan a final, brief cutover later

### Step 9 — Post-conversion cleanup

After successful boot of the VM:

1. **Install VMware Tools** in the VM (replaces any physical-machine
   drivers with VM-aware drivers)
2. **Remove unused devices** from Device Manager (Windows): hidden
   devices accumulate from physical hardware that no longer exists
3. **Remove unused services**: vendor-specific tools (Dell OpenManage,
   HP iLO, etc.) are no longer needed
4. **Verify license activation**: Windows may flag a "hardware change"
   and require reactivation
5. **Right-size the VM**: physical machines often have over-provisioned
   resources; reduce CPU/RAM in the VM settings to match actual needs
6. **Take a baseline snapshot** named `post_p2v_<date>`

---

## Common Issues

### Conversion fails at "Cannot create snapshot" on Windows source

**Cause:** VSS (Volume Shadow Copy Service) is not functioning, often
because of disk pressure or a conflicting backup tool.

**Resolution:**

```cmd
vssadmin list writers
```

Look for any writer in `failed` state. Restart that service.

If VSS itself is unhealthy:

```cmd
net stop "Volume Shadow Copy"
net start "Volume Shadow Copy"
```

### "Permission denied" connecting to vCenter

**Cause:** the user account does not have sufficient privileges in vCenter.

**Resolution:** the account needs at least the **Administrator** role on
the target Datacenter, OR a custom role with these permissions:

- Datastore: Allocate space, Browse datastore, Update virtual machine
  metadata
- Host: Configuration → Storage Partition Configuration
- Network: Assign network
- Resource: Assign virtual machine to resource pool
- Virtual machine: Inventory → Create new, Configuration → Add new disk,
  Add or remove device

### Conversion is extremely slow

**Cause:** typically network bandwidth or source disk I/O bottleneck.

**Diagnosis:**

- Watch network utilization on source and target during the copy
- Check source disk performance (`Resource Monitor` on Windows)
- Verify the source NIC is not 100 Mbit (some old servers default to
  half-duplex)

**Resolution:**

- Schedule conversion during off-hours when source disk is less busy
- If on a 100 Mbit link, plan for 12+ hours per 100 GB used data
- Consider moving the source temporarily to a 1 Gbit network port

### Converted VM does not boot

**Cause:** typically driver incompatibility — the source had specific
storage controller drivers that do not apply to VMware Paravirtual SCSI
or LSI Logic SAS.

**Resolution:**

1. Boot the VM with a Windows install ISO mounted
2. Choose **Repair your computer → Troubleshoot → Command Prompt**
3. Inject the VMware Paravirtual SCSI driver into the boot image:
   ```
   dism /Image:C:\ /Add-Driver /Driver:D:\drivers\pvscsi /Recurse
   ```
4. Boot normally

For Linux: ensure `initramfs` includes the `vmw_pvscsi` and `vmxnet3`
modules, or use the LSI Logic / E1000 emulated drivers (less performant
but compatible).

### Converted VM has a different MAC address

**Cause:** ESXi assigns a new virtual MAC by default.

**Implication:** Windows licensing may reset, network MAC reservations
elsewhere may break, applications keyed to MAC may misbehave.

**Resolution:** edit the VM settings → Network adapter → set MAC address
manually to match the original physical NIC's MAC (only do this if the
physical machine is decommissioned to avoid duplication on the network).

---

## When P2V Is Not the Right Answer

P2V is a powerful tool, but consider these alternatives first:

| Scenario | Better approach |
|---|---|
| New deployment of a known application | Build a fresh VM from scratch |
| Old Windows XP / Server 2003 | Forget P2V; rebuild on supported OS |
| Linux with custom kernel modules | `virt-v2v` from a recovery boot instead |
| You want to migrate to non-VMware | CloneZilla, then attach the disk image |
| You need 100% identical state | Cold-clone the disk, then virtualize the image |

P2V works well when: the source is healthy, the OS is in active support,
the target is VMware, and you want minimal downtime.

---

## Disclaimer

VMware Converter 6.4 is the last version published by Broadcom at the
time of writing. It supports modern Windows and Linux source machines
but its compatibility with brand-new OS releases lags. Always verify
support for your specific source OS in the official Converter release
notes before starting a production migration.

For non-VMware destinations (including our current Proxmox VE stack),
this tool is not applicable; use `virt-v2v` or image-based clone
techniques instead.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
