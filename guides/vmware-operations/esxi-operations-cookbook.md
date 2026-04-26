# ESXi Operations Cookbook
## SSH KeepAlive, hardware audit and routine cluster hygiene

> **Operational procedures used during 2025–2026 across an 8-host ESXi
> cluster. Released as community reference; primary stack now on
> Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-8.0-green.svg)](https://www.vmware.com/)

---

## Overview

This cookbook covers small but important operational topics that do not
deserve a full guide each but recur in every cluster:

1. **SSH KeepAlive on guest VMs** — preventing idle disconnects
2. **Hardware verification across hosts** — auditing what is really in each
   host vs what was specified
3. **ESXi SSH access** — when to enable, when to disable
4. **Common quick-reference commands** — daily admin shortcuts

These are the "operations hygiene" topics that separate a stable cluster
from a fragile one.

---

## 1. SSH KeepAlive on Guest VMs

### The problem

In a cluster with multiple VMs, an SSH session that has been idle for a few
minutes often dies silently:

```
client_loop: send disconnect: Broken pipe
```

This happens because:

- NAT routers and firewalls drop idle TCP connections
- The session is not actively sending packets
- The TCP stack on either end has no way to detect the silent drop

### The solution: server-side KeepAlive

Configure `sshd` on each guest VM to send periodic keepalive probes.

### Procedure

On each guest VM:

1. Edit the SSH server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

2. Add or modify these two parameters:

```
ClientAliveInterval 300
ClientAliveCountMax 2
```

**What these mean:**

- `ClientAliveInterval 300`: send a keepalive probe every 300 seconds (5 min)
  if no data is received from the client
- `ClientAliveCountMax 2`: if 2 probes go unanswered, terminate the
  connection — total 600 seconds before disconnect, well within typical
  router NAT timeouts

3. Verify the configuration is valid:

```bash
sudo sshd -T | grep -i clientalive
```

Expected output:

```
clientaliveinterval 300
clientalivecountmax 2
```

4. Restart `sshd`:

```bash
sudo systemctl restart ssh
```

> **Heads up:** restarting `sshd` does not kill existing SSH sessions, but
> if the configuration is broken your existing session may be your last one.
> Always verify with `sshd -T` before restarting.

### Tracking which VMs have it applied

Maintain a simple inventory table:

| VM | IP (static) | Interval 300? | CountMax 2? | Verified |
|---|---|---|---|---|
| vm-app-01 | 192.168.X.X | YES | YES | YES |
| vm-app-02 | 192.168.X.X | YES | YES | YES |
| vm-data-01 | 192.168.X.X | YES | YES | YES |
| vm-monitoring | 192.168.X.X | YES | YES | YES |
| vm-build-srv | 192.168.X.X | YES | YES | YES |

This is small enough to keep up to date manually, and the audit forces you
to actually verify each VM rather than assuming.

### Client-side alternative

If you cannot modify the server (shared service, etc.), configure your local
SSH client. Edit `~/.ssh/config`:

```
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

This sends client-side probes — sufficient for most NAT scenarios. Server-
side is preferred because it works for any client.

---

## 2. Hardware Verification Across Hosts

### Why this matters

In a heterogeneous cluster (which is most real-world clusters), hosts often
look similar in vCenter but have meaningfully different hardware. This
matters when:

- Planning workloads — a host may have less RAM than expected
- Patching — different CPU generations may handle a kernel update differently
- Troubleshooting — knowing the exact NIC chipset may explain a network bug
- Capacity planning — actual GPU model and VRAM determines what fits

The trap is assuming hosts are identical because they are in the same
cluster. They rarely are.

### Audit methodology

For each host, document the following:

| Field | Where to find |
|---|---|
| CPU model | vCenter → Host → Configure → Hardware → CPU |
| Total RAM | Host → Summary → Memory |
| GPU model and VRAM | Host → Configure → Hardware → PCI Devices |
| ESXi version + build | Host → Summary → ESXi version |
| Primary NIC + driver | Host → Configure → Networking → Physical NICs |
| Storage controllers | Host → Configure → Storage → Storage Adapters |
| BIOS / firmware version | Host → Configure → Hardware → Health Status |

### Sample comparison table

| Field | HOST_A (spec) | HOST_B (actual) | Match? |
|---|---|---|---|
| CPU | AMD Threadripper PRO 9965WX | AMD Ryzen 7 5800X 8-Core | NO |
| RAM | 256 GB | 16 GB | NO |
| GPU | 1× RTX PRO 6000 96 GB | 1× RTX 2000 16 GB | NO |
| ESXi | 8.0.3 build 24677879 | 8.0.3 build 24677879 | YES |
| NIC primary | vmnic0 (`i40en` driver) | vmnic1 1 Gbit/s | NO |
| Identical? | — | — | NO |

The example above shows hosts in the same cluster with **completely
different hardware**. This is normal — the audit is what reveals it.

### Where the data comes from

For each row in the audit:

- Whenever possible: read directly from vCenter or the ESXi Host Client
- For things vCenter does not show clearly (e.g. specific GPU SKU): cross-
  check with the original purchase / spec
- Ask the senior architect or original installer if the spec is ambiguous

> **Document the source.** If you got the GPU model from the architect's
> memory rather than from a label or invoice, write that down. It is the
> difference between a verified audit and a guess.

### Programmatic audit via PowerCLI

For larger clusters, scripted audits beat manual ones:

```powershell
# Connect to vCenter
Connect-VIServer -Server <vcenter-fqdn>

# Hardware summary for all hosts
Get-VMHost | Select-Object Name, Model,
    @{N="CPU";E={$_.ProcessorType}},
    @{N="Cores";E={$_.NumCpu}},
    @{N="RAM_GB";E={[math]::Round($_.MemoryTotalGB,2)}},
    Version, Build |
    Format-Table -AutoSize

# Disconnect
Disconnect-VIServer -Confirm:$false
```

For ESXi-only environments without vCenter:

```bash
# SSH to each host, run:
esxcli hardware platform get
esxcli hardware cpu list | head -20
esxcli hardware memory get
esxcli hardware pci list | grep -i -E 'nvidia|amd|intel' -A 4
```

---

## 3. ESXi SSH Access — When and How

ESXi SSH is **disabled by default** for security reasons. The web UI and
vCenter API cover most operations, but for some maintenance tasks SSH is
the right tool.

### When you need SSH on the host

- Diagnosing boot or network issues that prevent the web UI from loading
- Running `esxcli` commands not exposed in the web UI
- Examining `/var/log/vmkernel.log` and other system logs in real time
- Manually editing `/etc/vmware/config` for advanced PCI passthrough tuning
- Recovering from a failed patch (rollback procedures)

### Enabling SSH temporarily

**vCenter:**

1. Hosts and Clusters → select the host
2. **Configure → Services**
3. Select **SSH** → **Start**
4. Optional: Set **Startup Policy** to `Start and stop manually`

**Direct via Host Client:**

1. `https://<host-ip>/`
2. **Manage → Services**
3. Select **TSM-SSH** → **Start**

**Direct via DCUI** (Direct Console UI, the yellow ESXi screen):

1. F2 → Login as root
2. Troubleshooting Options → Enable SSH

### Disabling after maintenance

ESXi raises a yellow alert when SSH is enabled — that is intentional. After
finishing maintenance:

1. Same path as above → **Stop SSH**
2. Acknowledge the alert

### Suppressing the alert (NOT recommended)

There is an Advanced Setting `UserVars.SuppressShellWarning = 1` that hides
the alert. **Do not use it.** The alert is a useful reminder that SSH is
enabled, and the cost of acknowledging it is zero.

### Hardening SSH on ESXi

When you do enable SSH, harden the configuration:

```bash
# SSH to the host, then:

# Limit authentication attempts
esxcli system settings advanced set -o /UserVars/ESXiShellTimeOut -i 600

# Auto-disable shell after timeout
esxcli system settings advanced set -o /UserVars/ESXiShellInteractiveTimeOut -i 600

# Verify
esxcli system settings advanced list -o /UserVars/ESXiShellTimeOut
esxcli system settings advanced list -o /UserVars/ESXiShellInteractiveTimeOut
```

These settings auto-stop the shell after 10 minutes of inactivity.

---

## 4. Quick Reference: Daily Admin Commands

### Host status

```bash
# Health summary
esxcli system version get
uptime

# Hardware overview
esxcli hardware platform get
esxcli hardware memory get
esxcli hardware cpu global get

# All PCI devices
esxcli hardware pci list

# Just GPUs
esxcli hardware pci list | grep -i -A 4 'nvidia\|amd\|intel arc'
```

### Storage

```bash
# Datastores
esxcli storage filesystem list

# LUNs
esxcli storage core path list

# NFS mounts
esxcli storage nfs list
```

### Networking

```bash
# Physical NICs
esxcli network nic list

# vSwitches
esxcli network vswitch standard list

# IP config
esxcli network ip interface ipv4 get

# Routing
esxcli network ip route ipv4 list
```

### VMs (without vCenter)

```bash
# Running VMs
vim-cmd vmsvc/getallvms

# Power state of one VM
vim-cmd vmsvc/power.getstate <vmid>

# Graceful shutdown
vim-cmd vmsvc/power.shutdown <vmid>

# Hard power off
vim-cmd vmsvc/power.off <vmid>

# Power on
vim-cmd vmsvc/power.on <vmid>
```

### Logs (during incidents)

```bash
# Kernel log (most useful for hardware issues)
tail -f /var/log/vmkernel.log

# Host management daemon
tail -f /var/log/hostd.log

# Authentication
tail -f /var/log/auth.log

# Quick search across all logs
grep -ri "<keyword>" /var/log/
```

---

## Disclaimer

These procedures were operated in our environment during 2025–2026. SSH
configuration changes carry risk if applied incorrectly — always verify
with `sshd -T` before restarting the daemon. Hardware audits should be
re-run after every hardware change or BIOS update.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
