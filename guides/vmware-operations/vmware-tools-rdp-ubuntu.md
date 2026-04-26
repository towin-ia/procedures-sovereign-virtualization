# VMware Tools and RDP on Ubuntu Guest VMs
## Open-source `open-vm-tools` and `xrdp` setup for daily operations

> **Standard procedure operated during 2025–2026 across our Ubuntu fleet on
> VMware ESXi. Released as community reference; primary stack now on
> Proxmox VE 9.1.1 (where `qemu-guest-agent` replaces `open-vm-tools`).**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04-orange.svg)](https://ubuntu.com/)

---

## Why this matters

Two small things make daily operations of a Linux VM on ESXi noticeably
better:

1. **`open-vm-tools`** — the open-source VMware Tools — gives ESXi visibility
   into the guest (graceful shutdown, IP reporting, time sync, clipboard
   copy/paste, dynamic memory ballooning).
2. **`xrdp`** — a Microsoft Remote Desktop Protocol server — lets you connect
   to the Ubuntu desktop from any RDP client (Windows Remote Desktop, mac
   Microsoft Remote Desktop, Linux Remmina). Faster and more responsive than
   the ESXi web console, and supports clipboard and file transfer.

Together they turn a "headless server" into a daily-driver desktop.

---

## Part 1 — Installing `open-vm-tools`

### On Ubuntu Server (no GUI)

```bash
sudo apt update
sudo apt install -y open-vm-tools
```

That is enough for ESXi to see the guest, report its IP, and trigger graceful
shutdowns from the Power menu.

### On Ubuntu Desktop

```bash
sudo apt update
sudo apt install -y open-vm-tools-desktop
```

The `-desktop` package adds clipboard copy/paste, drag-and-drop and
auto-resizing of the screen.

### Verification

```bash
# Service is running
systemctl status open-vm-tools

# Guest info reaching the host
vmware-toolbox-cmd timesync status
```

In vCenter or the ESXi Host Client, the VM Summary tab should now show:

- **VMware Tools:** `Running, version 1XXXX (Open-source)`
- IP address visible without needing to log in

### Important: console clipboard limitation

The ESXi web HTML5 console **does not allow copy/paste** for security
reasons, even with `open-vm-tools-desktop` installed. To use clipboard:

- Use the **VMware Remote Console** (a separate downloadable application)
- Or use SSH / RDP

---

## Part 2 — Installing `xrdp` for Remote Desktop

> **Use case:** any Ubuntu Desktop VM you want to operate from a Windows /
> Mac workstation as if it were local.

### Install

```bash
sudo apt update
sudo apt install -y xrdp
```

### Enable and start the service

```bash
sudo systemctl enable xrdp
sudo systemctl start xrdp
```

### Verify

```bash
sudo systemctl status xrdp
```

Look for `Active: active (running)`.

### Open the firewall port

If `ufw` is enabled (it is by default on many distributions):

```bash
sudo ufw allow 3389/tcp
```

If you only want to allow RDP from a specific subnet:

```bash
sudo ufw allow from 192.168.0.0/16 to any port 3389 proto tcp
```

### Add the user to the `ssl-cert` group

Ubuntu's `xrdp` reads the SSL certificate via group membership. Without
this step, sessions either hang at the login screen or you get a black
screen after auth.

```bash
sudo usermod -aG ssl-cert <username>
```

Replace `<username>` with the user you log in as (e.g. `admin`).

### Restart `xrdp`

```bash
sudo systemctl restart xrdp
```

### Connect from a client

- **Windows:** open Remote Desktop Connection → enter `<vm-ip>` →
  authenticate as the Linux user
- **macOS:** Microsoft Remote Desktop app → New PC → enter `<vm-ip>`
- **Linux:** Remmina or `xfreerdp /v:<vm-ip> /u:<username>`

---

## Part 3 — Common Issues and Fixes

### Issue: black screen after login

**Cause:** the `ssl-cert` group membership did not apply, or the user is
already logged in on the local console.

**Resolution:**

```bash
# Verify group membership
groups <username>
# Should include: ssl-cert

# If not:
sudo usermod -aG ssl-cert <username>

# Log out fully (not just close window) before reconnecting

# Make sure no console session is active for the same user
who
```

### Issue: `xrdp` allows login but session terminates immediately

**Cause:** Wayland session conflict. `xrdp` works with X11, not Wayland.

**Resolution:**

Edit `/etc/gdm3/custom.conf`:

```ini
[daemon]
WaylandEnable=false
```

Then:

```bash
sudo systemctl restart gdm3
```

Reboot the VM if the change does not take effect.

### Issue: connection refused

**Cause:** firewall blocks port 3389.

**Resolution:**

```bash
sudo ufw status
sudo ufw allow 3389/tcp
```

### Issue: `open-vm-tools` does not start

**Cause:** kernel mismatch after a major kernel upgrade.

**Resolution:**

```bash
sudo apt install --reinstall open-vm-tools
sudo systemctl restart open-vm-tools
```

### Issue: VM time drifts despite VMware Tools running

**Cause:** NTP and VMware Tools time sync conflict.

**Resolution:** pick one, not both.

```bash
# Disable VMware time sync
vmware-toolbox-cmd timesync disable

# Use systemd-timesyncd or chrony exclusively
sudo systemctl enable --now systemd-timesyncd
```

---

## Hardening Recommendations

### Limit RDP to specific source IPs

`ufw` rules can restrict to your management VLAN:

```bash
sudo ufw allow from 192.168.X.0/24 to any port 3389 proto tcp
```

### Disable RDP root login

Edit `/etc/xrdp/sesman.ini`:

```ini
[Globals]
AllowRootLogin = false
```

Then restart `xrdp`.

### Tunnel RDP over SSH

For traversal across less trusted networks, do not expose 3389 directly.
Tunnel:

```bash
ssh -L 3389:localhost:3389 <username>@<vm-ip>
```

Then connect your RDP client to `localhost:3389`.

### Enable session logging

```bash
sudo journalctl -u xrdp -f
```

Watch in another terminal during sensitive sessions to detect anomalies.

---

## Notes on Proxmox VE Migration

When migrating Linux VMs from ESXi to Proxmox:

- **Replace `open-vm-tools` with `qemu-guest-agent`** before migration
- The agent provides equivalent functionality (shutdown, IP reporting,
  filesystem freeze for backups)
- `xrdp` is hypervisor-agnostic — it works the same on Proxmox guests

```bash
# On Ubuntu guest before migration to Proxmox:
sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
sudo apt remove -y open-vm-tools open-vm-tools-desktop  # optional, can coexist
```

In Proxmox, enable the QEMU Guest Agent in the VM options:
**VM → Options → QEMU Guest Agent → Enable**.

---

## Disclaimer

These procedures were tested on Ubuntu 22.04 LTS and 24.04 LTS guests on
VMware ESXi 8.0. Behavior on Debian, Fedora or RHEL is similar but package
names differ (`xrdp` is universally available; the VMware Tools equivalent
package may be `open-vm-tools` or `open-vm-tools-desktop`).

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
