# Architecture Overview
## The infrastructure context behind these guides

> **Released alongside the technical guides in this repository to give
> readers the operational context for the procedures published here.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

---

## Why this document exists

The technical guides in this repository solve specific problems — patching
ESXi at scale, recovering a locked NVMe disk, controlling NVIDIA fans
under hypervisor passthrough, configuring multi-NIC NAS routing for
OpenVPN. Each guide is self-contained and assumes you know why you would
care about that problem.

This document gives you the **bigger picture**: what kind of infrastructure
generates these problems, how the components relate, and which guide
applies to which situation. Read this if you want to understand the
**operational context** before diving into specific procedures.

---

## The infrastructure shape

The procedures in this repository were developed and validated on a
**heterogeneous on-premise GPU compute cluster** with the following
characteristics:

### Compute layer

- **Multiple physical hosts** with mixed CPU generations
  (AMD Threadripper PRO, Threadripper, Ryzen)
- **Heterogeneous GPU configurations** per host: NVIDIA RTX PRO 6000 (96 GB),
  NVIDIA RTX 4000 / 5060 / 2000 (16–24 GB), AMD Radeon Pro W7800 (48 GB),
  AMD Radeon VII
- **GPU passthrough as the rule, not the exception** — every meaningful
  workload runs in a VM with one or more GPUs assigned via PCI passthrough

### Hypervisor layer

- **VMware ESXi 8.0** as primary hypervisor during 2025–2026
- **vCenter Server 7.0** for centralized management of the cluster
- **Migration to Proxmox VE 9.1.1** completed April 2026; reduced ESXi
  footprint continues in parallel for legacy workloads

### Storage layer

- **Local NVMe** datastores per host for latency-sensitive workloads
  (model files, vector stores, active databases)
- **Synology NAS (DS1621+)** with multiple physical NICs as shared
  storage hub: NFS for VMware datastores, SMB for general workloads,
  rsync targets for backups
- **Per-NIC VLAN segmentation** to prevent storage and management
  traffic from competing on the same wires

### Network layer

- Multiple VLANs: management, storage, VM workloads, OpenVPN remote access
- Mixed 1 GbE and 10 GbE interfaces
- OpenVPN Server on the NAS for remote access; multi-NIC routing fix
  required (see Synology guide)

### Software layer (inside guests)

- **Ubuntu 22.04 / 24.04 LTS** as primary guest OS
- **Windows 11** for occasional desktop / lab VMs
- Stateful services with local SQL (MariaDB), vector stores (Qdrant),
  web frontends (Open WebUI)
- LLM inference workloads using `llama.cpp` with CUDA (NVIDIA) and
  HIP/ROCm (AMD)

---

## Where each guide fits

The guides cluster naturally into operational categories. Use this map
to find the right document for what you are doing.

### "I am setting up a new host"

- **vCenter Server Installation** — install or upgrade the management
  layer first
- **NVIDIA GPU Passthrough on ESXi** — for hosts with NVIDIA GPUs
- **AMD ROCm Driver Installation on Ubuntu 22.04** — for AMD GPU guests
- **AMD W7000 Multi-GPU on ESXi** — multi-GPU host configuration
- **ESXi Datastore Operations** — naming convention, NFS mount

### "I need to recover from a problem"

- **ESXi NVMe Disk Recovery** — when ESXi installed itself on the wrong
  disk and locked it
- **ROCm ESXi Passthrough Bug Report** — known issue with W7800 + ESXi
  + ROCm 6.4 (and the workaround we used)
- **VMware Tools and RDP on Ubuntu** — standard guest tooling and
  troubleshooting

### "I need to operate the cluster day-to-day"

- **VMware Lifecycle Manager Patching** — security patching procedure
  with GPU passthrough verification
- **ESXi Operations Cookbook** — SSH KeepAlive, hardware audits, daily
  commands
- **ESXi VM Autostart Configuration** — recovery from power events
- **ESXi NTP CLI Override** — fixing the recurring UI bug
- **Wake-on-LAN Cluster Setup** — energy-saving cold/warm host management

### "I need to manage GPU thermals"

- **NVIDIA Fan Control NVML Daemon** — full code + systemd service for
  NVIDIA in passthrough
- **AMD Thermal Management on ESXi** — empirical finding that AMD does
  not need a daemon

### "I need to migrate or relocate workloads"

- **P2V VMware Converter Migration** — physical to virtual on ESXi
- **Stateful VM Transition Pattern** — moving a stateful service between
  hosts of different capacity using NAS as a bridge
- **Migration Guide: ESXi to Proxmox VE** — our own migration path
  (companion document)

### "I need to handle the network and access"

- **Synology OpenVPN Multi-NIC** — fixing asymmetric routing on multi-NIC
  NAS hosting OpenVPN
- **Windows 11 TPM/Secure Boot Bypass** — for lab/test Windows VMs

---

## The decisions behind the architecture

Reading the guides may reveal patterns. They are not accidental — they
reflect specific decisions:

### Decision 1: PCI passthrough over vGPU

We chose to pass entire physical GPUs to single VMs rather than use
NVIDIA vGPU or similar partitioning. Reasons:

- vGPU requires expensive licensing
- Workloads need full control of the GPU (CUDA contexts, memory model)
- Simplifies operations (one GPU = one VM = one workload)

Trade-off: less density (one workload per GPU instead of several), but
more predictable performance and no licensing cost.

### Decision 2: Local NVMe over shared block storage

Most workload data lives on local NVMe in each host. Shared NAS is used
for backups, model file distribution, and the OpenVPN server — not for
primary storage.

Reasons:

- Latency: local NVMe is microseconds; NFS is milliseconds
- Cost: NVMe is dramatically cheaper per GB than enterprise shared storage
- Independence: each host can survive an NAS outage

Trade-off: VM mobility is limited (no live migration with PCI passthrough
anyway), and data must be replicated to the NAS for cross-host availability
(see Stateful VM Transition Pattern).

### Decision 3: Heterogeneous on purpose

The cluster mixes AMD and NVIDIA, mixes consumer and workstation GPUs,
mixes Threadripper PRO and Ryzen CPUs.

Reasons:

- Different workloads have different GPU requirements (FLUX images vs
  LLM inference vs cybersecurity agents)
- Procurement reality: GPUs were acquired over time as needs evolved
- Resilience: no single vendor failure takes the whole cluster down

Trade-off: more documentation required (this repository), more knowledge
of each platform's quirks, no uniform tooling.

### Decision 4: VMware first, then Proxmox

We started on VMware ESXi for ecosystem maturity. We migrated to Proxmox
VE in April 2026 for sovereignty and licensing reasons. The VMware
guides remain relevant because:

- Many operators are still on VMware
- Several procedures (GPU passthrough configuration, MMIO sizing, NTP
  CLI fix) translate conceptually to other hypervisors
- The migration itself is documented (Migration Guide companion)

Trade-off: documentation has to span both platforms during the transition
period.

---

## What this is not

To set realistic expectations:

- **Not a hyperscaler-grade infrastructure.** This is on-premise,
  small-to-medium scale, 8–10 hosts, single site
- **Not vendor-perfect.** Multi-vendor, multi-generation, real-world
  trade-offs
- **Not a managed service.** Every problem in these guides was solved
  by a small operations team, often manually
- **Not a finished system.** Infrastructure evolves; the guides reflect
  the state at the time of writing

---

## Reading order recommendation

If you are new to this kind of cluster:

1. **This document** (you are here)
2. **Migration Guide: ESXi to Proxmox VE** — for the historical context
3. **vCenter Server Installation** — to understand the management plane
4. **AMD W7000 Multi-GPU on ESXi** — your first hands-on guide
5. **NVIDIA GPU Passthrough on ESXi** — comparison view for NVIDIA
6. **VMware Lifecycle Manager Patching** — operations after deployment

If you are debugging a specific problem, jump straight to the relevant
guide via the section "Where each guide fits" above.

---

## Contributing

This repository is open to community contributions. If you operate similar
infrastructure and have:

- Better solutions to problems we documented
- Extensions covering platforms we did not (Hyper-V, KVM standalone,
  Nutanix)
- Bug reports on procedures that did not work in your environment

Please open an issue or submit a pull request. See `CONTRIBUTING.md`
for details.

---

## Disclaimer

This overview describes infrastructure decisions specific to our
environment during 2025–2026. Different scales, budgets, regulatory
requirements and team capacities will lead to different decisions. The
guides themselves are general; this overview explains why they exist
in the form they do.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
