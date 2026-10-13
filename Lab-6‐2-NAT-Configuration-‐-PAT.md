# Lab 6-2: NAT PAT (Port Address Translation)

## Overview

Dynamic NAT translates one inside IP to one public IP, so you need as many public IPs as you have inside hosts. PAT (also called NAT overload) lets many inside hosts share a single public IP. The router tells the connections apart by port number.

In this lab, every PC on the private 192.168.0.0/24 network shares the public address 30.0.0.120. Router 1 is the NAT device.

## Topology

```
PCs (192.168.0.0/24) --- FE0/0 [Router 1] S0/0/0 --- S0/0/0 [Router 2] FE0/0 --- Server (20.0.0.2)
                         192.168.0.1    30.0.0.1      30.0.0.2        20.0.0.1
                          (inside)      (outside)
```

## Step 1: Configure router interfaces

**Router 1**

```
Router(config)#hostname Router1
Router1(config)#interface fastethernet 0/0
Router1(config-if)#ip address 192.168.0.1 255.255.255.0
Router1(config-if)#no shutdown
Router1(config-if)#exit
Router1(config)#interface serial 0/0/0
Router1(config-if)#ip address 30.0.0.1 255.0.0.0
Router1(config-if)#no shutdown
Router1(config-if)#exit
```

**Router 2**

```
Router(config)#interface fastethernet 0/0
Router(config-if)#ip address 20.0.0.1 255.0.0.0
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#interface serial 0/0/0
Router(config-if)#ip address 30.0.0.2 255.0.0.0
Router(config-if)#no shutdown
```

## Step 2: Configure the default route on Router 1

```
Router1(config)#ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

- Router 1 only knows the networks directly attached to it (192.168.0.0 and 30.0.0.0).
- `0.0.0.0 0.0.0.0` matches any destination Router 1 doesn't already know.
- `30.0.0.2` is the next hop (Router 2), so unknown traffic is sent there.
- Without this route, pings to 20.0.0.2 fail because Router 1 has nowhere to send them.

## Step 3: Configure PAT on Router 1

### 3.1 Define the inside and outside interfaces

```
Router1(config)#interface serial 0/0/0
Router1(config-if)#ip nat outside
Router1(config-if)#exit
Router1(config)#interface fastethernet 0/0
Router1(config-if)#ip nat inside
Router1(config-if)#exit
```

- `ip nat inside` goes on the interface facing the private network (FE 0/0).
- `ip nat outside` goes on the interface facing the public side (Serial 0/0/0).
- NAT only translates traffic that travels between an inside and an outside interface.

### 3.2 Create the address pool

```
Router1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

- Creates a pool named `test`, which is the set of public addresses the router can translate to.
- `30.0.0.120 30.0.0.120` is the start and end of the range. They are the same, so the pool has one IP.
- `netmask 255.0.0.0` is the subnet mask for those addresses.
- This only defines the pool. It does not translate anything yet.

### 3.3 Create the access list

```
Router1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
```

- Defines *which* inside addresses are allowed to be translated.
- `0.0.0.255` is a wildcard mask (the inverse of a subnet mask). A 0 means that part must match exactly, and a 255 means any value is accepted.
- This matches every address from 192.168.0.0 to 192.168.0.255.
- Addresses that don't match are not translated.

### 3.4 Link the access list and the pool

```
Router1(config)#ip nat inside source list 1 pool test overload
```

- `ip nat inside source` translates the source address of traffic coming from the inside.
- `list 1` limits it to the addresses permitted by access-list 1.
- `pool test` translates them to an address from the pool named `test` (30.0.0.120).
- `overload` is what makes this PAT. Many inside hosts share the one public IP, and each connection gets its own port number.

## How PAT works

- Each connection (not each PC) gets its own port on 30.0.0.120.
- One PC visiting two websites uses two different ports.
- The router records each one in the NAT table. When a reply arrives at 30.0.0.120:1025, the router looks up that port and sends the reply to the right inside PC.
- There are about 64,000 usable ports, so one public IP can track roughly 64,000 simultaneous connections.
- If the ports run out, new connections fail until old entries time out. The fix is to add more public IPs to the pool.

## Step 4: Verify

From each PC, browse to the web server at 20.0.0.2, then run this on Router 1:

```
Router1#show ip nat translations
```

![IP NAT table](REPLACE-WITH-YOUR-SCREENSHOT.png)

```
Pro  Inside global     Inside local       Outside local      Outside global
tcp  30.0.0.120:1024   192.168.0.6:1025   20.0.0.2:80        20.0.0.2:80
tcp  30.0.0.120:1025   192.168.0.7:1025   20.0.0.2:80        20.0.0.2:80
tcp  30.0.0.120:1026   192.168.0.5:1025   20.0.0.2:80        20.0.0.2:80
tcp  30.0.0.120:1027   192.168.0.4:1025   20.0.0.2:80        20.0.0.2:80
tcp  30.0.0.120:1028   192.168.0.3:1025   20.0.0.2:80        20.0.0.2:80
tcp  30.0.0.120:1029   192.168.0.2:1025   20.0.0.2:80        20.0.0.2:80
```

- **Inside local:** the PC's real private address and port.
- **Inside global:** what the PC looks like to the outside (30.0.0.120 plus a unique port).
- **Outside local / Outside global:** the destination, which is the web server at 20.0.0.2 on port 80.

Six different PCs all appear as 30.0.0.120, each on a different port, so PAT is working.

## Quick reference (summary of commands)

| Command | Purpose |
|---|---|
| `ip nat inside` | Marks the interface facing the private network |
| `ip nat outside` | Marks the interface facing the public network |
| `ip route 0.0.0.0 0.0.0.0 30.0.0.2` | Default route: sends unknown traffic to Router 2 |
| `ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0` | Defines the public IP(s) available |
| `access-list 1 permit 192.168.0.0 0.0.0.255` | Defines which inside hosts can be translated |
| `ip nat inside source list 1 pool test overload` | Links the ACL and pool, and enables PAT |
| `show ip nat translations` | Displays the NAT table |