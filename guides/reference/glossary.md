# Glossary
## Terms used across the repository

> **Quick reference for terms, acronyms and product names used throughout
> the technical guides in this repository.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

---

This glossary is non-exhaustive and intentionally pragmatic. Definitions
are written from an operator's point of view, not a textbook. If a term
appears in a guide and is missing here, please open an issue.

---

## A

**Above 4G Decoding**
A motherboard BIOS setting that allows the system to address PCIe device
memory above the 32-bit (4 GB) boundary. **Mandatory** for GPU passthrough
on cards with > 4 GB VRAM. See: AMD/NVIDIA passthrough guides.

**ACS (Access Control Services)**
A PCIe feature that controls peer-to-peer access between devices.
Affects GPU passthrough; the parameter `pciPassthru.RelaxACSforP2P`
loosens this for multi-GPU VMs.

**`amdgpu`**
The open-source kernel driver for AMD Radeon GPUs in Linux. Integrated
into the kernel; provides full thermal control via `sysfs/hwmon`. Unlike
NVIDIA's proprietary driver, `amdgpu` retains fan regulation under ESXi
passthrough.

**`amdgpu-install`**
AMD's official installer script for the ROCm and graphics driver stacks
on Ubuntu and other supported distributions.

**AGPL (Affero GPL)**
Copyleft software license (v3) used by Proxmox VE. Requires source
disclosure for modifications, including those used over a network.

**Apache 2.0**
Permissive open-source license used by this repository. Allows
commercial use, modification and redistribution with minimal
requirements (attribution + license notice).

**API (Application Programming Interface)**
Programmatic access to a service. In context: vCenter API, Proxmox API,
Synology DSM API, NVML API.

**Asymmetric routing**
A network condition where outbound and inbound traffic for the same
session take different network paths. Common cause of "VPN connects but
no LAN access" issues. See Synology OpenVPN Multi-NIC guide.

**Autostart**
The ability of a hypervisor to power on VMs automatically when the host
boots. Critical for service availability after power events.

---

## B

**BAR (Base Address Register)**
PCIe device's memory-mapped address space. Modern GPUs have multiple
BARs covering hundreds of GB of address space (for VRAM access). Sizing
the host's MMIO to accommodate all BARs is critical for passthrough.

**Baseline (in vCenter Lifecycle Manager)**
A defined set of patches or upgrades to apply to ESXi hosts. Created
once, attached to hosts, then remediated.

**BIOS / UEFI**
Firmware that initializes hardware before OS load. UEFI is required for
modern OS like Windows 11 and is recommended for new VMs. BIOS still
exists for legacy compatibility.

**Bridge (network)**
A virtual network device that forwards frames between physical and
virtual interfaces. Used in KVM/QEMU/Proxmox to expose VMs to the LAN.

---

## C

**CARLOS, ISABEL, TORQUEMADA, etc. (referenced in source documents)**
Internal codenames for AI agents in our organizational deployment.
Removed from public documentation; mentioned in the source `.docx`
files only. These guides describe hypervisor and infrastructure
procedures, not the agents themselves.

**Ceph**
Distributed storage system supported natively by Proxmox VE. Provides
shared block storage across cluster nodes. Powerful but operationally
complex.

**`chrony`**
Modern NTP client/server for Linux. Used by Proxmox; replaces the older
`ntpd` daemon.

**CIFS / SMB**
Common Internet File System / Server Message Block — Windows-style file
sharing protocol. Synology and most NAS units expose shares via SMB.

**CLI (Command Line Interface)**
Text-based interaction with a system. In context: `esxcli`, `vim-cmd`,
PowerCLI, `qm` (Proxmox).

**CONTRIBUTING.md**
Standard file in open-source repositories explaining how to submit
contributions, report bugs, and follow project conventions.

**Corosync**
Cluster communication protocol used by Proxmox VE for quorum and node
membership.

**CSV (Certificate Signing Request)**
Cryptographic document submitted to a Certificate Authority to obtain a
signed certificate.

**CUDA (Compute Unified Device Architecture)**
NVIDIA's parallel computing platform and API for GPU compute. The
proprietary equivalent to ROCm/HIP.

---

## D

**Datastore**
Storage container in VMware ESXi where VM files (disks, configurations,
snapshots) reside. Can be local (NVMe, SSD) or shared (NFS, iSCSI).

**Datacenter Manager (Proxmox)**
Central management interface for multiple Proxmox VE clusters,
introduced in Proxmox VE 8+. Equivalent in spirit to vCenter for ESXi.

**DKMS (Dynamic Kernel Module Support)**
Linux framework that automatically rebuilds kernel modules when the
kernel updates. Used by AMD, NVIDIA and ZFS for keeping their out-of-tree
modules working across kernel upgrades.

**DRS (Distributed Resource Scheduler)**
VMware feature that automatically balances VM placement across cluster
hosts based on load. Requires Enterprise Plus license.

**DSM (DiskStation Manager)**
Synology's NAS operating system. Currently DSM 7.x.

---

## E

**EFI / UEFI**
Extensible Firmware Interface — modern replacement for BIOS. Required
for Windows 11 and recommended for all new VMs. Required for GPU
passthrough on most platforms.

**`esxcli`**
The primary command-line tool for managing ESXi hosts. Used for
configuration that the web UI cannot reliably perform (NTP override,
storage operations, advanced settings).

**ESXi (Elastic Sky X integrated)**
VMware's bare-metal hypervisor. Type-1 hypervisor; runs directly on
hardware. Currently versions 7.x and 8.x are supported.

---

## F

**Firewall (ESXi)**
ESXi has its own firewall that protects management services. Some
operations (NTP, SSH) require explicit ruleset enabling via `esxcli`.

**FQDN (Fully Qualified Domain Name)**
Complete hostname including domain (e.g., `vcenter.example.local`).
Required by vCenter installation; preferred over IPs for NTP and other
services.

---

## G

**`gfx1100`**
AMD's identifier for the W7800 / RX 7900 XTX architecture (RDNA 3).
Referenced in the ROCm ESXi Bug Report.

**GPU passthrough**
Assigning an entire physical GPU to a single VM via PCI passthrough.
Bypasses the hypervisor's GPU virtualization layer, giving the VM direct
control. Required for compute workloads that need full GPU access.

**Guest (VM)**
A virtual machine running on a hypervisor (the "host").

---

## H

**HA (High Availability)**
Cluster feature that automatically restarts VMs on a different host if
their original host fails. Available in vSphere with appropriate license,
or in Proxmox VE with built-in HA manager.

**HCL (Hardware Compatibility List)**
VMware's official list of certified hardware. Worth checking before any
major hardware purchase.

**HIP (Heterogeneous-compute Interface for Portability)**
AMD's CUDA-compatible programming API. Allows code written for CUDA to
run on AMD GPUs with minimal modification.

**`hostd`**
ESXi's host management agent. The process that handles vCenter
communication, web UI requests, etc. Restartable via
`/etc/init.d/hostd restart`.

**HSA (Heterogeneous System Architecture)**
AMD's compute runtime layer. Sits between the kernel driver and ROCm.
Closed-source library `libhsa-runtime64.so.1`; subject of the ROCm Bug
Report in this repository.

**hypervisor**
Software that runs and manages virtual machines. Type-1 (ESXi, Proxmox,
Hyper-V) runs on bare metal; Type-2 (VMware Workstation, VirtualBox)
runs as an application on a host OS.

---

## I

**IOMMU (Input-Output Memory Management Unit)**
Hardware feature that maps device DMA addresses to physical memory.
**Mandatory** for PCI passthrough. Called VT-d on Intel, AMD-Vi on AMD.

**`iptables`**
Linux firewall framework. Used in the Synology OpenVPN guide for NAT
and forwarding rules.

---

## K

**KVM (Kernel-based Virtual Machine)**
Linux's built-in hypervisor. Foundation of QEMU, libvirt, and Proxmox VE.

**Kernel parameters**
Boot-time options passed to the Linux kernel via GRUB. Used to enable
features like IOMMU (`iommu=pt`), or to load specific drivers
(`amdgpu.si_support=1`).

---

## L

**Lifecycle Manager (vCenter)**
VMware's tool for managing host updates and patching at scale. See the
Patching guide.

**Live migration**
Moving a running VM between hosts without downtime. Supported on Proxmox
for VMs without PCI passthrough; not possible (on either ESXi or
Proxmox) for VMs with passthrough.

**LXC (Linux Containers)**
Operating-system-level virtualization. Lighter than VMs but only for
Linux workloads. Used by Proxmox VE for some workloads.

---

## M

**Maintenance Mode (ESXi)**
A state in which an ESXi host can be safely shut down or patched. VMs
must be powered off or migrated before entering. Required step in the
Lifecycle Manager Patching procedure.

**MASQUERADE**
`iptables` NAT rule that rewrites source IPs of outgoing packets. Used
in OpenVPN setups to make VPN clients appear as the VPN server's LAN IP.

**MMIO (Memory-Mapped I/O)**
Mechanism for the CPU to communicate with devices via memory addresses.
GPUs use large MMIO regions. The ESXi parameter
`pciPassthru.64bitMMIOSizeGB` reserves host address space for these.

**MOK (Machine Owner Key)**
Linux kernel feature for signing custom modules so they can load with
Secure Boot enabled. Often needed for `nvidia` and `amdgpu` modules.

---

## N

**NAT (Network Address Translation)**
Rewriting IP addresses in packet headers, typically to allow private
addresses to communicate with public networks.

**NFS (Network File System)**
File-sharing protocol common in Linux/Unix environments. Used by ESXi
for shared datastores and by many backup setups.

**NTP (Network Time Protocol)**
Standard for synchronizing system clocks across networks. Critical for
log correlation, certificate validity, and storage protocols.

**NVME (Non-Volatile Memory Express)**
High-performance storage protocol for solid-state drives connecting via
PCIe. Standard for modern VM hosts.

**NVML (NVIDIA Management Library)**
NVIDIA's API for monitoring and controlling GPUs. Used by the fan
control daemon to bypass ESXi's I2C blocking.

---

## O

**OpenVPN**
Open-source VPN solution. Used in our infrastructure on a Synology NAS
for remote access. See Multi-NIC OpenVPN guide.

**Open vSwitch (OVS)**
Multi-layer virtual switch used by Synology DSM and Proxmox. Supports
VLAN tagging, advanced flow rules, and per-interface routing tables.

**OSDATA**
ESXi's system partition (VMFS-L). Lives on whichever disk ESXi was
installed on. Locks that disk from other use until ESXi is reinstalled
elsewhere. See ESXi NVMe Recovery guide.

**OVF / OVA (Open Virtualization Format)**
Industry-standard format for distributing virtual machines. OVA is a
single tar archive containing OVF descriptor + disk files.

---

## P

**Passthrough**
See "GPU passthrough" / "PCI passthrough". General term for assigning a
physical device directly to a VM.

**Patch baseline**
A defined set of patches in vCenter Lifecycle Manager. See Patching guide.

**PCIe (Peripheral Component Interconnect Express)**
The standard interconnect for modern GPUs, NVMe drives, and high-speed
network cards. Generations 3, 4, and 5 are common; speed differences
matter for GPU compute.

**PCIe bifurcation**
Splitting a single PCIe slot's lanes among multiple devices (e.g.,
x16 → x4×4 for four NVMe drives on a single slot). Motherboard support
required.

**Policy-based routing**
Routing decisions based on factors beyond just the destination IP — for
example, source IP or interface. Synology DSM uses per-interface routing
tables that require explicit VPN routes added.

**Proxmox VE**
Open-source virtualization platform combining KVM and LXC with a
web-based management interface. Developed by Proxmox Server Solutions
(Austria). Released under AGPLv3.

**Proxmox Datacenter Manager (PDM)**
Central management for multiple Proxmox VE clusters. New in Proxmox VE 8+.

**Proxmox Backup Server**
Companion product for deduplicated, incremental backups of Proxmox VE
VMs and containers.

**PuTTY**
Common SSH client for Windows. Mentioned in WoL and console-based
host configuration guides.

---

## Q

**QCOW2 (QEMU Copy-On-Write v2)**
KVM/QEMU's native disk image format. Supports snapshots, thin
provisioning, encryption. Target format for VMware-to-Proxmox migrations.

**QEMU (Quick EMUlator)**
Generic hardware emulator and virtualizer. Foundation of KVM
virtualization. Provides the `qemu-img` tool used for disk format
conversion.

**`qemu-guest-agent`**
Helper agent that runs inside guest VMs to communicate with the
hypervisor. Equivalent of VMware Tools for KVM/Proxmox.

**`qm`**
Proxmox VE's command-line tool for VM management. Equivalent to ESXi's
`vim-cmd` + `esxcli` combination for VM operations.

**Q4, Q6, Q8 (model quantization)**
Reduced-precision representations of LLM model weights. Q4 = 4-bit, Q8 =
8-bit. Smaller quantization = less VRAM but lower accuracy.

---

## R

**RAID (Redundant Array of Independent Disks)**
Disk redundancy schemes. RAID5 (parity across drives) commonly used on
NAS units for capacity + redundancy.

**RDM (Raw Device Mapping)**
ESXi's mechanism for exposing a physical disk directly to a VM, bypassing
VMFS. Less common than VMFS datastores.

**Re-Size BAR (Resizable BAR)**
PCIe feature allowing the OS to access the GPU's full VRAM as a single
resizable BAR. Required for modern GPUs with > 4 GB VRAM. See Above 4G
Decoding.

**ROCm (Radeon Open Compute)**
AMD's open-source GPU compute platform. Includes drivers, runtime
libraries (HIP, OpenCL), and developer tools. CUDA's main competitor.

**RPO / RTO**
Recovery Point Objective (how much data loss is acceptable) and Recovery
Time Objective (how quickly services must be restored). Backup planning
metrics.

---

## S

**SDN (Software-Defined Networking)**
Network configuration done in software rather than per-switch. Both
NSX (VMware) and Proxmox SDN provide this.

**Secure Boot**
UEFI feature requiring boot binaries to be signed by a trusted
authority. Often disabled on VMs because GPU drivers and custom kernels
require additional signing setup.

**SDMA (System DMA)**
DMA engine on AMD GPUs. Disabling it (`HSA_ENABLE_SDMA=0`) is one of the
workarounds attempted in the ROCm ESXi Bug Report.

**Snapshot**
Point-in-time capture of a VM's state. Supports rollback. Should be used
liberally before any risky operation. Should be deleted promptly after
verification — long-lived snapshots cause performance degradation.

**SSH (Secure Shell)**
Encrypted remote terminal protocol. Disabled by default on ESXi for
security; enable temporarily for maintenance.

**SMU (System Management Unit)**
Microcontroller on AMD GPUs and CPUs that handles power, thermal, and
clock management. Firmware mismatches between SMU and ROCm cause issues
(see ROCm Bug Report).

**Synology**
Taiwanese NAS manufacturer. Their DS1621+ is the storage hub in our
deployment.

**`sysctl`**
Linux interface for kernel tunables. Used to enable IP forwarding for
VPN setups.

**`systemd-timesyncd`**
Lightweight NTP client included in modern systemd-based Linux. Default
on Ubuntu Server.

---

## T

**TPM (Trusted Platform Module)**
Hardware (or virtual) chip for secure key storage. Required by Windows
11 by default. Bypassable for lab VMs (see TPM Bypass guide).

**Threadripper / Threadripper PRO**
AMD's high-end desktop / workstation CPU lines. The PRO line includes
ECC support and full-bandwidth PCIe lanes. Common choice for GPU
compute hosts.

**TSM-SSH**
ESXi's SSH service name as displayed in the Host Client Services UI.

**`tun0`**
The default OpenVPN tunnel interface on Linux. Carries VPN traffic
between the server and connected clients.

---

## V

**VAST.ai**
Marketplace for renting GPU compute capacity. Mentioned in the original
source documents (now sanitized out of the public guides).

**vCenter**
VMware's centralized management platform for ESXi. Required for many
advanced features (DRS, HA, Lifecycle Manager).

**VCSA (vCenter Server Appliance)**
The Linux-based virtual machine that runs vCenter Server. Replaced the
older Windows-based vCenter installer.

**VLAN (Virtual LAN)**
Logical network segmentation over a physical network. Used to separate
management, storage, and workload traffic.

**VMDK (Virtual Machine Disk)**
VMware's native disk format. Convertible to QCOW2 with `qemu-img convert`.

**VMware Converter**
VMware's P2V (physical to virtual) migration tool. Currently version 6.4
(Broadcom-revived). VMware-only target.

**VMware Tools / `open-vm-tools`**
Guest additions for VMs running on VMware ESXi. Provides graceful
shutdown, IP reporting, time sync, clipboard sharing. `open-vm-tools`
is the open-source version pre-packaged in modern Ubuntu.

**vMotion**
VMware's live migration technology. Requires Enterprise license; not
available for VMs with PCI passthrough.

**`vfio-pci`**
Linux kernel driver for PCI passthrough. Used by KVM/Proxmox to assign
devices to VMs. The Linux equivalent of ESXi's passthrough mechanism.

**VRAM**
Video RAM — the dedicated memory on a GPU. Determines how large a model
can fit in a single GPU. The primary scaling constraint for LLM
inference.

---

## W

**WoL (Wake-on-LAN)**
Network protocol for waking a powered-down machine via a special
"magic packet". See Wake-on-LAN Cluster guide.

**`wakeonlan` / `etherwake`**
Linux command-line tools for sending WoL magic packets.

**WireGuard**
Modern VPN protocol. Faster and simpler than OpenVPN. Not used in the
guides published here, but referenced as alternative in the OpenVPN
guide.

**Workstation chassis vs server chassis**
Workstation chassis (tower form factor) is appropriate for standalone
deployments. Server chassis (rack-mount) is appropriate for racked
multi-host deployments.

---

## X

**`xrdp`**
Open-source RDP server for Linux. Allows Windows Remote Desktop clients
to connect to Linux desktops. See VMware Tools + RDP guide.

---

## Z

**ZFS (Zettabyte File System)**
Advanced filesystem with built-in volume management, snapshots,
compression and replication. Common choice on Proxmox for VM storage.

---

## Acronyms Quick Reference

| Acronym | Expanded |
|---|---|
| BAR | Base Address Register |
| BIOS | Basic Input/Output System |
| CIFS | Common Internet File System |
| CLI | Command Line Interface |
| CUDA | Compute Unified Device Architecture |
| DKMS | Dynamic Kernel Module Support |
| DRS | Distributed Resource Scheduler |
| DSM | DiskStation Manager (Synology) |
| ECC | Error-Correcting Code (memory) |
| EFI | Extensible Firmware Interface |
| FQDN | Fully Qualified Domain Name |
| HA | High Availability |
| HCL | Hardware Compatibility List |
| HIP | Heterogeneous-compute Interface for Portability |
| HSA | Heterogeneous System Architecture |
| IOMMU | Input-Output Memory Management Unit |
| KVM | Kernel-based Virtual Machine |
| LXC | Linux Containers |
| MMIO | Memory-Mapped I/O |
| MOK | Machine Owner Key |
| NAT | Network Address Translation |
| NFS | Network File System |
| NTP | Network Time Protocol |
| NVMe | Non-Volatile Memory Express |
| NVML | NVIDIA Management Library |
| OVA | Open Virtual Appliance |
| OVF | Open Virtualization Format |
| OVS | Open vSwitch |
| P2V | Physical to Virtual |
| PCIe | Peripheral Component Interconnect Express |
| PDM | Proxmox Datacenter Manager |
| PSU | Power Supply Unit |
| QCOW2 | QEMU Copy-On-Write v2 |
| QEMU | Quick EMUlator |
| RAID | Redundant Array of Independent Disks |
| RDM | Raw Device Mapping |
| RDP | Remote Desktop Protocol |
| ROCm | Radeon Open Compute |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| SDN | Software-Defined Networking |
| SMB | Server Message Block |
| SMU | System Management Unit |
| SSD | Solid-State Drive |
| SSH | Secure Shell |
| TPM | Trusted Platform Module |
| UDP | User Datagram Protocol |
| UEFI | Unified Extensible Firmware Interface |
| VCSA | vCenter Server Appliance |
| VLAN | Virtual LAN |
| VMDK | Virtual Machine Disk |
| VPN | Virtual Private Network |
| VRAM | Video Random Access Memory |
| VSS | Volume Shadow Service (Windows) |
| WoL | Wake-on-LAN |
| ZFS | Zettabyte File System |

---

## Disclaimer

This glossary aims to be helpful, not definitive. Some definitions are
simplified for operational clarity. For authoritative definitions,
consult the official documentation of the relevant product or
technology.

If you find an error or want to add a term, please open a pull request.

---

**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
