# Lab 4-1: Small Enterprise Class Lab (NET-330)

## Goal
Build three hospital networks (West, Central, East) in Packet Tracer using 3560 multilayer switches (MLS) and 2960 edge switches. Deliverable: the **West Clinic PC** can ping the **East Admin PC**.

## Topology

```
     West-MLS ──────── Central-MLS ──────── East-MLS      (Backbone VLAN 50)
     /      \           /       \           /      \
 North-W   South-W  North-C   South-C   North-E   South-E  (2960 edge switches)
    |         |        |         |         |         |
 W-Clinic  W-Admin  C-Clinic  C-Admin  E-Clinic  E-Admin   (PCs)
```

## VLAN Assignments

| VLAN Name | VLAN # | Network | Default Gateway |
|---|---|---|---|
| West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 |
| West Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |
| Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East Admin | 310 | 192.168.31.0/24 | 192.168.31.1 |
| Backbone | 50 | 192.168.50.0/24 | West .1 / Central .2 / East .3 |

## Cabling

| From | To | Cable |
|---|---|---|
| North-X-Wing-SW Fa0/24 | X-MLS Fa0/1 | Crossover |
| South-X-Wing-SW Fa0/24 | X-MLS Fa0/2 | Crossover |
| X-Clinic PC | North-X-Wing-SW Fa0/1 | Straight-through |
| X-Admin PC | South-X-Wing-SW Fa0/2 | Straight-through |
| West-MLS Gig0/1 | Central-MLS Gig0/1 | Crossover |
| Central-MLS Gig0/2 | East-MLS Gig0/1 | Crossover |

X = West, Central, or East.

---

## Step 1: Configure the MLSs (3560)

### VLANs (same on all three MLSs)

```
vlan 50
 name Backbone-future
vlan 100
 name West-Clinic
vlan 110
 name West-Admin
vlan 200
 name Central-Clinic
vlan 210
 name Central-Admin
vlan 300
 name East-Clinic
vlan 310
 name East-Admin
exit
```

### West-MLS

```
enable
configure terminal
hostname West-MLS
ip routing
! (paste VLAN block here)
interface vlan 50
 ip address 192.168.50.1 255.255.255.0
interface vlan 100
 ip address 192.168.10.1 255.255.255.0
interface vlan 110
 ip address 192.168.11.1 255.255.255.0
interface range fa0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface g0/1
 switchport mode access
 switchport access vlan 50
exit
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3
end
copy run start
```

### Central-MLS

```
enable
configure terminal
hostname Central-MLS
ip routing
! (paste VLAN block here)
interface vlan 50
 ip address 192.168.50.2 255.255.255.0
interface vlan 200
 ip address 192.168.20.1 255.255.255.0
interface vlan 210
 ip address 192.168.21.1 255.255.255.0
interface range fa0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface range g0/1 - 2
 switchport mode access
 switchport access vlan 50
exit
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3
end
copy run start
```

### East-MLS

```
enable
configure terminal
hostname East-MLS
ip routing
! (paste VLAN block here)
interface vlan 50
 ip address 192.168.50.3 255.255.255.0
interface vlan 300
 ip address 192.168.30.1 255.255.255.0
interface vlan 310
 ip address 192.168.31.1 255.255.255.0
interface range fa0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface g0/1
 switchport mode access
 switchport access vlan 50
exit
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
end
copy run start
```

> **Note:** On the 3560, `switchport trunk encapsulation dot1q` must come **before** `switchport mode trunk` or the switch rejects it.

---

## Step 2: Configure the Edge Switches (2960)

Template (use for all six):

```
enable
configure terminal
hostname <NAME>
vlan <CLINIC#>
 name <CLINIC-NAME>
vlan <ADMIN#>
 name <ADMIN-NAME>
exit
interface fa0/1
 switchport mode access
 switchport access vlan <CLINIC#>
interface fa0/2
 switchport mode access
 switchport access vlan <ADMIN#>
interface fa0/24
 switchport mode trunk
end
copy run start
```

| Hostname | Clinic VLAN | Admin VLAN |
|---|---|---|
| North-West-Wing-SW / South-West-Wing-SW | 100 West-Clinic | 110 West-Admin |
| North-Central-Wing-SW / South-Central-Wing-SW | 200 Central-Clinic | 210 Central-Admin |
| North-East-Wing-SW / South-East-Wing-SW | 300 East-Clinic | 310 East-Admin |

---

## Step 3: Configure the PCs

Desktop → IP Configuration. Subnet mask is `255.255.255.0` for all.

| PC | IP Address | Default Gateway |
|---|---|---|
| West-Clinic | 192.168.10.10 | 192.168.10.1 |
| West-Admin | 192.168.11.10 | 192.168.11.1 |
| Central-Clinic | 192.168.20.10 | 192.168.20.1 |
| Central-Admin | 192.168.21.10 | 192.168.21.1 |
| East-Clinic | 192.168.30.10 | 192.168.30.1 |
| East-Admin | 192.168.31.10 | 192.168.31.1 |

---

## Step 4: Verify and Test

Verification commands:

```
show vlan brief          ! VLANs and access ports
show interfaces trunk    ! trunk ports and encapsulation
show ip interface brief  ! VLAN interface IPs and status
show ip route            ! routing table
```

Ping tests (in order):

1. East-Clinic → `ping 192.168.30.1` (own gateway)
2. East-Clinic → `ping 192.168.31.10` (routing within one hospital)
3. **West-Clinic → `ping 192.168.31.10` (deliverable)**

The first ping or two may time out while ARP resolves. Run it again.

---

## New Commands Learned

| Command | Purpose |
|---|---|
| `hostname <name>` | Sets the device name |
| `ip routing` | Enables Layer 3 routing on the MLS |
| `vlan <#>` / `name <name>` | Creates and names a VLAN |
| `interface vlan <#>` | Creates a VLAN interface (SVI) used as a default gateway |
| `switchport trunk encapsulation dot1q` | Sets 802.1Q tagging on a 3560 trunk |
| `switchport mode trunk` | Makes a port carry all VLANs |
| `switchport mode access` / `switchport access vlan <#>` | Puts a port into one VLAN |
| `ip route <net> <mask> <next-hop>` | Adds a static route |
| `copy run start` | Saves the configuration |
| `show vlan brief` | Lists VLANs and their ports |

## Troubleshooting Notes

- **VLAN names can't have spaces.** `name West Clinic` failed; used `West-Clinic` instead.
- **Can't assign a network address to an interface.** `192.168.10.0` gave "Bad mask"; the gateway needs a host address like `192.168.10.1`.
- **Slash notation isn't accepted.** `ip address 192.168.10.0/24` failed; the full mask `255.255.255.0` is required.
- **`no shutdown` doesn't work in VLAN config mode.** VLANs are active once created; `no shutdown` is only for interfaces.
- **Exporting a config copies MAC addresses.** Loading one MLS's exported config onto another copied its SVI MAC addresses and IPs, which would cause conflicts. Rebuilt the second switch from commands instead.
- **Duplicate gateways across MLSs.** All three MLSs originally had SVIs for every VLAN. Fixed so each MLS is only the `.1` gateway for its own hospital's VLANs.
- **No path between hospitals.** The lab doesn't define a link between the MLSs, so the West → East ping had no route. Used the Backbone VLAN 50 (192.168.50.0/24) to connect the MLSs and added static routes.
- **Ports showing "Down."** Normal until a device is cabled to the port.
- **Vlan1 shut down on edge switches.** Normal; edge switches don't need an IP.
- **Trunk ports don't appear in `show vlan brief`.** Expected, since that command only lists access ports.