# Hardware Notes for GPU Compute Hosts
## What we learned procuring and configuring GPU hosts during 2025–2026

> **Practical hardware notes accumulated while building an on-premise GPU
> cluster for AI workloads. Released as community reference for operators
> facing similar procurement decisions.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

---

## Why this document exists

Most GPU hardware guides focus on the GPU itself. In our experience the
GPU is rarely the constraint — it is the platform around it. The wrong
motherboard, insufficient RAM, an underspecced PSU or a cheap PCIe
riser will cause more downtime than the GPU ever does.

This document captures the platform-level lessons we wish we had known
when procuring our first GPU hosts.

---

## CPU and platform

### Threadripper PRO vs Threadripper vs EPYC vs Ryzen

For GPU hosts running multiple GPUs in passthrough, the platform decision
matters more than CPU speed.

| Platform | Pros | Cons | Best for |
|---|---|---|---|
| Threadripper PRO (WRX80/WRX90) | 128 PCIe lanes, 8-channel ECC, multi-GPU friendly | Expensive, motherboard cost dominates | 3+ GPU hosts, datacenter use |
| Threadripper (TRX40/50) | 88 PCIe lanes, 4-channel, cheaper | Limited multi-GPU scaling beyond 2 cards | 2 GPU hosts, prosumer use |
| EPYC | Massive lanes, ECC, server-grade | High cost, requires server motherboard | Pure server deployments |
| Ryzen (X670/B650) | Cheap, fast cores | Only 24 PCIe lanes shared | 1 GPU max, edge devices |

**Our pattern:** Threadripper PRO for the heaviest hosts (3 GPUs, 256 GB
ECC), Threadripper for mid hosts (2 GPUs, 128 GB), Ryzen for single-GPU
edge nodes (16–32 GB).

### CPU cores: less than you think

For GPU compute, CPU cores are mostly idle. The GPU does the work.
Allocate enough cores for:

- Hypervisor overhead (~4 cores)
- Guest OS (~2–4 cores)
- Data preprocessing pipelines (varies; profile your workload)

We typically reserve **8–16 cores per VM** with a GPU. More than that is
usually wasted. Save the budget for RAM and PCIe lanes.

---

## Motherboard considerations

### PCIe slot layout matters more than slot count

A motherboard with "5 PCIe slots" may only have **2 slots wired at x16
electrical**. The rest are x8, x4, or shared with M.2 storage.

Always check the **electrical width** of each slot in the manual, not
just the physical width.

For multi-GPU hosts, prefer:

- 2× PCIe x16 (electrical) for the GPUs
- 1× PCIe x8 for a high-speed NIC if needed
- Remaining slots for storage controllers

### Bifurcation support

If you want to run 3+ GPUs or NVMe-on-PCIe in unusual configurations,
the motherboard must support **PCIe bifurcation** (splitting a x16 slot
into x4x4x4x4 or similar). This is set in BIOS and is highly
motherboard-dependent.

Verify bifurcation support before purchasing. Workstation boards (ASUS
WS, ASUS Pro WS, ASRock Rack) typically support it. Gaming boards often
do not.

### Above 4G Decoding and Re-Size BAR

These two BIOS settings are **mandatory** for GPUs with > 4 GB VRAM in
passthrough. Without them, the GPU appears with truncated BAR space and
the driver fails to initialize.

Both have been standard on workstation/server boards since ~2020. On
older or budget boards, verify in the manual that both are supported.

---

## Memory: ECC matters; capacity matters more

### ECC vs non-ECC

For 24/7 GPU compute hosts, ECC RAM is strongly recommended. Bit flips
do happen, especially under sustained high memory pressure.

- **Threadripper PRO + EPYC:** support ECC natively (use it)
- **Threadripper:** depends on motherboard; some support unbuffered ECC
- **Ryzen:** unofficial ECC support varies wildly by motherboard

If the platform supports ECC, use it. The cost premium is small relative
to the GPU costs you are already paying.

### Capacity sizing for GPU passthrough

A common mistake: under-spec'ing host RAM and discovering you cannot run
multiple GPU VMs simultaneously.

Rough rule:

```
Host RAM ≥ (Sum of all VM RAM allocations) + 16 GB hypervisor overhead
```

For VMs with PCI passthrough, you typically reserve all guest memory
(see GPU Passthrough guide). This means RAM is dedicated, not
overcommitted.

Example:

- 2 GPU VMs × 32 GB RAM each = 64 GB allocated
- 1 utility VM × 8 GB = 8 GB
- Hypervisor overhead = 16 GB
- **Minimum host RAM: 88 GB → round up to 96 or 128 GB**

### MMIO consideration (ESXi-specific, somewhat)

The MMIO sizing parameter (`pciPassthru.64bitMMIOSizeGB` on ESXi) reserves
host address space for GPU BARs. This does not consume RAM directly but
must fit within the motherboard's PCIe address space.

We saw issues on hosts with 128 GB RAM trying to host 3 GPUs of 96 GB
VRAM each — the MMIO requirement was higher than the available address
space. Resolution: either fewer GPUs per host, or more RAM (256 GB), or
move to a platform with larger address space.

---

## GPU selection

### Workstation vs consumer vs datacenter

| Class | Examples | When to use |
|---|---|---|
| Datacenter | NVIDIA H100, A100, AMD Instinct MI300 | Pure compute farms; budget allows |
| Workstation | NVIDIA RTX PRO 6000, RTX PRO 4000, AMD Radeon Pro W7800 | Sustained 24/7 compute, mixed workloads |
| Consumer | RTX 4090, RTX 5090, AMD RX 7900 XTX | Cost-sensitive deployments, single-GPU hosts |

Our cluster mixes workstation (RTX PRO 6000, W7800) and consumer (RTX
2000, RTX 4000, RTX 5060) GPUs based on workload requirements and budget.

### Workstation GPUs justify their price for 24/7 workloads

Consumer GPUs work, but for sustained compute they:

- Throttle more aggressively under thermal pressure
- Have shorter MTBF in continuous operation
- Often lack good fan profiles for sustained load
- Have less mature driver support for compute frameworks

Workstation GPUs (RTX PRO, Quadro RTX, AMD Radeon Pro) are designed for
sustained operation. The price premium is justified for production
inference servers.

### VRAM is the constraint, not flops

For LLM inference, you care about:

1. **VRAM capacity** — determines what model fits
2. **Memory bandwidth** — determines how fast tokens generate
3. **Compute (FLOPS)** — typically the *least* constrained

A 96 GB GPU running a quantized 70B model at 30 tok/s is more useful than
a 24 GB GPU running 13B at 80 tok/s, for most production scenarios. Plan
VRAM first, throughput second.

---

## Storage: NVMe is non-negotiable

### Why NVMe for VM datastores

For VM hosting, NVMe outperforms SATA SSD in ways that matter:

- Boot times for VMs (seconds vs tens of seconds)
- Snapshot operations
- Backup throughput
- Random I/O for databases inside VMs

The price difference between NVMe and SATA SSD per TB is now small
enough that there is rarely a reason to choose SATA for new builds.

### Multiple NVMe per host

For meaningful capacity in a GPU host, plan for 2–3 NVMe slots:

- 1× boot/system (small, can be SATA SSD)
- 1× hot data (NVMe Gen 4, 1–2 TB)
- 1× cold data or backup (NVMe Gen 4, 2 TB+)

ESXi's habit of installing OSDATA on whichever disk it picks first (see
NVMe Recovery guide) makes a dedicated boot device essential.

### USB boot for ESXi (recommended)

Install ESXi on a **dedicated USB stick** (8–32 GB), reserving all NVMe
disks for VM datastores. This is VMware's recommended best practice and
prevents the OSDATA-locking problem entirely.

---

## Networking

### 1 GbE is fine for management; 10 GbE matters for storage

Modern motherboards often include 1× 1 GbE + 1× 2.5 GbE or 10 GbE.

- **1 GbE** is enough for management and most VM traffic
- **10 GbE** matters for:
  - Storage (NFS to NAS, especially backup operations)
  - Live migration on Proxmox
  - High-throughput workloads

For GPU hosts that pull large model files from a central NAS, 10 GbE
saves real time. The model file fetch goes from ~10 minutes (1 GbE) to
~1 minute (10 GbE) for a 60 GB model.

### NIC chipset matters for hypervisors

Avoid Realtek-based NICs on GPU hosts. They work but are notoriously
flaky under hypervisor virtualization. Prefer:

- **Intel** (i225, i350, X710, X550) — best general-purpose support
- **Mellanox/NVIDIA** ConnectX (5, 6, 7) — premium, datacenter-grade
- **Broadcom** server NICs — OK, depends on driver support in your
  hypervisor

### Multi-NIC NAS deserves planning

If your NAS has multiple physical NICs, segment traffic by VLAN:

- Management VLAN
- Storage VLAN(s)
- VPN access VLAN

This prevents storage traffic from competing with management traffic on
the same wire — critical when a backup job is running.

The companion Synology OpenVPN guide documents the routing pitfalls of
multi-NIC NAS configurations; learn from our pain.

---

## Power and cooling

### PSU sizing

Sum the TDP of all major components and add 30–50% headroom:

- CPU: 250 W (Threadripper PRO under load) to 105 W (Ryzen)
- Each GPU: 250–450 W depending on model
- Drives, motherboard, cooling: ~50 W
- Headroom: 30–50%

Example: dual-GPU Threadripper PRO host:

```
CPU       250 W
2× GPU    700 W (350 W each, RTX 4000 ada / W7800)
Other     100 W
Subtotal  1050 W
+ 40%     1470 W → use a 1500 W PSU minimum
```

Cheap PSUs at the limit will cause silent failures that look like
hardware bugs. Spend on quality (Seasonic, Corsair RM-series, Be Quiet!
Dark Power) — it pays back in stability.

### Cooling for sustained load

GPU compute hosts run hot continuously. Plan for:

- **At least 2× front intake fans, 1× rear exhaust** in the case
- **Top exhaust** if the case supports it
- **CPU cooler rated for the CPU TDP** (not just compatible — rated)
- **Case airflow optimization**: cable management matters at sustained load

For multi-GPU hosts in a closed rack, ambient temperature management is
the limiting factor. Plan rack airflow before adding GPUs.

### Fan control under hypervisor

NVIDIA fans do not auto-regulate under ESXi passthrough. AMD fans do.
This is documented in the companion Thermal Management and NVML Daemon
guides — read them before specifying NVIDIA hosts.

---

## Specific procurement learnings

### Compatibility lists from VMware/Proxmox first

Before any major component decision, check:

- **VMware HCL:** https://www.vmware.com/resources/compatibility/
- **Proxmox compatibility:** less formal, but check the Proxmox forum
  for your specific hardware

Skipping this step has burned us — a card that worked in baremetal Linux
failed under ESXi passthrough due to subtle BAR mapping issues.

### Order spares of small components

For production hosts, keep on hand:

- 1× spare PSU (matching wattage)
- 1× spare boot device (USB stick or M.2)
- 1× spare CPU fan
- 1× spare network cable per host (especially 10 GbE DAC cables)

The cost is trivial compared to a host being down waiting for shipping.

### BIOS firmware updates BEFORE installing the hypervisor

BIOS updates can change PCI device IDs, enable/disable features (like
bifurcation), and fix passthrough bugs. **Update BIOS first**, then
install the hypervisor. Doing it in the other order can break GPU
passthrough or change device enumeration.

---

## Cost-benefit observations

After two years of operation, our observations on cost vs value:

| Component | Worth premium? | Why |
|---|---|---|
| Workstation GPU vs consumer | YES for 24/7 | Reliability, fan profiles, driver support |
| ECC RAM | YES if supported | Cheap insurance against memory errors |
| Premium PSU | YES | Cheap PSUs cause hard-to-debug failures |
| Threadripper PRO over Threadripper | DEPENDS | Only if you need 3+ GPUs or 256+ GB RAM |
| 10 GbE NIC | YES if you have a NAS | Time savings on every model fetch |
| Premium NVMe (Optane, datacenter) | NO for general use | Standard Gen 4 NVMe is fine |
| Liquid cooling | NO for servers | Adds failure modes; air is fine if rack-cooled |
| Server vs workstation chassis | DEPENDS | Server chassis in rack, workstation case if standalone |

---

## Disclaimer

These notes reflect our experience procuring and operating GPU hosts
during 2025–2026 in a small-to-medium scale on-premise environment.
Larger scales, regulated environments and different workloads will lead
to different decisions.

Hardware vendor quality varies. Specific models that worked for us may
have been revised, discontinued or replaced. Always verify current
generations and read recent reviews before purchasing.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
