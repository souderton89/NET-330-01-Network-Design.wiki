# Foster 202 Co. Network: Challenge 2 BGP Setup Guide (Cisco Packet Tracer)

This guide extends **Challenge 1**. Foster 202 Co. already routes internally with OSPF. Now we use **BGP** to connect Foster 202 to two ISPs, a **Partner** company, and a **Customer** company, so a Customer PC can reach the Foster 202 Data Center.

> **Prerequisite:** Challenge 1 must be finished and working: all Foster 202 interfaces configured, VLANs on the BTV multi-layer switch, OSPF running, and all internal laptops pinging each other.

---

## Table of Contents

1. [Goal](#1-goal)
2. [Topology and Addressing](#2-topology-and-addressing)
3. [Key Concepts in Plain English](#3-key-concepts-in-plain-english)
4. [How to Read the Diagram for BGP](#4-how-to-read-the-diagram-for-bgp)
5. [Step 1: Configure Interfaces on the New Routers](#5-step-1-configure-interfaces-on-the-new-routers)
6. [Step 2: Configure BTV-Router (Foster 202 Edge)](#6-step-2-configure-btv-router-foster-202-edge)
7. [Step 3: Configure Vermont-ISP](#7-step-3-configure-vermont-isp)
8. [Step 4: Configure Pacific-ISP](#8-step-4-configure-pacific-isp)
9. [Step 5: Configure Partner Co](#9-step-5-configure-partner-co)
10. [Step 6: Configure Customer Co](#10-step-6-configure-customer-co)
11. [Step 7: Configure the Partner and Customer PCs](#11-step-7-configure-the-partner-and-customer-pcs)
12. [Step 8: Verify and Take Submission Screenshots](#12-step-8-verify-and-take-submission-screenshots)
13. [Common Mistakes (and How to Fix Them)](#13-common-mistakes-and-how-to-fix-them)
14. [Useful Commands Cheat Sheet](#14-useful-commands-cheat-sheet)

---

## 1. Goal

- **OSPF** keeps handling routing **inside** Foster 202 Co. (from Challenge 1)
- **BGP** handles routing **between** organizations: Vermont ISP, Pacific ISP, Partner, Customer, and Foster 202
- BTV-Router gets **one** default route to the ISP. **No other static routes** are allowed anywhere
- The **Customer PC** can ping the **DataCenter-Station** (172.16.6.2)

### What to submit

- Screenshot of `show ip route` on **Pacific-ISP**
- Screenshot of `show ip route` on **Vermont-ISP**
- Screenshot of `show ip route` on **BTV-Router**
- Screenshot of **Customer PC** pinging **DataCenter-Station** (172.16.6.2)

---

## 2. Topology and Addressing

### Autonomous Systems (AS)

| Organization | AS Number | Router(s) |
|---|---|---|
| Foster 202 Company | **3033** | BTV-Router (edge), MTL-Router, BTV-Dist switch |
| Vermont ISP | **1010** | Vermont-ISP |
| Pacific ISP | **2054** | Pacific-ISP |
| Partner Company | **34908** | Partner Co |
| Customer Company | **5132** | Customer Co. |

### Physical Links

```
Foster 202 (AS 3033)          Vermont ISP (AS 1010)          Pacific ISP (AS 2054)
BTV-Router 192.168.2.2 ---- 192.168.2.1 Vermont-ISP 192.168.1.1 ---- 192.168.1.2 Pacific-ISP
                                                                        |           |
                                                              192.168.3.1           192.168.4.1 (serial)
                                                                        |           |
                                                              192.168.3.2           192.168.4.2 (serial)
                                                               Partner Co            Customer Co.
                                                              (AS 34908)             (AS 5132)
                                                              LAN 10.15.6.0/24       LAN 10.200.24.0/24
```

### Networks

| Network | Mask | Link | Owned by (advertised by) |
|---|---|---|---|
| 192.168.2.0/30 | 255.255.255.252 | BTV-Router ↔ Vermont-ISP | AS 1010 (Vermont) |
| 192.168.1.0/30 | 255.255.255.252 | Vermont-ISP ↔ Pacific-ISP | AS 1010 (Vermont) |
| 192.168.3.0/30 | 255.255.255.252 | Pacific-ISP ↔ Partner Co | AS 2054 (Pacific) |
| 192.168.4.0/30 | 255.255.255.252 | Pacific-ISP ↔ Customer Co. (serial) | AS 2054 (Pacific) |
| 10.15.6.0/24 | 255.255.255.0 | Partner LAN | AS 34908 (Partner) |
| 10.200.24.0/24 | 255.255.255.0 | Customer LAN | AS 5132 (Customer) |
| 172.16.x.x | various | All Foster 202 networks (Challenge 1) | AS 3033, via `redistribute ospf 1` |

> **Partner and Customer LAN masks:** this guide assumes /24 (255.255.255.0). Check your lab sheet; if it differs, change the masks to match.

### IP Assignments

| Device | Interface | IP Address | Mask |
|---|---|---|---|
| BTV-Router | Interface to Vermont-ISP | 192.168.2.2 | 255.255.255.252 |
| Vermont-ISP | Interface to BTV-Router | 192.168.2.1 | 255.255.255.252 |
| Vermont-ISP | Interface to Pacific-ISP | 192.168.1.1 | 255.255.255.252 |
| Pacific-ISP | Interface to Vermont-ISP | 192.168.1.2 | 255.255.255.252 |
| Pacific-ISP | Interface to Partner Co | 192.168.3.1 | 255.255.255.252 |
| Pacific-ISP | Serial to Customer Co. | 192.168.4.1 | 255.255.255.252 |
| Partner Co | Interface to Pacific-ISP | 192.168.3.2 | 255.255.255.252 |
| Partner Co | Interface to Partner Switch | 10.15.6.1 | 255.255.255.0 |
| Customer Co. | Serial to Pacific-ISP | 192.168.4.2 | 255.255.255.252 |
| Customer Co. | Interface to Customer Switch | 10.200.24.1 | 255.255.255.0 |
| Partner PC | NIC | 10.15.6.2 | 255.255.255.0 (gateway 10.15.6.1) |
| Customer PC | NIC | 10.200.24.2 | 255.255.255.0 (gateway 10.200.24.1) |

> **Interface names vary** (`g0/0`, `fa0/1`, `s0/0/0`, `s0/1/0`...). Run `show ip interface brief` on each router and match names to how the cables are connected. In the commands below, replace anything in `<angle brackets>`.

---

## 3. Key Concepts in Plain English

**OSPF vs. BGP**
- **OSPF** = routing **inside one organization**. Foster 202 uses it between BTV and Montreal.
- **BGP** = routing **between organizations** (companies, ISPs). This is how the real internet works.

**AS (Autonomous System)**
One organization's network, under one routing policy. Think of the **AS number as the company's ID**. All of Foster 202 (BTV *and* Montreal) is **one** AS (3033), even though it has several routers inside.

**Where do AS numbers come from?**
- **In this lab:** your instructor chose them; they're written on the diagram. Copy them exactly.
- **In the real world:** organizations register a unique public AS number from a regional registry (ARIN in North America). A private range (64512–65534) exists for internal use, like private IPs.

**Does the BGP number matter?**
**Yes, very much.** This is different from OSPF:
- `router ospf 1` → the `1` is just a local label. Neighbors never check it.
- `router bgp 1010` → the `1010` is the router's AS. **Neighbors check it**, and if it doesn't match what they expect, they refuse to connect.

**BGP peer (neighbor)**
A directly connected router in **another** AS that you exchange routes with. BGP neighbors must be told about each other **manually** with the `neighbor` command.

**The three BGP steps (on every BGP router)**
1. **Define the router instance:** "I'm a BGP router in this AS." → `router bgp <MY AS>`
2. **Identify peers:** "These are my neighbors and their AS numbers." → `neighbor <their IP> remote-as <THEIR AS>`
3. **Advertise networks:** "These are the networks my AS owns." → `network <network> mask <subnet mask>`

**`router bgp` vs. `remote-as` ("I am / you are")**
- `router bgp ____` = **MY** AS number
- `remote-as ____` = **THE NEIGHBOR'S** AS number

The two sides of a link mirror each other:
```
On Vermont-ISP:                          On BTV-Router:
router bgp 1010        ← "I am 1010"     router bgp 3033        ← "I am 3033"
 neighbor 192.168.2.2 remote-as 3033     neighbor 192.168.2.1 remote-as 1010
                       ← "you are 3033"                         ← "you are 1010"
```

**BGP uses a normal subnet mask, not a wildcard**
- OSPF: `network 172.16.5.0 0.0.0.255 area 0` (wildcard)
- BGP: `network 10.15.6.0 mask 255.255.255.0` (regular mask, with the word `mask`)

**Default route**
`0.0.0.0 0.0.0.0` means "anything I don't have a specific route for." BTV-Router sends all unknown traffic to the ISP.

**`default-information originate`**
Tells OSPF to share BTV-Router's default route with the rest of Foster 202. Now the BTV switch and MTL-Router know: "for anything outside Foster 202, go to BTV-Router."

**`redistribute ospf 1`**
Takes every network Foster 202 learned through OSPF (all the 172.16.x.x networks) and hands them to BGP, so the outside world learns how to reach Foster 202. This is why BTV-Router needs **no `network` lines** in BGP.

---

## 4. How to Read the Diagram for BGP

Each organization is drawn inside a **circle or box labeled with its AS number**.

**For `router bgp ____`:** use the AS number of the circle **this router is inside**.

**For `neighbor <IP> remote-as ____`:**
1. Who is at that IP? (Follow the cable to the router on the other end.)
2. What circle is **that** router inside?
3. Use **that** circle's AS number.

**For `network ... mask ...`:** use the networks **your AS owns**, from the lab instructions:
- 192.168.1.0/30 and 192.168.2.0/30 are in **AS 1010**
- 192.168.3.0/30 and 192.168.4.0/30 are in **AS 2054**
- Partner and Customer advertise their own LANs

> **Important:** a network being "in AS 1010" does **not** mean every router on that network is in AS 1010.
> 192.168.2.0/30 is the cable between Vermont-ISP and BTV-Router. The ISP provides that connection, so the ISP owns and advertises the addresses (like how your home ISP gives your router its public IP). But BTV-Router at 192.168.2.2 is still a **Foster 202** router, so it's still **AS 3033**.

### Summary: Who Peers With Whom

| Router | `router bgp` | Neighbors (`neighbor IP remote-as AS`) | `network` lines |
|---|---|---|---|
| BTV-Router | 3033 | 192.168.2.1 → 1010 | none (uses `redistribute ospf 1`) |
| Vermont-ISP | 1010 | 192.168.2.2 → 3033; 192.168.1.2 → 2054 | 192.168.1.0 /30; 192.168.2.0 /30 |
| Pacific-ISP | 2054 | 192.168.1.1 → 1010; 192.168.3.2 → 34908; 192.168.4.2 → 5132 | 192.168.3.0 /30; 192.168.4.0 /30 |
| Partner Co | 34908 | 192.168.3.1 → 2054 | 10.15.6.0 /24 |
| Customer Co. | 5132 | 192.168.4.1 → 2054 | 10.200.24.0 /24 |

---

## 5. Step 1: Configure Interfaces on the New Routers

Before BGP, every link must have IPs, be **up**, and **ping across**. BGP neighbors cannot connect over a broken link.

**Recommended first on every router (stops alert messages from cutting into your typing):**
```
enable
configure terminal
line console 0
 logging synchronous
exit
```

### BTV-Router (ISP-facing interface only; the rest was done in Challenge 1)
```
interface <interface to Vermont-ISP>
 description Link to Vermont-ISP
 ip address 192.168.2.2 255.255.255.252
 no shutdown
exit
```

### Vermont-ISP
```
hostname Vermont-ISP
interface <interface to BTV-Router>
 description Link to BTV-Router (Foster 202)
 ip address 192.168.2.1 255.255.255.252
 no shutdown
exit
interface <interface to Pacific-ISP>
 description Link to Pacific-ISP
 ip address 192.168.1.1 255.255.255.252
 no shutdown
exit
```

### Pacific-ISP
```
hostname Pacific-ISP
interface <interface to Vermont-ISP>
 description Link to Vermont-ISP
 ip address 192.168.1.2 255.255.255.252
 no shutdown
exit
interface <interface to Partner Co>
 description Link to Partner Co
 ip address 192.168.3.1 255.255.255.252
 no shutdown
exit
interface <serial interface to Customer Co>
 description Serial link to Customer Co
 ip address 192.168.4.1 255.255.255.252
 no shutdown
exit
```

### Partner Co
```
hostname Partner-CO-Router
interface <interface to Pacific-ISP>
 description Link to Pacific-ISP
 ip address 192.168.3.2 255.255.255.252
 no shutdown
exit
interface <interface to Partner Switch>
 description Partner LAN
 ip address 10.15.6.1 255.255.255.0
 no shutdown
exit
```

### Customer Co.
```
hostname Customer-CO-Router
interface <serial interface to Pacific-ISP>
 description Serial link to Pacific-ISP
 ip address 192.168.4.2 255.255.255.252
 no shutdown
exit
interface <interface to Customer Switch>
 description Customer LAN
 ip address 10.200.24.1 255.255.255.0
 no shutdown
exit
```

### Serial link clock rate
The Pacific ↔ Customer link is **serial** (red zigzag line). One end is the **DCE** (shown with a clock icon in Packet Tracer) and needs a clock rate:
```
interface <the DCE serial interface>
 clock rate 64000
```
Check which end is DCE with: `show controllers <serial interface>`

### Test each link before moving on

| From | Ping | Tests |
|---|---|---|
| BTV-Router | 192.168.2.1 | Foster 202 ↔ Vermont |
| Vermont-ISP | 192.168.1.2 | Vermont ↔ Pacific |
| Pacific-ISP | 192.168.3.2 | Pacific ↔ Partner |
| Pacific-ISP | 192.168.4.2 | Pacific ↔ Customer (serial) |

> The **Partner and Customer switches** are Layer 2 and need no configuration.

---

## 6. Step 2: Configure BTV-Router (Foster 202 Edge)

BTV-Router is the **only** router that runs both OSPF and BGP. It's the doorway between Foster 202 and the internet.

```
enable
configure terminal

! 1. Default route: "anything I don't know, send to the ISP"
ip route 0.0.0.0 0.0.0.0 192.168.2.1

! 2. Share that default route with the rest of Foster 202
router ospf 1
 default-information originate
exit

! 3. BGP: peer with Vermont ISP and advertise all Foster 202 routes
router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
end

copy running-config startup-config
```

**What each part does:**

| Command | Where | What it does |
|---|---|---|
| `ip route 0.0.0.0 0.0.0.0 192.168.2.1` | `(config)#` | The **only** static route allowed. Sends unknown traffic to Vermont-ISP |
| `default-information originate` | under `router ospf 1` | Tells BTV switch and MTL-Router "send outside traffic to me" |
| `router bgp 3033` | `(config)#` | "I am AS 3033 (Foster 202)" |
| `neighbor 192.168.2.1 remote-as 1010` | under `router bgp` | "My neighbor at 192.168.2.1 is AS 1010 (Vermont)" |
| `redistribute ospf 1` | under `router bgp` | Advertises all 172.16.x.x networks to the outside world |

> No `network` lines on BTV-Router. `redistribute ospf 1` handles advertising Foster 202's networks.

**Quick check:** on the **BTV switch** or **MTL-Router**, run `show ip route`. You should see:
```
O*E2 0.0.0.0/0 [110/1] via ...
```
That's the default route arriving through OSPF.

---

## 7. Step 3: Configure Vermont-ISP

Vermont-ISP is in **AS 1010** and peers with **BTV-Router (3033)** and **Pacific-ISP (2054)**.

```
enable
configure terminal
router bgp 1010
 neighbor 192.168.2.2 remote-as 3033
 neighbor 192.168.1.2 remote-as 2054
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
end
copy running-config startup-config
```

| Line | Meaning |
|---|---|
| `router bgp 1010` | I am Vermont ISP, AS 1010 |
| `neighbor 192.168.2.2 remote-as 3033` | BTV-Router is in the **Foster 202** circle → 3033 |
| `neighbor 192.168.1.2 remote-as 2054` | Pacific-ISP is in the **Pacific** circle → 2054 |
| `network 192.168.1.0 ...` / `192.168.2.0 ...` | The instructions say these two networks belong to AS 1010 |

When BTV and Vermont connect, you'll see:
```
%BGP-5-ADJCHANGE: neighbor 192.168.2.2 Up
```

---

## 8. Step 4: Configure Pacific-ISP

Pacific-ISP is in **AS 2054** and is the hub: it peers with **Vermont (1010)**, **Partner (34908)**, and **Customer (5132)**.

```
enable
configure terminal
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
end
copy running-config startup-config
```

---

## 9. Step 5: Configure Partner Co

Partner Co is in **AS 34908** and peers only with **Pacific-ISP (2054)**.

```
enable
configure terminal
router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 10.15.6.0 mask 255.255.255.0
end
copy running-config startup-config
```

---

## 10. Step 6: Configure Customer Co

Customer Co. is in **AS 5132** and peers only with **Pacific-ISP (2054)**.

```
enable
configure terminal
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 10.200.24.0 mask 255.255.255.0
end
copy running-config startup-config
```

---

## 11. Step 7: Configure the Partner and Customer PCs

Click the PC → **Desktop** → **IP Configuration** → **Static**.

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Partner PC | 10.15.6.2 | 255.255.255.0 | 10.15.6.1 |
| Customer PC | 10.200.24.2 | 255.255.255.0 | 10.200.24.1 |

Test: each PC should ping its own gateway first.

---

## 12. Step 8: Verify and Take Submission Screenshots

### Check BGP neighbors (every BGP router)
```
show ip bgp summary
```
At the bottom, each neighbor should show a **number** in the last column (`State/PfxRcd`), meaning routes received. If it says `Idle` or `Active`, the neighbor is **not** connected (see [Common Mistakes](#13-common-mistakes-and-how-to-fix-them)).

### Check routing tables
```
show ip route
```

Route codes:
| Code | Meaning |
|---|---|
| `C` | Directly connected |
| `L` | Local (the router's own IP) |
| `O` | Learned by OSPF (inside Foster 202) |
| `O*E2` | Default route shared by OSPF |
| `B` | Learned by **BGP** |
| `S*` | Static default route |

**What to expect:**

| Router | Should show |
|---|---|
| **BTV-Router** | `S*` 0.0.0.0/0 via 192.168.2.1; `O` routes for 172.16.x.x; `B` routes for 192.168.1.0, 192.168.3.0, 192.168.4.0, 10.15.6.0, 10.200.24.0 |
| **Vermont-ISP** | `B` routes for 172.16.x.x (from Foster 202), 192.168.3.0, 192.168.4.0, 10.15.6.0, 10.200.24.0 |
| **Pacific-ISP** | `B` routes for 172.16.x.x, 192.168.2.0, 10.15.6.0, 10.200.24.0 |

> BGP can take **up to a minute** to share all routes. If routes are missing, wait and run `show ip route` again.

### Final ping test
From the **Customer PC** Command Prompt:
```
ping 172.16.6.2
```
The first one or two packets may time out while ARP resolves; run it again if needed.

**How the traffic flows:**
- **Customer → Data Center:** Customer Co. → Pacific-ISP → Vermont-ISP → BTV-Router → BTV switch → DataCenter-Station. Each router learned the 172.16.x.x routes through BGP (from `redistribute ospf 1`).
- **Data Center → Customer (the reply):** BTV switch doesn't know 10.200.24.0, so it uses the **default route** (from `default-information originate`) → BTV-Router → its static default → Vermont-ISP → Pacific-ISP (learned via BGP) → Customer Co.

### Submission checklist

- [ ] `show ip route` on **Pacific-ISP**
- [ ] `show ip route` on **Vermont-ISP**
- [ ] `show ip route` on **BTV-Router**
- [ ] **Customer PC** successfully pinging **172.16.6.2**

---

## 13. Common Mistakes (and How to Fix Them)

These are real problems hit while building this lab.

### ❌ Mistake 1: Using your own AS number in `remote-as`
```
Vermont-ISP(config-router)#neighbor 192.168.2.2 remote-as 1010
```
**Why it's wrong:** 192.168.2.2 is **BTV-Router**, which is in Foster 202, **AS 3033**. `remote-as` is always the **neighbor's** AS, never your own.
**Fix:**
```
router bgp 1010
 no neighbor 192.168.2.2 remote-as 1010
 neighbor 192.168.2.2 remote-as 3033
```
**Remember:** `router bgp` = **I am**. `remote-as` = **you are**.

### ❌ Mistake 2: Thinking every router on a network shares that network's AS
The instructions say "192.168.2.0/30 is in AS 1010," which made it look like 192.168.2.2 (BTV-Router) should be 1010.
**Why it's wrong:** that line only tells you which AS **advertises** the network with a `network` command. The ISP provides the link, so it owns the addresses. The router at each end is still in its **own** organization's AS.
**Two separate questions:**
- `neighbor ... remote-as` → **look at the diagram:** which AS circle is that router in?
- `network ... mask` → **look at the instructions:** which networks does my AS own?

### ❌ Mistake 3: Thinking all routers use the same BGP number
Each router uses the AS of **its own** circle on the diagram: BTV = 3033, Vermont = 1010, Pacific = 2054, Partner = 34908, Customer = 5132. Only routers inside the same organization share a number.

### ❌ Mistake 4: Treating the BGP number like the OSPF process number
In OSPF, `router ospf 1` is a local label that doesn't need to match anything. In BGP, the number is the AS and **must** match what your neighbors put in their `remote-as`. A mismatch gives an error like:
```
%BGP-3-NOTIFICATION: sent to neighbor 192.168.2.2 2/2 (peer in wrong AS)
```
and the neighbor never comes up.

### ❌ Mistake 5: Using a wildcard mask in BGP
```
network 10.15.6.0 0.0.0.255          ← wrong (that's OSPF style)
network 10.15.6.0 mask 255.255.255.0 ← correct
```
BGP uses the word `mask` and a **normal** subnet mask.

### ❌ Mistake 6: Alert messages cutting into your command
```
Partner-CO-Router(config-router)# network 10.15.6.0 mask 255.255.255.0%BGP-5-ADJCHANGE:
neighbor 192.168.3.1 Up
```
**Why it happens:** the router printed the "neighbor Up" alert while you were typing. The command usually still went through.
**Check:** `show running-config | section bgp`. If the line is missing, re-enter it.
**Prevent:** `line console 0` → `logging synchronous`

### Other things to check if something doesn't work

| Symptom | Likely cause | Fix |
|---|---|---|
| Neighbor stuck in `Idle` or `Active` | Link doesn't ping, wrong neighbor IP, or `remote-as` mismatch | Ping the neighbor; check both sides' `router bgp` and `remote-as` |
| Serial link down/down | Missing clock rate on DCE end | `clock rate 64000` on the DCE serial interface |
| Interface `administratively down` | Forgot `no shutdown` | `no shutdown` under the interface |
| BTV switch / MTL-Router has no `O*E2` default route | Missing `default-information originate`, or BTV has no default route | Add both on BTV-Router |
| ISPs don't show any 172.16.x.x routes | Missing `redistribute ospf 1` on BTV-Router | Add it under `router bgp 3033` |
| A network isn't advertised | `network` line mask doesn't exactly match the interface's network | Fix the mask (BGP needs an exact match) |
| Customer can reach Pacific but not Foster 202 | Return path broken: BTV default route or `default-information originate` missing | Check `show ip route` on BTV switch for `O*E2` |
| Routes missing right after config | BGP is slow to converge | Wait up to a minute, then check again |

---

## 14. Useful Commands Cheat Sheet

| Command | What it shows / does |
|---|---|
| `show ip bgp summary` | BGP neighbors and whether they're up |
| `show ip bgp` | All routes BGP knows about |
| `show ip route` | Routing table (`B` = BGP, `O` = OSPF, `S*` = static default) |
| `show running-config \| section bgp` | Just the BGP config |
| `show running-config \| section ospf` | Just the OSPF config |
| `show ip interface brief` | Every interface's IP and status |
| `show controllers <serial int>` | Shows whether a serial end is DCE (needs clock rate) |
| `no neighbor <ip> remote-as <as>` | Remove a wrong neighbor line |
| `clear ip bgp *` | Restart all BGP sessions (use after big changes) |
| `copy running-config startup-config` | Save the config |
| `ping <ip>` | Test connectivity |

---

> **Adding this to a GitHub Wiki:** copy the **raw text** of this file (open the `.md` file in Notepad), not the formatted preview. Copying from a formatted preview turns the table-of-contents links into links to the page you copied from.
