# IPv6 Study Guide + Lab 12-1 Walkthrough

This guide has three parts:

1. **IPv6 Explained Simply**: what IPv6 is and how to read an address
2. **Exam Questions Explained**: the answer to each question and *why*
3. **Lab 12-1 Step-by-Step**: build the IPv6 lab in Packet Tracer from zero

---

# Part 1: IPv6 Explained Simply

## Why IPv6 exists

Every device on a network needs an address, like a house needs a street address.

The old system, **IPv4**, looks like this: `192.168.1.10`. IPv4 only has about **4.3 billion** addresses. That sounds like a lot, but there are more devices than that in the world now (phones, laptops, TVs, cameras, and so on). We ran out.

**IPv6** is the new system. It has so many addresses that we will never run out. There are enough to give every grain of sand on Earth its own address, many times over.

| | IPv4 | IPv6 |
|---|---|---|
| Size | 32 bits | **128 bits** |
| Written as | Decimal numbers with dots | **Hexadecimal with colons** |
| Example | `192.168.1.10` | `2620:E4:C000:2:1000:9B:330A:1` |
| Number of addresses | About 4.3 billion | About 340 undecillion (a 39-digit number) |

## What is hexadecimal?

Normal numbers use 10 digits: 0 to 9.
**Hexadecimal (hex)** uses 16 digits: **0–9** and then **A–F**.

| Hex | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| Normal number | 10 | 11 | 12 | 13 | 14 | 15 |

The important part: **one hex digit = 4 bits.**

## How an IPv6 address is built

An IPv6 address is **8 groups**, separated by **colons** ( : ).
Each group is **4 hex digits**.

```
2001 : 0db8 : 0000 : 0000 : 0000 : ff00 : 0042 : 8329
 G1     G2     G3     G4     G5     G6     G7     G8
```

The math:
- 1 hex digit = 4 bits
- 1 group = 4 hex digits = **16 bits**
- 8 groups × 16 bits = **128 bits**

This way of writing it is called **colon hexadecimal notation**.

## Shortening rules (very important)

IPv6 addresses are long, so there are two rules to make them shorter.

### Rule 1: Drop the zeros at the front of a group

You can remove **leading zeros** (zeros at the *start*) in any group.

| Full group | Shortened |
|---|---|
| `0db8` | `db8` |
| `0003` | `3` |
| `0042` | `42` |
| `0000` | `0` |

⚠️ You can only drop zeros at the **front**. `1000` stays `1000`, because those zeros are at the end.

### Rule 2: Replace a run of all-zero groups with `::`

If one or more groups in a row are **all zeros**, you can replace them with a double colon `::`.

```
2001:db8:0:0:0:ff00:42:8329
2001:db8::ff00:42:8329
```

⚠️ You can only use `::` **once** in an address. If you used it twice, nobody could tell how many zeros each one stands for.

### How to "un-shorten" an address

Count the groups you can see, then fill the `::` with enough zero groups to make 8 in total.

Example: `FF0C::B1`
- You can see 2 groups: `FF0C` and `B1`.
- 8 − 2 = 6, so `::` stands for 6 groups of zeros.
- Full address: `FF0C:0000:0000:0000:0000:0000:0000:00B1`

The address is **still 128 bits**. Shortening only changes how it's *written*, not how big it is.

## The 3 parts of an IPv6 address

A normal IPv6 address is split into 3 parts:

```
|<---- 48 bits ---->|<- 16 ->|<------------ 64 bits ------------>|
|  Global Prefix    | Subnet |          Interface ID             |
|  (Routing Prefix) |   ID   |          (Host ID)                |
|   Groups 1-3      | Grp 4  |          Groups 5-8               |
```

| Part | Size | What it means | Real-life example |
|---|---|---|---|
| **Global Prefix** (Routing Prefix) | 48 bits (groups 1–3) | Which **organization** this is. Your ISP gives it to you. | The **city** |
| **Subnet ID** | 16 bits (group 4) | Which **network inside** the organization | The **street** |
| **Interface ID** (Host ID) | 64 bits (groups 5–8) | Which **device** on that network | The **house number** |

The first 64 bits (Global Prefix + Subnet ID) together are the **network** part. This is also called the **network prefix**, and you'll often see it written as **/64**.

### Example: Champlain's address

```
2620:E4:C000 : 2 : 1000:9B:330A:1
└─ Global ──┘ └┬┘ └─ Interface ID ─┘
   Prefix    Subnet
```

- **Global/Routing Prefix:** `2620:E4:C000` (this is Champlain College)
- **Subnet ID:** `2` (one specific network at Champlain)
- **Interface ID / Host ID:** `1000:9B:330A:1` (one specific computer)
- **Network (the /64):** `2620:E4:C000:2`

## How many subnets?

The Subnet ID is **16 bits**. Each bit can be a 0 or a 1, so:

**2¹⁶ = 65,536 subnets.**

Champlain can make 65,536 separate networks, and each one can hold a huge number of devices (2⁶⁴).

## Special kinds of IPv6 addresses

| Starts with | Name | What it's for |
|---|---|---|
| `2` or `3` | **Global Unicast** | A public address that works on the internet (like `2620:...`) |
| `FE80` | **Link-Local** | Only works on the local link (the same cable or switch). **Every IPv6 interface has one automatically.** |
| `FF` | **Multicast** | Sends to a group of devices at once |
| `FF02::1` | All nodes | Every device on the local link |
| `FF02::2` | All routers | Every router on the local link |
| `::1` | Loopback | "Myself" (like `127.0.0.1` in IPv4) |

Note: `169.254.x.x` is the **IPv4** version of link-local (called APIPA). Don't mix it up with `FE80`.

## How devices get an IPv6 address automatically (SLAAC)

**SLAAC** = **S**tate**l**ess **A**ddress **A**uto**c**onfiguration.
It lets a computer give *itself* an IPv6 address without a DHCP server.

Here's what happens, step by step:

1. **The computer makes a link-local address** (`FE80::...`) for itself, so it can talk on the local network.
2. **The computer asks "Is there a router here?"** It sends a **Router Solicitation** (ICMPv6 **type 133**) to `FF02::2` (all routers).
3. **The router answers** with a **Router Advertisement** (ICMPv6 **type 134**). The answer includes the **network prefix**, for example `2620:E4:C000::/64`.
4. **The computer builds its own address** by putting the prefix in front and making its own Interface ID for the back half.
5. **The router becomes the default gateway.** The computer uses the router's link-local address as its gateway.

```
  Computer                               Router
     |  --- Router Solicitation (133) -->  |
     |       "Any routers out there?"      |
     |                                     |
     |  <-- Router Advertisement (134) --  |
     |    "Yes! The prefix is 2620:E4:C000" |
     |                                     |
  Computer builds: 2620:E4:C000:0:[its own ID]
```

## EUI-64: making a host ID from a MAC address

A device needs a **64-bit** Interface ID. One way to make it is from the device's **MAC address**. This method is called **EUI-64**.

The problem: a MAC address is only **48 bits**. We need 64.

The fix: put **`FFFE`** (16 bits) in the middle. 48 + 16 = 64 ✔

Example with MAC `00:D0:FF:07:BD:01`:

1. Split the MAC in half: `00D0FF` | `07BD01`
2. Put `FFFE` in the middle: `00D0FF` **`FFFE`** `07BD01`
3. Flip the **7th bit** of the first byte (the "Universal/Local" bit): `00` becomes `02`
4. Result: `02D0:FFFF:FE07:BD01`

That's exactly what the VTEL router got in the lab: `1800:2200:185:0:2D0:FFFF:FE07:BD01`. You can spot EUI-64 addresses by the **`FF:FE`** in the middle of the host part.

---

# Part 2: Exam Questions Explained

## IPv6 questions

### Q: Writing an IPv6 address like `69DC:8864:FFFF:FFFF:0:1280:8C0A:FFFF` is called ______ ______ notation.

**Answer: Colon hexadecimal**

**Why:** The address is written in **hexadecimal** digits (0–9, A–F), and the groups are separated by **colons**.

### Q: In `3ffe:1900:4545:3:200:f8ff:fe21:67cf`, the `:3:` is short for what?

**Answer: `:0003:`**

**Why:** Every group is really 4 hex digits. Leading zeros can be dropped (Rule 1), so `0003` is written as `3`.

### Q: How many bits are in the IPv6 address `FF0C::B1`?

**Answer: 128 bits**

**Why:** **Every** IPv6 address is 128 bits, no matter how short it looks. The `::` just hides groups of zeros. Un-shortened, it's `FF0C:0000:0000:0000:0000:0000:0000:00B1`.

### Q: Parse the Champlain address `2620:E4:C000:2:1000:9B:330A:1`

| Part | Answer | Why |
|---|---|---|
| **Routing prefix** | `2620:E4:C000` | The first 48 bits (groups 1–3). It tells the internet "this is Champlain." |
| **Subnet ID** | `2` | Group 4 (16 bits). It picks the network inside Champlain. |
| **Host ID** | `1000:9B:330A:1` | The last 64 bits (groups 5–8). It picks the device. |
| **Network ID** | `2620:E4:C000:2` | Routing prefix + subnet = the full /64 network. |

### Q: EUI-64. MAC addresses are ___ bits long, so EUI-64 adds the 16-bit hex value ___ in the middle.

**Answer: 48** and **FFFE**

**Why:** A Host ID must be 64 bits, but a MAC address is only 48 bits. Adding `FFFE` (16 bits) fills the gap: 48 + 16 = 64.

⚠️ Common mistake: writing "16" in the second box. The question already tells you it's 16 bits. It wants the actual **value**, which is `FFFE`.

### Q: All IPv6 interfaces have a Link-Local Address that starts with:

**Answer: FE80**

**Why the other choices are wrong:**
- `169.254` is IPv4 link-local (APIPA), not IPv6.
- `FF02` is IPv6 **multicast**, not link-local.
- `2620` is Champlain's global (public) prefix.

### Q: Champlain's Global Prefix is `2620:E4:C000` (48 bits), the subnet is 16 bits, and the Interface ID is 64 bits. How many subnets can Champlain have?

**Answer: 65,536**

**Why:** The subnet part is 16 bits, so 2¹⁶ = **65,536**.

### Q: After a Router Solicitation (type 133), the router replies with an ICMPv6 type 134 message. What useful information does it include?

**Answer: Network Prefix (aka Network Address)**

**Why:** Type 134 is the **Router Advertisement**. It gives the host the **network prefix**, so the host can build its own global address with SLAAC.

Why the others are wrong:
- **Unique identifier:** the host makes its own Interface ID. The router doesn't hand it out.
- **Traceroute hop count:** has nothing to do with this message.
- **DNS server:** not the main job of this message.

## Other questions from the exam

### Distance Vector vs. Link State

- **Distance Vector:** finds the best path by **counting hops** (how many routers it takes to get there). Each router only shares its information with the routers **right next to it**. It's slow to react to changes and can get routing loops, so it's **not good for big networks**. Example: **RIP** (max 15 hops).
- **Link State:** each router learns whether the links to its neighbors are **up or down** (and their cost), and shares that with **every** router. Every router builds a full map of the network and picks the best path. If a link goes down, traffic goes another way fast. **Used in big networks.** Example: **OSPF**.

### Hierarchical Internetworking Model: match the layer

| Description | Layer |
|---|---|
| Provides high-speed, highly redundant forwarding | **Core** |
| Connects end-stations (PCs, printers) to the network | **Edge** (also called Access) |
| Manages routing, filtering, and QoS policies | **Distribution** |
| Connects a network to the broader internet | **Border** |

**Memory trick:** Data moves from the outside in: **Border** (internet) → **Core** (fast highway) → **Distribution** (rules and routing) → **Edge** (your PC).

### What is the primary function of a routing protocol?

A routing protocol lets routers **share route information** with each other, so they can build their routing tables and find the **best path** for traffic. It also **updates routes automatically** when the network changes.

### Two reasons network segmentation (zoning) is important

1. **Less traffic:** it keeps the network from getting overcrowded, which would slow everything down.
2. **Security:** it keeps groups apart. For example, regular users or guests shouldn't be on the same network as payroll. It also keeps servers from being reachable from the internet, and if one part gets hacked, the attacker can't easily reach the rest.

### What is the role of an "Area" in OSPF?

An area breaks a big OSPF network into **smaller groups** of routers. Routers only share their full information inside their own area, which means **less traffic and faster updates**. **Area 0** is the main area (the backbone), and all other areas must connect to it.

### ACL questions

The ACL on Router 3 (outgoing on Fa0/0):
```
permit tcp host 192.168.1.10 host 192.168.4.100 eq 80
deny ip 192.168.2.0 0.0.0.255 192.168.4.0 0.0.0.255
```

**Key idea:** An ACL is checked **top to bottom**, and it stops at the **first match**. At the end of every ACL there is an invisible **"deny everything"** (called the **implicit deny**).

| Question | Answer | Why |
|---|---|---|
| Can 192.168.1.10 reach port 80 on 192.168.4.100? | **True** | It matches line 1 exactly. |
| Can 192.168.2.20 reach port 80 on 192.168.4.100? | **False** | It matches line 2 (the whole 192.168.2.x network is denied). |
| Can 192.168.3.30 reach port 80 on 192.168.4.100? | **False** | It matches **neither** line, so the **implicit deny** blocks it. |
| A new web server is added to 192.168.4.0. How many of the 3 machines can reach it? | **0 (none)** | Line 1 only allows .1.10 to reach **.4.100**, not the new server. .2.20 is blocked by line 2. Everything else hits the implicit deny. |

### The 3 common types of NAT

1. **Static NAT:** one private IP is always mapped to the **same** public IP. Used for servers.
2. **Dynamic NAT:** private IPs borrow a public IP from a **pool**, first come, first served.
3. **PAT (NAT Overload):** **many** private IPs share **one** public IP, kept apart by **port numbers**. This is what home routers use.

### Two reasons an organization would use NAT

1. **Not enough public IPv4 addresses.** NAT lets many devices share one public IP.
2. **Security / hiding:** NAT hides your inside IP addresses from the internet. (It can also give an inside server a public IP using static NAT.)

### What is an Autonomous System (AS)?

An autonomous system is a **group of networks run by one organization** (a company, school, or ISP) with one routing policy. Each one gets its own number (an **ASN**). Inside an AS, routers use protocols like OSPF. **Between** autonomous systems, routers use **BGP** to tell each other which networks they can reach.

### BGP Peering

Peering is when an organization connects with its ISP (or other networks) and they **share routes using BGP**. If you peer with **more than one ISP** (called **multi-homed**), there are multiple paths to your network. Other routers pick the best one, and if one connection goes down, traffic can use the other.

### IGP vs. EGP

- **IGP (Interior Gateway Protocol):** used **inside** one organization's network (one AS). Examples: **OSPF, RIP, EIGRP**.
- **EGP (Exterior Gateway Protocol):** used **between** different organizations' networks across the internet. Example: **BGP**.

---

# Part 3: Lab 12-1, IPv6 in Packet Tracer (Step-by-Step)

## What you're building

Two colleges, **Champlain** and **Middlebury**, each have their own IPv6 network. An internet provider, **VTEL**, connects them. By the end, a computer at Champlain will be able to ping a computer at Middlebury using IPv6.

```
 Champlain Host                                          Middlebury Host
 (PC)                                                    (PC)
   |                                                        |
   | Fa0/1                                            Fa0/1 |
 [Champlain Router]                              [Middlebury Router]
   | Fa0/0                                            Fa0/0 |
   |                                                        |
   +-------------------[ Switch ]---------------------------+
                           |
                           | Fa0/0
                     [VTEL Router]
                       (the ISP)
```

### The networks (given by the lab)

| Network | Prefix | Who uses it |
|---|---|---|
| Champlain LAN | `2620:E4:C000::/64` | Champlain router Fa0/1 + Champlain Host |
| Middlebury LAN | `2001:1890:139D::/64` | Middlebury router Fa0/1 + Middlebury Host |
| VTEL (ISP link) | `1800:2200:185::/64` | Fa0/0 on all 3 routers |

### What each step does (the big picture)

| Step | What you do | IPv6 idea you're learning |
|---|---|---|
| I | Give the Champlain router an address and turn on IPv6 routing | Static addressing, general prefix |
| II | Let the Champlain PC get its address automatically | **SLAAC** |
| III | Repeat for Middlebury | Same idea, different prefix |
| IV | Give VTEL an address made from its MAC | **EUI-64** |
| V | Let the college routers get VTEL addresses automatically | Router autoconfig |
| VI | Turn on RIP so the routers share routes | Dynamic routing (**RIPng**) |

---

## Step 0: Set up Packet Tracer

### 0.1 Add the devices

From the bottom-left device menu, drag these onto the workspace:

| Device | Where to find it | How many |
|---|---|---|
| Router **1841** or **2811** | Network Devices → Routers | 3 |
| Switch **2960** | Network Devices → Switches | 1 |
| PC | End Devices | 2 |

💡 Use a **1841 or 2811** router. Their ports are named **FastEthernet0/0** and **FastEthernet0/1**, which match the lab instructions. Newer routers like the 4331 use "GigabitEthernet" names.

### 0.2 Rename the devices (so the picture is easy to read)

Click a device's label under its icon and type a new name:
- Router 1 → **Champlain**
- Router 2 → **Middlebury**
- Router 3 → **VTEL**
- PC 1 → **Champlain Host**
- PC 2 → **Middlebury Host**

### 0.3 Connect the cables

Click the **lightning bolt** (Connections) in the bottom-left, then pick the **orange lightning bolt** ("Automatically Choose Connection Type") **or** the copper cable. With the copper cable you choose the ports yourself, so use it here:

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| Champlain Host | FastEthernet0 | Champlain router | **Fa0/1** | Copper **Cross-Over** |
| Middlebury Host | FastEthernet0 | Middlebury router | **Fa0/1** | Copper **Cross-Over** |
| Champlain router | **Fa0/0** | Switch | Fa0/1 | Copper Straight-Through |
| Middlebury router | **Fa0/0** | Switch | Fa0/2 | Copper Straight-Through |
| VTEL router | **Fa0/0** | Switch | Fa0/3 | Copper Straight-Through |

💡 **Why cross-over for PC to router?** A PC and a router are both "end" devices, so they need a cross-over cable when connected directly. Anything connected to a **switch** uses straight-through.

💡 **Why a switch?** The lab only uses **one** port (Fa0/0) on VTEL, so all three routers have to meet on the same switch to share the VTEL network.

The link lights will be **red** at first. That's normal, because router ports start turned off. They turn **green** after you run `no shutdown`.

### 0.4 How to type commands on a router

1. Click a router.
2. Open the **CLI** tab.
3. If it asks *"Would you like to enter the initial configuration dialog? [yes/no]"*, type **`no`** and press Enter.
4. Press Enter again to get the prompt `Router>`.

**The 3 command "modes" you'll see:**

| Prompt | Mode | How to get there | What it's for |
|---|---|---|---|
| `Router>` | User mode | Starting point | Look only |
| `Router#` | Privileged mode | Type `enable` | `show` commands, `ping` |
| `Router(config)#` | Global config | Type `conf t` | Change settings for the whole router |
| `Router(config-if)#` | Interface config | Type `interface fa0/1` | Change settings for one port |

Type `end` to jump back to `Router#` from any config mode.

💡 **Tip:** You can copy a whole block of commands from this guide and paste it into the CLI. It runs line by line.

---

## Step I: Configure the Champlain router

Click the **Champlain** router → **CLI** tab and enter:

```
enable
conf t
hostname Champlain
ipv6 unicast-routing
ipv6 general-prefix champ-pre 2620:E4:C000::/64
interface fa0/1
 ipv6 address champ-pre ::1/64
 no shutdown
end
```

### What each line does

| Command | What it does, in plain words |
|---|---|
| `enable` | Go to privileged mode. |
| `conf t` | Go into config mode so you can make changes. |
| `hostname Champlain` | Name the router "Champlain". The prompt changes to `Champlain(config)#`. |
| `ipv6 unicast-routing` | **Turn on IPv6 routing.** Cisco routers don't route IPv6 until you do this. It also makes the router send **Router Advertisements**, which the PCs need for SLAAC. |
| `ipv6 general-prefix champ-pre 2620:E4:C000::/64` | Save Champlain's prefix under the nickname **champ-pre**, so you don't have to type the full prefix again. |
| `interface fa0/1` | Go into the port that connects to the Champlain PC. |
| `ipv6 address champ-pre ::1/64` | Give this port the address **prefix + ::1**, which is `2620:E4:C000::1`. This will be the PC's **default gateway**. |
| `no shutdown` | **Turn the port on.** The cable light should turn green. |
| `end` | Go back to `Champlain#`. |

💡 **If `ipv6 address champ-pre ::1/64` gives an error**, type this instead (it does the same thing):
```
ipv6 address 2620:E4:C000::1/64
```

### Check your work

```
show ipv6 interface brief
```

You should see:
```
FastEthernet0/1            [up/up]
    FE80::xxxx:xxxx:xxxx:xxxx      <- link-local (made automatically)
    2620:E4:C000::1                <- the address you set
```

Notice the router made a **FE80** link-local address on its own. Every IPv6 interface has one.

---

## Step II: Set up the Champlain Host with SLAAC

1. Click **Champlain Host**.
2. Go to the **Desktop** tab → **IP Configuration**.
3. Under **IPv6 Configuration**, click **Automatic** (in some versions it says **Auto Config**).
4. Wait a few seconds. You should see:
   - **IPv6 Address:** starts with `2620:E4:C000:0:...`
   - **Link Local Address:** starts with `FE80::`
   - **Default Gateway:** an `FE80::` address (this is the router's link-local address)

### What just happened

This is **SLAAC** in action:
1. The PC made its own `FE80` link-local address.
2. It sent a **Router Solicitation (type 133)** asking for a router.
3. The Champlain router answered with a **Router Advertisement (type 134)** containing the prefix `2620:E4:C000::/64`.
4. The PC built its own full address using that prefix plus its own Interface ID.
5. It set the router as its default gateway.

Nobody typed the PC's address. It configured itself.

### Test it

On the Champlain Host, go to **Desktop** → **Command Prompt** and type:

```
ping 2620:E4:C000::1
```

You should get **4 replies**. That means the PC can talk to its router.

---

## Step III: Repeat for Middlebury

Do the same thing on the **Middlebury** router, using Middlebury's prefix.

```
enable
conf t
hostname Middlebury
ipv6 unicast-routing
ipv6 general-prefix midd-pre 2001:1890:139D::/64
interface fa0/1
 ipv6 address midd-pre ::1/64
 no shutdown
end
```

The backup command, if the general-prefix line errors, is `ipv6 address 2001:1890:139D::1/64`.

Then:
1. On **Middlebury Host** → Desktop → IP Configuration → click **Automatic**.
2. The address should start with `2001:1890:139D:0:...`.
3. In Command Prompt: `ping 2001:1890:139D::1` should get 4 replies.

---

## Step IV: Configure the VTEL router (EUI-64)

Click the **VTEL** router → **CLI** and enter:

```
enable
conf t
hostname VTEL
ipv6 unicast-routing
interface fa0/0
 ipv6 address 1800:2200:185::/64 eui-64
 no shutdown
end
show ipv6 interface brief
```

### What's new here

| Command | What it does |
|---|---|
| `ipv6 address 1800:2200:185::/64 eui-64` | Use the VTEL prefix for the **front** half, and build the **back** half (the host ID) from this port's **MAC address** using **EUI-64**. |

### What you should see

```
FastEthernet0/0            [up/up]
    FE80::2D0:FFFF:FE07:BD01
    1800:2200:185:0:2D0:FFFF:FE07:BD01
```

Your numbers will be different, but look for **`FF:FE`** in the middle of the host part. That's the `FFFE` that EUI-64 adds to stretch a 48-bit MAC into a 64-bit host ID.

💡 VTEL's Fa0/1 might say `up/down` or `administratively down`. That's fine, because nothing is plugged into it.

---

## Step V: Let the college routers get VTEL addresses automatically

Now the Champlain and Middlebury routers need addresses on the VTEL network. Instead of typing them, you'll let them **autoconfigure**, the same way the PCs did.

**On the Champlain router:**
```
conf t
interface fa0/0
 ipv6 address autoconfig
 no shutdown
end
```

**On the Middlebury router:**
```
conf t
interface fa0/0
 ipv6 address autoconfig
 no shutdown
end
```

### What this does

`ipv6 address autoconfig` makes the router's port act like a PC using SLAAC. **VTEL** sends out the prefix `1800:2200:185::/64`, and each router builds its own address from it.

### Check your work

On **each** router, run:
```
show ipv6 interface brief
```

Fa0/0 should now have an address starting with **`1800:2200:185:0:`**. Write down each router's 1800 address, because you'll need them for the next test.

Example from a working lab:

| Router | Fa0/0 VTEL address |
|---|---|
| Champlain | `1800:2200:185:0:201:C7FF:FE71:8E01` |
| Middlebury | `1800:2200:185:0:20A:41FF:FED8:7C01` |
| VTEL | `1800:2200:185:0:2D0:FFFF:FE07:BD01` |

⏳ If no 1800 address shows up, wait 10–20 seconds and check again. VTEL has to send a Router Advertisement first.

### Test it

From the **Champlain** router, ping the other two (use **your** addresses):
```
ping 1800:2200:185:0:2D0:FFFF:FE07:BD01
ping 1800:2200:185:0:20A:41FF:FED8:7C01
```

You want to see `!!!!!` and **Success rate is 100 percent**.

- `!` = a reply came back ✔
- `.` = no reply (timed out) ✘

---

## Step VI: Turn on RIP so the routers share their routes

Right now, each router only knows about the networks plugged directly into it.
- Champlain doesn't know how to reach Middlebury's network (`2001:1890:139D::/64`).
- Middlebury doesn't know how to reach Champlain's network (`2620:E4:C000::/64`).

**RIP** fixes that. Routers running RIP tell each other which networks they know about. (RIP for IPv6 is called **RIPng**.)

You turn RIP on **per interface**: on every port that has an IPv6 address.

**Champlain router** (both ports):
```
conf t
interface fa0/0
 ipv6 rip process1 enable
interface fa0/1
 ipv6 rip process1 enable
end
```

**Middlebury router** (both ports):
```
conf t
interface fa0/0
 ipv6 rip process1 enable
interface fa0/1
 ipv6 rip process1 enable
end
```

**VTEL router** (only Fa0/0 is used):
```
conf t
interface fa0/0
 ipv6 rip process1 enable
end
```

### What `ipv6 rip process1 enable` means

- `ipv6 rip`: use RIP for IPv6.
- `process1`: a **name** for this RIP process. It can be any word, but it must be the **same on every router**.
- `enable`: turn it on for this port. The router will now share this port's network with the others, and listen for networks from them.

### Check the routing tables

On **each** router, run:
```
show ipv6 route
```

**How to read it.** The letter at the start of each line tells you where the route came from:

| Code | Meaning |
|---|---|
| **C** | **Connected**: plugged directly into this router |
| **L** | **Local**: this router's own address |
| **R** | **RIP**: learned from another router ✔ This is what you're looking for |
| **S** | Static |

**What each router should show:**

| Router | Look for this R line |
|---|---|
| Champlain | `R  2001:1890:139D::/64` (learned Middlebury's network) |
| Middlebury | `R  2620:E4:C000::/64` (learned Champlain's network) |
| VTEL | **Both** of those R lines |

Example from Champlain:
```
R   2001:1890:139D::/64 [120/2]
     via FE80::20A:41FF:FED8:7C01, FastEthernet0/0
```

This means: *"To reach Middlebury's network, send it to the router at FE80::20A:41FF:FED8:7C01 out port Fa0/0. I learned this from RIP."*
- `120` = RIP's trust level (administrative distance)
- `2` = the hop count

Notice routers use each other's **FE80 link-local** addresses as the "next hop." That's normal in IPv6.

📸 **Take a screenshot of `show ipv6 route` on all 3 routers.**

---

## Step VII: The final test, PC to PC

1. Click **Middlebury Host** → Desktop → **IP Configuration**. Copy its **IPv6 Address** (for example `2001:1890:139D:0:202:17FF:FED9:E22B`).
2. Click **Champlain Host** → Desktop → **Command Prompt**.
3. Type `ping` and the Middlebury Host's address:
   ```
   ping 2001:1890:139D:0:202:17FF:FED9:E22B
   ```
4. You should see:
   ```
   Reply from 2001:1890:139D:0:202:17FF:FED9:E22B: bytes=32 time<1ms TTL=126
   ...
   Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
   ```

💡 The **first reply might time out**. That's normal: the devices are still finding each other. Run the ping again.

💡 **TTL=126** means the packet crossed **2 routers** (it started at 128 and lost 1 at each router).

📸 **Take a screenshot of this ping.**

**What just happened:** The ping left the Champlain PC, went to the Champlain router, crossed the VTEL network, reached the Middlebury router, and arrived at the Middlebury PC. The routers knew the way because **RIP** shared the routes. Every address along the way was IPv6.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Cable lights stay **red** | Port is turned off | Go into the interface and type `no shutdown` |
| PC gets no `2620`/`2001` address | Router isn't sending Router Advertisements | Make sure you typed `ipv6 unicast-routing` on that router, and Fa0/1 is up. Click **Static** then **Automatic** again on the PC. |
| Router Fa0/0 has no `1800` address | VTEL isn't sending Router Advertisements | Check VTEL has `ipv6 unicast-routing` and its Fa0/0 is up. Wait 20 seconds, then check again. |
| No **R** routes in `show ipv6 route` | RIP isn't on every port | Run `show run \| include rip` on each router. Every IPv6 port needs `ipv6 rip process1 enable`, with the **same name** on all routers. |
| Router-to-router pings work, but PC-to-PC fails | The router doesn't list its own LAN as **C** (a Packet Tracer quirk with `general-prefix`) | On that router's Fa0/1, replace the prefix shortcut with the full address (see below). Then refresh the PC's IPv6 (Static → Automatic). |
| "% Invalid input detected" | Typo, or you're in the wrong mode | Look at the `^` marker under the error. Check the prompt: interface commands need `(config-if)#`. |
| First ping times out | Neighbor discovery is still happening | Normal. Ping again. |

**The fix for the PC-to-PC problem:**

Champlain:
```
conf t
interface fa0/1
 no ipv6 address champ-pre ::1/64
 ipv6 address 2620:E4:C000::1/64
end
```

Middlebury:
```
conf t
interface fa0/1
 no ipv6 address midd-pre ::1/64
 ipv6 address 2001:1890:139D::1/64
end
```

---

## What to submit

| Required | Command | Where |
|---|---|---|
| ✅ Champlain routing table | `show ipv6 route` | Champlain router CLI |
| ✅ Middlebury routing table | `show ipv6 route` | Middlebury router CLI |
| ✅ VTEL routing table | `show ipv6 route` | VTEL router CLI |
| ✅ PC-to-PC ping | `ping [Middlebury Host IPv6]` | **Champlain Host** → Desktop → Command Prompt |

**Tips:**
- Put a **label** above each screenshot (for example "Champlain Router: show ipv6 route").
- The ping must come from the **PC's** Command Prompt, not the router's CLI.
- Extra screenshots (`show ipv6 interface brief`, router pings) are fine to include, but they don't replace the required ones.

---

## Quick review: what this lab taught you

| Concept | Where you saw it |
|---|---|
| **IPv6 addresses are 128 bits, written in colon hex** | Every address in the lab |
| **Prefix + Interface ID** | `2620:E4:C000::` (prefix) + `::1` (interface) |
| **Link-local (FE80)** | Every interface made one automatically, and routers use them as next hops |
| **SLAAC** | The PCs and router Fa0/0 ports configured themselves |
| **Router Solicitation (133) / Router Advertisement (134)** | How the PCs learned their prefix |
| **EUI-64 (FFFE in the middle)** | VTEL's address: `...2D0:FFFF:FE07:BD01` |
| **`ipv6 unicast-routing`** | Needed before a Cisco router routes IPv6 |
| **RIPng** | Routers shared routes, and the **R** lines appeared in the table |
