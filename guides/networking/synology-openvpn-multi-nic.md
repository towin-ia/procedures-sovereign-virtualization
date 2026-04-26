# Synology OpenVPN with Multi-NIC NAS
## Solving asymmetric routing and policy-based routing issues

> **Solution validated in production during 2025–2026 on a Synology
> DS1621+ NAS with multiple LAN interfaces and an OpenVPN server.
> Released as community reference; the asymmetric routing problem is
> common to any multi-NIC NAS hosting a VPN endpoint.**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Synology](https://img.shields.io/badge/Synology-DSM%207.x-blue.svg)](https://www.synology.com/)
[![OpenVPN](https://img.shields.io/badge/OpenVPN-2.4%2B-orange.svg)](https://openvpn.net/)

---

## The Problem

You set up OpenVPN Server on a Synology NAS that has multiple LAN
interfaces (e.g., LAN1, LAN2, LAN3, plus a 10 GbE NIC). Clients can
connect to the VPN successfully — they get an IP in the VPN tunnel range,
the connection establishes, no errors. But once connected they **cannot
access LAN resources**:

- Cannot SMB-browse shared folders
- Cannot SSH to LAN hosts
- Cannot ping LAN devices
- Sometimes cannot even ping the NAS's own LAN IPs

This is **not** a misconfigured OpenVPN server. The server is working.
The problem is at the **routing layer** of DSM, specifically how Synology
implements **policy-based routing** for multi-interface NAS units.

---

## Root Cause

Synology DSM uses **policy-based routing tables**, one per physical
interface, named `ovs_eth0-table`, `ovs_eth1-table`, etc. Each table is
populated with routes specific to that interface.

When a packet originates from one of the NAS's LAN IPs, DSM looks up
the routing table associated with that IP's interface. If the destination
network — including the VPN tunnel network (`10.8.0.0/24` by default) —
is **not present** in that interface's routing table, the packet is
dropped or routed incorrectly.

By default, **the OpenVPN tunnel route is only added to the main routing
table**, not to the per-interface tables. Result: traffic from the VPN
clients arrives at the NAS, but reply packets cannot find their way back.

This is **asymmetric routing**: incoming on one path, outgoing on a
different path that does not know about the VPN client.

---

## Symptoms

| Test | Bad result | What it means |
|---|---|---|
| `ping <vpn-client>` from NAS | Works | Outbound route exists in main table |
| Client `ping <nas-lan-ip>` | Fails | Reply traffic cannot route back |
| Client SSH to LAN host | Fails | Same routing issue |
| Client SMB browse | Fails | Same |
| `ip route get <vpn-client-ip>` | Wrong source IP | Confirms the asymmetric routing |

---

## The Fix (Three Components)

A complete, persistent fix has three parts:

1. **iptables FORWARD rules** allowing traffic between the VPN network
   (`10.8.0.0/24`) and the LAN
2. **NAT MASQUERADE** rules so VPN clients appear as if they are on the
   LAN
3. **Policy routing entries** adding the VPN network to each interface's
   routing table

All three must be present, and all three must persist across NAS reboots.

---

## Step 1 — iptables Rules

These rules go on the NAS itself.

```bash
# Allow forwarding between LAN and VPN
sudo iptables -A FORWARD -i tun0 -j ACCEPT
sudo iptables -A FORWARD -o tun0 -j ACCEPT

# NAT: VPN clients appear as the NAS's LAN address
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -j MASQUERADE
```

> **Note:** the OpenVPN tunnel network is `10.8.0.0/24` by default. If
> you changed it, substitute your actual network. Check by running
> `ip addr show tun0` on the NAS.

### Verify

```bash
sudo iptables -L FORWARD -n -v | grep tun0
sudo iptables -t nat -L POSTROUTING -n -v | grep 10.8.0.0
```

You should see ACCEPT rules for `tun0` and a MASQUERADE rule for the VPN
network.

---

## Step 2 — Policy Routing Entries

This is the part most documentation misses. For each physical interface
on the NAS, you must add the VPN network to that interface's routing
table:

```bash
# Find your interface table names
ip rule list

# Typical names on DSM 7.x with Open vSwitch:
# ovs_eth0-table, ovs_eth1-table, ovs_eth2-table, etc.
```

For **each** interface table, add the VPN route:

```bash
sudo ip route add 10.8.0.0/24 dev tun0 scope link table ovs_eth0-table
sudo ip route add 10.8.0.0/24 dev tun0 scope link table ovs_eth1-table
sudo ip route add 10.8.0.0/24 dev tun0 scope link table ovs_eth2-table
# ... repeat for every interface table ...
```

### Verify

```bash
sudo ip route show table ovs_eth0-table | grep tun0
# Expected: 10.8.0.0/24 dev tun0 scope link
```

You should see a `10.8.0.0/24 dev tun0 scope link` entry in **every**
interface table you added it to.

---

## Step 3 — IP Forwarding

```bash
# Verify it is enabled
sysctl net.ipv4.ip_forward
# Expected: net.ipv4.ip_forward = 1

# If not, enable it
sudo sysctl -w net.ipv4.ip_forward=1
```

For persistence, add to `/etc/sysctl.conf`:

```
net.ipv4.ip_forward = 1
```

---

## Making It Persistent (Reboot-Safe)

DSM does not preserve manual `iptables` rules or policy routes across
reboots. You need a startup script.

### Create the restore script

`/usr/local/etc/rc.d/openvpn-restore.sh`:

```bash
#!/bin/sh
# Restore VPN routing on Synology DSM
# Place at: /usr/local/etc/rc.d/openvpn-restore.sh
# Make executable: chmod +x /usr/local/etc/rc.d/openvpn-restore.sh

# Wait for the OpenVPN tunnel to be up
for i in $(seq 1 30); do
    if ip addr show tun0 >/dev/null 2>&1; then
        break
    fi
    sleep 2
done

# 1. iptables rules
iptables -A FORWARD -i tun0 -j ACCEPT
iptables -A FORWARD -o tun0 -j ACCEPT
iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -j MASQUERADE

# 2. Policy routing — add to each interface table that exists
for table in ovs_eth0-table ovs_eth1-table ovs_eth2-table \
             ovs_eth3-table ovs_eth4-table; do
    if ip route show table $table >/dev/null 2>&1; then
        ip route add 10.8.0.0/24 dev tun0 scope link table $table 2>/dev/null
    fi
done

# 3. Ensure IP forwarding is enabled
sysctl -w net.ipv4.ip_forward=1

# Log success
logger -t openvpn-restore "VPN routing restored on $(date)"
```

### Make it executable

```bash
sudo chmod +x /usr/local/etc/rc.d/openvpn-restore.sh
```

### Trigger it on boot

DSM 7.x runs scripts in `/usr/local/etc/rc.d/` on system startup. The
script will run automatically.

For a more controlled approach, use **Task Scheduler** in DSM:

1. Control Panel → Task Scheduler
2. Create → Triggered Task → User-defined script
3. Trigger: **Boot-up**
4. User: `root`
5. Run command: `/usr/local/etc/rc.d/openvpn-restore.sh`

### Verify after reboot

After a controlled reboot:

```bash
# Wait 1-2 minutes after boot, then SSH in and check
sudo iptables -L FORWARD -n -v | grep tun0
sudo iptables -t nat -L POSTROUTING -n -v | grep 10.8.0.0
sudo ip route show table ovs_eth0-table | grep tun0
```

All three checks should show the expected entries.

---

## Diagnostic Script

Save as `/usr/local/bin/vpn-diagnose.sh`:

```bash
#!/bin/bash
echo "═══════════════════════════════════════════"
echo "  Synology OpenVPN Diagnostic"
echo "═══════════════════════════════════════════"
echo ""

echo "1. OpenVPN service listening?"
OPENVPN=$(sudo netstat -tlnp 2>/dev/null | grep openvpn)
if [[ $OPENVPN == *"0.0.0.0:1194"* ]]; then
    echo "   ✓ Listening on 0.0.0.0:1194"
else
    echo "   ✗ Not found or wrong interface: $OPENVPN"
fi
echo ""

echo "2. tun0 interface up?"
if ip addr show tun0 >/dev/null 2>&1; then
    IP=$(ip addr show tun0 | grep -oP 'inet \K[0-9.]+/[0-9]+')
    echo "   ✓ tun0 up: $IP"
else
    echo "   ✗ tun0 not found"
fi
echo ""

echo "3. IP forwarding?"
FWD=$(sysctl -n net.ipv4.ip_forward)
if [[ $FWD == "1" ]]; then
    echo "   ✓ Enabled"
else
    echo "   ✗ Disabled — run: sysctl -w net.ipv4.ip_forward=1"
fi
echo ""

echo "4. iptables FORWARD rules?"
if sudo iptables -L FORWARD -n | grep -q "tun0"; then
    echo "   ✓ FORWARD rules present"
else
    echo "   ✗ FORWARD rules missing"
fi
echo ""

echo "5. iptables NAT MASQUERADE?"
if sudo iptables -t nat -L POSTROUTING -n | grep -q "10.8.0.0/24"; then
    echo "   ✓ MASQUERADE rule present"
else
    echo "   ✗ MASQUERADE rule missing"
fi
echo ""

echo "6. Policy routing per interface?"
for table in ovs_eth0-table ovs_eth1-table ovs_eth2-table; do
    if sudo ip route show table $table 2>/dev/null | grep -q "tun0"; then
        echo "   ✓ $table has VPN route"
    else
        echo "   ✗ $table missing VPN route"
    fi
done
echo ""

echo "═══════════════════════════════════════════"
```

Run after every reboot or whenever VPN clients report connectivity issues.

---

## Architecture: Why Per-Interface Tables Matter

Standard Linux routing uses one main table (`254`) plus a few well-known
tables. Synology with Open vSwitch creates **one table per physical
interface**:

```
NAS interfaces
├── ovs_eth0  →  ovs_eth0-table   (LAN 1)
├── ovs_eth1  →  ovs_eth1-table   (LAN 2 — usually default gateway)
├── ovs_eth2  →  ovs_eth2-table   (LAN 3)
├── ovs_eth3  →  ovs_eth3-table   (LAN 4)
├── ovs_eth4  →  ovs_eth4-table   (10 GbE)
└── tun0      →  10.8.0.1/24      (OpenVPN tunnel)
```

When a packet enters or originates on a specific interface, DSM uses the
matching table. The main table contains the VPN route by default
(OpenVPN's `--push "route 10.8.0.0 255.255.255.0"` adds it), but the
per-interface tables do not.

This is why connections from VPN clients can reach the NAS but the reply
packets fail — the reply originates from an interface whose table has no
knowledge of the VPN.

The fix is to **explicitly add the VPN route to every interface table**.

---

## Common Issues

### VPN works but only from some clients

**Cause:** OpenVPN client routing differs by platform. iOS may set up the
default route correctly, while Windows clients may need an explicit route
push from the server config.

**Resolution:** in OpenVPN server config, ensure the route is pushed:

```
push "route 192.168.X.0 255.255.255.0"
```

(Replace with your actual LAN subnet.)

### `tun0` does not exist after reboot

**Cause:** OpenVPN service did not start, or started before the network
was ready.

**Resolution:**

```bash
sudo synopkgctl status VPNCenter
sudo synopkgctl start VPNCenter
```

If the service does not stay up, check:

```bash
tail -100 /var/log/synolog/synopkg.log
```

### Self-signed certificate rejection

**Cause:** newer OpenVPN clients (3.x) reject CA certificates with weak
signatures or short keys.

**Resolution:** regenerate the OpenVPN CA in DSM with stronger settings:

- Control Panel → Security → Certificate → Add → Add a new certificate
  → Create self-signed certificate
- Use **RSA 2048 bits or higher**, SHA-256 minimum
- Re-export the client `.ovpn` file with the new certificate

### Some LAN hosts reachable, others not

**Cause:** the unreachable hosts have firewall rules that block traffic
from the VPN subnet.

**Resolution:** on the LAN host, allow inbound from `10.8.0.0/24`:

```bash
# On a Linux host
sudo ufw allow from 10.8.0.0/24

# On a Windows host: Windows Defender Firewall → Inbound rule allowing
# the VPN subnet on the relevant port
```

---

## Why This Solution Is Reliable

The persistence layer (`/usr/local/etc/rc.d/`) is preserved across DSM
upgrades — Synology does not overwrite this directory during system
updates. The script approach is decoupled from any DSM UI configuration,
which means a UI change in a future DSM version will not break the fix.

The diagnostic script is essential operational tooling. Run it after
every reboot, after every DSM update, and whenever a VPN user reports
a problem. Most issues are caught in seconds.

---

## Disclaimer

This solution was validated in our environment during 2025–2026 on a
Synology DS1621+ running DSM 7.x with five physical interfaces and an
OpenVPN server. Behavior may differ on other Synology models, DSM
versions, or with non-standard network configurations.

The OpenVPN network range used here (`10.8.0.0/24`) is the OpenVPN
default. If you customized it in your server config, substitute your
actual range throughout.

---

**Authored by:** TOWIN-IA Technical Team
**Maintained by:** TYBSI SL · Zamora, Spain
**License:** Apache-2.0
