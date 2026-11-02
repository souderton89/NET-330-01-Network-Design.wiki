<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Foster 202 Co. Network: Challenge 1 Setup Guide (Cisco Packet Tracer)</h1>
<p>This guide walks through building the <strong>internal Foster 202 Co. network</strong>: interfaces, VLANs on the multi-layer switch, and OSPF routing, until every laptop can ping every other laptop.</p>
<blockquote>
<p><strong>Scope:</strong> Only the Foster 202 Co. devices are configured here. The ISP links (like <code>192.168.2.0/30</code> toward BURLINGTON-BTV) and remote sites are <strong>Challenge 2</strong> and are left alone.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#1-goal">Goal</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#2-topology-and-addressing">Topology and Addressing</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#3-key-terms-in-plain-english">Key Terms in Plain English</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#4-cisco-cli-modes-reading-the-prompt">Cisco CLI Modes (Reading the Prompt)</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#5-step-1-configure-montreal">Step 1: Configure Montreal</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#6-step-2-configure-the-btv-router">Step 2: Configure the BTV Router</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#7-step-3-configure-the-btv-multi-layer-switch">Step 3: Configure the BTV Multi-Layer Switch</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#8-step-4-configure-the-laptops">Step 4: Configure the Laptops</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#9-step-5-test-adjacent-links">Step 5: Test Adjacent Links</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#10-step-6-configure-ospf-routing">Step 6: Configure OSPF Routing</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#11-step-7-final-verification">Step 7: Final Verification</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#12-common-mistakes-and-how-to-fix-them">Common Mistakes (and How to Fix Them)</a></li>
<li><a href="https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#13-useful-commands-cheat-sheet">Useful Commands Cheat Sheet</a></li>
</ol>
<hr>
<h2>1. Goal</h2>
<p>When finished:</p>
<ul>
<li>All interfaces have the correct IP addresses and are <strong>up/up</strong></li>
<li>The BTV multi-layer switch has VLANs for <strong>Users</strong> and <strong>Data Center</strong></li>
<li><strong>OSPF</strong> builds every routing table automatically (no static routes)</li>
<li>These devices can all ping each other:
<ul>
<li>BTV <strong>User-Laptop</strong></li>
<li>BTV <strong>DataCenter-Station</strong></li>
<li><strong>MTL</strong> (Montreal) laptops</li>
</ul>
</li>
</ul>
<hr>
<h2>2. Topology and Addressing</h2>
<h3>Devices</h3>

Device | Model | Role
-- | -- | --
BTV-Router | Router | Connects BTV to Montreal; gateway for the BTV Core network
BTV-Dist-Multi (3550-BTV-Dist-Multi-LayerSwitch) | 3560-24PS | Multi-layer switch; routes between the User and DC VLANs
MTL-Router | Router | Montreal router
MTL Switch | Layer 2 switch | No configuration needed
User-Laptop | Laptop-PT | BTV user
DataCenter-Station | Laptop-PT | BTV data center
MTL laptop(s) | Laptop-PT | Montreal users

</body></html><!--EndFragment-->
</body>
</html># Foster 202 Co. Network: Challenge 1 Setup Guide (Cisco Packet Tracer)

This guide walks through building the **internal Foster 202 Co. network**: interfaces, VLANs on the multi-layer switch, and OSPF routing, until every laptop can ping every other laptop.

> **Scope:** Only the Foster 202 Co. devices are configured here. The ISP links (like `192.168.2.0/30` toward BURLINGTON-BTV) and remote sites are **Challenge 2** and are left alone.

---

## Table of Contents

1. [[Goal](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#1-goal)](#1-goal)
2. [[Topology and Addressing](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#2-topology-and-addressing)](#2-topology-and-addressing)
3. [[Key Terms in Plain English](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#3-key-terms-in-plain-english)](#3-key-terms-in-plain-english)
4. [[Cisco CLI Modes (Reading the Prompt)](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#4-cisco-cli-modes-reading-the-prompt)](#4-cisco-cli-modes-reading-the-prompt)
5. [[Step 1: Configure Montreal](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#5-step-1-configure-montreal)](#5-step-1-configure-montreal)
6. [[Step 2: Configure the BTV Router](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#6-step-2-configure-the-btv-router)](#6-step-2-configure-the-btv-router)
7. [[Step 3: Configure the BTV Multi-Layer Switch](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#7-step-3-configure-the-btv-multi-layer-switch)](#7-step-3-configure-the-btv-multi-layer-switch)
8. [[Step 4: Configure the Laptops](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#8-step-4-configure-the-laptops)](#8-step-4-configure-the-laptops)
9. [[Step 5: Test Adjacent Links](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#9-step-5-test-adjacent-links)](#9-step-5-test-adjacent-links)
10. [[Step 6: Configure OSPF Routing](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#10-step-6-configure-ospf-routing)](#10-step-6-configure-ospf-routing)
11. [[Step 7: Final Verification](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#11-step-7-final-verification)](#11-step-7-final-verification)
12. [[Common Mistakes (and How to Fix Them)](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#12-common-mistakes-and-how-to-fix-them)](#12-common-mistakes-and-how-to-fix-them)
13. [[Useful Commands Cheat Sheet](https://claude.ai/chat/b4d3139b-4683-4a07-928d-8fc4f831c1f1#13-useful-commands-cheat-sheet)](#13-useful-commands-cheat-sheet)

---

## 1. Goal

When finished:

- All interfaces have the correct IP addresses and are **up/up**
- The BTV multi-layer switch has VLANs for **Users** and **Data Center**
- **OSPF** builds every routing table automatically (no static routes)
- These devices can all ping each other:
  - BTV **User-Laptop**
  - BTV **DataCenter-Station**
  - **MTL** (Montreal) laptops

---

## 2. Topology and Addressing

### Devices

| Device | Model | Role |
|---|---|---|
| BTV-Router | Router | Connects BTV to Montreal; gateway for the BTV Core network |
| BTV-Dist-Multi (3550-BTV-Dist-Multi-LayerSwitch) | 3560-24PS | Multi-layer switch; routes between the User and DC VLANs |
| MTL-Router | Router | Montreal router |
| MTL Switch | Layer 2 switch | **No configuration needed** |
| User-Laptop | Laptop-PT | BTV user |
| DataCenter-Station | Laptop-PT | BTV data center |
| MTL laptop(s) | Laptop-PT | Montreal users |

### Networks

| Network | Mask | Purpose |
|---|---|---|
| 172.16.0.0/30 | 255.255.255.252 | BTV ↔ MTL link (serial) |
| 172.16.10.0/24 | 255.255.255.0 | BTV Core (BTV-Router ↔ BTV switch) |
| 172.16.5.0/24 | 255.255.255.0 | BTV Users |
| 172.16.6.0/24 | 255.255.255.0 | BTV Data Center |
| 172.16.20.0/24 | 255.255.255.0 | MTL network |

### IP Assignments

| Device | Interface | IP Address | Mask |
|---|---|---|---|
| BTV-Router | Serial (to MTL) | 172.16.0.1 | 255.255.255.252 |
| BTV-Router | Interface to switch (e.g., G0/0) | 172.16.10.1 | 255.255.255.0 |
| MTL-Router | Serial0/1/0 (to BTV) | 172.16.0.2 | 255.255.255.252 |
| MTL-Router | Interface to MTL switch (e.g., G0/0) | 172.16.20.1 | 255.255.255.0 |
| BTV-Dist-Multi | VLAN 10 (core link) | 172.16.10.2 | 255.255.255.0 |
| BTV-Dist-Multi | VLAN 105 (Users) | 172.16.5.1 | 255.255.255.0 |
| BTV-Dist-Multi | VLAN 106 (Data Center) | 172.16.6.1 | 255.255.255.0 |
| User-Laptop | NIC | 172.16.5.2 | 255.255.255.0 (gateway 172.16.5.1) |
| DataCenter-Station | NIC | 172.16.6.2 | 255.255.255.0 (gateway 172.16.6.1) |
| MTL laptop | NIC | 172.16.20.2 | 255.255.255.0 (gateway 172.16.20.1) |

> **Interface names vary.** Your router might use `g0/0`, `fa0/0`, `s0/0/0`, `s0/1/0`, etc. Run `show ip interface brief` on each device and match the names to how the cables are connected in your topology.

> **VLAN numbers:** This build uses VLAN **105** (Users) and **106** (Data Center). The diagram labels them VLAN 5 and VLAN 6. Either works, because VLAN numbers only matter inside the switch. If your instructor grades against the diagram, use 5 and 6 instead.

### Switch Port Map

| Switch Port | Connects To | Mode | VLAN |
|---|---|---|---|
| Fa0/1 | BTV-Router | access | 10 |
| Fa0/2 | User-Laptop | access | 105 |
| Fa0/6 | DataCenter-Station | access | 106 |

---

## 3. Key Terms in Plain English

**Port / Interface**
A physical plug on a device where a cable goes in, like `FastEthernet0/1` or `Serial0/1/0`. On Cisco, "port" and "interface" mean nearly the same thing.

**IP address**
The device's "street address" on a network.

**Subnet mask**
Tells the device how big its neighborhood is. `255.255.255.0` (/24) = a normal-sized network; `255.255.255.252` (/30) = a tiny network with just 2 usable addresses, perfect for a link between two routers.
**Both ends of a link must use the same mask.**

**Default gateway**
The "exit door" a laptop uses to reach any other network. It's the IP of the router or switch interface the laptop connects to.

**VLAN (Virtual LAN)**
A way to split one physical switch into several separate networks. Ports in VLAN 105 can't talk directly to ports in VLAN 106. Traffic has to be routed between them.

**SVI (Switch Virtual Interface) = `interface vlan X`**
A "virtual" interface that represents a whole VLAN. On a multi-layer switch, **this is where the IP address goes**, not on the physical port. It becomes the gateway for every device in that VLAN.

**Access port**
A switch port that belongs to **one VLAN only**. Use it for anything that sits on a single network: laptops, servers, and (in this lab) the link to the router. **Every port in this lab is an access port.**

**Trunk port**
A switch port that carries **many VLANs** over one cable (each frame is tagged with its VLAN number). Only needed for switch-to-switch links or "router-on-a-stick." **Not used in this lab.**

**Layer 2 switch vs. multi-layer (Layer 3) switch**
- Layer 2 switch (the MTL switch): just forwards traffic, no IPs, no routing. Needs no config here.
- Multi-layer switch (the BTV 3560): a switch that can also **route** between VLANs once you turn on `ip routing`.

**Router vs. switch: where the IP goes**
- **Router:** IP goes **directly on the physical interface**. Routers don't use VLANs in this lab.
- **Multi-layer switch:** IP goes on the **VLAN interface** (`interface vlan X`). Physical ports just get assigned to a VLAN.

**OSPF**
A routing protocol. Routers "talk" to their neighbors and share which networks they know about, so every routing table fills in automatically. No static routes needed.

**Wildcard mask**
OSPF uses this instead of a subnet mask. It's the subnet mask "flipped": subtract each number from 255.

| Subnet Mask | Wildcard Mask |
|---|---|
| 255.255.255.0 (/24) | 0.0.0.255 |
| 255.255.255.252 (/30) | 0.0.0.3 |

**Area**
OSPF groups routers into areas. Everything in this lab is **area 0**.

---

## 4. Cisco CLI Modes (Reading the Prompt)

The prompt tells you **where you are**, and each mode only accepts certain commands. Most "Invalid input" errors happen because you're in the wrong mode.

| Prompt | Mode | How you get there | What you do there |
|---|---|---|---|
| `Router>` | User EXEC | Default when you open the CLI | Very little; type `enable` |
| `Router#` | Privileged EXEC | `enable` | `show` commands, `ping`, save config |
| `Router(config)#` | Global config | `configure terminal` (or `conf t`) | Hostname, `ip routing`, enter other modes |
| `Router(config-if)#` | Interface config | `interface g0/0` or `interface vlan 10` | IP addresses, `no shutdown`, `switchport` commands |
| `Switch(config-vlan)#` | VLAN config | `vlan 10` | **Only** create/name a VLAN (`name ...`) |
| `Router(config-router)#` | Routing config | `router ospf 1` | `network ... area 0` lines |

**Moving around:**
- `exit` goes back one level
- `end` jumps straight back to `#`
- In any config mode, put `do` in front of a show command to run it without leaving: `do show ip interface brief`

**Saving your work:**
```
copy running-config startup-config
```
(or `write memory`)

---

## 5. Step 1: Configure Montreal

Montreal is the simpler site, so start here.

### MTL Switch
**No configuration needed.** It's a Layer 2 switch; just make sure it's cabled correctly.

### MTL-Router

```
enable
configure terminal
hostname MTL-Router

interface g0/0
 description MTL LAN
 ip address 172.16.20.1 255.255.255.0
 no shutdown
exit

interface s0/1/0
 description Link to BTV-Router
 ip address 172.16.0.2 255.255.255.252
 no shutdown
end

copy running-config startup-config
```

> Replace `g0/0` and `s0/1/0` with your actual interface names (`show ip interface brief`).

---

## 6. Step 2: Configure the BTV Router

**The router does not use VLANs.** IPs go directly on its physical interfaces.

The diagram's "VLAN10-GW-172.16.10.1" label means: the *switch side* of this link is VLAN 10, and the router's interface is the gateway for that network.

```
enable
configure terminal
hostname BTV-Router

interface g0/0
 description Link to BTV-Dist switch (BTV Core)
 ip address 172.16.10.1 255.255.255.0
 no shutdown
exit

interface s0/0/0
 description Link to MTL-Router
 ip address 172.16.0.1 255.255.255.252
 no shutdown
end

copy running-config startup-config
```

> Do **not** touch the `192.168.2.x` interface toward BURLINGTON-BTV. That's the ISP link for Challenge 2.

---

## 7. Step 3: Configure the BTV Multi-Layer Switch

This is the only device using VLANs. Remember:
1. **Create** the VLANs (`vlan X`)
2. **Assign ports** to VLANs (on the physical port, `switchport ...`)
3. **Put the IPs on the VLAN interfaces** (`interface vlan X`)

### 7.1 Create the VLANs

```
enable
configure terminal
hostname BTV-Dist-Multi

vlan 10
 name BTV-Core
exit
vlan 105
 name BTV-Users
exit
vlan 106
 name BTV-DataCenter
exit
```

### 7.2 Assign Ports to VLANs (all access mode)

```
interface fastethernet 0/1
 description Uplink to BTV-Router
 switchport mode access
 switchport access vlan 10
exit

interface fastethernet 0/2
 description User-Laptop
 switchport mode access
 switchport access vlan 105
exit

interface fastethernet 0/6
 description DataCenter-Station
 switchport mode access
 switchport access vlan 106
exit
```

### 7.3 Put the IPs on the VLAN Interfaces (SVIs)

```
interface vlan 10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
exit

interface vlan 105
 ip address 172.16.5.1 255.255.255.0
 no shutdown
exit

interface vlan 106
 ip address 172.16.6.1 255.255.255.0
 no shutdown
end

copy running-config startup-config
```

### 7.4 Verify the Switch

```
show vlan brief
```
Fa0/1 should be in VLAN 10, Fa0/2 in VLAN 105, Fa0/6 in VLAN 106.

```
show ip interface brief
```
You should see:

| Interface | IP | Status |
|---|---|---|
| Vlan10 | 172.16.10.2 | up / up |
| Vlan105 | 172.16.5.1 | up / up |
| Vlan106 | 172.16.6.1 | up / up |

> The physical ports (Fa0/1, Fa0/2...) will show **no IP (`unassigned` / `<not set>`)**. That is **correct** on a multi-layer switch.
>
> `Vlan1` may show **down** with no IP. That's fine, since nothing uses VLAN 1.
>
> If a VLAN interface shows **down**, it usually means no connected, active port is assigned to that VLAN. Check the cabling and `switchport access vlan`.

---

## 8. Step 4: Configure the Laptops

In Packet Tracer: click the laptop → **Desktop** tab → **IP Configuration** → choose **Static**.

| Laptop | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| User-Laptop | 172.16.5.2 | 255.255.255.0 | 172.16.5.1 |
| DataCenter-Station | 172.16.6.2 | 255.255.255.0 | 172.16.6.1 |
| MTL laptop | 172.16.20.2 | 255.255.255.0 | 172.16.20.1 |

> The **gateway must be in the same network** as the laptop. A DC laptop at 172.16.6.2 with a gateway of 172.16.1.1 will never work.

To check a laptop's settings: **Desktop → Command Prompt** → `ipconfig`

---

## 9. Step 5: Test Adjacent Links

**Before setting up routing**, make sure every directly connected pair can ping. OSPF can't form neighbors over a broken link.

| From | Ping | Tests |
|---|---|---|
| MTL laptop | 172.16.20.1 | Laptop ↔ MTL-Router |
| MTL-Router | 172.16.0.1 | MTL ↔ BTV serial link |
| BTV-Dist-Multi | 172.16.10.1 | Switch ↔ BTV-Router |
| User-Laptop | 172.16.5.1 | Laptop ↔ its gateway |
| DataCenter-Station | 172.16.6.1 | Laptop ↔ its gateway |

The first ping may lose 1–2 packets while the devices learn each other's MAC addresses (ARP). That's normal.

At this point, pings **between** different networks (e.g., User-Laptop → MTL laptop) will fail. That's expected until routing is set up.

---

## 10. Step 6: Configure OSPF Routing

Routing is a multi-step process:
1. **Turn on routing** (`ip routing`, multi-layer switches only; routers do this by default)
2. **Create the OSPF instance** (`router ospf 1`)
3. **Advertise every directly connected network** (`network <network> <wildcard> area 0`)

The `1` in `router ospf 1` is just a local ID number. It doesn't have to match between devices. The **area (0)** does have to match.

### BTV-Dist-Multi (switch)

```
enable
configure terminal
ip routing
router ospf 1
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.5.0 0.0.0.255 area 0
 network 172.16.6.0 0.0.0.255 area 0
end
copy running-config startup-config
```

### BTV-Router

```
enable
configure terminal
router ospf 1
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.0.0 0.0.0.3 area 0
end
copy running-config startup-config
```

> Do **not** add `192.168.2.0`. That's the ISP link (Challenge 2).

### MTL-Router

```
enable
configure terminal
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.20.0 0.0.0.255 area 0
end
copy running-config startup-config
```

When a neighbor connects, you'll see a message like:
```
%OSPF-5-ADJCHG: Process 1, Nbr 172.16.10.1 on Serial0/1/0 from LOADING to FULL, Loading Done
```
**FULL** = the neighbors are fully connected. 

---

## 11. Step 7: Final Verification

### Check OSPF neighbors (on each router/switch)
```
show ip ospf neighbor
```
Every neighbor should show **FULL**.

| Device | Should see neighbor(s) |
|---|---|
| BTV-Dist-Multi | BTV-Router |
| BTV-Router | BTV-Dist-Multi and MTL-Router |
| MTL-Router | BTV-Router |

### Check routing tables
```
show ip route
```
Routes learned by OSPF start with **O**. Each device should see every network it is not directly connected to. For example, MTL-Router should show:

```
O    172.16.5.0  [110/...] via 172.16.0.1 ...
O    172.16.6.0  [110/...] via 172.16.0.1 ...
O    172.16.10.0 [110/...] via 172.16.0.1 ...
```

### Final ping test (from laptop Command Prompts)

| From | To | IP |
|---|---|---|
| User-Laptop | DataCenter-Station | `ping 172.16.6.2` |
| User-Laptop | MTL laptop | `ping 172.16.20.2` |
| DataCenter-Station | MTL laptop | `ping 172.16.20.2` |
| MTL laptop | User-Laptop | `ping 172.16.5.2` |
| MTL laptop | DataCenter-Station | `ping 172.16.6.2` |

**All pings succeed = Challenge 1 complete.** 🎉

---

## 12. Common Mistakes (and How to Fix Them)

These are real problems hit while building this lab.

### ❌ Mistake 1: Putting an IP on a switch port
```
BTV-Dist-Multi(config)#interface fastethernet 0/1
BTV-Dist-Multi(config-if)#ip address 172.16.10.2 255.255.255.0
% Invalid input detected at '^' marker.
```
**Why:** On the multi-layer switch, physical ports are Layer 2. They can't hold an IP.
**Fix:** Assign the port to a VLAN, then put the IP on the VLAN interface:
```
interface fastethernet 0/1
 switchport mode access
 switchport access vlan 10
exit
interface vlan 10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
```

### ❌ Mistake 2: Confusing `vlan 1` with `interface vlan 1`
```
BTV-Dist-Multi(config)#vlan 1
BTV-Dist-Multi(config-vlan)#no shutdown
% Invalid input detected at '^' marker.
```
**Why:** These are two different commands:
- `vlan 1` → `(config-vlan)#` only **creates/names** the VLAN
- `interface vlan 1` → `(config-if)#` is the VLAN's **interface**, where the IP and `no shutdown` go

**Fix:** Use `interface vlan X` for IPs and `no shutdown`.

### ❌ Mistake 3: Running `switchport` commands in VLAN mode
```
BTV-Dist-Multi(config-vlan)#switchport mode access
% Invalid input detected at '^' marker.
```
**Why:** `switchport` commands belong to a **physical port**, not a VLAN.
**Fix:** `exit` first, then go into the port:
```
exit
interface fastethernet 0/1
 switchport mode access
 switchport access vlan 10
```
**Tip:** Always check the prompt. `(config-vlan)#` ≠ `(config-if)#`.

### ❌ Mistake 4: Wrong IP on a VLAN interface
VLAN 106 (Data Center) was set to `172.16.1.1`, but the DC network is `172.16.6.0/24` and the DC laptop is `172.16.6.2`. They were on different networks, so the laptop couldn't reach its gateway.
**Fix:** Typing a new `ip address` replaces the old one:
```
interface vlan 106
 ip address 172.16.6.1 255.255.255.0
```
**Lesson:** The gateway IP must be in the same network as the devices using it. Always match against the diagram's network list.

### ❌ Mistake 5: Wrong subnet mask on the core link
The BTV Core link (172.16.10.0) was set as a **/30** when the diagram says **/24**. This had to be fixed in **two places on two devices** (the IP mask and the OSPF network line, on both the switch and BTV-Router):
```
interface vlan 10
 ip address 172.16.10.2 255.255.255.0
exit
router ospf 1
 no network 172.16.10.0 0.0.0.3 area 0
 network 172.16.10.0 0.0.0.255 area 0
```
**Lesson:** Check the diagram's **Networks** box before typing masks. Both ends of a link must use the same mask, and the OSPF wildcard must match it.

### ❌ Mistake 6: Expecting the router to use VLANs
The diagram label "VLAN10-GW-172.16.10.1" next to the router looks like the router needs a VLAN. **It doesn't.** The router's IP goes directly on its physical interface. The VLAN 10 part only applies to the switch side.

### ❌ Mistake 7: Using a trunk when access is correct
Every port in this lab is **access**. Trunks are only for cables that must carry multiple VLANs (switch-to-switch or router-on-a-stick). Here the switch does the inter-VLAN routing itself, and the router link carries only one network.

### ❌ Mistake 8: Forgetting the area number
```
MTL-Router(config-router)#network 172.16.20.0 0.0.0.255 area
% Incomplete command.
```
**Fix:** End with the area number: `network 172.16.20.0 0.0.0.255 area 0`

### Other things to check if something doesn't work

| Symptom | Likely cause | Fix |
|---|---|---|
| Interface shows `administratively down` | Forgot `no shutdown` | Go into the interface, type `no shutdown` |
| VLAN interface shows `down` | No active port in that VLAN | Check cabling and `switchport access vlan` |
| Laptops can ping their gateway but not other networks | OSPF not set up, or `ip routing` missing on the switch | Add `ip routing`; check `network` lines |
| No OSPF neighbor | Link doesn't ping, mismatched area, or missing `network` line | Ping the neighbor first; check `show run \| section ospf` |
| Serial link down/down | Missing clock rate on the DCE end | On the DCE side: `clock rate 64000` under the serial interface |
| Used a subnet mask in `network` command | OSPF needs a wildcard | `255.255.255.0` → `0.0.0.255` |

---

## 13. Useful Commands Cheat Sheet

| Command | What it shows / does |
|---|---|
| `show ip interface brief` | Every interface's IP and up/down status |
| `show running-config` | The full current configuration |
| `show running-config interface g0/0` | Config for one interface |
| `show running-config \| section ospf` | Just the OSPF config |
| `show vlan brief` | VLANs and which ports belong to each |
| `show ip ospf neighbor` | OSPF neighbors (look for FULL) |
| `show ip route` | Routing table (O = learned by OSPF, C = connected) |
| `do <command>` | Run a show command from inside config mode |
| `no <command>` | Remove/undo a command |
| `copy running-config startup-config` | Save the config |
| `ping <ip>` | Test connectivity |
| `ipconfig` | (Laptop) show the laptop's IP settings |