<html>
<body>
<!--StartFragment--><html><head></head><body><h1>NET-330 Lab 5-1: Small Enterprise-Class Network (Healthcare Facility)</h1>
<p>Design and build of a small enterprise network in Cisco Packet Tracer for a community healthcare facility, using VLANs, inter-VLAN routing on a multilayer switch, DHCP, and DNS.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#pre-lab">Pre-Lab</a></li>
<li><a href="https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#ip-addressing-plan">IP Addressing Plan</a></li>
<li><a href="https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#topology">Topology</a></li>
<li><a href="https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#build-guide">Build Guide</a></li>
<li><a href="https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#verification">Verification</a></li>
<li><a href="https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#issues-and-fixes">Issues and Fixes</a></li>
<li><a href="https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#lessons-learned">Lessons Learned</a></li>
</ol>
<hr>
<h2>Pre-Lab</h2>
<ul>
<li><strong>Options → Preferences → Miscellaneous</strong> → set Auto File Backup Interval to <strong>1 minute</strong>.</li>
<li><strong>File → Save As</strong> → <code>NET-330-Lab-5-1-name.pkt</code>.</li>
<li>The file must be saved once before auto backup works, because Packet Tracer needs a file location to back up to.</li>
</ul>
<hr>
<h2>IP Addressing Plan</h2>
<p>Base network: <strong>10.20.0.0/16</strong>. Subnets were allocated largest-first (VLSM) so each one lands on a clean boundary.</p>
<ul>
<li>300 hosts → <strong>/23</strong> (510 usable). A /24 only has 254.</li>
<li>150 hosts → <strong>/24</strong> (254 usable). A /25 only has 126.</li>
</ul>

VLAN | Name | Hosts Needed | Network | Subnet Mask | Usable Host Range | Default Gateway | DHCP Pool Range
-- | -- | -- | -- | -- | -- | -- | --
10 | Clinic | 300 | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 – 10.20.1.254 | 10.20.0.1 | 10.20.0.11 – 10.20.1.254
20 | Visitor | 300 | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 – 10.20.3.254 | 10.20.2.1 | 10.20.2.11 – 10.20.3.254
30 | Office | 300 | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 – 10.20.5.254 | 10.20.4.1 | 10.20.4.11 – 10.20.5.254
1 | Default (Services) | 150 | 10.20.6.0/24 | 255.255.255.0 | 10.20.6.1 – 10.20.6.254 | 10.20.6.1 | 10.20.6.11 – 10.20.6.254
40 | Counseling | 150 | 10.20.7.0/24 | 255.255.255.0 | 10.20.7.1 – 10.20.7.254 | 10.20.7.1 | 10.20.7.11 – 10.20.7.254


<p><img src="https://claude.ai/chat/images/dhcp.png" alt="DHCP Address">
<img src="https://claude.ai/chat/images/ping-intervlan.png" alt="Inter-VLAN Ping">
<img src="https://claude.ai/chat/images/ping-north-south.png" alt="North to South Ping">
<img src="https://claude.ai/chat/images/dns.png" alt="DNS Resolution"></p>
<hr>
<h2>Issues and Fixes</h2>
<h3>1. Trunk commands rejected on the router</h3>
<p><strong>Problem:</strong> <code>interface range gi1/0/1 - 2</code> returned <code>interface range not validated - command rejected</code>, and every <code>switchport</code> command after it failed with <code>% Invalid input detected</code>.
<strong>Cause:</strong> The device placed was a <strong>3560-24PS</strong>, not a 3650. Its ports are named <code>FastEthernet0/x</code>, not <code>GigabitEthernet1/0/x</code>. Once the interface command failed, the CLI stayed in global config, so the following commands had nowhere to apply.
<strong>Fix:</strong> Ran <code>show ip interface brief</code> to find the real port names and re-entered the trunk config using <code>fa0/1 - 2</code> and <code>fa0/3</code>.</p>
<h3>2. <code>show interfaces trunk</code> returned nothing</h3>
<p><strong>Problem:</strong> No trunks listed after configuring the router.
<strong>Cause:</strong> No cables were connected yet. <code>show ip interface brief</code> showed every port as down/down. A trunk only appears once the link is up.
<strong>Fix:</strong> Cabled the router to the three core switches. The ports came up and the trunks appeared.</p>
<h3>3. North-Wing uplink plugged into an access port</h3>
<p><strong>Problem:</strong> North-Wing showed Fa0/1 <strong>Up</strong> and Fa0/24 (the trunk) <strong>Down</strong>.
<strong>Cause:</strong> The cable from North-Core was plugged into Fa0/1, which is an access port in VLAN 10 (Clinic). Only Clinic traffic could pass.
<strong>Fix:</strong> Moved the cable from North-Wing Fa0/1 to Fa0/24.</p>
<h3>4. South-Wing spanning tree error</h3>
<p><strong>Problem:</strong></p>
<pre><code>%SPANTREE-2-RECV_PVID_ERR: Received 802.1Q BPDU on non trunk FastEthernet0/1 VLAN1.
%SPANTREE-2-BLOCK_PVID_LOCAL: Blocking FastEthernet0/1 on VLAN0001. Inconsistent port type.
</code></pre>
<p><strong>Cause:</strong> Same as Issue 3. The uplink from South-Core (a trunk) was on South-Wing's Fa0/1 (an access port). Spanning tree blocked the port because of the trunk/access mismatch.
<strong>Fix:</strong> Moved the cable to South-Wing Fa0/24.</p>
<h3>5. Counseling switch connected to the wrong core switch</h3>
<p><strong>Problem:</strong> The Counseling switch was cabled to Data-Center-Core.
<strong>Cause:</strong> Data-Center-Core's link to the router is VLAN 1 only, so VLAN 40 traffic could never reach the router.
<strong>Fix:</strong> Moved the cable to South-Core Fa0/4 and made that port a trunk. The Counseling Center is located in the South Wing, so it belongs under South-Core.</p>
<h3>6. Command entered on the wrong device</h3>
<p><strong>Problem:</strong> The trunk command meant for South-Core Fa0/4 was entered on Data-Center-Core.
<strong>Fix:</strong> Reverted it on Data-Center-Core with <code>switchport mode access</code>, then applied it on South-Core.
<strong>Takeaway:</strong> Always check the prompt (<code>Device-Name#</code>) before typing, especially with several CLI windows open.</p>
<h3>7. PC received a 169.254.x.x address</h3>
<p><strong>Problem:</strong> PC0 was set to DHCP but got 169.254.17.118 / 255.255.0.0 (APIPA).
<strong>Troubleshooting:</strong> PC0's port on North-Wing was up, and the router could ping the DHCP server (100% success), so the network path was fine. That pointed to the server.
<strong>Cause:</strong> No DHCP pools had been added. Only the default serverPool existed.
<strong>Fix:</strong> Added the four pools (clicking <strong>Add</strong>, not Save) and renewed DHCP on the PC. It received 10.20.0.11.</p>
<h3>8. Wrong subnet mask in the DHCP pool</h3>
<p><strong>Problem:</strong> The Clinic pool was being entered with mask 255.255.255.0.
<strong>Cause:</strong> Clinic is a /23, so the mask is 255.255.<strong>254</strong>.0. A /24 mask would only cover half the subnet.
<strong>Fix:</strong> Corrected the third octet to 254 before adding the pool. Same for Visitor and Office.</p>
<h3>9. Inter-VLAN ping timing out</h3>
<p><strong>Problem:</strong> <code>ping 10.20.2.11</code> from PC0 returned "Request timed out."
<strong>Troubleshooting:</strong> PC0 could ping its own gateway (10.20.0.1) and the Visitor gateway (10.20.2.1), so routing was working. The problem was on the destination side.
<strong>Cause:</strong> The Visitor PC had not been added/configured yet, so nothing existed at 10.20.2.11.
<strong>Fix:</strong> Added a PC on a Visitor port (Fa0/7 – 10), set it to DHCP, and the ping succeeded.</p>
<h3>10. No station number for DNS records</h3>
<p><strong>Problem:</strong> The lab asks for <code>ns.station-number-word.com</code>, but no station number was assigned.
<strong>Fix:</strong> Used <code>Home.com</code> as the domain (<code>ns.Home.com</code>, <code>dhcp.Home.com</code>).</p>
<hr>
<h2>Lessons Learned</h2>
<ul>
<li><strong>Check the device model first.</strong> Interface names differ between models, and one wrong name causes every command after it to fail.</li>
<li><strong>Physical cabling matters as much as config.</strong> Three of the problems were caused by cables in the wrong port or on the wrong switch, not by bad commands.</li>
<li><strong>Trunk on both ends, access on the edge.</strong> An uplink landing on an access port breaks VLAN traffic and can trigger spanning tree blocking.</li>
<li><strong>Troubleshoot one hop at a time.</strong> Pinging the local gateway, then the remote gateway, then the remote host quickly shows where traffic stops.</li>
<li><strong>169.254.x.x means DHCP failed.</strong> Check the path to the server, the helper address, and whether the pools exist.</li>
<li><strong>Watch the prompt.</strong> Verify you're on the right device before entering commands.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># NET-330 Lab 5-1: Small Enterprise-Class Network (Healthcare Facility)

Design and build of a small enterprise network in Cisco Packet Tracer for a community healthcare facility, using VLANs, inter-VLAN routing on a multilayer switch, DHCP, and DNS.

---

## Table of Contents
1. [[Pre-Lab](https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#pre-lab)](#pre-lab)
2. [[IP Addressing Plan](https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#ip-addressing-plan)](#ip-addressing-plan)
3. [[Topology](https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#topology)](#topology)
4. [[Build Guide](https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#build-guide)](#build-guide)
5. [[Verification](https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#verification)](#verification)
6. [[Issues and Fixes](https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#issues-and-fixes)](#issues-and-fixes)
7. [[Lessons Learned](https://claude.ai/chat/0fab251c-c84e-4b02-91ab-e47ecfeec3d8#lessons-learned)](#lessons-learned)

---

## Pre-Lab

- **Options → Preferences → Miscellaneous** → set Auto File Backup Interval to **1 minute**.
- **File → Save As** → `NET-330-Lab-5-1-name.pkt`.
- The file must be saved once before auto backup works, because Packet Tracer needs a file location to back up to.

---

## IP Addressing Plan

Base network: **10.20.0.0/16**. Subnets were allocated largest-first (VLSM) so each one lands on a clean boundary.

- 300 hosts → **/23** (510 usable). A /24 only has 254.
- 150 hosts → **/24** (254 usable). A /25 only has 126.

| VLAN | Name | Hosts Needed | Network | Subnet Mask | Usable Host Range | Default Gateway | DHCP Pool Range |
|---|---|---|---|---|---|---|---|
| 10 | Clinic | 300 | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 – 10.20.1.254 | 10.20.0.1 | 10.20.0.11 – 10.20.1.254 |
| 20 | Visitor | 300 | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 – 10.20.3.254 | 10.20.2.1 | 10.20.2.11 – 10.20.3.254 |
| 30 | Office | 300 | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 – 10.20.5.254 | 10.20.4.1 | 10.20.4.11 – 10.20.5.254 |
| 1 | Default (Services) | 150 | 10.20.6.0/24 | 255.255.255.0 | 10.20.6.1 – 10.20.6.254 | 10.20.6.1 | 10.20.6.11 – 10.20.6.254 |
| 40 | Counseling | 150 | 10.20.7.0/24 | 255.255.255.0 | 10.20.7.1 – 10.20.7.254 | 10.20.7.1 | 10.20.7.11 – 10.20.7.254 |

Addresses .1 – .10 in each subnet are reserved for the gateway and static devices. 10.20.8.0 and up is left free for growth.

### Static Addresses

| Device | IP Address | Mask | Gateway |
|---|---|---|---|
| DHCP Server | 10.20.6.2 | 255.255.255.0 | 10.20.6.1 |
| DNS Server | 10.20.6.3 | 255.255.255.0 | 10.20.6.1 |

---

## Topology

Single Distribution Area design. The multilayer switch acts as both the **Border** and **Distribution** layer.

| Layer | Devices |
|---|---|
| Border / Distribution | Hospital-Router (3560-24PS multilayer switch) |
| Core | North-Core, South-Core, Data-Center-Core (2960), DHCP server, DNS server |
| Edge | North-Wing, South-Wing, Counseling (2960), PCs |

![Topology](images/topology.png)

### Cabling

| From | Port | To | Port | Link Type |
|---|---|---|---|---|
| Hospital-Router | Fa0/1 | North-Core | Fa0/1 | Trunk |
| Hospital-Router | Fa0/2 | South-Core | Fa0/2 | Trunk |
| Hospital-Router | Fa0/3 | Data-Center-Core | Fa0/3 | Access (VLAN 1) |
| North-Core | Fa0/2 | North-Wing | Fa0/24 | Trunk |
| South-Core | Fa0/3 | South-Wing | Fa0/24 | Trunk |
| South-Core | Fa0/4 | Counseling | Fa0/24 | Trunk |
| Data-Center-Core | Fa0/1 | DHCP Server | Fa0 | Access (VLAN 1) |
| Data-Center-Core | Fa0/2 | DNS Server | Fa0 | Access (VLAN 1) |

### Edge Port Assignments

| Switch | Ports | VLAN |
|---|---|---|
| North-Wing / South-Wing | Fa0/1 – 6 | 10 Clinic |
| North-Wing / South-Wing | Fa0/7 – 10 | 20 Visitor |
| North-Wing / South-Wing | Fa0/11 – 16 | 30 Office |
| North-Wing / South-Wing | Fa0/24 | Trunk (uplink) |
| Counseling | Fa0/1 – 6 | 40 Counseling |
| Counseling | Fa0/24 | Trunk (uplink) |

---

## Build Guide

### 1. Hospital-Router (3560 Multilayer Switch)

```
enable
configure terminal
hostname Hospital-Router
ip routing

vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit

interface vlan 1
 ip address 10.20.6.1 255.255.255.0
 no shutdown
interface vlan 10
 ip address 10.20.0.1 255.255.254.0
 ip helper-address 10.20.6.2
interface vlan 20
 ip address 10.20.2.1 255.255.254.0
 ip helper-address 10.20.6.2
interface vlan 30
 ip address 10.20.4.1 255.255.254.0
 ip helper-address 10.20.6.2
interface vlan 40
 ip address 10.20.7.1 255.255.255.0
 ip helper-address 10.20.6.2
exit

interface range fa0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface fa0/3
 switchport mode access
 switchport access vlan 1
end
write memory
```

- `ip routing` enables inter-VLAN routing on the multilayer switch.
- `switchport trunk encapsulation dot1q` is required on the multilayer switch before a port can become a trunk. A 2960 does not use this command.
- `ip helper-address` forwards DHCP broadcasts from each client VLAN to the DHCP server in VLAN 1.
- VLAN 1's interface is shut down by default, so it needs `no shutdown`.

### 2. North-Core

```
enable
configure terminal
hostname North-Core
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface range fa0/1 - 2
 switchport mode trunk
end
write memory
```

### 3. South-Core

```
enable
configure terminal
hostname South-Core
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
interface range fa0/2 - 4
 switchport mode trunk
end
write memory
```

### 4. North-Wing (South-Wing is identical except for the hostname)

```
enable
configure terminal
hostname North-Wing
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
exit
interface range fa0/1 - 6
 switchport mode access
 switchport access vlan 10
interface range fa0/7 - 10
 switchport mode access
 switchport access vlan 20
interface range fa0/11 - 16
 switchport mode access
 switchport access vlan 30
interface fa0/24
 switchport mode trunk
end
write memory
```

### 5. Counseling (Bonus)

```
enable
configure terminal
hostname Counseling
vlan 40
 name Counseling
exit
interface range fa0/1 - 6
 switchport mode access
 switchport access vlan 40
interface fa0/24
 switchport mode trunk
end
write memory
```

### 6. Data-Center-Core

Only uses VLAN 1, which exists by default, so only a hostname is needed.

```
enable
configure terminal
hostname Data-Center-Core
end
write memory
```

### 7. DHCP Server

**Desktop → IP Configuration → Static:** 10.20.6.2 / 255.255.255.0, gateway 10.20.6.1, DNS 10.20.6.3.

**Services → DHCP → On.** Add one pool per client VLAN (click **Add**, not Save):

| Pool Name | Default Gateway | DNS Server | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|---|
| Clinic | 10.20.0.1 | 10.20.6.3 | 10.20.0.11 | 255.255.254.0 | 501 |
| Visitor | 10.20.2.1 | 10.20.6.3 | 10.20.2.11 | 255.255.254.0 | 501 |
| Office | 10.20.4.1 | 10.20.6.3 | 10.20.4.11 | 255.255.254.0 | 501 |
| Counseling | 10.20.7.1 | 10.20.6.3 | 10.20.7.11 | 255.255.255.0 | 245 |

Packet Tracer auto-filled Max Users based on the mask.

### 8. DNS Server

**Desktop → IP Configuration → Static:** 10.20.6.3 / 255.255.255.0, gateway 10.20.6.1.

**Services → DNS → On.** A records:

| Name | Type | Address |
|---|---|---|
| ns.Home.com | A Record | 10.20.6.3 |
| dhcp.Home.com | A Record | 10.20.6.2 |

---

## Verification

| Test | Command | Result |
|---|---|---|
| Router reaches DHCP server | `ping 10.20.6.2` (Hospital-Router) | 5/5 success |
| Clinic PC gets DHCP address | PC0 → IP Configuration → DHCP | 10.20.0.11 / 255.255.254.0, GW 10.20.0.1, DNS 10.20.6.3 |
| Inter-VLAN: Clinic → Visitor | `ping 10.20.2.11` (PC0) | 4/4 replies, TTL=127 |
| North → South | `ping 10.20.4.11` (PC0 → PC3) | 4/4 replies |
| South → North | `ping 10.20.0.11` (PC3 → PC0) | 4/4 replies |
| DNS resolution | `nslookup dhcp.Home.com` | Resolved to 10.20.6.2 |

TTL=127 (down from 128) confirms the traffic was routed through one Layer 3 hop, the Hospital-Router.

### Useful Verification Commands

| Command | Purpose |
|---|---|
| `show vlan brief` | Which ports are in which VLAN |
| `show interfaces trunk` | Which ports are trunking |
| `show ip interface brief` | Interface up/down status and IPs |
| `ipconfig` (PC) | Confirm the PC's address, mask, and gateway |

![DHCP Address](images/dhcp.png)
![Inter-VLAN Ping](images/ping-intervlan.png)
![North to South Ping](images/ping-north-south.png)
![DNS Resolution](images/dns.png)

---

## Issues and Fixes

### 1. Trunk commands rejected on the router
**Problem:** `interface range gi1/0/1 - 2` returned `interface range not validated - command rejected`, and every `switchport` command after it failed with `% Invalid input detected`.
**Cause:** The device placed was a **3560-24PS**, not a 3650. Its ports are named `FastEthernet0/x`, not `GigabitEthernet1/0/x`. Once the interface command failed, the CLI stayed in global config, so the following commands had nowhere to apply.
**Fix:** Ran `show ip interface brief` to find the real port names and re-entered the trunk config using `fa0/1 - 2` and `fa0/3`.

### 2. `show interfaces trunk` returned nothing
**Problem:** No trunks listed after configuring the router.
**Cause:** No cables were connected yet. `show ip interface brief` showed every port as down/down. A trunk only appears once the link is up.
**Fix:** Cabled the router to the three core switches. The ports came up and the trunks appeared.

### 3. North-Wing uplink plugged into an access port
**Problem:** North-Wing showed Fa0/1 **Up** and Fa0/24 (the trunk) **Down**.
**Cause:** The cable from North-Core was plugged into Fa0/1, which is an access port in VLAN 10 (Clinic). Only Clinic traffic could pass.
**Fix:** Moved the cable from North-Wing Fa0/1 to Fa0/24.

### 4. South-Wing spanning tree error
**Problem:**
```
%SPANTREE-2-RECV_PVID_ERR: Received 802.1Q BPDU on non trunk FastEthernet0/1 VLAN1.
%SPANTREE-2-BLOCK_PVID_LOCAL: Blocking FastEthernet0/1 on VLAN0001. Inconsistent port type.
```
**Cause:** Same as Issue 3. The uplink from South-Core (a trunk) was on South-Wing's Fa0/1 (an access port). Spanning tree blocked the port because of the trunk/access mismatch.
**Fix:** Moved the cable to South-Wing Fa0/24.

### 5. Counseling switch connected to the wrong core switch
**Problem:** The Counseling switch was cabled to Data-Center-Core.
**Cause:** Data-Center-Core's link to the router is VLAN 1 only, so VLAN 40 traffic could never reach the router.
**Fix:** Moved the cable to South-Core Fa0/4 and made that port a trunk. The Counseling Center is located in the South Wing, so it belongs under South-Core.

### 6. Command entered on the wrong device
**Problem:** The trunk command meant for South-Core Fa0/4 was entered on Data-Center-Core.
**Fix:** Reverted it on Data-Center-Core with `switchport mode access`, then applied it on South-Core.
**Takeaway:** Always check the prompt (`Device-Name#`) before typing, especially with several CLI windows open.

### 7. PC received a 169.254.x.x address
**Problem:** PC0 was set to DHCP but got 169.254.17.118 / 255.255.0.0 (APIPA).
**Troubleshooting:** PC0's port on North-Wing was up, and the router could ping the DHCP server (100% success), so the network path was fine. That pointed to the server.
**Cause:** No DHCP pools had been added. Only the default serverPool existed.
**Fix:** Added the four pools (clicking **Add**, not Save) and renewed DHCP on the PC. It received 10.20.0.11.

### 8. Wrong subnet mask in the DHCP pool
**Problem:** The Clinic pool was being entered with mask 255.255.255.0.
**Cause:** Clinic is a /23, so the mask is 255.255.**254**.0. A /24 mask would only cover half the subnet.
**Fix:** Corrected the third octet to 254 before adding the pool. Same for Visitor and Office.

### 9. Inter-VLAN ping timing out
**Problem:** `ping 10.20.2.11` from PC0 returned "Request timed out."
**Troubleshooting:** PC0 could ping its own gateway (10.20.0.1) and the Visitor gateway (10.20.2.1), so routing was working. The problem was on the destination side.
**Cause:** The Visitor PC had not been added/configured yet, so nothing existed at 10.20.2.11.
**Fix:** Added a PC on a Visitor port (Fa0/7 – 10), set it to DHCP, and the ping succeeded.

### 10. No station number for DNS records
**Problem:** The lab asks for `ns.station-number-word.com`, but no station number was assigned.
**Fix:** Used `Home.com` as the domain (`ns.Home.com`, `dhcp.Home.com`).

---

## Lessons Learned

- **Check the device model first.** Interface names differ between models, and one wrong name causes every command after it to fail.
- **Physical cabling matters as much as config.** Three of the problems were caused by cables in the wrong port or on the wrong switch, not by bad commands.
- **Trunk on both ends, access on the edge.** An uplink landing on an access port breaks VLAN traffic and can trigger spanning tree blocking.
- **Troubleshoot one hop at a time.** Pinging the local gateway, then the remote gateway, then the remote host quickly shows where traffic stops.
- **169.254.x.x means DHCP failed.** Check the path to the server, the helper address, and whether the pools exist.
- **Watch the prompt.** Verify you're on the right device before entering commands.