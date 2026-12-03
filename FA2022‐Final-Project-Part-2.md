# NET 330 Final Project — Hospital Network Wiki

# Part 1

Dec 2, 2026

## Overview

Part 1 is done when the main campus routes between every VLAN with OSPF (with authentication), and a PC in one VLAN can ping a PC in another. This wiki records the full build, every mistake I made along the way, and how to check the work, so I can repeat it without getting stuck.

**The scenario:** a hospital with a main campus (East, Central and West buildings) and two small remote hospitals (North and South).

**What Part 1 asks for:**

1. A subnet/VLAN table for all internal networks (Main, South, North): VLAN ID, name, network, mask, gateway.
2. A Packet Tracer design with Main, North and South on the map, plus an ISP router.
3. A working configuration for **the main campus only**: VLANs, trunks, gateway IPs, OSPF with authentication, and test PCs.
4. Proof that it works: pings between VLANs, and `show ip route` showing OSPF routes.

North and South only need to be in the table and on the map. Their configuration is Part 2.

## Key concepts in plain words

Most of my mistakes came from mixing up these ideas, so learn them first.

| Term | What it means | Where it shows up in this project |
| --- | --- | --- |
| VLAN | A separate group of devices on the same switches, like a separate floor in a building. Devices in different VLANs need a router to talk. | Clinic, Guest, Psych, etc. Each one is its own VLAN. |
| Access port | A switch port that belongs to ONE VLAN. PCs plug into these. | Edge switch ports going to PCs. |
| Trunk port | A switch port that carries MANY VLANs between switches. | Links between edge, distribution and core switches. |
| SVI (VLAN interface) | A virtual router interface on a multi-layer switch, created with `interface vlan X`. Its IP is the gateway for that VLAN. | On the 3560 distribution switches. |
| Default gateway | The router IP a PC sends traffic to when the destination is in another VLAN. | Usually the .1 of each subnet. |
| `ip routing` | Turns ON routing on a 3560. Without it, the 3560 acts like a plain switch. | All 3 distribution switches. |
| OSPF | A routing protocol. Routers share their networks with each other automatically, so you don't type routes by hand. | Border router + 3 distribution switches, area 0. |
| OSPF neighbor | Another router that OSPF is talking to. If there are no neighbors, no routes get shared. | Each main campus router should have 3. |
| DR / BDR / DROTHER | Roles OSPF picks on a shared network. DROTHERs go FULL only with the DR and BDR, and stay 2WAY with each other. **2WAY is normal.** | Seen in `show ip ospf neighbor`. |
| OSPF authentication | A shared password. Routers ignore neighbors whose password doesn't match. | MD5 key on VLAN 100 / Gi0/1. |
| Static route (`ip route`) | A route typed by hand. It overrides OSPF. **Not needed in this project.** | I added some by mistake and had to remove them. |
| `show ip route` codes | **C** = directly connected, **O** = learned by OSPF, **S** = static, **L** = the router's own IP. | Used to check the work. |

### CLI modes (this tripped me up several times)

| Prompt ends in | Mode | What works there | How to move |
| --- | --- | --- | --- |
| `>` | User mode | Almost nothing | `enable` goes to `#` |
| `#` | Privileged mode | All `show` commands, `write memory`, `clear` | `configure terminal` goes to config |
| `(config)#` or `(config-if)#` | Config mode | Setup commands only | `end` goes back to `#` |

In config mode, `enable` means something else (setting a password), so it fails with "Incomplete command." To run a `show` command from config mode, put `do` in front, for example `do show ip route`.

## Topology and port map

The main campus is a tree: border router, core switch, three distribution switches, four edge switches, then the PCs. Every link between switches is a trunk, except the core-to-border link, which is an access port in VLAN 100.

```
                 [ISP router 2911]  (not configured in Part 1)
                        |
North hospital - - - - -+- - - - - South hospital   (Part 2)
                        |
          [Main-Border 2911]  Gi0/1 172.16.0.1   * OSPF
                        |
             [Core 2960]  Fa0/1 = access VLAN 100
          /             |              \
 [West 3560] *     [Central 3560] *    [East 3560] *
 172.16.0.2        172.16.0.3          172.16.0.4
 gw: Counseling    gw: all others      gw: Psych
      |              /        \              |
 [West-Edge]  [Central-Edge] [Data Center Edge]  [East-Edge]
   /     \          |              |              |
Counseling Clinic  Clinic Dental  Production     Psych East
VLAN 140  West     VLAN 110       VLAN 150       VLAN 135
          VLAN 110

* = OSPF router (area 0, MD5). All OSPF neighbors meet on VLAN 100 (172.16.0.0/24).
```

The four routers marked * are the only ones running OSPF, and they all meet on VLAN 100 through the core switch.

| Device | Model | Port | Connects to | Port type |
| --- | --- | --- | --- | --- |
| Main-Border | 2911 | Gi0/1 | Core Fa0/1 | Routed, 172.16.0.1/24 |
| Core | 2960 | Fa0/1 | Main-Border Gi0/1 | Access, VLAN 100 |
| Core | 2960 | Fa0/2 | West Fa0/1 | Trunk |
| Core | 2960 | Fa0/3 | Central Fa0/1 | Trunk |
| Core | 2960 | Fa0/4 | East Fa0/1 | Trunk |
| West | 3560 | Fa0/2 | West-Edge Fa0/1 | Trunk |
| Central | 3560 | Fa0/2 | Central-Edge Fa0/1 | Trunk |
| Central | 3560 | Fa0/3 | Data Center Edge Fa0/1 | Trunk |
| East | 3560 | Fa0/2 | East-Edge Fa0/1 | Trunk |
| West-Edge | 2960 | Fa0/2 | Counseling PC | Access, VLAN 140 |
| West-Edge | 2960 | Fa0/3 | Clinic West PC | Access, VLAN 110 |
| Central-Edge | 2960 | Fa0/2 | Clinic Dental PC | Access, VLAN 110 |
| Data Center Edge | 2960 | Fa0/2 | Production PC | Access, VLAN 150 |
| East-Edge | 2960 | Fa0/2 | Psych East PC | Access, VLAN 135 |

Write this table down BEFORE configuring. Configs written for different ports are an easy way to break the core switch.

## Subnet / VLAN table

Every internal VLAN comes out of 172.16.0.0/16. Size each subnet first, then hand out blocks with no overlaps.

### How to size a subnet

Pick the smallest mask whose usable hosts (2^host bits − 2) covers what you need.

| IPs needed | Mask | Dotted mask | Usable hosts |
| --- | --- | --- | --- |
| 600 | /22 | 255.255.252.0 | 1022 |
| 400 | /23 | 255.255.254.0 | 510 |
| 150 | /24 | 255.255.255.0 | 254 |

**Rule:** the network address must be a multiple of the block size in the third octet. A /22 covers 4 third-octet values, so it starts at 0, 4, 8, 12, and so on. A /23 covers 2, so it starts on an even number. That's why Clinic is 172.16.8.0/22 and Shared is 172.16.20.0/23.

### The table I submitted

| VLAN ID | Name | Network | Mask | Gateway (owner) | Broadcast |
| --- | --- | --- | --- | --- | --- |
| 100 | Backbone (150) | 172.16.0.0 | 255.255.255.0 | No gateway. Border .1, West .2, Central .3, East .4 | 172.16.0.255 |
| 110 | Clinic (600) | 172.16.8.0 | 255.255.252.0 | 172.16.8.1 (Central) | 172.16.11.255 |
| 120 | Guest (600) | 172.16.12.0 | 255.255.252.0 | 172.16.12.1 (Central) | 172.16.15.255 |
| 130 | Shared / Building Controls (400) | 172.16.20.0 | 255.255.254.0 | 172.16.20.1 (Central) | 172.16.21.255 |
| 135 | Psych (150) | 172.16.24.0 | 255.255.255.0 | 172.16.24.1 (**East**) | 172.16.24.255 |
| 140 | Counseling (150) | 172.16.27.0 | 255.255.255.0 | 172.16.27.1 (**West**) | 172.16.27.255 |
| 150 | Production Servers (150) | 172.16.28.0 | 255.255.255.0 | 172.16.28.1 (Central) | 172.16.28.255 |
| 160 | Development Servers (150) | 172.16.29.0 | 255.255.255.0 | 172.16.29.1 (Central) | 172.16.29.255 |
| 170 | Health Record Servers (150) | 172.16.30.0 | 255.255.255.0 | 172.16.30.1 (Central) | 172.16.30.255 |
| 180 | South Clinic (150) | 172.16.31.0 | 255.255.255.0 | 172.16.31.1 (South) | 172.16.31.255 |
| 190 | South Guest (150) | 172.16.32.0 | 255.255.255.0 | 172.16.32.1 (South) | 172.16.32.255 |
| 200 | South Building Control (150) | 172.16.33.0 | 255.255.255.0 | 172.16.33.1 (South) | 172.16.33.255 |
| 220 | North Clinic (150) | 172.16.34.0 | 255.255.255.0 | 172.16.34.1 (North) | 172.16.34.255 |
| 240 | North Guest (150) | 172.16.35.0 | 255.255.255.0 | 172.16.35.1 (North) | 172.16.35.255 |
| 250 | North Building Control (150) | 172.16.36.0 | 255.255.255.0 | 172.16.36.1 (North) | 172.16.36.255 |

**Gateway rule from the assignment:** Central is the gateway for every main campus VLAN except Psych (East) and Counseling (West). I got this wrong in the build at first; see What I had wrong.

**Naming tip:** the assignment calls VLAN 130 the "building controls" VLAN. Naming it "Building Controls (Shared)" makes it obvious to the grader.

## Step-by-step build

Build from the PCs up: edge switches, then core, then distribution, then the border router. Check each device before moving on. These are the final working configs. Change port numbers if your cabling differs.

**Before typing anything:** check the prompt shows the right hostname, and that a switch says `Switch` or its name, not `Router`. Hover over a device to see its model.

### Step 1: Place and cable the devices

1. Border router: **2911**. Core: **2960**. Distribution: **3560** (x3). Edge: **2960** (x4). ISP router: **2911**.
2. Add North and South too: a 3560 plus a 2960 edge switch each. They stay unconfigured in Part 1.
3. Cable types: straight-through for switch ↔ router and switch ↔ PC; crossover for switch ↔ switch and router ↔ router. Or use the lightning-bolt Automatic connection. Match the ports in the topology table above.

### Step 2: Edge switches (2960)

Each edge switch needs: its VLANs, the PC ports as access ports, and Fa0/1 as a trunk.

**West-Edge**

```
enable
configure terminal
hostname West-Edge
vlan 110
 name Clinic
vlan 120
 name Guest
vlan 130
 name Building-Control
vlan 140
 name Counseling
 exit
interface fa0/1
 switchport mode trunk
interface fa0/2
 switchport mode access
 switchport access vlan 140
interface fa0/3
 switchport mode access
 switchport access vlan 110
 end
write memory
```

**Main-Central-Edge:** same pattern with VLANs 110, 120 and 130. Fa0/1 is a trunk, and Fa0/2 is access VLAN 110 (the Clinic PC).

**DATA-Center-Edge:** VLANs 150 Production, 160 Development and 170 Health-Record. Fa0/1 is a trunk, and Fa0/2 is access VLAN 150.

**Main-East-Edge:** VLANs 110, 120, 130 and 135 Psych. Fa0/1 is a trunk, and Fa0/2 is access VLAN 135.

### Step 3: Core switch (2960)

The core switch carries every main campus VLAN. The border router port is an **access port in VLAN 100**, because a plain router port only speaks one VLAN.

```
enable
configure terminal
hostname Core
vlan 100
 name Backbone
vlan 110
 name Clinic
vlan 120
 name Guest
vlan 130
 name Shared
vlan 135
 name Psych
vlan 140
 name Counseling
vlan 150
 name Production
vlan 160
 name Development
vlan 170
 name Health_Records
 exit
interface fa0/1
 description To Main-Border
 switchport mode access
 switchport access vlan 100
interface range fa0/2 - 4
 description Trunks to West, Central, East
 switchport mode trunk
 switchport trunk allowed vlan 100,110,120,130,135,140,150,160,170
 end
write memory
```

### Step 4: Distribution switches (3560)

Each one needs: `ip routing`, its VLANs, trunk ports (3560s need the `encapsulation dot1q` line first), its gateway SVIs, and OSPF with authentication.

**Important:** a switch must have a VLAN in its database to pass it along a trunk, but it only gets an SVI (gateway IP) for the VLANs it **owns**. West carries Clinic to West-Edge but does NOT get a Clinic SVI.

**Central-Distribution-Router** (gateway for everything except Psych and Counseling)

```
enable
configure terminal
hostname Central-Distribution-Router
ip routing
vlan 100
vlan 110
vlan 120
vlan 130
vlan 150
vlan 160
vlan 170
 exit
interface range fa0/1 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 100
 ip address 172.16.0.3 255.255.255.0
 ip ospf message-digest-key 1 md5 Network_design
 no shutdown
interface vlan 110
 ip address 172.16.8.1 255.255.252.0
 no shutdown
interface vlan 120
 ip address 172.16.12.1 255.255.252.0
 no shutdown
interface vlan 130
 ip address 172.16.20.1 255.255.254.0
 no shutdown
interface vlan 150
 ip address 172.16.28.1 255.255.255.0
 no shutdown
interface vlan 160
 ip address 172.16.29.1 255.255.255.0
 no shutdown
interface vlan 170
 ip address 172.16.30.1 255.255.255.0
 no shutdown
 exit
router ospf 1
 network 172.16.0.0 0.0.255.255 area 0
 area 0 authentication message-digest
 end
write memory
```

**East-Distribution-Router** (gateway for Psych only)

```
enable
configure terminal
hostname East-Distribution-Router
ip routing
vlan 100
vlan 110
vlan 120
vlan 130
vlan 135
 exit
interface range fa0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 100
 ip address 172.16.0.4 255.255.255.0
 ip ospf message-digest-key 1 md5 Network_design
 no shutdown
interface vlan 135
 ip address 172.16.24.1 255.255.255.0
 no shutdown
 exit
router ospf 1
 network 172.16.0.0 0.0.255.255 area 0
 area 0 authentication message-digest
 end
write memory
```

**West-Distribution-Router** (gateway for Counseling only)

```
enable
configure terminal
hostname West-Distribution-Router
ip routing
vlan 100
vlan 110
vlan 120
vlan 130
vlan 140
 exit
interface range fa0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 100
 ip address 172.16.0.2 255.255.255.0
 ip ospf message-digest-key 1 md5 Network_design
 no shutdown
interface vlan 140
 ip address 172.16.27.1 255.255.255.0
 no shutdown
 exit
router ospf 1
 network 172.16.0.0 0.0.255.255 area 0
 area 0 authentication message-digest
 end
write memory
```

**Why one network line is enough:** `network 172.16.0.0 0.0.255.255 area 0` matches every 172.16.x.x interface on the device, so every SVI joins OSPF automatically. Listing each subnet by hand is how I left the Backbone out.

### Step 5: Border router (2911)

```
enable
configure terminal
hostname Main-Border
interface g0/1
 ip address 172.16.0.1 255.255.255.0
 ip ospf message-digest-key 1 md5 Network_design
 no shutdown
 exit
router ospf 1
 network 172.16.0.0 0.0.255.255 area 0
 area 0 authentication message-digest
 end
write memory
```

No static routes are needed. A default route to the ISP is optional and not part of Part 1.

### Step 6: PCs

On each PC, go to **Desktop > IP Configuration** and set a static IP, mask and gateway from its VLAN. Example values:

| PC | VLAN | IP | Mask | Gateway |
| --- | --- | --- | --- | --- |
| Psych East | 135 | 172.16.24.10 | 255.255.255.0 | 172.16.24.1 |
| Counseling West | 140 | 172.16.27.10 | 255.255.255.0 | 172.16.27.1 |
| Clinic West | 110 | 172.16.8.10 | 255.255.252.0 | 172.16.8.1 |
| Clinic Dental (Central) | 110 | 172.16.8.11 | 255.255.252.0 | 172.16.8.1 |
| Production Data Center | 150 | 172.16.28.10 | 255.255.255.0 | 172.16.28.1 |

Clinic West and Clinic Dental are in different buildings but the same VLAN, so they both use Central's 172.16.8.1. The Clinic VLAN reaches West over the trunks.

## What I had wrong

I hit 14 problems, and the three OSPF ones (mistakes 7, 8 and 9) were the reason East couldn't reach anything. Each entry says what I saw, why it happened, the fix, and the lesson.

### At a glance

| # | Mistake | Symptom I saw | Category |
| --- | --- | --- | --- |
| 1 | Typed switch commands on a router | `% Invalid input` under `switchport` and `vlan` | Wrong device |
| 2 | Ran commands in the wrong CLI mode | `% Invalid input` on `show`, or `% Incomplete command` on `enable` | CLI modes |
| 3 | Pasted commands into the wrong device | A fix had no effect; a check ran on the wrong switch | Wrong device |
| 4 | Added static routes I didn't need | `ip route` lines on West and Central pointing at each other | Routing |
| 5 | West owned the Clinic and Guest gateways | West had 172.16.8.1; Central had 172.16.8.2 | Gateways |
| 6 | Central was missing 4 gateways | No Vlan120, 130, 160 or 170 on Central | Gateways |
| 7 | Backbone left out of OSPF | East had 0 neighbors; others paired over Vlan110 | OSPF |
| 8 | Authentication on, but no password | "No key configured" in `show ip ospf interface` | OSPF |
| 9 | Different passwords on different devices | Border router had 0 neighbors | OSPF |
| 10 | Wrong wildcard for a /23 | Central's 172.16.20.0 line used 0.0.0.255 | OSPF |
| 11 | Central kept a stale routing table | Counseling (27.0) missing on Central only | Packet Tracer quirk |
| 12 | Trunk left on "auto" | West-Edge Fa0/1 mode showed `auto` | Trunks |
| 13 | Typos and unsupported commands | `how interfaces trunk`, `ing`, `show ip ospf interface vlan 100` | CLI |
| 14 | Map incomplete | No ISP router, North or South on the map | Design |

### 1. Typed switch commands on a router

**What I saw:** `switchport mode access` and `vlan 100` both failed with `% Invalid input detected at '^' marker.` The prompt said `Router(config-if)#`.

**Why:** a router (2911) has no switchport or VLAN commands at all. Only switches (2960, 3560) do. I had the border router's CLI open, not a switch's.

**Fix:** close the window and open the switch. A switch's default prompt is `Switch>`.

**Lesson:** read the prompt before typing. `Router` means router; `Switch` means switch. Hover over a device to see its model.

### 2. Ran commands in the wrong CLI mode

**What I saw:** `show run | include ip route` failed on Central and West (prompt ended in `>`), and on East (prompt `(config)#`). Then typing `enable` in config mode gave `% Incomplete command.`

**Why:** `show` commands need privileged mode (`#`). In user mode (`>`) they don't exist. In config mode, `show` isn't accepted, and `enable` means "set an enable password," so it wants more words.

**Fix:** from `>`, type `enable`. From `(config)#`, type `end`. Or prefix with `do`: `do show ip route`.

**Lesson:** `>` → `enable` → `#` → `configure terminal` → `(config)#` → `end` → `#`.

### 3. Pasted commands into the wrong device

**What I saw:** I pasted the border router's password fix into a different device. Later I ran Central's static-route check on West-Edge, and ran the md5 check twice on the border instead of once on Central.

**Why:** I didn't check the prompt name before pasting. Several devices still had default names at first.

**Fix:** undo on the wrong device (`no ip ospf message-digest-key 1 md5 Network_design` under `interface g0/1`), then rerun on the right one.

**Lesson:** give every device a hostname first (`hostname Main-Border`), and glance at the prompt before every paste.

### 4. Added static routes I didn't need

**What I saw:**

- West: `ip route 172.16.8.0 255.255.252.0 172.16.0.3`
- Central: `ip route 172.16.8.0 255.255.252.0 172.16.0.2`

**Why it's wrong:**

- A static route beats OSPF (administrative distance 1 vs 110), so routes show as **S** instead of **O**. That hides whether OSPF is working, which is the thing the assignment wants proven.
- These two pointed at each other: West said Clinic is via Central, and Central said Clinic is via West. That's a routing loop waiting to happen.
- Central owns Clinic (it's directly connected), so it never needed a route to it.
- On Central, the bad route didn't even show in `show ip route`, because a connected route beats a static one. Only `show run | include ip route` revealed it.

**Fix:**

```
configure terminal
no ip route 172.16.8.0 255.255.252.0 172.16.0.3
end
write memory
```

(On Central, the same with `172.16.0.2` at the end.)

**Lesson:** `ip routing` (turn on routing) and `ip route` (a static route) are different commands. This project needs the first, not the second.

### 5. West owned the Clinic and Guest gateways

**What I saw:** West's `show ip route` listed `C 172.16.8.0/22 Vlan110` and `C 172.16.12.0/22 Vlan120`. OSPF showed West at 172.16.8.1 and Central at 172.16.8.2.

**Why it's wrong:** the assignment says Central is the gateway for every VLAN except Psych and Counseling. With West holding 172.16.8.1, every Clinic PC on campus would send its traffic to West.

**Fix:** remove West's SVIs first, then fix Central (otherwise two devices hold 172.16.8.1):

```
no interface vlan 110
no interface vlan 120
```

**Lesson:** a distribution switch needs a VLAN in its **database** to pass it on a trunk, but only gets an **SVI** for VLANs it owns.

### 6. Central was missing 4 gateways

**What I saw:** Central's route table only had Vlan100, 110 and 150 as connected. Guest (120), Shared (130), Development (160) and Health Records (170) had no gateway anywhere.

**Fix:** on Central, set 172.16.8.1 on Vlan110 and create SVIs for 120, 130, 160 and 170 with `no shutdown` (full config in Step 4).

**Lesson:** after building, compare `show ip route` against the gateway column of the table. Every VLAN needs exactly one **C** somewhere.

### 7. Backbone left out of OSPF

**What I saw:**

- East: `show ip ospf neighbor` was empty, and its route table had no **O** routes.
- West and Central were neighbors, but over **Vlan110**, not Vlan100.
- The border router was a neighbor with no one.

**Why:** `show ip protocols` showed the "Routing for Networks" list. **No device listed 172.16.0.0**, so OSPF never spoke on the Backbone. East's only network was 172.16.24.0, and the Backbone is its only path to the others.

**How I proved it wasn't the cabling:** `ping 172.16.0.1` from the switches worked, so VLAN 100 was connected and the problem was OSPF config.

**Fix:** on every router, one line covers everything:

```
router ospf 1
 network 172.16.0.0 0.0.255.255 area 0
```

**Lesson:** OSPF only talks on interfaces matched by a `network` line. Neighbors forming on the wrong VLAN is a sign the intended one is missing.

### 8. Authentication on, but no password

**What I saw:** `show ip ospf interface` said `Message digest authentication enabled` and then `No key configured, using default key id 0`.

**Why:** `area 0 authentication message-digest` turns on MD5, but the password is a separate interface command. I had done only half.

**Fix:** on each device's Backbone interface (Vlan100 on the 3560s, Gi0/1 on the border):

```
interface vlan 100
 ip ospf message-digest-key 1 md5 Network_design
```

**Lesson:** OSPF authentication is two commands: the area line under `router ospf`, and the key on the interface. The check is `Youngest key id is 1`.

### 9. Different passwords on different devices

**What I saw:** after mistake 8, the 3 distribution switches became neighbors, but the border router still had 0 neighbors, even though it showed `Youngest key id is 1`.

**Why:** `show run | include md5` showed the border used `NET330`, while Central used `Network_design`. OSPF silently ignores neighbors with the wrong password.

**Fix:** a key number can't be overwritten, so remove it, then add the right one:

```
interface g0/1
 no ip ospf message-digest-key 1 md5 NET330
 ip ospf message-digest-key 1 md5 Network_design
 end
clear ip ospf process
```

**Lesson:** pick one password, write it down, and check it with `show run | include md5` on **every** device. It's case-sensitive.

### 10. Wrong wildcard for a /23

**What I saw:** Central's network list had `172.16.20.0 0.0.0.255`, but Shared is a /23.

**Why:** the wildcard is the inverse of the mask. For 255.255.254.0 it's 0.0.1.255. For a /22 (255.255.252.0) it's 0.0.3.255.

**Fix:** the single `network 172.16.0.0 0.0.255.255 area 0` line replaces all the per-subnet lines.

**Lesson:** wildcard = 255.255.255.255 minus the mask.

### 11. Central kept a stale routing table

**What I saw:** East and West had the Counseling route (172.16.27.0), but Central didn't. Speeding up time in Packet Tracer didn't help.

**Why:** Most likely Central was holding old OSPF information from before the fixes (when West and Central were neighbors over Vlan110), and didn't rebuild cleanly. Packet Tracer sometimes does this after big OSPF changes.

**Fix:** `clear ip ospf process`, answer `yes`, wait about 40 seconds.

**Lesson:** after big OSPF changes, if one router's table looks wrong while the others are right, reset OSPF on that router.

### 12. Trunk left on "auto"

**What I saw:** `show interfaces trunk` on West-Edge said mode `auto` (and encapsulation `n-802.1q`).

**Why:** I never configured Fa0/1. It only trunked because the other side was forcing it.

**Fix:** `interface fa0/1` then `switchport mode trunk`. Mode now says `on`.

**Lesson:** the assignment says to *configure* trunks, so set every trunk explicitly.

### 13. Typos and unsupported commands

- `how interfaces trunk` (missing "s") and `ing` (missing "p") just fail. Retype them.
- `show ip ospf interface vlan 100` isn't accepted in Packet Tracer. Use `show ip ospf interface` and scroll.
- `show ip interface brief` scrolls the Vlan lines off screen. Use `show ip interface brief | include Vlan`.

### 14. Map incomplete

The assignment wants the ISP router (2911) above the border router, plus North and South (a 3560 and a 2960 each) on the map. They don't need configuring in Part 1, but they must be there.

## Verification

The build is right when every router has 3 OSPF neighbors on the Backbone and every PC can ping every other VLAN. Run these from the `#` prompt.

### Edge switches (all 4)

```
show vlan brief
show interfaces trunk
```

- Each PC port is under its VLAN: West Fa0/2 = 140, Fa0/3 = 110; Central Fa0/2 = 110; Data Center Fa0/2 = 150; East Fa0/2 = 135.
- Fa0/1 shows **mode on**, status **trunking**.

### Core switch

```
show vlan brief
show interfaces trunk
```

- All 9 main campus VLANs are listed, and Fa0/1 is under VLAN 100.
- Fa0/2, Fa0/3 and Fa0/4 are trunking, with VLANs 100–170 allowed.

### Distribution switches (all 3)

```
show run | include ip routing
show ip interface brief | include Vlan
show interfaces trunk
show ip protocols
show ip ospf interface
show ip ospf neighbor
show ip route
show run | include ip route
show run | include md5
```

| Check | Correct result |
| --- | --- |
| `ip routing` | Prints `ip routing` |
| VLAN interfaces | Right IPs, **up up**. Central: 100, 110, 120, 130, 150, 160, 170. East: 100, 135. West: 100, 140 |
| Trunks | Fa0/1 and Fa0/2 trunking (plus Fa0/3 on Central) |
| `show ip protocols` | "Routing for Networks" includes **172.16.0.0 0.0.255.255** |
| `show ip ospf interface` | `Message digest authentication enabled` and `Youngest key id is 1` on Vlan100 |
| `show ip ospf neighbor` | **3 neighbors, all on Vlan100.** FULL or 2WAY are both fine |
| `show ip route` | All 9 campus networks, as **C** (owned) or **O** (learned). No **S** |
| `include ip route` | Prints **nothing** |
| `include md5` | The **same password** on every device |

### Border router

```
show ip interface brief
show ip ospf neighbor
show ip route
```

- Gi0/1 = 172.16.0.1, **up up**.
- 3 neighbors (172.16.0.2, 0.3 and 0.4) on Gi0/1.
- **O** routes to 8.0, 12.0, 20.0, 24.0, 27.0, 28.0, 29.0 and 30.0.

### What my final results looked like

| Router | Router ID | Neighbors | Role | Routes |
| --- | --- | --- | --- | --- |
| Main-Border | 172.16.0.1 | 0.2, 0.3, 0.4 | DROTHER | 8 × O |
| West | 172.16.0.2 | 0.1, 0.3, 0.4 | DROTHER | 27.0 C, rest O |
| Central | 172.16.0.3 | 0.1, 0.2, 0.4 | BDR | 7 × C, 24.0 and 27.0 O |
| East | 172.16.0.4 | 0.1, 0.2, 0.3 | DR | 24.0 C, rest O |

Border and West show **2WAY** with each other. That's normal: two DROTHERs only go FULL with the DR and BDR.

### Final proof: PC pings

On each PC: **Desktop > Command Prompt**. Run `ipconfig` first to confirm IP, mask and gateway. The first ping may time out while ARP resolves, so run each twice.

| From | Ping | Proves |
| --- | --- | --- |
| Psych East | Its gateway 172.16.24.1 | PC, port and VLAN are right |
| Psych East | Counseling West PC | East ↔ West routing |
| Psych East | Production Data Center PC | East ↔ Central routing |
| Counseling West | Clinic Dental PC | West ↔ Central routing |
| Clinic West | Clinic Dental PC | Clinic VLAN trunked across buildings |
| Any PC | 172.16.0.1 | Reaches the border router |

Screenshot these replies for the submission.

## Troubleshooting and checklist for next time

When something fails, match the symptom below and run its check before changing anything.

| Symptom | Likely cause | Check with | Fix |
| --- | --- | --- | --- |
| `% Invalid input` on `switchport` or `vlan` | You're on a router | Look at the prompt / device model | Open the switch |
| `% Invalid input` on a `show` command | Wrong mode (`>` or `(config)#`) | Look at the prompt | `enable`, or `end`, or prefix `do` |
| `% Incomplete command` on `enable` | You're in config mode | Prompt shows `(config)#` | `end` first |
| A VLAN interface is **down** | VLAN not created on that switch, or no active port/trunk carries it | `show vlan brief`, `show interfaces trunk` | Create the VLAN; fix the trunk |
| PC can't ping its own gateway | Wrong access VLAN, wrong PC gateway, or SVI missing | `show vlan brief` on the edge, `ipconfig` on the PC | Fix the port VLAN or PC settings |
| PC pings gateway but not other VLANs | OSPF not sharing routes, or `ip routing` off | `show ip route`, `show ip ospf neighbor` | See the OSPF rows below |
| 0 OSPF neighbors, but `ping` to the neighbor works | Backbone not in a `network` line, or password mismatch | `show ip protocols`, `show run \| include md5` | Add `network 172.16.0.0 0.0.255.255 area 0`; match keys |
| Neighbors form on the wrong VLAN | The intended VLAN isn't in OSPF | `show ip ospf neighbor` (Interface column) | Fix the `network` line |
| "No key configured" | Area auth on, key missing | `show ip ospf interface` | `ip ospf message-digest-key 1 md5 <pw>` on the interface |
| One router missing routes the others have | Stale OSPF state (Packet Tracer) | Compare `show ip route` across routers | `clear ip ospf process`, `yes`, wait 40 s |
| Routes show as **S** instead of **O** | Leftover static routes | `show run \| include ip route` | `no ip route ...` |
| Two devices claim the same gateway | SVI on the wrong switch | `show ip interface brief \| include Vlan` on each | `no interface vlan X` on the wrong one |

### Checklist

- [ ] Size subnets (600 = /22, 400 = /23, 150 = /24) and fill the table with no overlaps
- [ ] Decide which switch owns each gateway: Central for all, except Psych (East) and Counseling (West)
- [ ] Pick ONE OSPF password and write it down
- [ ] Write down which port connects to what before configuring
- [ ] Place all devices, including the ISP router, North and South
- [ ] Set a hostname on every device first
- [ ] Edge switches: VLANs, access ports, `switchport mode trunk` on Fa0/1
- [ ] Core: all VLANs, trunks to distribution, border port = access VLAN 100
- [ ] Distribution: `ip routing`, VLANs, `encapsulation dot1q` + trunk, SVIs only for owned VLANs, Vlan100 IP + MD5 key
- [ ] OSPF on all 4 routers: `network 172.16.0.0 0.0.255.255 area 0` and `area 0 authentication message-digest`
- [ ] Border: Gi0/1 IP, MD5 key, `no shutdown`
- [ ] NO `ip route` commands
- [ ] PCs: static IP, mask, gateway from their VLAN
- [ ] Verify: 3 neighbors each, all routes C or O, no S, same md5 key everywhere
- [ ] PC pings across VLANs, screenshot them
- [ ] `write memory` on every device and save the .pkt file
- [ ] Submit the subnet table and the .pkt file

# Part 2

# Part 2 — DHCP, ISP routing, NAT and PAT

Part 2 is done when a North or South PC opens the Main web server's page at its public IP, http://152.16.10.10. Part 1 must be working first.

## Overview and address plan

Part 2 connects all three hospitals to the internet through the ISP and makes PCs get their IPs automatically. Decide every IP below before configuring anything.

**The four jobs:**

1. **DHCP:** a server hands out IPs, so PCs no longer need static addresses.
2. **ISP routing:** connect the 3 border routers to the ISP router, and give each a default route to it.
3. **Static NAT:** give one internal web server a public IP so outsiders can reach it.
4. **PAT:** let all private PCs share their border router's public IP to reach the internet.

**Submit:** the Packet Tracer file only.

### New terms

| Term | What it means |
| --- | --- |
| DHCP pool | A range of IPs, plus mask and gateway, that a DHCP server hands out for one VLAN |
| Helper address | `ip helper-address <server>` on a gateway. It forwards a PC's DHCP broadcast to a server in another VLAN |
| Default route | `ip route 0.0.0.0 0.0.0.0 <next hop>`. "Anything I don't know, send there" |
| `default-information originate` | Makes OSPF share the border router's default route with the other OSPF routers |
| NAT inside / outside | Marks which interfaces face the private network (inside) and the ISP (outside) |
| Static NAT | One private IP always maps to one public IP. Used for a server people must reach |
| PAT (overload) | Many private IPs share one public IP, told apart by port numbers. Used for PCs |

### Address plan

| Device | Interface | IP / mask | Gateway or note |
| --- | --- | --- | --- |
| ISP router (2911) | G0/0 → Main-Border | 152.16.10.1 /24 |  |
| ISP router | G0/1 → North | 89.25.202.1 /24 |  |
| ISP router | G0/2 → South | 212.232.16.1 /24 |  |
| Main-Border (2911) | G0/0 → ISP | 152.16.10.2 /24 | NAT outside |
| Main-Border | G0/1 → Core | 172.16.0.1 /24 | From Part 1. NAT inside |
| North-Border (3560) | Vlan1 | 89.25.202.2 /24 | Public IP, NAT outside |
| South-Border (3560) | Vlan1 | 212.232.16.2 /24 | Public IP, NAT outside |
| Main DHCP server | VLAN 150 | 172.16.28.5 /24 | Gateway 172.16.28.1 |
| Main web server | VLAN 150 | 172.16.28.6 /24 | Gateway 172.16.28.1 |
| Web server public IP | Static NAT | 152.16.10.10 | The address North and South browse to |
| North DHCP server | VLAN 220 | 172.16.34.2 /24 | Gateway 172.16.34.1 |
| South DHCP server | VLAN 180 | 172.16.31.2 /24 | Gateway 172.16.31.1 |

The web server's public IP (152.16.10.10) comes from Main's own public block, on the same network as the ISP link. Main-Border answers for it and translates it to 172.16.28.6.

## Step 1: Cabling

Add 2 servers on Main, plus a DHCP server and PCs at North and South, then cable everything below. The ISP-to-Main-Border link is router-to-router, so it needs a **crossover** cable.

| From | To | Cable |
| --- | --- | --- |
| ISP G0/0 | Main-Border G0/0 | Copper crossover (router ↔ router) |
| ISP G0/1 | North 3560 Fa0/1 | Copper straight-through (router ↔ switch) |
| ISP G0/2 | South 3560 Fa0/1 | Copper straight-through |
| North 3560 Fa0/2 | North edge 2960 Fa0/1 | Copper crossover (switch ↔ switch) |
| South 3560 Fa0/2 | South edge 2960 Fa0/1 | Copper crossover |
| North edge Fa0/2, Fa0/3, Fa0/4 | DHCP server, Clinic PC, Guest PC | Copper straight-through |
| South edge Fa0/2, Fa0/3, Fa0/4 | DHCP server, Clinic PC, Guest PC | Copper straight-through |
| DATA-Center-Edge Fa0/3 | Main DHCP server | Copper straight-through |
| DATA-Center-Edge Fa0/4 | Main web server | Copper straight-through |

Not sure of the type? Use the lightning-bolt **Automatic** connection in Packet Tracer; it picks the right one. A link with red triangles at both ends means wrong cable or a shut-down port.

## Step 2: ISP router

The ISP only needs its 3 IPs. All 3 public networks are directly connected to it, so it needs **no routes**.

```
enable
configure terminal
hostname ISP
interface g0/0
 ip address 152.16.10.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 89.25.202.1 255.255.255.0
 no shutdown
interface g0/2
 ip address 212.232.16.1 255.255.255.0
 no shutdown
 end
write memory
```

## Step 3: Main-Border (ISP link, default route, PAT, static NAT)

All of Main's internet setup lives on Main-Border. Do Step 4 first if you want to test the web server right away; the order doesn't matter for the config.

```
enable
configure terminal
interface g0/0
 ip address 152.16.10.2 255.255.255.0
 ip nat outside
 no shutdown
interface g0/1
 ip nat inside
 exit
ip route 0.0.0.0 0.0.0.0 152.16.10.1
router ospf 1
 default-information originate
 exit
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface g0/0 overload
ip nat inside source static 172.16.28.6 152.16.10.10
 end
write memory
```

| Line | What it does |
| --- | --- |
| `ip nat outside` on G0/0 | G0/0 faces the ISP (public side) |
| `ip nat inside` on G0/1 | G0/1 faces the campus (private side) |
| `ip route 0.0.0.0 0.0.0.0 152.16.10.1` | Default route: anything not on campus goes to the ISP |
| `default-information originate` | OSPF hands that default route to the 3 distribution switches. **Without it, campus PCs can't reach the internet** |
| `access-list 1 permit 172.16.0.0 0.0.255.255` | Matches every internal address (hint #1 from the assignment) |
| `ip nat inside source list 1 interface g0/0 overload` | PAT: every matched PC shares G0/0's public IP, 152.16.10.2 |
| `ip nat inside source static 172.16.28.6 152.16.10.10` | Static NAT: the web server is always 152.16.10.10 to the outside |

**Order of words matters in the static NAT line:** private (inside local) first, then public (inside global).

**Wildcard vs mask:** the access list uses a wildcard (0.0.255.255), not a mask (255.255.0.0). Getting this backwards is a common mistake.

## Step 4: Main DHCP

One server in the Production VLAN serves every main campus VLAN. Gateways forward PC requests to it with a helper address.

### 4a. Put the server ports in VLAN 150

On **DATA-Center-Edge**:

```
enable
configure terminal
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 150
 end
write memory
```

### 4b. Give both servers static IPs

On each server: **Desktop > IP Configuration > Static**.

| Server | IP | Mask | Gateway |
| --- | --- | --- | --- |
| Main DHCP server | 172.16.28.5 | 255.255.255.0 | 172.16.28.1 |
| Main web server | 172.16.28.6 | 255.255.255.0 | 172.16.28.1 |

The web server's HTTP service is on by default (**Services > HTTP**). Leave it on.

### 4c. Build the DHCP pools

On the DHCP server: **Services > DHCP**, set Service to **On**.

1. Click **serverPool** in the list, change its fields to the Backbone row below, click **Save**.
2. For every other row: type the values, leave DNS as 0.0.0.0, click **Add**.

| Pool name | Default gateway | Start IP | Subnet mask |
| --- | --- | --- | --- |
| serverPool (edit, Backbone) | 172.16.0.1 | 172.16.0.100 | 255.255.255.0 |
| Clinic | 172.16.8.1 | 172.16.8.10 | 255.255.252.0 |
| Guest | 172.16.12.1 | 172.16.12.10 | 255.255.252.0 |
| Shared | 172.16.20.1 | 172.16.20.10 | 255.255.254.0 |
| Production | 172.16.28.1 | 172.16.28.20 | 255.255.255.0 |
| Development | 172.16.29.1 | 172.16.29.10 | 255.255.255.0 |
| HealthRecords | 172.16.30.1 | 172.16.30.10 | 255.255.255.0 |
| Psych | 172.16.24.1 | 172.16.24.10 | 255.255.255.0 |
| Counseling | 172.16.27.1 | 172.16.27.10 | 255.255.255.0 |

Why these choices:

- **Backbone starts at .100** so it never hands out .1–.4, which the routers use.
- **Production starts at .20** so it never hands out the servers' own .5 and .6.
- **Psych and Counseling** aren't Central VLANs, but their PCs still need IPs, and "workstations must get IPs from the proper pool."
- The **gateway field is how the server picks the pool.** A relayed request carries the gateway's IP, and the server matches it to the pool with that gateway. A typo here means the PC gets nothing.

### 4d. Add helper addresses

The helper goes on the **gateway SVI** of each VLAN with PCs, never on an edge switch.

**Central-Distribution-Router:**

```
enable
configure terminal
interface vlan 110
 ip helper-address 172.16.28.5
interface vlan 120
 ip helper-address 172.16.28.5
interface vlan 130
 ip helper-address 172.16.28.5
interface vlan 160
 ip helper-address 172.16.28.5
interface vlan 170
 ip helper-address 172.16.28.5
 end
write memory
```

**East-Distribution-Router:**

```
enable
configure terminal
interface vlan 135
 ip helper-address 172.16.28.5
 end
write memory
```

**West-Distribution-Router:**

```
enable
configure terminal
interface vlan 140
 ip helper-address 172.16.28.5
 end
write memory
```

VLAN 150 needs no helper: the Production PC is in the same VLAN as the server, so its broadcast reaches the server directly.

### 4e. Switch the PCs to DHCP

On each Main PC: **Desktop > IP Configuration**, click **DHCP**. Within a few seconds it should show an address from its VLAN's pool, for example Psych East gets 172.16.24.10 with gateway 172.16.24.1.

If the Production PC (same VLAN as the server) gets an address from the wrong pool, set it back to static (172.16.28.20, 255.255.255.0, gateway 172.16.28.1). Every other PC must come from DHCP.

## Step 5: North and South

At North and South, one 3560 is both the border router and the gateway. Its public IP goes on **VLAN 1** (hint #2), because NAT can't use a 3560's physical ports, only its VLAN interfaces.

| Setting | North | South |
| --- | --- | --- |
| Hostname | North-Border | South-Border |
| Clinic / Guest / Building VLANs | 220 / 240 / 250 | 180 / 190 / 200 |
| Clinic / Guest / Building subnets | 172.16.34 / 35 / 36 .0 | 172.16.31 / 32 / 33 .0 |
| Public IP (Vlan1) | 89.25.202.2 | 212.232.16.2 |
| ISP next hop | 89.25.202.1 | 212.232.16.1 |
| DHCP server | 172.16.34.2 | 172.16.31.2 |

### North-Border (3560)

```
enable
configure terminal
hostname North-Border
ip routing
vlan 220
 name North-Clinic
vlan 240
 name North-Guest
vlan 250
 name North-Building
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 1
interface fa0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 1
 ip address 89.25.202.2 255.255.255.0
 ip nat outside
 no shutdown
interface vlan 220
 ip address 172.16.34.1 255.255.255.0
 ip nat inside
 no shutdown
interface vlan 240
 ip address 172.16.35.1 255.255.255.0
 ip helper-address 172.16.34.2
 ip nat inside
 no shutdown
interface vlan 250
 ip address 172.16.36.1 255.255.255.0
 ip helper-address 172.16.34.2
 ip nat inside
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 89.25.202.1
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface vlan 1 overload
 end
write memory
```

### North-Edge (2960)

```
enable
configure terminal
hostname North-Edge
vlan 220
 name North-Clinic
vlan 240
 name North-Guest
vlan 250
 name North-Building
 exit
interface fa0/1
 switchport mode trunk
interface range fa0/2 - 3
 switchport mode access
 switchport access vlan 220
interface fa0/4
 switchport mode access
 switchport access vlan 240
 end
write memory
```

### South-Border (3560)

```
enable
configure terminal
hostname South-Border
ip routing
vlan 180
 name South-Clinic
vlan 190
 name South-Guest
vlan 200
 name South-Building
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 1
interface fa0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 1
 ip address 212.232.16.2 255.255.255.0
 ip nat outside
 no shutdown
interface vlan 180
 ip address 172.16.31.1 255.255.255.0
 ip nat inside
 no shutdown
interface vlan 190
 ip address 172.16.32.1 255.255.255.0
 ip helper-address 172.16.31.2
 ip nat inside
 no shutdown
interface vlan 200
 ip address 172.16.33.1 255.255.255.0
 ip helper-address 172.16.31.2
 ip nat inside
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 212.232.16.1
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface vlan 1 overload
 end
write memory
```

### South-Edge (2960)

```
enable
configure terminal
hostname South-Edge
vlan 180
 name South-Clinic
vlan 190
 name South-Guest
vlan 200
 name South-Building
 exit
interface fa0/1
 switchport mode trunk
interface range fa0/2 - 3
 switchport mode access
 switchport access vlan 180
interface fa0/4
 switchport mode access
 switchport access vlan 190
 end
write memory
```

### North and South DHCP servers

1. **Desktop > IP Configuration > Static:** North 172.16.34.2, South 172.16.31.2. Mask 255.255.255.0. Gateway North 172.16.34.1, South 172.16.31.1.
2. **Services > DHCP**, set Service to **On**.
3. Edit **serverPool** for the Clinic VLAN, click **Save**. Then **Add** the Guest pool.

| Server | Pool | Default gateway | Start IP | Subnet mask |
| --- | --- | --- | --- | --- |
| North | serverPool (edit, Clinic) | 172.16.34.1 | 172.16.34.10 | 255.255.255.0 |
| North | North-Guest (add) | 172.16.35.1 | 172.16.35.10 | 255.255.255.0 |
| South | serverPool (edit, Clinic) | 172.16.31.1 | 172.16.31.10 | 255.255.255.0 |
| South | South-Guest (add) | 172.16.32.1 | 172.16.32.10 | 255.255.255.0 |

Then set the Clinic and Guest PCs at each site to **DHCP**. The Clinic PC is in the server's own VLAN, so it needs no helper; the Guest PC's request is relayed by the Guest gateway's helper address.

## Step 6: Testing

Test in this order; each test depends on the one before it. The last test is the one the assignment grades.

| # | Test | Where | Correct result |
| --- | --- | --- | --- |
| 1 | `ping 152.16.10.1` | Main-Border | Replies: the ISP link works |
| 2 | `ping 89.25.202.1` | North-Border | Replies |
| 3 | `ping 212.232.16.1` | South-Border | Replies |
| 4 | `ping 89.25.202.2` and `ping 212.232.16.2` | Main-Border | Replies: border-to-border through the ISP works (needs the default routes) |
| 5 | `show ip route` | Any Main distribution switch | A line `O*E2 0.0.0.0/0 via 172.16.0.1`: OSPF is sharing the default route |
| 6 | `ipconfig` | Every PC | An IP from its own VLAN's pool, and the right gateway |
| 7 | `ping 152.16.10.1` | A Main PC | Replies: PAT works for Main |
| 8 | `ping 152.16.10.1` | A North PC and a South PC | Replies: PAT works for North and South |
| 9 | `show ip nat translations` | Main-Border, North-Border | Entries appear after tests 7–8; the static one for 152.16.10.10 is always there |
| 10 | **Desktop > Web Browser**, URL `http://152.16.10.10` | A North PC and a South PC | **The web server's page loads. This is the final proof.** |

The first ping often times out while ARP resolves. Run each ping twice before deciding it failed.

## Troubleshooting

Match the symptom, run its check, then fix. Most Part 2 failures are one missing line.

| Symptom | Likely cause | Check with | Fix |
| --- | --- | --- | --- |
| Red link to the ISP | Wrong cable (router ↔ router needs crossover) or port shut down | Look at the link lights | Recable, or `no shutdown` |
| Border can't ping the ISP | Wrong IP or mask on either end | `show ip interface brief` on both | Fix the IP |
| Main-Border can't ping North/South public IPs | Default route missing on one of the borders | `show ip route` (look for `S*`) | `ip route 0.0.0.0 0.0.0.0 <ISP IP>` |
| North 3560 public IP is down | Vlan1 shut down, or `ip routing` missing | `show ip interface brief \| include Vlan` | `no shutdown` on Vlan1; `ip routing` |
| PC says "DHCP request failed" | Helper missing on its gateway, DHCP service Off, or pool gateway typo | `show run \| include helper` on the gateway; server's DHCP page | Add the helper; turn On; fix the pool's gateway |
| PC gets an IP from the wrong pool | Pool's gateway field doesn't match the VLAN's gateway | Server's DHCP page | Fix the gateway field |
| Main PCs can't reach the ISP | `default-information originate` missing, so distribution switches have no default route | `show ip route` on a distribution switch (no `O*E2`) | Add it under `router ospf 1` on Main-Border |
| PCs can't reach the ISP, but borders can | NAT inside/outside missing or swapped, or access list wrong | `show run \| include nat`; `show access-lists` | Inside = private side, outside = ISP side; ACL `172.16.0.0 0.0.255.255` |
| Web page doesn't load from North/South | Static NAT line wrong, server IP/gateway wrong, or HTTP off | `show ip nat translations` on Main-Border | Fix the static line (private first, public second); check the server |

### Mistakes to watch for (learned from Part 1)

- Check the prompt name before pasting. Part 2 adds 7 new devices.
- Use `show` commands from `#`, not `>` or `(config)#`.
- One wrong letter in a long paste can silently skip a line. After pasting, run `show run` and read it.
- `write memory` on every device before saving the .pkt file.

### What I had wrong in Part 2

Log each mistake here as it happens, in the same way as Part 1: what I saw, why, the fix, the lesson.

## Checklist

- [ ] Cable the ISP to all 3 borders (crossover to Main-Border)
- [ ] ISP: 3 IPs, `no shutdown`, no routes
- [ ] Main-Border: G0/0 IP, NAT inside/outside, default route, `default-information originate`, ACL, PAT, static NAT
- [ ] Main: DHCP server and web server in VLAN 150 with static IPs
- [ ] Main DHCP: service On, serverPool edited for Backbone, 8 pools added
- [ ] Helper addresses on Central (110, 120, 130, 160, 170), East (135), West (140)
- [ ] Main PCs set to DHCP and getting the right addresses
- [ ] North-Border and South-Border: `ip routing`, VLANs, trunk, Vlan1 public IP + `no shutdown`, SVIs, helpers, NAT, default route, PAT
- [ ] North-Edge and South-Edge: VLANs, trunk, access ports
- [ ] North and South DHCP servers: static IP, service On, serverPool = Clinic, Guest pool added
- [ ] North and South PCs set to DHCP
- [ ] Tests 1–10 pass, ending with the web page loading from North and South
- [ ] `write memory` on every device, save the .pkt file, submit it
