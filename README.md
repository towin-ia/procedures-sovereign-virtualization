# procedures-sovereign-virtualization

> **Production-tested VMware ESXi procedures for sovereign on-premise infrastructure.
> Released to the community by TOWIN-IA — Zamora, Spain.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-7.x%20%7C%208.x-green.svg)](https://www.vmware.com/)
[![Proxmox VE](https://img.shields.io/badge/Proxmox%20VE-9.1.1-orange.svg)](https://www.proxmox.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 🇪🇸 Español

### ¿Qué es este repositorio?

23 guías técnicas operadas en producción durante 2025–2026 sobre un cluster
heterogéneo de hosts GPU corriendo VMware ESXi. Cubren GPU passthrough
(NVIDIA y AMD), operaciones VMware, recovery, migración hacia Proxmox VE
y referencia general.

Publicado para la comunidad técnica por **TOWIN-IA** (TYBSI SL · Zamora,
España) tras la migración de nuestra infraestructura primaria a
**Proxmox VE 9.1.1**, con presencia VMware reducida operando en paralelo.

### ¿Por qué publicamos esto?

La virtualización GPU para compute sobre hipervisor sigue siendo un dominio
con poca documentación pública de calidad. Los problemas que resolvimos en
nuestro entorno —desde regulación térmica de NVIDIA bajo passthrough hasta
recuperación de discos NVMe bloqueados por OSDATA— son los mismos que
encuentran otros operadores. Liberar nuestro archivo es la forma más
eficiente de devolver valor a la comunidad que nos enseñó.

### Estado de la infraestructura

| Período | Estado |
|---|---|
| 2025–2026 | VMware ESXi 8.0 + vCenter 7.0 sobre 8 hosts heterogéneos |
| Abril 2026 | Migración primaria a Proxmox VE 9.1.1 (5 hosts) |
| Actual | Proxmox como stack principal · ESXi reducido en paralelo |

### Cobertura de las guías

- ✅ NVIDIA GPU passthrough en ESXi (RTX PRO 6000, RTX 4000, RTX 5060, RTX 2000)
- ✅ AMD ROCm install + thermal management (W7800, RDNA 3)
- ✅ Instalación vCenter 7.0
- ✅ Patching crítico de ESXi con verificación GPU
- ✅ Operaciones de datastore, NTP, autostart, SSH KeepAlive
- ✅ Recovery de discos NVMe bloqueados (locked OSDATA)
- ✅ Bug report ROCm 6.4 + ESXi passthrough (gfx1100)
- ✅ Wake-on-LAN para clusters multi-host
- ✅ Migración P2V con VMware Converter
- ✅ Patrón de transición VM stateful entre hosts
- ✅ Migración completa ESXi → Proxmox VE (narrativa real)
- ✅ Synology OpenVPN multi-NIC (asymmetric routing fix)
- ✅ Windows 11 TPM/Secure Boot bypass para lab VMs
- ✅ Hardware notes para hosts GPU
- ✅ Glosario completo (100+ términos)

---

## 🇬🇧 English

### What is this repository?

23 technical guides operated in production during 2025–2026 on a
heterogeneous GPU host cluster running VMware ESXi. Topics include GPU
passthrough (NVIDIA and AMD), VMware operations, recovery, migration to
Proxmox VE and general reference material.

Released to the technical community by **TOWIN-IA** (TYBSI SL · Zamora,
Spain) after our primary infrastructure migrated to **Proxmox VE 9.1.1**,
with a reduced VMware footprint continuing in parallel.

### Why we are publishing this

GPU virtualization for compute under hypervisors remains a domain with
limited public quality documentation. The problems we solved in our
environment — from NVIDIA fan regulation under passthrough to recovery
of NVMe disks locked by OSDATA — are the same problems other operators
face. Releasing our archive is the most efficient way we found to return
value to the community that taught us.

### Infrastructure status

| Period | Status |
|---|---|
| 2025–2026 | VMware ESXi 8.0 + vCenter 7.0 on 8 heterogeneous hosts |
| April 2026 | Primary migration to Proxmox VE 9.1.1 (5 hosts) |
| Current | Proxmox as main stack · reduced ESXi continues in parallel |

### What the guides cover

- ✅ NVIDIA GPU passthrough on ESXi (RTX PRO 6000, RTX 4000, RTX 5060, RTX 2000)
- ✅ AMD ROCm install + thermal management (W7800, RDNA 3)
- ✅ vCenter Server 7.0 installation
- ✅ Critical ESXi patching with GPU verification
- ✅ Datastore operations, NTP, autostart, SSH KeepAlive
- ✅ Recovery of NVMe disks locked by OSDATA
- ✅ ROCm 6.4 + ESXi passthrough bug report (gfx1100)
- ✅ Wake-on-LAN for multi-host clusters
- ✅ P2V migration with VMware Converter
- ✅ Stateful VM transition pattern between hosts
- ✅ Complete ESXi → Proxmox VE migration (real narrative)
- ✅ Synology OpenVPN multi-NIC (asymmetric routing fix)
- ✅ Windows 11 TPM/Secure Boot bypass for lab VMs
- ✅ Hardware notes for GPU hosts
- ✅ Complete glossary (100+ terms)

---

## 📚 Index of Guides / Índice de Guías

### 🎮 GPU Passthrough

| Guide | Description |
|---|---|
| [AMD W7000 Multi-GPU on ESXi](guides/gpu-passthrough/amd-w7000-multi-gpu-esxi.md) | Complete configuration for AMD W7800/W7900 in PCI passthrough |
| [AMD Thermal Management](guides/gpu-passthrough/amd-thermal-management-esxi.md) | Empirical finding: AMD fans regulate natively on ESXi (unlike NVIDIA) |
| [NVIDIA Fan Control NVML Daemon](guides/gpu-passthrough/nvidia-fan-control-nvml-daemon.md) | Python daemon + systemd service for NVIDIA fan regulation |
| [NVIDIA GPU Passthrough on ESXi](guides/gpu-passthrough/nvidia-gpu-passthrough-esxi.md) | Required VM parameters, MMIO sizing, checklist |
| [AMD ROCm Install on Ubuntu 22.04](guides/gpu-passthrough/amd-rocm-ubuntu-install.md) | Step-by-step ROCm 7.2 installation procedure |

### 🔧 VMware Operations

| Guide | Description |
|---|---|
| [vCenter Server 7.0 Installation](guides/vmware-operations/vcenter-server-7-installation.md) | Two-stage GUI walkthrough + JSON CLI alternative |
| [Lifecycle Manager Patching](guides/vmware-operations/lifecycle-manager-patching.md) | Critical procedure for patching ESXi with GPU verification |
| [ESXi Datastore Operations](guides/vmware-operations/esxi-datastore-operations.md) | NFS, naming convention, inventory, VM recovery |
| [VMware Tools + RDP on Ubuntu](guides/vmware-operations/vmware-tools-rdp-ubuntu.md) | open-vm-tools and xrdp setup for Linux guests |
| [ESXi Operations Cookbook](guides/vmware-operations/esxi-operations-cookbook.md) | SSH KeepAlive, hardware audit, daily commands |
| [ESXi VM Autostart](guides/vmware-operations/esxi-vm-autostart.md) | Power event recovery configuration |
| [ESXi NTP CLI Override](guides/vmware-operations/esxi-ntp-cli-override.md) | Bypassing the recurring UI bug with esxcli |

### 🚨 Recovery & Troubleshooting

| Guide | Description |
|---|---|
| [ESXi NVMe Disk Recovery](guides/recovery-troubleshooting/esxi-nvme-disk-recovery.md) | When ESXi installs OSDATA on the wrong disk and locks it |
| [ROCm ESXi Passthrough Bug Report](guides/recovery-troubleshooting/rocm-esxi-passthrough-bug-report.md) | Documented bug: ROCm 6.4 + W7800 + ESXi crash |
| [Wake-on-LAN Cluster Setup](guides/recovery-troubleshooting/wake-on-lan-cluster-setup.md) | Remote power-on for multi-host infrastructure |
| [Windows 11 TPM/SecureBoot Bypass](guides/recovery-troubleshooting/windows-11-tpm-bypass.md) | For lab VMs and legacy recovery scenarios |

### 🔄 Migration

| Guide | Description |
|---|---|
| [Stateful VM Transition Pattern](guides/migration/stateful-vm-transition-pattern.md) | NAS-mediated synchronization for cross-host service moves |
| [P2V VMware Converter Migration](guides/migration/p2v-vmware-converter.md) | Physical to virtual migration with VMware Converter 6.4 |
| [ESXi to Proxmox VE Migration](guides/migration/esxi-to-proxmox-migration.md) | Real-world migration narrative + lessons learned |

### 🌐 Networking

| Guide | Description |
|---|---|
| [Synology OpenVPN Multi-NIC](guides/networking/synology-openvpn-multi-nic.md) | Fixing asymmetric routing on multi-NIC NAS hosting OpenVPN |

### 📖 Reference

| Guide | Description |
|---|---|
| [Architecture Overview](guides/reference/architecture-overview.md) | Operational context behind these 23 guides |
| [Hardware Notes for GPU Hosts](guides/reference/hardware-notes-gpu-hosts.md) | Procurement and configuration lessons |
| [Glossary](guides/reference/glossary.md) | 100+ terms used across the repository |

---

## 🚀 Where to Start

**🇪🇸 Si nunca has trabajado con clusters GPU virtualizados:**
1. Lee [Architecture Overview](guides/reference/architecture-overview.md) — contexto general
2. Lee [Hardware Notes](guides/reference/hardware-notes-gpu-hosts.md) — qué hardware funciona y por qué
3. Decide tu hipervisor: ESXi (las 23 guías) o Proxmox (próximamente otro repo)
4. Para problemas concretos, salta directo a la guía correspondiente

**🇬🇧 If you have never worked with virtualized GPU clusters:**
1. Read [Architecture Overview](guides/reference/architecture-overview.md) — general context
2. Read [Hardware Notes](guides/reference/hardware-notes-gpu-hosts.md) — what hardware works and why
3. Decide your hypervisor: ESXi (these 23 guides) or Proxmox (separate repo coming)
4. For specific problems, jump directly to the relevant guide

---

## 🤝 Contributing

We welcome contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

Especially valuable:
- Procedure corrections based on your environment
- Coverage of platforms we did not (Hyper-V, KVM standalone, Nutanix)
- Bug reports on procedures that did not work for you
- Translations to other languages

---

## 📖 Glossary

Many acronyms and product-specific terms are defined in the
[Glossary](guides/reference/glossary.md). When in doubt, check there
before opening an issue.

---

## ⚖️ License

Apache License 2.0 — see [LICENSE](LICENSE).

You are free to use these guides commercially, modify them, redistribute
them and incorporate them into your own documentation. Attribution is
appreciated but not required.

**No warranty.** These procedures were operated in our specific
environment. Always test in a development environment before applying to
production.

---

## 🏛️ About TOWIN-IA

**TOWIN-IA** is the sovereign AI infrastructure project of **TYBSI SL**,
based in **Zamora, Spain**. We build on-premise AI compute capacity for
European clients under European jurisdiction, with European-origin models
running on hardware we control.

Our infrastructure is operated under principles of **digital sovereignty**:
hardware in our datacenter, models from European vendors (Mistral, OLMo),
data that never leaves our racks, full compliance with EU regulations
(GDPR, NIS2, AI Act).

This repository is one expression of our commitment to giving back to the
technical community that makes our work possible.

🌐 [towinia.es](https://towinia.es) · ✉️ onpremise@towinia.es

---

## 📅 Repository History

| Version | Date | Notes |
|---|---|---|
| v1.0 | April 2026 | Initial public release · 23 guides |

---

## 🌟 Acknowledgments

To the operators, developers, and technical communities who make
on-premise infrastructure possible:

- The **AMD ROCm** team for an open-source GPU compute platform
- The **Proxmox Server Solutions** team (Austria) for sovereign virtualization
- The **VMware Communities** forum operators
- The **r/homelab** and **r/VFIO** communities
- The students from **IES Lliçà**, **CECAC Santa Coloma**, and
  **Salesianos Cádiz** who built and operated this infrastructure with us

---

**Built with rigor in Zamora, Spain.**
**Released to the community.**
