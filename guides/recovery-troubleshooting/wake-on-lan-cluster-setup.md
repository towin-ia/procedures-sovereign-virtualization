# Wake-on-LAN Cluster Setup
## Remote power-on for multi-host infrastructure

> **Procedure operated in production for a multi-host cluster during 2025–2026.
> Released as community reference; primary stack now on Proxmox VE 9.1.1.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Linux](https://img.shields.io/badge/Linux-Debian%2FUbuntu-orange.svg)](https://www.debian.org/)

---

## Overview

Wake-on-LAN (WoL) is a network protocol that allows a powered-down machine to
be woken up by a special network frame (the "magic packet"). This guide covers:

- Enabling WoL at the BIOS / firmware level
- Verifying WoL support at the OS level
- Sending magic packets from a controller host
- Automating cluster-wide power-on with a Bash script
- Best practices for production multi-host clusters

**Why this matters in a homelab or small datacenter:** keeping nodes powered
off when idle saves significant energy. WoL turns each node into an
on-demand resource that wakes up only when a workload requires it.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| NIC supports WoL | Most modern Intel/Realtek/Broadcom NICs do |
| WoL enabled in BIOS/UEFI | Often called "Wake on LAN", "Power on by PCI-E", or similar |
| Network cable connected | Even with the host powered off |
| Controller host always on | One host in the cluster acts as the WoL sender |
| MAC addresses recorded | Required for sending the magic packet |

---

## BIOS / Firmware Configuration

The exact menu path varies by motherboard, but the relevant options are
typically named:

```
Wake on LAN:                    ENABLED
Wake on PCI / PCI-E:            ENABLED
Power on by PCI-E:              ENABLED
ErP / EuP Ready:                DISABLED   (this can block WoL on some boards)
```

Save and exit. Power down the host completely (not just reboot) and verify
the NIC link LED remains lit when the system is off — this indicates the NIC
remains powered for WoL.

---

## OS-Level Verification (Linux)

### Check NIC capabilities

```bash
# Find your network interface name
ip link show

# Check WoL support and current setting
sudo ethtool <interface>
# Look for: "Supports Wake-on: pumbg"
# And:      "Wake-on: g"   (g = magic packet enabled)
```

### Enable WoL on the interface (if not already)

```bash
sudo ethtool -s <interface> wol g
```

To make this persistent across reboots, add to `/etc/network/interfaces` or
the equivalent NetworkManager / systemd-networkd configuration. Example for
systemd-networkd:

```ini
[Link]
WakeOnLan=magic
```

---

## Installing the WoL Sender

On the **controller host** (the one that will send magic packets):

### Option A — `wakeonlan` (simpler)

```bash
sudo apt update
sudo apt install -y wakeonlan
```

### Option B — `etherwake` (alternative)

```bash
sudo apt install -y etherwake
```

---

## Sending a Magic Packet

### With `wakeonlan`

```bash
wakeonlan <MAC_address>
```

Example:

```bash
wakeonlan aa:bb:cc:dd:ee:ff
```

### With `etherwake`

```bash
sudo etherwake -i <interface> <MAC_address>
```

Example:

```bash
sudo etherwake -i eth0 aa:bb:cc:dd:ee:ff
```

> `etherwake` typically requires root because it sends raw frames.
> `wakeonlan` works as a normal user because it sends a UDP broadcast.

---

## Cluster-Wide Power-On Script

For multi-host clusters, automate sequential power-on with a Bash script.

### Recommended structure

Create `/opt/cluster/scripts/wol_all_hosts.sh`:

```bash
#!/bin/bash
# Cluster WoL — Power on all hosts sequentially

# Replace these MAC addresses with your real values
declare -A HOSTS=(
    ["host01"]="aa:bb:cc:dd:ee:01"
    ["host02"]="aa:bb:cc:dd:ee:02"
    ["host03"]="aa:bb:cc:dd:ee:03"
    ["host04"]="aa:bb:cc:dd:ee:04"
    ["host05"]="aa:bb:cc:dd:ee:05"
    ["host06"]="aa:bb:cc:dd:ee:06"
)

# Delay between hosts in seconds
DELAY=10

echo "=== Cluster WoL — starting at $(date) ==="

for hostname in "${!HOSTS[@]}"; do
    mac="${HOSTS[$hostname]}"
    echo "Waking $hostname ($mac)..."
    wakeonlan "$mac"
    sleep "$DELAY"
done

echo ""
echo "=== All magic packets sent ==="
echo "Allow 3-5 minutes for VMs to be available."
```

### Why a delay between hosts

Powering on multiple hosts simultaneously can cause:

- Inrush current spikes that trip circuit breakers
- Network broadcast storms during DHCP / mDNS discovery
- Storage subsystem race conditions if hosts share NFS / iSCSI

A 10-second delay between hosts is conservative and safe for typical setups.
Adjust based on your power infrastructure.

### Make executable and test

```bash
sudo chmod +x /opt/cluster/scripts/wol_all_hosts.sh
sudo /opt/cluster/scripts/wol_all_hosts.sh
```

### Expected output

```
=== Cluster WoL — starting at Thu Apr 24 14:32:15 CEST 2026 ===
Waking host01 (aa:bb:cc:dd:ee:01)...
Sending magic packet to 255.255.255.255:9 with aa:bb:cc:dd:ee:01
Waking host02 (aa:bb:cc:dd:ee:02)...
Sending magic packet to 255.255.255.255:9 with aa:bb:cc:dd:ee:02
...
=== All magic packets sent ===
Allow 3-5 minutes for VMs to be available.
```

---

## Adding a New Host

1. Boot the new host and identify its MAC address:
   ```bash
   ip link show | grep -A1 <interface>
   ```
2. Edit the WoL script:
   ```bash
   sudo nano /opt/cluster/scripts/wol_all_hosts.sh
   ```
3. Add a new entry to the `HOSTS` associative array:
   ```bash
   ["host07"]="aa:bb:cc:dd:ee:07"
   ```
4. Test individually first:
   ```bash
   wakeonlan aa:bb:cc:dd:ee:07
   ```
5. Then test the full script.

---

## Common Issues

### Host does not wake up

| Possible cause | How to verify |
|---|---|
| WoL disabled in BIOS | Check BIOS settings, look for power LED on NIC when off |
| WoL disabled in OS | `ethtool <iface>` should show `Wake-on: g` |
| NIC powered off | Some boards have an "ErP/EuP Ready" setting that disables NIC power when off — disable it |
| Magic packet on wrong subnet | WoL UDP broadcast is L2-bound; sender must be on same VLAN |
| Wrong MAC address | Re-check; some hosts have multiple NICs |

### Wakes intermittently

- Cheap unmanaged switches sometimes drop UDP broadcasts when ports are idle
- Try sending the packet 2–3 times with `for i in 1 2 3; do wakeonlan <mac>; done`
- Verify the controller host's NIC is properly broadcasting

### "Sending magic packet" succeeds but host does not wake

- 99% of cases are BIOS settings, not the script
- Test by physically observing the host's network LED — should light up when
  packet arrives
- Try a different switch port to rule out switch-specific issues

---

## Security Considerations

WoL packets are **not authenticated** by default. Anyone on your L2 segment
who knows a MAC address can wake up that host.

For most homelab and small datacenter scenarios this is not a concern because:

1. The L2 segment is private
2. Waking a host does not bypass any login
3. The attacker would still need credentials to do anything useful

For higher-security environments, consider:

- **SecureOn:** WoL with a 6-byte password embedded in the magic packet.
  Not all NICs support it.
- **VPN gateway:** require all WoL senders to be inside a VPN
- **Out-of-band management:** IPMI/iDRAC/iLO with proper authentication
  (more secure but more expensive)

---

## Best Practices for Production

1. **Document MAC addresses centrally** — keep an authoritative inventory.
   Update it when NICs change.
2. **Run the controller as a systemd timer** if you want scheduled cluster
   power-on (e.g. weekday mornings).
3. **Wait between hosts** — at least 10 seconds, more if you have heavy
   inrush or shared storage.
4. **Verify post-wake** — combine WoL with `ping` / SSH checks to know when
   each host is actually ready.
5. **Pair with safe shutdown scripts** — WoL is half the equation; you also
   need clean shutdown scheduling for energy savings.

### Example: combining WoL with health check

```bash
#!/bin/bash
# Wake host and wait for SSH to respond

MAC="aa:bb:cc:dd:ee:01"
IP="192.168.X.X"
TIMEOUT=300

echo "Waking $IP ($MAC)..."
wakeonlan "$MAC"

echo "Waiting for SSH..."
end=$((SECONDS + TIMEOUT))
while [ $SECONDS -lt $end ]; do
    if nc -z -w 2 "$IP" 22 2>/dev/null; then
        echo "Host $IP is up after $SECONDS seconds."
        exit 0
    fi
    sleep 5
done

echo "Timeout: host $IP did not respond within ${TIMEOUT}s."
exit 1
```

---

## Disclaimer

The configuration above was operated in our production environment for
approximately two years. WoL behavior depends heavily on motherboard
firmware, NIC driver and switch capabilities — your mileage will vary.

Always test WoL setup in a non-production environment first, and verify
post-wake health checks before relying on WoL for any automated workflow.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
