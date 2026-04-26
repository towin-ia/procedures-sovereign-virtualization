# VM Autostart Configuration on ESXi Standalone
## Ensuring services come back after host reboot

> **Procedure operated in production during 2025–2026 across an ESXi
> cluster. Released as community reference; primary stack now on
> Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![ESXi](https://img.shields.io/badge/ESXi-7.x%20%7C%208.x-green.svg)](https://www.vmware.com/)

---

## Purpose and Scope

This document establishes the procedures and best practices for configuring
automatic VM startup on **standalone ESXi hosts**. The goal is to guarantee
that critical services come back online automatically after a host reboot
or power outage.

**Applicable to:** any standalone ESXi host where VMs must be available
without manual intervention after a power event.

> **Note:** if your environment uses vCenter with HA/DRS clustering, the
> cluster manages VM placement and restart policies. The procedure below
> is for standalone hosts where each ESXi manages its own VMs directly.

---

## Why VM Autostart Matters

| Benefit | Why it matters |
|---|---|
| Availability | Services restore automatically after failures or maintenance |
| Reduced downtime | Eliminates the need for manual VM startup |
| Disaster recovery | Faster RTO (Recovery Time Objective) |
| Operational efficiency | Reduces administrative workload after power events |

Without autostart configured, a power outage can leave critical services
offline indefinitely until an operator manually intervenes.

---

## Global Host Configuration

### 1. SSH access to the host

```bash
ssh root@<esxi-host-ip>
```

> If SSH is not enabled, see the ESXi Operations Cookbook for how to
> temporarily enable it.

### 2. Verify current autostart configuration

```bash
esxcfg-advcfg -q | grep -i autostart
```

This shows the current global autostart settings.

### 3. Configure global startup delay (optional)

Sets the delay between sequential VM startups. Recommended: 30 seconds.

```bash
esxcli system settings advanced set -o /Startup/AutoStart/Delay -i 30
```

A delay between VMs prevents simultaneous load spikes (CPU, I/O, network)
when many VMs start at once.

---

## Enabling Autostart per VM

### Method 1 — vSphere Web Client (GUI)

1. Open `https://<esxi-host-ip>/`
2. Select the VM in the inventory
3. Right-click → **Edit Settings**
4. Find **VM Auto Start**
5. Set **Autostart: Enabled**
6. Configure **Startup Delay** (seconds before this VM starts)
7. Click **OK**

### Method 2 — Command line (`esxcli`)

For a specific VM:

```bash
esxcli vm settings general set -e true -v "<vm-name-or-id>"
```

For all VMs (automated script):

```bash
for vmid in $(esxcli vm process list | grep vmid | awk '{print $1}'); do
    esxcli vm settings general set -e true -v "$vmid"
done
```

> **Caution:** the script above enables autostart for **every** running VM.
> Review your VM inventory and exclude any test/dev VMs that should not
> auto-start.

---

## Verification and Testing

### List VMs with autostart enabled

```bash
vim-cmd vmsvc/getallvms | awk 'NR>1 {print $1, $2}' | while read id name; do
    echo "VM: $name (ID: $id)"
    vim-cmd vmsvc/get.config $id | grep -i "autostart"
done
```

### Practical test

1. Power off the ESXi host (or trigger a controlled reboot)
2. Observe that VMs power on automatically in sequence
3. Verify all services are available after the boot cycle completes

**Successful test:** all VMs powered on automatically and all services
became available within the expected timeframe.

> **Recommendation:** schedule a quarterly test of the autostart sequence
> in a maintenance window. This is the only way to know it actually works
> when you need it.

---

## Recommended Configuration

| Parameter | Recommended value | Rationale |
|---|---|---|
| Global Startup Delay | 30 seconds | Avoids simultaneous load spikes |
| Shutdown Behavior | Guest Shutdown | Clean per-VM shutdown via guest tools |
| Boot order | By service priority | Database → Backend services → Applications |
| Per-VM delay | 15–30 seconds (if critical) | Extra spacing between critical VMs |

---

## Boot Order Best Practice

Plan the boot sequence by service dependency:

1. **Database VMs first** — applications need a working DB to connect to
2. **Backend / API services next** — once the DB is up
3. **Frontend / web services last** — depend on backends being ready
4. **Test/dev VMs** — typically not autostarted at all

For a typical 3-tier application:

```
T+0   Database VM           autostart enabled, delay 0
T+30  Backend API VM        autostart enabled, delay 30
T+60  Frontend web VM       autostart enabled, delay 60
```

The total cold-start time for the stack is approximately 60 seconds
plus each VM's individual boot time.

---

## Best Practices

| Practice | Why |
|---|---|
| Plan the boot order | Services come up in dependency order |
| Configure adequate delays | Avoids resource contention and failed boots |
| Document the inventory | Keep a record of which VMs autostart and which do not |
| Monitor startup logs | Review `/var/log/messages` after each cold boot |
| Run periodic tests | Simulate reboots quarterly to validate the configuration |
| Consider redundancy | For critical services, use clustering instead of (or in addition to) autostart |

---

## Common Issues

### VM does not start automatically

1. Verify autostart is enabled for that VM:
   ```bash
   vim-cmd vmsvc/get.config <vmid>
   ```
2. Review host logs:
   ```bash
   tail -f /var/log/messages
   ```
3. Check VM file integrity in the datastore
4. Verify the VM's datastore is mounted and accessible at boot time

### VMs start slowly or in parallel (causing CPU spikes)

1. Increase the global startup delay:
   ```bash
   esxcli system settings advanced set -o /Startup/AutoStart/Delay -i 60
   ```
2. Verify host has adequate resources (CPU, memory, I/O headroom)
3. For storage on a shared NAS, verify the NAS is fully ready before
   ESXi attempts VM startup (NAS-dependent boot delays may apply)

### Autostart works after power-on but not after `reboot`

This typically indicates timing issues with the storage subsystem. Local
NVMe is ready immediately at boot; NFS-mounted datastores take longer.

Resolution: increase global startup delay, or move latency-sensitive VMs
to local storage.

---

## Migration Note for Proxmox VE

When migrating to Proxmox VE, the equivalent feature is per-VM:

- VM → **Options → Start at boot** → Yes
- VM → **Options → Start/Shutdown order** → set numeric priority + delay

Proxmox handles boot ordering more granularly than ESXi standalone — you
can specify exact priority numbers and per-VM delays without scripting.

---

## Disclaimer

These procedures were operated in our environment during 2025–2026.
Behavior may vary slightly between ESXi 7.x and 8.x. Changes to autostart
configuration carry low but real risk — always test in a maintenance
window first, with the option to manually power on VMs if autostart fails.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
