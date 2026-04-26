# VMware Lifecycle Manager — Patching ESXi at Scale
## Step-by-step procedure for security-critical updates across a multi-host cluster

> **Procedure operated in production during 2025–2026 for an 8-host ESXi
> cluster with mixed AMD and NVIDIA GPU passthrough. Released as community
> reference; primary stack now on Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![vCenter](https://img.shields.io/badge/vCenter-7.0-blue.svg)](https://www.vmware.com/)
[![ESXi](https://img.shields.io/badge/ESXi-8.0-green.svg)](https://www.vmware.com/)

---

## Why this document

Patching ESXi hosts is operationally simple — a few clicks in vCenter
Lifecycle Manager. But on a cluster with **GPU passthrough VMs running
production AI workloads**, the simple action carries real risk:

- A bad patch can break GPU passthrough on reboot
- A VM may not return after Maintenance Mode if config drifted
- The order in which you patch hosts matters when some hosts have critical
  workloads

This guide is the procedure we wrote and followed in our environment, with
explicit checkpoints, GPU verification table, and rollback steps. It is
written for an operator who is competent with vCenter but has not patched a
GPU-heavy cluster before.

---

## Risk Summary

**Risk if you do NOT patch:** an attacker with network access who knows the
CVE can gain full hypervisor control. Root access to all VMs — agents,
client data, models, everything compromised.

**Risk of patching:** the host reboots. Low but real risk that something
fails: GPU passthrough breaks, a VM does not start, or the host does not
return. **For this reason we patch from least critical to most critical and
verify between each host.**

---

## Patching Order

Always work from least critical to most critical. **If something fails on a
host, STOP before touching the next one.**

| # | Host class | Priority logic |
|---|---|---|
| 1 | Test or sandbox host | If it breaks, no impact |
| 2 | Hosts running CPU-only agents | Easy to recover, no GPU dependency |
| 3 | Hosts with simple consumer GPUs | Active workload but low cost if it fails |
| 4 | Hosts with workstation GPUs without active agents | GPU complexity, no workload risk |
| 5 | Hosts with multi-GPU AMD/NVIDIA without active agents | Maximum GPU complexity, no workload |
| 6 | The vCenter host itself | Patch AFTER all managed hosts; vCenter migrating itself is risky |
| 7 | Hosts with active security agents (LEZO/audit equivalents) | Active workload; coordinate downtime |
| 8 | The most critical production host | LAST. Only with explicit approval and a planned window |

> **The most critical host:** schedule a nighttime or weekend window. Notify
> the entire team. The primary AI agent or production VM will be unavailable
> for ~30–60 minutes.

---

## Prerequisites

Verify all of these BEFORE starting the procedure:

- [ ] ESXi root passwords changed (do **not** patch with default credentials)
- [ ] vCenter access confirmed (`https://<vcenter-fqdn>:443` with
      `administrator@vsphere.local`)
- [ ] Patch ISO uploaded to Lifecycle Manager (or Online Depot configured)
- [ ] SSH terminal open in case direct host access is needed
- [ ] New ESXi passwords at hand
- [ ] NAS / shared storage reachable (in case rollback files are needed)
- [ ] Stakeholders notified that the patching window is starting

---

## Procedure

Repeat **all steps** for **each host** in the order from the table above.
**Do not skip steps.**

### Stage 1 — Verify the patch source in Lifecycle Manager

This stage is done **once**, before the first host.

1. Open vCenter web UI → log in as `administrator@vsphere.local`
2. Hamburger menu → **Lifecycle Manager**
3. In the left panel, look for **Imported ISOs** or **Image Depot**
   - If you see the ESXi update ISO (e.g. `VMware-ESXi-7.0U3x-XXXXXXX.iso`):
     proceed
   - If you see no ISO: **STOP**. Either upload one or use the Online Depot

#### Option A — Create Baseline from ISO

1. **Lifecycle Manager → Baselines → New Baseline**
2. Name: `ESXi-Security-Patch-<YYYYMMDD>`
3. Type:
   - **Host Upgrade** if the ISO is a newer version
   - **Host Patch** if it is a patch ZIP
4. Select the imported ISO as source → **Finish**

#### Option B — Create Baseline from Online Depot

1. **Lifecycle Manager → Settings** → verify "Download patches from default
   sources" is enabled
2. **Sync → Download Now** (can take 30–60 minutes)
3. **Baselines → New Baseline**
4. Name: `ESXi-Critical-Patches-<YYYYMMDD>`
5. Type: **Host Patch Baseline**
6. Criteria: select **Critical** and **Security** patches → **Finish**

**Checkpoint Stage 1:** screenshot the created baseline.

### Stage 2 — Attach the baseline to hosts

This stage is done **once**.

1. In vCenter → navigate to the Datacenter or Cluster containing the hosts
2. **Updates** tab → **Host Updates**
3. **Attach Baseline** (or **Attach Baseline Group**)
4. Select the baseline created in Stage 1 → **Attach**

The baseline is now linked to all hosts in the datacenter.

> **Alternative:** attach host-by-host if you want more control. For each
> host: click → **Updates** → **Host Updates** → **Attach Baseline**.

**Checkpoint Stage 2:** screenshot showing the baseline attached.

### Stage 3 — Scan compliance

1. Select the Datacenter or Cluster → **Updates → Host Updates**
2. **Check Compliance** (or **Scan for Updates**)
3. Wait 2–5 minutes per host

Each host shows a compliance state:

| State | Meaning | Action |
|---|---|---|
| **Compliant** (green) | Patch already applied | Do nothing |
| **Non-Compliant** (red) | Needs patching | Remediate |
| **Unknown** (grey) | Could not scan | Check connectivity |
| **Incompatible** | Patch does not apply to this version | Investigate |

**Checkpoint Stage 3:** screenshot of all hosts' compliance states. Save as
`compliance_scan_<YYYYMMDD>.png` in your documentation repository.

### Stage 4 — Prepare a host for patching

> **Repeat this section for each host, one at a time, in the priority order.**

#### 4A — Document pre-patch state

1. Select the host in vCenter (start with the lowest-priority host)
2. Note: ESXi version (Summary → ESXi version)
3. Note: build number (Summary → Build)
4. Note: VMs currently running on this host (Summary → Virtual Machines)
5. Screenshot the Summary screen → save as `pre_patch_<host>_<date>.png`

#### 4B — Enter Maintenance Mode

Maintenance Mode powers off or migrates VMs so the host can reboot cleanly.

1. Right-click the host → **Maintenance Mode → Enter Maintenance Mode**
2. Dialog options:
   - **Move powered off and suspended VMs to other hosts:** NO (only relevant
     with vMotion + DRS license; if you have DRS you can use it)
   - DRS recommendations: leave default
3. VMs power down automatically (Guest Shutdown if VMware Tools is running)
4. Wait until the host shows **Maintenance Mode** state (orange wrench icon)
5. If a VM does not power down within 5 minutes: power it off manually

> **If the host runs a critical agent or workload:** verify the agent has
> stopped cleanly before proceeding. `docker ps` (or equivalent) should show
> no running containers.

> **If this is the most critical host:** the entire team must know it is
> unavailable.

### Stage 5 — Remediate (apply the patch)

This is the actual update. The host updates and reboots.

1. With the host in Maintenance Mode, go to **Updates → Host Updates**
2. Select the baseline from Stage 1
3. Click **Remediate** (or **Stage and Remediate**)
4. Wizard screens:
   - **Baselines:** verify the correct baseline is selected → Next
   - **Hosts:** verify ONLY the host you want is selected → Next
   - **EULA:** accept if shown → Next
   - **Schedule:** **Immediately** → Next
   - **Options:**
     - "Disable any removable media devices": **YES**
     - "Retry entering maintenance mode": **YES**, timeout 60 minutes
     - "Ignore warnings": **NO** (we want to see issues)
   - **Review** → Finish
5. The process begins:
   - Patch / ISO downloads to the host
   - Update is applied
   - Host reboots automatically
   - Host reconnects to vCenter
6. Estimated time: **10–30 minutes** depending on the host and update size

> **During the reboot: do not touch anything. Do not close the browser tab.
> Do not try to SSH to the host. Wait.**

> **If after 45 minutes the host has not returned:** physically check the
> host. Verify it is not stuck on a BIOS screen or error. If there is an
> error on screen: photograph it and escalate.

### Stage 6 — Post-patch verification

The host has returned. Verify everything before exiting Maintenance Mode.

#### 6A — Verify version

- Select the host in vCenter
- Summary → ESXi version: must be the new version (compare to 4A notes)
- Summary → Build: must be a different (higher) build number
- If the version did NOT change: the patch was not applied. Check Recent
  Tasks for the error
- Screenshot: `post_patch_<host>_<date>.png`

#### 6B — Exit Maintenance Mode

- Right-click the host → **Maintenance Mode → Exit Maintenance Mode**
- Wait 1–2 minutes for the host to stabilize (icon back to green)

#### 6C — Restart VMs and verify

- Power on the VMs that were active before the patch (from 4A notes)
- Wait for each VM to fully boot
- Verify VMware Tools shows **Running** for each VM

#### 6D — Verify GPU passthrough (CRITICAL)

If the host has GPUs in passthrough, verify they are still functional.

| GPU type | Command in the VM | Expected | If it fails |
|---|---|---|---|
| NVIDIA (any) | `nvidia-smi` | All GPUs visible with correct VRAM | STOP, investigate |
| AMD (any RDNA / CDNA) | `rocm-smi` | All GPUs visible | STOP, investigate |
| Intel Arc / Flex | `intel_gpu_top` | GPU visible | STOP, investigate |

#### 6E — Verify agents / workloads

If the host runs an active agent or workload:

- HTTP healthcheck endpoint reachable? `curl http://<vm-ip>:<port>/health`
- Container orchestrator clean? `docker ps` / `kubectl get pods`
- Application logs free of errors?

If not responding within 15 minutes: investigate logs, GPU, network. Do not
proceed to the next host.

#### 6F — If GPU does not appear after the patch

- Do not patch any more hosts until resolved
- Verify in **ESXi → Configure → Hardware → PCI Devices** that the GPU is
  still in passthrough state
- If the GPU disappeared from PCI Devices: the patch changed something in
  the kernel. Escalate.
- If the GPU is in PCI Devices but the VM does not see it: verify VM config
  → Edit Settings → PCI Device. Sometimes you need to:
  - Remove the PCI device from the VM
  - Add it again
  - Restart the VM

**Checkpoint Stage 6:** for each patched host: new version + GPU OK + agent
OK. Screenshot each verification.

### Stage 7 — Re-scan compliance

After patching all hosts, verify everything is now Compliant.

1. vCenter → Datacenter → **Updates → Check Compliance**
2. All hosts should show **Compliant** (green)
3. If any remain Non-Compliant: check that Remediate completed without errors
4. Final screenshot: `compliance_final_<YYYYMMDD>.png`

**Final checkpoint:** all hosts Compliant + all GPUs OK + all agents OK.

---

## Visual Process Summary

For **each host** in the priority order:

```
1. Document pre-patch state (version, running VMs)        → screenshot
2. Enter Maintenance Mode (VMs power down)
3. Remediate (apply patch / ISO)
4. Wait for reboot (10-30 min — DO NOT TOUCH)
5. Verify new version
6. Exit Maintenance Mode
7. Power on VMs
8. Verify GPU passthrough (nvidia-smi / rocm-smi)
9. Verify agent / workload health
10. If ALL OK → next host
11. If GPU or workload FAILS → STOP, escalate
```

**Total time estimate:** 30–45 minutes per host. With 8 hosts: 4–6 hours if
everything goes well. We recommend splitting: 5–6 hosts in one day, the most
critical 2–3 in a planned window on a separate day.

---

## Rollback Procedures

If a host fails after patching:

### Option A — Host boots but GPU does not work

- SSH to the host: `esxcli hardware pci list | grep -i nvidia` (or amd)
- If the GPU appears in PCI: the issue is VM configuration, not ESXi
- Solution: Edit Settings of the VM → remove PCI device → add it again →
  restart VM
- If still not working: the patch broke the GPU driver in the ESXi kernel
- Solution: rollback (Option C)

### Option B — Host boots but VMs do not start

- Verify datastores: does the host see the same datastores as before?
- Verify networking: does `vmnic0` have an IP? Can you ping the gateway?
- If host is fine but VMs are not: the issue is the VM, not the patch

### Option C — Patch rollback

- If the host boots and the issue is the patch itself: SSH to the host
- List system snapshots: `esxcli software profile get`
- ESXi keeps a snapshot of the system before applying patches
- Rollback: `esxcli software profile update --depot=<original-depot-url>`
- Or restore from backup if you have one
- Last resort: reinstall ESXi from a USB ISO and re-import the host config

> **Before reinstalling: escalate to your senior architect or change board.**

### Option D — Host does not boot at all (stuck in BIOS or error)

- Physically attend the host
- Photograph the error screen
- If boot error: may need reinstall
- If stuck in BIOS: verify the boot disk is still configured
- **Do not attempt repair without proper review.**

---

## Hard Rules During Patching

- **One host at a time.** Never two in parallel
- **Verify GPU + agent BEFORE moving to the next host**
- **If anything fails: STOP.** Do not patch more hosts until resolved
- **Screenshots of every step:** they are the evidence the procedure was
  followed
- **The most critical host: only with explicit written approval and a
  planned window**
- **Save all evidence** in your shared documentation repository
- **Notify** anyone whose workload depends on the host being patched

---

## Disclaimer

This procedure was developed and refined during 2025–2026 in our specific
environment. ESXi patch behavior varies with hardware, firmware revisions
and patch contents. Always test in a non-production environment first.

GPU passthrough is particularly sensitive to kernel changes. Some patches
have been known to break passthrough; rollback procedures are essential.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
