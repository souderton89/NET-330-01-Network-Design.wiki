# Lab 8-1: Configuring OSPF (Tech Journal)

## Goal

Connect four routers with OSPF so that **East-PC can ping West-PC**, even though they're on different networks with a router in the middle.

## Topology

```
                Border-Router1
                      |
                 (10.1.1.0/29)
                      |
West-Router4 ---- DataCenter-Router3 ---- East-Router2
   (10.1.1.32/30)                 (10.1.1.20/30)
      |                                   |
 West-Switch                         East-Switch
      |                                   |
   West-PC                             East-PC
 (10.1.40.0/24)                     (10.1.20.0/24)
```

## Key Ideas in Simple Terms

### What is OSPF?
OSPF is a **routing protocol**. Routers use it to tell each other which networks they're connected to. Without it, each router only knows about the networks plugged directly into it. East-Router2 has no idea the West LAN exists, so the ping fails.

With OSPF, each router shares its networks with its neighbors, and they pass that info along. Eventually every router knows how to reach every network.

### What does "X" mean in the table?
X is your birth **day** (1–31), not your birth year. It goes in an IP octet, and an octet can only be 0–255, so a year like 2005 won't fit. In this lab, X = 1.

### What's a wildcard mask?
OSPF's `network` command uses a **wildcard mask** instead of a subnet mask. It's just the subnet mask flipped.

**How to get it:** subtract each octet of the subnet mask from 255.

| Subnet Mask | Prefix | Wildcard |
|---|---|---|
| 255.255.255.0 | /24 | 0.0.0.255 |
| 255.255.255.248 | /29 | 0.0.0.7 |
| 255.255.255.252 | /30 | 0.0.0.3 |

Example: 255 − 252 = 3, so 255.255.255.252 becomes 0.0.0.3.

**Common mistake:** putting the subnet mask (255.255.255.0) in the network command. That's wrong. It has to be the wildcard (0.0.0.255).

### Who gets which address on a router-to-router link?
A /30 link only has **2 usable addresses**. The rule from the assignment:

> The "router acting as gateway" gets the first usable address. The other router gets the next one.

Read the **"Router acting as Gateway"** column for each row. It changes from link to link:

| Link | Gateway router (gets 1st address) | Other router (gets 2nd address) |
|---|---|---|
| Border to Data Center (10.1.1.0/29) | Border: 10.1.1.1 | Data Center: 10.1.1.2 |
| East to Data Center (10.1.1.20/30) | **East**: 10.1.1.21 | Data Center: 10.1.1.22 |
| Data Center to West (10.1.1.32/30) | **Data Center**: 10.1.1.33 | West: 10.1.1.34 |

**Why this confused me:** I assumed the Data Center was the gateway on the East link because it's the "hub" East goes through. But in this table, "gateway" is just a label for who gets the first address on that link. The table says East-Router is the gateway there, so East gets .21.

**Why it matters:** if two routers have the same IP on one link, they can't talk, OSPF won't connect them, and the ping fails.

### Why does every router need ALL its networks in OSPF?
Routers only become OSPF **neighbors** over a network they've *both* advertised. If East only advertises its LAN and not its link to the Data Center, East and the Data Center never connect, so no routes are shared.

So each router advertises **every network plugged into it**, including the router-to-router links, not just its LAN.

### Why doesn't the Data Center advertise the East and West LANs?
Each router only advertises its **directly connected** networks. The Data Center isn't plugged into the East or West LANs, so it doesn't list them. It **learns** them from East and West through OSPF. That's what the **O** lines in `sh ip route` prove.

## Addressing Plan (X = 1)

| Router | Interface | IP Address | Mask | Network |
|---|---|---|---|---|
| Border-Router1 | (port facing Data Center) | 10.1.1.1 | 255.255.255.248 | Border to DC |
| DataCenter-Router3 | G0/2 | 10.1.1.2 | 255.255.255.248 | Border to DC |
| DataCenter-Router3 | G0/0 | 10.1.1.22 | 255.255.255.252 | East to DC |
| DataCenter-Router3 | G0/1 | 10.1.1.33 | 255.255.255.252 | DC to West |
| East-Router2 | G0/0 | 10.1.1.21 | 255.255.255.252 | East to DC |
| East-Router2 | G0/1 | 10.1.20.1 | 255.255.255.0 | East LAN |
| West-Router4 | G0/0 | 10.1.1.34 | 255.255.255.252 | DC to West |
| West-Router4 | G0/1 | 10.1.40.1 | 255.255.255.0 | West LAN |

| PC | IP Address | Mask | Default Gateway |
|---|---|---|---|
| East-PC | 10.1.20.10 | 255.255.255.0 | 10.1.20.1 |
| West-PC | 10.1.40.10 | 255.255.255.0 | 10.1.40.1 |

(Any unused address in the LAN works for the PCs.)

## Step-by-Step

### Step 0: Find which port connects where
Packet Tracer hides port names by default. To show them: **Options > Preferences > check "Always Show Port Labels in Logical Workspace."** You can also hover over a cable.

### Step 1: Set the hostname and interface IPs (every router)

```
enable
conf t
hostname YourName-East-Router2
interface g0/0
 ip address 10.1.1.21 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.1.20.1 255.255.255.0
 no shutdown
end
```

Repeat on each router with its own addresses from the plan above.

- `no shutdown` turns the interface on. Router interfaces are **off by default** (that's why the links show red triangles).
- To change an IP, just enter a new `ip address` command. It replaces the old one. To remove it entirely: `no ip address`.

### Step 2: Configure the PCs
Click the PC > **Desktop > IP Configuration**. Enter the IP, subnet mask, and default gateway.

The default gateway is the router's LAN address. It's where the PC sends anything going to another network.

### Step 3: Configure OSPF (every router)

```
conf t
router ospf 1
 network <network address> <wildcard> area 0
```

- `router ospf 1` starts OSPF. The `1` is just a process ID. It must be a real number, not the word `instance_number`.
- Add **one `network` line per directly connected network**, using the network address (not the interface IP) and the wildcard mask.
- `area 0` is the same on every line.

**DataCenter-Router3**
```
router ospf 1
 network 10.1.1.0 0.0.0.7 area 0
 network 10.1.1.20 0.0.0.3 area 0
 network 10.1.1.32 0.0.0.3 area 0
```

**East-Router2**
```
router ospf 1
 network 10.1.20.0 0.0.0.255 area 0
 network 10.1.1.20 0.0.0.3 area 0
```

**West-Router4**
```
router ospf 1
 network 10.1.40.0 0.0.0.255 area 0
 network 10.1.1.32 0.0.0.3 area 0
```

**Border-Router1**
```
router ospf 1
 network 10.1.1.0 0.0.0.7 area 0
```

**Quick trick:** count the cables coming out of a router in the diagram. That's how many `network` lines it needs.

After a few seconds, you'll see messages saying neighbors went to **FULL**. That means OSPF connected.

### Step 4: Test
1. On East-PC: **Desktop > Command Prompt**, then `ping 10.1.40.10`.
2. The first one or two pings may time out while ARP resolves. That's normal.

### Step 5: Verify with `sh ip route`
Run `sh ip route` on the Data Center, East, and West routers.

- **C** = directly connected network
- **L** = the router's own interface address
- **O** = learned through OSPF

You should see **O** lines for networks the router isn't directly connected to. For example, the Data Center shows the East LAN (10.1.20.0) and West LAN (10.1.40.0) as **O** routes.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `% Invalid input` on `network network_address wildcard_mask area 0` | Typed the placeholder words literally | Replace them with real numbers |
| `% Invalid input` on a `network` line | Prompt says `(config)#`, not `(config-router)#` | Run `router ospf 1` first |
| `% Invalid input` on `router ospf 1` | Not in config mode (prompt is `>` or `#`) | `enable`, then `conf t` |
| `% Invalid input` on a `show` command | `show` doesn't work in config mode | Put `do` in front: `do show ip protocols` |
| No **O** routes in `sh ip route` | Router-to-router links not added to OSPF | Add the missing `network` lines |
| Links show red triangles | Interfaces still shut down | `no shutdown` on each interface |
| Routers on a link can't talk | Same IP on both ends, or wrong subnet | Check with `show ip interface brief` |

## Useful Verification Commands

| Command | What it shows |
|---|---|
| `show ip interface brief` | Every interface's IP and whether it's up |
| `show ip route` | The routing table (look for **O** routes) |
| `show ip protocols` | Which networks OSPF is advertising ("Routing for Networks") |
| `show ip ospf neighbor` | Which routers this one is connected to through OSPF |

## Summary

1. Address every router interface and turn it on with `no shutdown`.
2. Give each PC an IP, mask, and default gateway.
3. On every router: `router ospf 1`, then a `network` line with a **wildcard mask** for **every directly connected network**.
4. Verify with `show ip protocols` and `sh ip route` (look for **O**), then ping.