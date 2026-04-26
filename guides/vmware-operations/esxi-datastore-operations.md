# ESXi Datastore Operations
## Creation, naming, inventory and VM recovery on existing datastores

> **Procedures operated in production during 2025–2026 across an 8-host
> ESXi cluster with mixed local NVMe and NFS datastores. Released as
> community reference; primary stack now on Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-8.0-green.svg)](https://www.vmware.com/)

---

## Overview

Datastores are the storage abstraction that VMs live on. Even small ESXi
deployments quickly accumulate inconsistencies: hosts created at different
times have datastores called `datastore1`, `datastore1 (1)`, `Datastore1 (2)`
— with no way to tell which physical disk is which.

This guide covers four common datastore operations:

1. **Mounting an NFS datastore** from a NAS
2. **Renaming local datastores** with a consistent naming convention
3. **Inventorying datastores** across multiple hosts
4. **Recovering an existing VM** by registering its `.vmdk` on a new datastore

All procedures are done through the ESXi web UI (Host Client). vCenter
operations are similar but with slightly different navigation paths.

---

## 1. Mounting an NFS Datastore

NFS datastores are useful for:

- Centralized VM storage (one NAS, many hosts can mount it)
- Backup target
- Shared ISO library
- Disaster recovery (a VM's `.vmdk` can be mounted from any host)

### Procedure

1. Log in to the ESXi host: `https://<host-ip>/`
2. Navigate to **Storage**
3. Click **New Datastore**
4. Choose **Mount NFS datastore** → **Next**
5. Fill in:
   - **Name:** descriptive name (see naming convention below)
   - **NFS server:** NAS IP address
   - **NFS share:** export path on the NAS (e.g. `/volume1/vmware_shared`)
   - **NFS version:** typically v3 for compatibility (v4.1 if your NAS supports it)
6. Review summary → **Finish**

The datastore appears immediately in the host's storage list and can be used
for VM placement.

### NFS pre-requisites on the NAS

- NFS service enabled
- The export path's permissions allow the ESXi host's IP
- "No squash root" or equivalent option enabled (ESXi mounts as root)
- Sufficient free space for the intended workload

### Mount the same NFS share on multiple hosts

Repeat the procedure on each host. The datastore will appear with the same
name on all hosts as long as you use the same name during creation. This
enables manual `.vmdk` "migration" by re-registering on another host (since
you do not have vMotion in many small deployments).

---

## 2. Datastore Naming Convention

ESXi creates local datastores with names like `datastore1`. With multiple
hosts and mixed disk types, this becomes unmanageable.

### Recommended convention

Format: `<TYPE>_<MODEL>_<SIZE>_<HOST>`

Examples:

| Default name | Renamed to | What it means |
|---|---|---|
| `datastore1` | `NVME_WD_1TB_H02` | NVMe Western Digital, 1 TB, on Host 02 |
| `Datastore1 (1)` | `NVME_KIOXIA_2TB_H07` | NVMe Kioxia, 2 TB, on Host 07 |
| `Datastore1 (2)` | `NVME_WD_2TB_H08` | NVMe Western Digital, 2 TB, on Host 08 |
| `Datastore1 (3)` | `NVME_SAMSUNG_1TB_H09` | NVMe Samsung, 1 TB, on Host 09 |
| `datastore_nfs1` | `NFS_NAS01_VMW_4TB` | NFS export from NAS01, 4 TB |
| `datastore_ssd1` | `SSD_INTEL_S4510_960` | SATA SSD Intel S4510, 960 GB |

### Why this convention works

- **Type prefix** (`NVME` / `SSD` / `NFS` / `HDD`) makes performance class
  immediately visible
- **Model fragment** allows identifying a failing disk by datastore name
  without needing to look up the host inventory
- **Size suffix** prevents confusion when multiple disks of the same model
  exist
- **Host suffix** (`H02`, `H07`, etc.) tells you which physical host hosts
  the datastore — essential when you have many hosts and need to act fast

### Renaming procedure

1. Host Client → **Storage**
2. Right-click the datastore → **Rename**
3. Enter the new name → **Save**

The rename is immediate and does **not** affect running VMs. The internal
UUID remains the same.

> **Important:** if your VMs reference the datastore by name in any external
> automation (backup jobs, monitoring), update those references after renaming.

### Document the inventory

Maintain a central spreadsheet or Markdown table of all datastores across
hosts. Sample format:

| Host | Default name | Renamed | Disk | Capacity | Free | Notes |
|---|---|---|---|---|---|---|
| Host 02 | `datastore1` | `NVME_WD_1TB_H02` | WD SN850X | 1 TB | 47% | Production VMs |
| Host 07 | `Datastore1 (1)` | `NVME_KIOXIA_2TB_H07` | Kioxia CD8 | 2 TB | 38% | AI workloads |
| Host 08 | `Datastore1 (2)` | `NVME_WD_2TB_H08` | WD SN850X | 2 TB | 71% | Test/dev |
| Host 09 | `Datastore1 (3)` | `NVME_SAMSUNG_1TB_H09` | Samsung 980 | 1 TB | 12% | ⚠ Low free |

Update this inventory after every host change, datastore expansion or
decommission.

---

## 3. Inventory: Identify Datastores Below 10% Free

A datastore below 10% free space is a serious operational risk. Snapshots
fail to grow, VM live operations stall, and once it hits 0% the host can
panic.

### Manual identification

Host Client → **Storage** → look at the **Free** column. Anything below 10%
needs immediate attention.

### Programmatic check via `esxcli`

SSH to the host (SSH must be enabled, see operations cookbook):

```bash
esxcli storage filesystem list
```

Output includes mount point, size and free space. Easy to script for
multi-host alerting.

Example one-liner to flag low-space datastores across many hosts:

```bash
for host in <host-list>; do
  ssh root@$host "esxcli storage filesystem list | awk '
    NR > 2 && \$NF < (\$(NF-1) * 0.1) { print \"WARN \"\$1\" on '\$host'\" }'"
done
```

### Recovery actions when a datastore is full

- Delete unused snapshots (often the largest consumers)
- Move (`vmkfstools -i`) old VMs to a less full datastore
- Expand the underlying LUN (NFS) or replace the disk (local NVMe)
- Decommission unused VMs

---

## 4. Recovering a VM on a New Datastore

This is essential when:

- A datastore failed or was migrated and you have an orphaned `.vmdk`
- You moved a VM's files manually between datastores
- You imported an OVA or VMware Workstation `.vmdk`

### Procedure

1. Place the VM's `.vmdk` files on the target datastore (e.g. via NFS copy,
   `scp`, or by mounting the source datastore on the same host)
2. Host Client → **Virtual Machines → Create / Register VM**
3. Choose **Create a new virtual machine** → **Next**
4. Fill basic VM data:
   - Name (must match the original VM name if you intend to maintain
     references in monitoring)
   - Compatibility (choose the same as the source ESXi version or higher)
   - Guest OS family / version (must match what is inside the `.vmdk`)
5. Pick the target datastore where the VM folder will live → **Next**
6. **Customize settings:**
   - Adjust CPU / memory to match original
   - **Hard disk:** click **Add hard disk → Existing hard disk**
   - Browse to the target datastore → select the original `.vmdk` file
   - Remove the default new hard disk that the wizard created
7. Network adapter: select the appropriate port group
8. CD/DVD: leave empty unless installing
9. **Finish**

The VM is registered in the inventory pointing at the recovered `.vmdk`.

### Power-on and verification

1. Power on the VM
2. ESXi may ask: "I moved it" or "I copied it"
   - **I moved it** preserves the original UUID/MAC (use this if you are
     restoring from a previous datastore the VM lived on)
   - **I copied it** generates a new UUID/MAC (use this if it is a real
     copy you want to run alongside the original)
3. After boot, verify:
   - VMware Tools running (Summary tab)
   - Network connectivity from inside the VM
   - Application services healthy
4. Take a snapshot named `post_recovery_<date>` for safety

### Common issues during recovery

| Symptom | Cause | Fix |
|---|---|---|
| Wizard cannot see the `.vmdk` | Wrong datastore selected for browse | Pick the datastore where the file actually is |
| VM boots but no network | Old port group reference | Edit Settings → Network Adapter → re-select the port group |
| Different MAC after boot | Selected "I copied it" | If you want the original MAC, edit settings, paste the original MAC |
| VM does not boot ("no bootable device") | Disk attached to wrong SCSI controller type | Edit Settings → SCSI controller → match the original (LSI Logic SAS, VMware Paravirtual) |
| `Disk not found` warning | Multi-disk VM, only restored one `.vmdk` | Place all `.vmdk` files (and their flat files) before registering |

---

## Best Practices Summary

1. **Use NFS for shared storage** when you need flexibility across hosts.
   Local NVMe is faster but pins VMs to one host.
2. **Rename every datastore** the moment you create or first see it. The
   default names are operational debt.
3. **Maintain an inventory** of datastores across hosts. Update after every
   change.
4. **Alert on < 10% free space** programmatically. Do not rely on manual
   checks.
5. **Always snapshot before recovery operations.** Recovery wizards make
   mistakes — snapshots let you roll back.
6. **Document `.vmdk` recovery procedures** for VMs that matter. The first
   time you do a recovery should not be during a real incident.

---

## Disclaimer

These procedures were operated in our environment during 2025–2026.
Specific UI paths may vary slightly between ESXi 7.x and 8.x. NFS server
configuration is highly vendor-specific (Synology, TrueNAS, Pure Storage,
NetApp) — consult your NAS vendor's documentation for export configuration
details.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
