# Migration Guide: VMware ESXi to Proxmox VE
## A real-world transition narrative with lessons learned

> **Migration completed April 2026 from an ESXi 8.0 cluster to Proxmox VE
> 9.1.1. This document captures what we did, what we learned, and what
> we would do differently. Released as community reference for operators
> considering the same path.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

---

## Why we migrated

This is not a vendor-bashing post. VMware ESXi worked well for us during
2025–2026. The migration to Proxmox VE was driven by three concrete
factors:

### 1. Licensing and pricing

After Broadcom's acquisition of VMware, perpetual licenses were
discontinued and subscription pricing increased substantially. Our
projected three-year cost on ESXi/vCenter rose to a level that no longer
matched the operational value we extracted from the platform. Proxmox VE
is open source (AGPLv3 with optional Enterprise subscription).

### 2. Sovereignty

Our infrastructure exists to provide sovereign on-premise AI services to
European clients. Running it on a hypervisor from a US-headquartered
multinational created a coherence gap in the value proposition. Proxmox
Server Solutions is an Austrian company. The hypervisor is under European
jurisdiction and distributed under a copyleft license — sovereignty in
practice, not just in marketing.

### 3. Direct kernel access

Proxmox VE is Debian + KVM + LXC + Open vSwitch, with a thin management
layer on top. When something goes wrong, you have the entire Linux
toolchain available to debug. ESXi is a closed appliance with a custom
kernel and limited shell — debugging often requires VMware support, which
is not always responsive at the timescales we need.

---

## What we did NOT migrate (yet)

The migration is not 100%. We deliberately kept a reduced VMware
footprint:

- **vCenter on a dedicated ESXi host** — manages the few remaining
  VMware VMs
- **Select legacy VMs** that have not yet been re-validated on Proxmox

These continue to operate. The migration is **gradual**, not all-or-nothing.

This was a deliberate choice. Trying to migrate everything in one
weekend would have been reckless given the production load.

---

## Pre-migration architecture (ESXi)

| Layer | Component |
|---|---|
| Hypervisor | VMware ESXi 8.0 |
| Management | vCenter Server 7.0 |
| Cluster size | 8 physical hosts |
| Host CPUs | AMD Threadripper PRO + Threadripper + Ryzen mix |
| GPUs | NVIDIA RTX PRO 6000 + RTX 4000 + RTX 5060 + RTX 2000 + AMD W7800 + Radeon VII |
| Storage | Local NVMe per host + Synology NAS NFS |
| Networking | 1 GbE management + 10 GbE storage on selected hosts |

---

## Post-migration architecture (Proxmox)

| Layer | Component |
|---|---|
| Hypervisor | Proxmox VE 9.1.1 |
| Management | Proxmox Datacenter Manager 1.0.1 |
| Cluster size | 5 hosts on Proxmox + reduced VMware footprint |
| Host CPUs | Same physical hosts |
| GPUs | Same — passed through to guest VMs via `vfio-pci` |
| Storage | Same physical layout, reformatted for Proxmox local-lvm + ZFS |
| Networking | Proxmox SDN zones, VLANs preserved |

---

## Migration timeline (compressed)

The actual work spanned approximately three weeks of part-time effort.

**Week 1: Planning and preparation**

- Inventory of every VM, datastore, network configuration, snapshot, license
- Decision matrix for each VM: migrate, rebuild, retire, postpone
- Test installation of Proxmox on a single host to validate hardware
  compatibility (especially GPU passthrough)
- Backup of every VM in OVF format from ESXi
- Test of `qemu-img convert` from `.vmdk` to `.qcow2` on representative VMs
- Document the rollback procedure

**Week 2: First wave of migrations**

- Install Proxmox on hosts that had no critical workloads
- Form initial Proxmox cluster (3 hosts)
- Validate networking (VLANs, SDN, internal traffic)
- Migrate test VMs first
- Migrate one production VM, validate full functionality, take 48 hours
  to confirm stability before proceeding
- Document each migration with before/after evidence

**Week 3: Second wave + reduction of VMware footprint**

- Migrate remaining production VMs in priority order (least critical first)
- Decommission ESXi on freshly-emptied hosts and reinstall as Proxmox
- Add the freshly-installed nodes to the Proxmox cluster
- Keep one ESXi host with vCenter + a small set of VMs that needed more
  validation time
- Final cluster: 5 nodes on Proxmox, 1 host on ESXi

---

## What worked well

### `qemu-img convert` for the VMDK to QCOW2 conversion

```bash
qemu-img convert -p -O qcow2 source.vmdk destination.qcow2
```

This is the most reliable path. The `-p` flag shows progress. Conversion
time is roughly 1 minute per 10 GB on modern NVMe.

For VMDKs in OVF bundles:

```bash
# Extract OVF first
tar -xf source.ova

# Then convert each disk
for disk in *.vmdk; do
    qemu-img convert -p -O qcow2 "$disk" "${disk%.vmdk}.qcow2"
done
```

### Network preservation via Open vSwitch

Both ESXi and Proxmox can work with Open vSwitch. We were able to keep
the same VLAN tags and switch ports — the network team did not need to
reconfigure switches.

### GPU passthrough in Proxmox is simpler than in ESXi

In Proxmox, GPU passthrough is a checkbox in the VM config:

- VM → Hardware → Add → PCI Device
- Select the GPU
- Check **All Functions**, **PCI-Express**, **ROM-Bar**
- Save

No need to manually add `pciPassthru.use64bitMMIO` parameters or worry
about MMIO sizing — the underlying kernel handles it. The VM started with
the GPU on the first attempt, with no advanced configuration required.

### Live migration for non-passthrough VMs

Proxmox VE supports live migration between cluster nodes for VMs without
PCI passthrough. This was a quality-of-life improvement we did not have
on ESXi at our license tier.

For VMs with passthrough (most of our AI workloads), the same Stateful
VM Transition Pattern from the companion guide applies — neither ESXi
nor Proxmox can live-migrate a VM with PCI passthrough.

### Backup with Proxmox Backup Server

While not strictly necessary for the migration, deploying Proxmox Backup
Server on the NAS gave us deduplicated, incremental backups out of the
box. This replaced an ad-hoc backup setup we had on ESXi.

---

## What was harder than expected

### Boot mode mismatches

Some ESXi VMs were created with BIOS firmware. Migrating them directly to
Proxmox kept them in BIOS mode and they booted fine — but the long-term
plan is to migrate them to UEFI. This requires Windows guest reinstalls
or careful Linux GRUB reconfiguration.

**Lesson:** when creating new VMs going forward, always use UEFI from
the start.

### Network adapter drivers

Windows VMs migrated from ESXi often appeared with no network adapter
recognized after first boot on Proxmox. The fix is to install the
**VirtIO drivers** in Windows BEFORE shutting down on ESXi for migration:

```
1. On the source ESXi VM (Windows):
   - Mount the VirtIO ISO from https://fedorapeople.org/groups/virt/virtio-win/
   - Install all drivers (Network, Storage, Balloon, Serial)
   - Shut down

2. On the destination Proxmox:
   - Set the Network Adapter type to VirtIO
   - Boot — driver will load automatically
```

If you forgot step 1, you can boot the migrated VM with an emulated E1000
NIC, install the VirtIO drivers from the ISO, then change the NIC to
VirtIO afterward.

### vSAN equivalent does not exist (out of the box)

vSAN was not in our deployment, but for operators who used it: Proxmox
does not have a built-in equivalent. The closest options are:

- **Ceph** (built into Proxmox via the web UI) — distributed storage
  across cluster nodes; powerful but requires careful planning
- **ZFS replication** — for two-host scenarios with simpler needs
- **External shared storage** — NFS, iSCSI, FC — works the same as on ESXi

Our choice was local NVMe + ZFS replication for critical VMs + NFS for
shared assets. Ceph remains an option for the future if cluster size
grows.

### Permission model differences

ESXi/vCenter has a fine-grained role-based permission system that took
years to mature. Proxmox has its own RBAC system that is simpler but
different. Existing groups and roles do not migrate automatically — they
must be recreated.

For small teams (2–5 operators), this is a half-day of work. For larger
teams with many roles, this is a real project.

---

## Decisions to make before you start

### Decision 1: Big bang vs phased

We chose **phased**: keep both running, migrate VMs in waves. This is
slower but lower risk.

The big bang approach (everything in one weekend) only makes sense if:

- You have a tested rollback path
- You have several operators available simultaneously
- All VMs have been validated on Proxmox in advance
- You can tolerate a full-day or weekend service window

For most teams, phased migration is the safer call.

### Decision 2: Same hardware vs new hardware

We migrated on **the same hardware** (reformatted hosts as we emptied
them). This was cheap and used existing capacity.

Migrating to new hardware in parallel is cleaner (you keep the old
running until the new is fully validated), but requires roughly double
the hardware budget during the transition period.

### Decision 3: Preserve VM IDs and MACs?

VM identifiers in Proxmox are different (VMID is a number 100–999999,
not a UUID). MAC addresses can be preserved by manually setting them on
the new VM.

If your monitoring or billing depends on stable VM identifiers or MACs,
preserve them. Otherwise, accept new identifiers and update your
monitoring.

### Decision 4: Cluster boundaries

Proxmox clusters cannot span more than ~32 nodes practically (corosync
quorum becomes complex beyond that). For our 5-node initial cluster, this
is irrelevant. For larger deployments, plan cluster boundaries early.

### Decision 5: Storage layout

Proxmox supports many storage types — local LVM, local-lvm thin, ZFS,
Ceph, NFS, iSCSI, GlusterFS. The choice affects performance, snapshot
capability, replication options, and operational complexity.

For us: local-lvm thin per host + NFS shared from the NAS for non-
performance-sensitive VMs. Simple, well-understood, snapshot-capable.

---

## Lessons we will carry forward

1. **Document everything as you go.** The guides in this repository
   exist because we documented every step. This made the migration
   reproducible across hosts and saved hours of repeated trial-and-error.

2. **Validate per-VM, not per-batch.** Migrating five VMs at once and
   then validating is high-risk. Migrate one, validate fully, then the
   next.

3. **Keep the rollback path real.** Until the last ESXi host is
   decommissioned, you have a path back. Do not destroy datastores
   until you are certain.

4. **Open-source means more work, not less.** Proxmox is excellent, but
   you debug your own problems. Budget time for learning the underlying
   stack (Debian, KVM, Open vSwitch, Corosync). The investment pays off.

5. **Sovereignty has operational value beyond the principle.** Being
   able to read the source code of your hypervisor when something is
   weird is genuinely useful. We had two debugging sessions during
   migration where this saved hours.

6. **Cost savings are real but not immediate.** The first year on
   Proxmox costs more than ESXi (training, migration time, maybe an
   Enterprise subscription). Years 2 onward are dramatically cheaper.
   Plan with this in mind.

---

## What we would do differently

If we had to do it over:

1. **Test GPU passthrough on Proxmox earlier.** We assumed it would
   work and it did, but the validation could have happened before the
   broader migration began.

2. **Standardize on UEFI from day one.** Several legacy VMs need
   eventual UEFI conversion, which is busywork that could have been
   avoided.

3. **Install VirtIO drivers on all Windows VMs before migration.** A
   one-day project that saved many post-migration headaches per VM.

4. **Build the Proxmox Backup Server on day one of the migration.**
   We added it later; having it from the start would have provided
   verifiable backups during the transition.

5. **Communicate the timeline more aggressively.** Operators of services
   that depended on the cluster wanted more notice than we provided
   in the early stages.

---

## When ESXi is still the right choice

To be fair: Proxmox is not always the answer. ESXi remains the right
call when:

- You are deeply embedded in the VMware ecosystem (vRealize, NSX,
  Aria) and the integration cost of moving outweighs licensing cost
- You require certified support contracts (regulated industries)
- You need vMotion or DRS at scale and have the licenses
- Your team has decades of VMware expertise and limited time to learn
  a new platform
- The cost difference does not move your business case meaningfully

The migration calculus is specific to each organization. We made the
choice that fit ours. Yours may differ.

---

## Disclaimer

This narrative reflects our specific migration during March–April 2026
from an 8-host ESXi cluster to a 5-host Proxmox cluster (with reduced
ESXi footprint continuing). Hardware, scale, regulatory environment and
team experience all differ between operators. Use this as a reference
point, not a blueprint.

The technical details in the rest of this repository's guides remain
applicable to ESXi. A separate `proxmox-procedures` repository will
document Proxmox-specific procedures once enough material accumulates.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
