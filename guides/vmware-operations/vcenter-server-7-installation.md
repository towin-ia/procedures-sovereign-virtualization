# vCenter Server 7.0 Installation Walkthrough
## GUI installation against a standalone ESXi host

> **Operated in production during 2025–2026 to manage a multi-host ESXi
> cluster. A reduced VMware footprint (vCenter + select VMs) continues in
> parallel after the primary stack migrated to Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![vCenter](https://img.shields.io/badge/vCenter-7.0-blue.svg)](https://www.vmware.com/)
[![ESXi](https://img.shields.io/badge/ESXi-8.0-green.svg)](https://www.vmware.com/)

---

## Status note

vCenter 7.0 reached end of general support in October 2025; security patches
are still being released under extended support. We continue to operate it for
legacy workloads while the primary infrastructure runs on Proxmox VE.

This walkthrough covers the **GUI installer**, which is the friendliest path
for first deployments. The CLI (JSON template) installer is more powerful
for repeatable production deployments — it is referenced at the end.

---

## Overview

The vCenter Server installer for the **vCenter Server Appliance (VCSA)** is a
two-stage process:

1. **Stage 1 — OVA deployment:** the installer connects to a target ESXi host
   and deploys the VCSA virtual machine.
2. **Stage 2 — Configuration:** the appliance is started, networking and SSO
   are configured, and the management services come up.

Both stages run from the same ISO. Plan a 60–90 minute window for a clean
small deployment.

---

## Prerequisites

| Component | Requirement |
|---|---|
| Installer host | Windows 10/11 or recent Linux/macOS workstation |
| Target ESXi host | ESXi 7.0 U2 or later (ESXi 8.0 supported) with root credentials |
| Network | Static IP and DNS resolution available for the VCSA hostname |
| Compute capacity on ESXi | Tiny: 2 vCPU / 12 GB RAM<br>Small: 4 vCPU / 21 GB RAM<br>Medium: 8 vCPU / 29 GB RAM |
| Storage on ESXi datastore | Minimum 415 GB free (Tiny) up to 1.5 TB (Medium) |
| Time / NTP | NTP server reachable from the ESXi host |
| FQDN | Resolvable forward and reverse DNS recommended |

> **Recommendation:** create a **dedicated datastore for vCenter** to isolate
> it from workload VMs. We did this in our environment and it simplified
> later maintenance.

---

## Pre-install Checklist

Before starting the installer, confirm:

- [ ] Target ESXi root password
- [ ] Static IPv4 address reserved for vCenter
- [ ] Default gateway and netmask
- [ ] DNS servers (at least one)
- [ ] FQDN chosen for vCenter (e.g. `vcenter.example.local`)
- [ ] SSO domain name chosen (default: `vsphere.local`)
- [ ] SSO administrator password (will be set at install time)
- [ ] NTP server reachable from ESXi
- [ ] Datastore on the target host with enough free space
- [ ] Maintenance window of approximately 90 minutes

---

## Stage 1 — OVA Deployment

### Launch the installer

1. Mount the vCenter Server ISO (e.g. `VMware-VCSA-all-7.0.X-XXXX.iso`).
2. Navigate to `vcsa-ui-installer/`, choose your platform subdirectory:
   - `win32/` for Windows
   - `lin64/` for Linux
   - `mac/` for macOS
3. Run `installer.exe` (or the equivalent binary).

### Walkthrough

1. **Welcome screen** → click **Install**.
2. **Introduction** → **Next**.
3. **EULA** → tick **I accept** → **Next**.
4. **vCenter Server deployment target:**
   - **ESXi host or vCenter Server name:** the IP or FQDN of the target ESXi
   - **HTTPS port:** 443 (default)
   - **User name:** `root`
   - **Password:** the ESXi root password
   - **Next**
5. **Certificate warning:** if the ESXi host uses the default self-signed
   certificate, the installer warns about untrusted SSL. For a fresh install
   accept and continue. In production, replace the ESXi cert with a trusted
   one before installing vCenter.
6. **Set up vCenter Server VM:**
   - **VM name:** the display name in the inventory (e.g. `vcenter01`)
   - **Set root password:** the future appliance OS root password — keep this
     in a password manager, you will need it
   - **Confirm password** → **Next**
7. **Select deployment size:**
   - For < 100 hosts and < 1000 VMs: **Tiny** is enough
   - For typical small/medium deployments: **Small**
   - We use **Small** in our environment → **Next**
8. **Select datastore:**
   - Pick the dedicated vCenter datastore (recommended)
   - Optionally tick **Enable Thin Disk Mode** to save space initially
   - **Next**
9. **Configure network settings:**
   - **Network:** the port group on the ESXi host
   - **IP version:** IPv4
   - **IP assignment:** static
   - **FQDN:** the vCenter hostname (e.g. `vcenter.example.local`)
   - **IP / netmask / gateway / DNS** as planned
   - **Next**
10. **Ready to complete Stage 1** — review all values → **Finish**.

### Wait for OVA deployment

- Stage 1 typically takes **15–25 minutes** depending on storage speed
- The installer shows a progress bar and creates the VM on the target host
- When complete, click **Continue** to proceed to Stage 2

---

## Stage 2 — Appliance Configuration

### Walkthrough

1. **Stage 2 introduction** → **Next**.
2. **Appliance configuration:**
   - **Time synchronization mode:** choose between
     - **Synchronize time with ESXi host** (simpler, but couples vCenter to host time)
     - **Synchronize time with NTP servers** (recommended) — provide NTP server addresses
   - **SSH access:** **Enabled** (recommended for troubleshooting; you can
     disable later)
   - **Next**
3. **SSO configuration:**
   - **Create a new SSO domain** (typical for first deployment)
   - **SSO domain name:** `vsphere.local` (default; do not use your AD domain)
   - **SSO username:** `administrator` (read-only, system-defined)
   - **SSO password:** strong password — this is the master credential
   - **Confirm password** → **Next**
4. **CEIP (Customer Experience Improvement Program):**
   - Up to you — joining is optional
   - **Next**
5. **Ready to complete** — review → **Finish**.
6. **Confirmation dialog:** "You will not be able to pause or stop the install
   from completing once it has started." → **OK**
7. Wait. Stage 2 typically takes **10–20 minutes**.

### Verify successful installation

When Stage 2 completes, the installer shows:

- The vCenter web UI URL (typically `https://<vcenter-fqdn>/`)
- The appliance management URL (typically `https://<vcenter-fqdn>:5480/`)

Open both URLs in a browser:

- Web UI → log in as `administrator@vsphere.local` with the SSO password
- Appliance management → log in as `root` with the OS root password

---

## Post-install Hardening

### Replace the self-signed certificate

vCenter installs with a self-signed certificate by default. For production:

1. Generate a CSR through the vCenter Certificate Manager
2. Submit to your CA (internal AD CS or a public CA like Let's Encrypt)
3. Install the signed certificate via the Certificate Manager

### Configure backup

Use the appliance management UI (port 5480) to configure file-based backup to
SFTP, FTPS or NFS. Schedule **daily backups** at minimum.

### Enable two-factor authentication

If you have an Active Directory or LDAP back-end:

1. Add the identity source in **Administration → SSO → Configuration**
2. Configure smart card or RSA SecurID authentication

### Review default permissions

The default `administrator@vsphere.local` is too powerful for routine work.
Create individual user accounts in your identity source and grant minimum
necessary roles (e.g. **VirtualMachineUser**, **NetworkAdministrator**) to
each operator.

---

## Connecting an ESXi Host to vCenter

After vCenter is up:

1. Log in to the web UI as `administrator@vsphere.local`
2. **Inventory → Hosts and Clusters**
3. Right-click the datacenter → **Add Host**
4. Provide the ESXi host FQDN/IP, root credentials
5. Accept the host certificate fingerprint when prompted
6. Choose the lockdown mode (we use **Normal**)
7. Confirm and wait for the host to be added (usually 1–2 minutes)

> The host's web UI remains accessible after joining vCenter, but **all
> management** should go through vCenter from this point — direct ESXi
> changes can drift from vCenter's view.

---

## Common Issues

### "vCenter Server installation failed: failed to start services"

**Common cause:** DNS resolution issue. vCenter requires forward AND reverse
DNS for its FQDN.

**Resolution:**
- SSH to the appliance (port 22 or 5480 BASH shell)
- `nslookup <vcenter-fqdn>` and `nslookup <vcenter-ip>`
- Both must resolve to each other
- Fix DNS, then run `service-control --start --all` on the appliance

### Installer cannot connect to ESXi target

**Common causes:**
- Wrong ESXi root password
- ESXi host firewall blocking the installer's IP
- Target ESXi has the **vSphere HA** agent in a transient state

**Resolution:**
- Test SSH login as `root` to the ESXi host first
- Verify ESXi web UI is reachable from the installer
- Reboot the ESXi host if it has been running with errors

### "Insufficient resources" warning

**Cause:** the target ESXi datastore or memory does not meet the deployment
size minimums.

**Resolution:**
- Pick a smaller deployment size (Tiny if available)
- Free up space on the datastore or use a different one
- Increase the host's memory if possible

### Stage 2 hangs at "Initializing services"

**Cause:** typically time skew between the appliance and the ESXi host.

**Resolution:**
- SSH to appliance: `chronyc sources` and verify NTP sync
- If broken: `chronyc -a 'burst 1/2'` and `chronyc -a makestep`
- Re-run the failed Stage 2 step from the wizard

---

## CLI / JSON Template Installation (Production)

For repeatable production deployments, use the CLI installer with a JSON
template. Example fragment:

```json
{
  "__version": "2.13.0",
  "__comments": "Sample VCSA deployment template",
  "new_vcsa": {
    "esxi": {
      "hostname": "<esxi-target>",
      "username": "root",
      "password": "<password>",
      "deployment_network": "VM Network",
      "datastore": "<datastore-name>"
    },
    "appliance": {
      "thin_disk_mode": true,
      "deployment_option": "small",
      "name": "vcenter01"
    },
    "network": {
      "ip_family": "ipv4",
      "mode": "static",
      "ip": "<vcenter-ip>",
      "dns_servers": ["<dns1>", "<dns2>"],
      "prefix": "24",
      "gateway": "<gateway>",
      "system_name": "<vcenter-fqdn>"
    },
    "os": {
      "password": "<root-password>",
      "ntp_servers": "<ntp-server>",
      "ssh_enable": true
    },
    "sso": {
      "password": "<sso-password>",
      "domain_name": "vsphere.local"
    }
  }
}
```

Run with:

```bash
./vcsa-deploy install \
    --accept-eula --no-ssl-certificate-verification \
    /path/to/template.json
```

This is the supported approach for automated deployments and CI/CD pipelines.

---

## Additional Resources

- [VMware vCenter Server documentation](https://docs.vmware.com/en/VMware-vSphere/index.html)
- [vCenter sizing guidelines](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.vcenter.install.doc/GUID-A0746A3C-AE10-4035-B89E-D1B1E33CA1B0.html)
- [vCenter lifecycle manager guide](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.vsphere.lcm.doc/GUID-8AB6A57F-EA86-444B-A6CE-DEA28FC1B7DF.html)

---

## Disclaimer

vCenter 7.0 is in extended support as of October 2025. New deployments
should consider vCenter 8.0 or, for sovereign and license-free environments,
**Proxmox Datacenter Manager** as we use today. This guide remains accurate
for operators maintaining existing 7.0 environments.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
