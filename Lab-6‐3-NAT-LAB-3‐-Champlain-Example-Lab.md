# Lab 6-3: NAT Lab (PAT and Static NAT) – Champlain / CNCS

## Objective

Using the Champlain/CNCS network as an example:

1. Configure IP addressing and gateways on all PCs and servers.
2. Configure **PAT** on the CC Border Router so the Foster and Skiff PCs (private 192.168.x.x addresses) can reach the Burlington Telecom (BT) Server using one shared public IP.
3. Configure **Static NAT** on the CC Border Router so the BT Server can reach the Ireland Pub Web Server, which uses a private address, through a public 219.93.144.x address.

Starting file: `NET-330 NAT Lab Starter File-FA19.pkt`

## Topology and addressing

| Network | Purpose |
|---|---|
| 153.104.18.0/24 | BT Server Net (the "internet") |
| 219.93.144.0/24 | CC-BT Net (Champlain's public network) |
| 192.168.100.0/24 | CC Backbone |
| 192.168.1.0/24 | Skiff |
| 192.168.3.0/24 | Foster |
| 192.168.7.0/24 | IDC (Ireland Data Center) |

| Device | Interface | IP Address |
|---|---|---|
| CC Border Router | Fa0/0 (inside) | 192.168.100.1/24 |
| CC Border Router | Fa0/1 (outside) | 219.93.144.1/24 |
| BT Router | Fa0/0 | 219.93.144.2/24 |
| BT Router | Fa0/1 | 153.104.18.1/24 |
| BT Server | NIC | 153.104.18.20/24 |
| Foster PC1 | NIC | 192.168.3.15/24 |
| Foster PC2 | NIC | 192.168.3.20/24 |
| Skiff PC1 | NIC | 192.168.1.10/24 |
| Skiff PC2 | NIC | 192.168.1.15/24 |
| Internal SRV | NIC | 192.168.7.15/24 |
| Pub Web SRV | NIC | 192.168.7.20/24 (public: 219.93.144.35) |

### Public addresses used on 219.93.144.0/24

| Address | Used for |
|---|---|
| 219.93.144.1 | CC Border Router outside interface |
| 219.93.144.2 | BT Router |
| 219.93.144.50 | PAT pool (shared by Foster and Skiff) |
| 219.93.144.35 | Static NAT for the Pub Web SRV |

## Entry 1: IP addressing on PCs and servers

I set static IP addresses on every PC and server from the subnet table (Config > FastEthernet0, and Config > Settings for the gateway). Each device's default gateway is its own router's address on that subnet.

**Why static and not DHCP?** The assignment asks for the addressing to be configured from the table. The servers need fixed addresses anyway (static NAT points at one specific IP), and with only a few PCs, DHCP would add extra work (a pool per subnet plus relay on the distribution routers) for no benefit.

## Entry 2: NAT interfaces on CC Border

```
CC-Border(config)#interface fastethernet 0/1
CC-Border(config-if)#ip nat outside
CC-Border(config-if)#exit
CC-Border(config)#interface fastethernet 0/0
CC-Border(config-if)#ip nat inside
CC-Border(config-if)#exit
```

- `ip nat outside` goes on Fa0/1, facing the BT Router (the internet side).
- `ip nat inside` goes on Fa0/0, facing the CC Backbone (the private side).
- NAT only translates traffic that crosses between an inside and an outside interface.

**Issue I hit:** I typed `ip nat ouside` and got `% Invalid input detected at '^' marker`. The `^` points at the typo. Retyping it correctly fixed it.

## Entry 3: Routing

### Default route on CC Border

```
CC-Border(config)#ip route 0.0.0.0 0.0.0.0 219.93.144.2
```

- `0.0.0.0 0.0.0.0` matches any destination CC Border doesn't already know.
- `219.93.144.2` is the next hop, the BT Router. All internet traffic goes there.

**Issue I hit:** I first tried `ip route 0.0.0.0 0.0.0.0 219.93.144.1` and got `%Invalid next hop address (it's this router)`. 219.93.144.1 is CC Border's own address. The next hop has to be the *neighbor* router, which is 219.93.144.2.

### Routes to the internal networks

The starter file already runs **RIP** on the internal routers, so CC Border learns the Foster, Skiff, and IDC networks automatically. I checked with:

```
CC-Border#show ip route
```

```
R    192.168.1.0/24 [120/1] via 192.168.100.4, FastEthernet0/0
R    192.168.3.0/24 [120/1] via 192.168.100.2, FastEthernet0/0
R    192.168.7.0/24 [120/1] via 192.168.100.3, FastEthernet0/0
C    192.168.100.0/24 is directly connected, FastEthernet0/0
C    219.93.144.0/24 is directly connected, FastEthernet0/1
S*   0.0.0.0/0 [1/0] via 219.93.144.2
```

`R` means learned by RIP, `C` means directly connected, and `S*` is my static default route. Because the internal networks were already there, CC Border did **not** need static routes to them.

**Issue I hit:** before checking the routing table, I tried adding static routes and got them wrong:

- `ip route 153.104.18.20 255.255.255.0 192.168.100.1` was wrong in three ways. 153.104.18.20 is a host, not a network, so it doesn't fit a /24 mask (`%Inconsistent address and mask`). 192.168.100.1 is CC Border's own address, so it can't be a next hop. And the default route already covers the BT network.
- `ip route 192.168.100.3 255.255.255.0 153.104.18.20` was backwards. The format is `ip route <destination network> <mask> <next hop>`, and I swapped them. It was also rejected for an inconsistent address and mask.

**Lesson:** run `show ip route` first to see what the router already knows before adding routes.

### Default routes on the internal routers

The internal routers knew the inside networks, but not how to reach the internet. I added a default route pointing to CC Border on the Ireland Data Center router (and on the Foster and Skiff distribution routers, for the PAT traffic):

```
Router(config)#ip route 0.0.0.0 0.0.0.0 192.168.100.1
```

- Any traffic for an unknown destination (like the BT network) goes to CC Border (192.168.100.1), the only way out.
- This is the same idea as Lab 6-1, where each router needed a route toward the other side.
- I used static routes instead of changing the RIP configuration. (An alternative is `default-information originate` under `router rip` on CC Border, which advertises the default route to the internal routers automatically.)

**Note:** the BT Router did **not** need any extra route. Unlike Lab 6-1, where the public address 50.0.0.1 was on a separate network, all my public addresses (.35 and .50) are on 219.93.144.0/24, which the BT Router is directly connected to.

## Entry 4: PAT for Foster and Skiff

### 4.1 Address pool

```
CC-Border(config)#ip nat pool Eagles 219.93.144.50 219.93.144.50 netmask 255.255.255.0
```

- Creates a pool named `Eagles` with a single public IP, 219.93.144.50.
- The start and end address are the same, so the pool holds one IP.
- With PAT, Foster and Skiff share this one address.

**Issue I hit:** I first made two pools, one per site:

```
ip nat pool Foster 219.93.144.50 219.93.144.50 netmask 255.255.255.0
ip nat pool Skiff 219.93.144.50 219.93.144.55 netmask 255.255.255.0
```

My idea was to keep each site separate with its own public addresses. The problems were that .50 was in **both** pools (overlap), and PAT doesn't need separate pools at all. `overload` lets every host share one IP, with port numbers keeping connections apart. I deleted both:

```
CC-Border(config)#no ip nat pool Foster
CC-Border(config)#no ip nat pool Skiff
```

### 4.2 Access lists (who can be translated)

```
CC-Border(config)#access-list 1 permit 192.168.3.0 0.0.0.255
CC-Border(config)#access-list 2 permit 192.168.1.0 0.0.0.255
```

- Access list 1 matches Foster (192.168.3.0/24), and access list 2 matches Skiff (192.168.1.0/24).
- `0.0.0.255` is a **wildcard mask**, the inverse of the subnet mask. A 0 means "must match," and a 255 means "anything."
- `192.168.3.0 0.0.0.255` matches 192.168.3.0 to 192.168.3.255, exactly the Foster network.

**Issue I hit:** I first used `access-list 1 permit 192.168.3.0 0.255.255.255`. That wildcard only requires the first octet to match, so it matches **all of 192.0.0.0 to 192.255.255.255** (a /8, about 16 million addresses), far too broad. The fix is to flip the subnet mask: a /24 is 255.255.255.0, so the wildcard is 0.0.0.255. I had to remove the bad list (`no access-list 1`) before re-entering it, because re-entering the same line doesn't replace it.

**Note:** the assignment hint suggests **one** access list with a `permit` line per network:

```
access-list 1 permit 192.168.3.0 0.0.0.255
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 pool Eagles overload
```

I used two lists, which also works, but the single-list version is cleaner and matches the instructions.

### 4.3 Linking the lists to the pool

```
CC-Border(config)#ip nat inside source list 1 pool Eagles overload
CC-Border(config)#ip nat inside source list 2 pool Eagles overload
```

- `ip nat inside source`: translate the source address of traffic coming from the inside.
- `list 1` / `list 2`: only for addresses matched by that access list.
- `pool Eagles`: translate them to 219.93.144.50.
- `overload`: this is what makes it **PAT**. Many hosts share one public IP, and each *connection* gets its own port number in the NAT table.

## Entry 5: Static NAT for the Pub Web SRV

### The command

```
CC-Border(config)#ip nat inside source static 192.168.7.20 219.93.144.35
```

| Part | Meaning |
|---|---|
| `ip nat inside source static` | A permanent one-to-one mapping for an inside host |
| `192.168.7.20` | Inside local: the Pub Web SRV's real private IP |
| `219.93.144.35` | Inside global: the public IP the outside world uses |

### Why this is needed

- The BT Server is "the internet." It can't reach private 192.168.x.x addresses, since they aren't routable and the BT Router doesn't know where they are.
- Static NAT gives the Pub Web SRV a public "stand-in" address on Champlain's public network (219.93.144.0/24).
- The BT Router is directly connected to 219.93.144.0/24, so traffic for 219.93.144.35 naturally reaches CC Border.
- **Inbound:** CC Border sees traffic for 219.93.144.35 and rewrites the *destination* to 192.168.7.20.
- **Outbound:** replies from 192.168.7.20 get their *source* rewritten back to 219.93.144.35.
- One static command handles both directions. There's no separate "destination NAT" command.

### Choosing the public address

Any **unused** address on 219.93.144.0/24 works. It just can't be .1 (CC Border), .2 (BT Router), or .50 (PAT pool). The exact number doesn't matter, like picking any free phone extension.

### The server keeps its private address

The Pub Web SRV is still configured as **192.168.7.20** (Config > FastEthernet0). The public address 219.93.144.35 exists **only** in CC Border's NAT table. The server never knows about it. If I had put 219.93.144.35 on the server itself, it would have broken connectivity, since that address doesn't belong on the 192.168.7.0 network.

### PAT vs static NAT

| | PAT | Static NAT |
|---|---|---|
| Direction | Inside hosts going **out** | Outside hosts coming **in** |
| Mapping | Many-to-one (shared IP, tracked by port) | One-to-one (permanent) |
| In NAT table | Only while connections are active | Always |
| Used for | Foster and Skiff PCs | Pub Web SRV |

### Issues I hit (this part took the most attempts)

1. `ip nat inside source static 219.93.144.1 153.104.18.20` had both addresses wrong. The first must be the server's **private** IP and the second an **unused public** 219.93.144.x. I had used CC Border's own outside IP and the BT Server's IP.
2. `ip nat inside source static 192.168.7.15 219.93.144.2`: 219.93.144.2 is already used by the BT Router.
3. I mapped **both** 192.168.7.15 and 192.168.7.20 to 219.93.144.1. That's CC Border's own address, and a static mapping is one-to-one, so two servers can't share a public IP.
4. `ip nat inside source static 192.168.7.20 153.104.93.1`: that address isn't on Champlain's public network (219.93.144.0/24).
5. I mapped both servers (192.168.7.15 → .30 and 192.168.7.20 → .35). It worked, but the assignment only asks for the **Pub Web SRV**. 192.168.7.15 is the **Internal SRV**, which should not be reachable from the internet, so I removed it:

```
CC-Border(config)#no ip nat inside source static 192.168.7.15 219.93.144.30
```

The Internal SRV is still reachable from inside (Foster and Skiff PCs use its private address directly). It's just hidden from the outside.

6. My first `no ip nat inside source static ...` failed with `% Invalid input detected` because I was at `CC-Border#` (privileged EXEC). Configuration commands, including `no` commands, only work in global config mode (`CC-Border(config)#`) after `conf t`.
7. `con t` gave `% Ambiguous command` because more than one command starts with "con." `conf t` works.

**Lesson:** to undo any config line, type `no` in front of the exact same command, in config mode. Check what's configured with:

```
CC-Border#show running-config | include ip nat
```

## Entry 6: Testing and verification

### Static NAT test (BT Server to Pub Web SRV)

From the BT Server, Desktop > Command Prompt:

```
C:\>ping 219.93.144.35
Reply from 219.93.144.35: bytes=32 time<1ms TTL=125
...
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

Then Desktop > Web Browser, URL `http://219.93.144.35`, and the Pub Web SRV's page loaded.

![BT Server browsing the Pub Web SRV](REPLACE-WITH-BROWSER-SCREENSHOT.png)

**Issue I hit, and why it wasn't actually a problem:** these tests "failed," but they were supposed to:

- `ping 192.168.7.20` from the BT Server returned `Destination host unreachable` from 153.104.18.1. The outside can never reach a private address. The BT Router correctly has no route to it, which is the whole reason for static NAT.
- **Dragging a simple PDU** from the BT Server onto the Pub Web SRV in Packet Tracer failed for the same reason: the PDU targets the device's real (private) IP, not its NAT address.
- Pings from the BT Server to the **Internal SRV** failed. That's correct, since it has no public mapping.

**Lesson:** from the outside, always test with the **public** address. Also, the first ping in Packet Tracer often fails while ARP resolves, so run tests twice.

### Inside connectivity test

Simple PDUs from inside all succeeded:

| Source | Destination | Result |
|---|---|---|
| Foster PC1 | Internal SRV | Successful |
| Skiff PC1 | Pub Web SRV | Successful |
| Skiff PC2 | Internal SRV | Successful |
| Foster PC2 | Pub Web SRV | Successful |

### Troubleshooting order I used

When the BT Server couldn't reach the inside, I pinged each hop from the BT Server in order to find where it stopped:

1. `ping 153.104.18.1` (its gateway, the BT Router)
2. `ping 219.93.144.2` (the BT Router's other interface)
3. `ping 219.93.144.1` (CC Border's outside interface)
4. `ping 219.93.144.35` (the Pub Web SRV through NAT)

The first one that fails shows where the problem is.

### PAT test and NAT table

From each Foster and Skiff PC, I pinged the BT Server (153.104.18.20), then ran this on CC Border:

```
CC-Border#show ip nat translations
```

![IP NAT translation table](REPLACE-WITH-NAT-TABLE-SCREENSHOT.png)

How to read it:

- **Inside local:** the PC's real private IP and port.
- **Inside global:** what the PC looks like outside. For Foster and Skiff PCs, that's 219.93.144.50 with a different port for each connection (PAT).
- **The static entry** (219.93.144.35 ↔ 192.168.7.20) always appears, even with no traffic.

## Final CC Border NAT configuration

```
interface FastEthernet0/0
 ip nat inside
interface FastEthernet0/1
 ip nat outside
ip route 0.0.0.0 0.0.0.0 219.93.144.2
ip nat pool Eagles 219.93.144.50 219.93.144.50 netmask 255.255.255.0
access-list 1 permit 192.168.3.0 0.0.0.255
access-list 2 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 pool Eagles overload
ip nat inside source list 2 pool Eagles overload
ip nat inside source static 192.168.7.20 219.93.144.35
```

On the internal routers:

```
ip route 0.0.0.0 0.0.0.0 192.168.100.1
```

## Quick reference

| Command | Purpose |
|---|---|
| `ip nat inside` / `ip nat outside` | Mark the private-facing and public-facing interfaces |
| `ip route 0.0.0.0 0.0.0.0 <next hop>` | Default route: send unknown traffic to the next router |
| `ip nat pool <name> <start> <end> netmask <mask>` | Define the public IP(s) for PAT |
| `access-list <#> permit <network> <wildcard>` | Define which inside hosts can be translated |
| `ip nat inside source list <#> pool <name> overload` | Enable PAT |
| `ip nat inside source static <private> <public>` | Static one-to-one NAT for a server |
| `no <command>` | Remove a config line (must be in config mode) |
| `show ip route` | See what networks the router knows |
| `show running-config \| include ip nat` | See all NAT config lines |
| `show ip nat translations` | View the NAT table |

## Reflection

- PAT and static NAT solve opposite problems. PAT lets many private hosts go out using one shared public IP, and static NAT lets the outside come in to one specific private server.
- Most of my mistakes came from using an address that was already taken (a router's own IP, the BT Server's IP) or putting the right addresses in the wrong order. Writing out a table of which public IPs are used before configuring would have saved time.
- `show ip route` and `show running-config | include ip nat` were the most useful commands for checking my work instead of guessing.
- Some "failures" are actually correct behavior. Private addresses should never be reachable from the outside.