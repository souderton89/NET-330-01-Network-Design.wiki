<img width="639" height="531" alt="{A7746437-9866-49D9-B851-55A88BF9CFFE}" src="https://github.com/user-attachments/assets/4d3db9cc-e051-4a29-a436-5bf38f652c3e" />


<img width="669" height="491" alt="{011FA821-6761-4A93-8DB9-03D68A9753E6}" src="https://github.com/user-attachments/assets/3a946aef-6c6c-4db1-a4a9-98f2069e682c" />

Lab 6-1: Static NAT Configuration – Tech Journal
Course: Networking
Lab: 6-1 NAT Configuration – Static NAT
Due: October 12, 11:59 PM
Tool: Cisco Packet Tracer (starting file: `NAT-Static-Lab1.pkt`)
---
Objective
Configure static NAT on Router 1 (R1) so that an internal web server using the private address `10.0.0.2` is reachable from the outside as the public address `50.0.0.1`. The test is that a PC on the `30.0.0.0/8` network (30.0.0.2) can browse to `50.0.0.1`.
Topology and Addressing
Device	Interface	IP Address	Subnet Mask
R1	FastEthernet 0/0 (inside)	10.0.0.1	255.0.0.0
R1	Serial 0/0/0 (outside)	20.0.0.2	255.0.0.0
R0	Serial 0/0/0	20.0.0.1	255.0.0.0
R0	FastEthernet 0/0	30.0.0.1	255.0.0.0
Web Server	NIC	10.0.0.2 (private)	255.0.0.0
Web Server	NAT address	50.0.0.1 (public)	n/a
PC	NIC	30.0.0.2	255.0.0.0
---
Entry 1: Initial Setup (Interfaces and Routing)
What I did: Opened `NAT-Static-Lab1.pkt` and configured the interfaces and static routes on both routers.
R1 interfaces
```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface fastethernet 0/0
R1(config-if)# ip address 10.0.0.1 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface serial 0/0/0
R1(config-if)# ip address 20.0.0.2 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)# exit
```
R0 interfaces (R0 is the DCE side of the serial link, so it needs the clock rate)
```
Router> enable
Router# configure terminal
Router(config)# hostname R0
R0(config)# interface fastethernet 0/0
R0(config-if)# ip address 30.0.0.1 255.0.0.0
R0(config-if)# no shutdown
R0(config-if)# exit
R0(config)# interface serial 0/0/0
R0(config-if)# ip address 20.0.0.1 255.0.0.0
R0(config-if)# clock rate 64000
R0(config-if)# bandwidth 64
R0(config-if)# no shutdown
R0(config-if)# exit
```
Static routes
```
R1(config)# ip route 30.0.0.0 255.0.0.0 20.0.0.1
R0(config)# ip route 50.0.0.0 255.0.0.0 20.0.0.2
```
Why it matters: R1 needs a route back to the `30.0.0.0/8` network. R0 needs a route to `50.0.0.0/8`, the public NAT address, pointing at R1. Without that route R0 would not know where to send traffic for 50.0.0.1.
Verification before NAT: Pinged 20.0.0.1 and 30.0.0.1 from the PCs, which worked. Pinging the web server at 10.0.0.2 from the 30.0.0.0/8 side failed, as expected, because there is no route to the private network from there.
---
Entry 2: Setting the NAT Interfaces
What I did: Told R1 which interface faces the private network (inside) and which faces the public network (outside).
```
R1(config)# interface fastEthernet 0/0
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface serial 0/0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
```
What I learned:
`ip nat inside` goes on the interface connected to the private LAN (Fa0/0, where the web server lives).
`ip nat outside` goes on the interface facing the rest of the network (Serial 0/0/0, toward R0).
NAT only translates traffic that crosses between an inside interface and an outside interface, so both have to be marked or nothing gets translated.
---
Entry 3: Static NAT Command and Example
What I did: Created the static one-to-one mapping between the server's private address and its public address.
Command syntax
```
R1(config)# ip nat inside source static <inside-local-address> <inside-global-address>
```
Example from this lab
```
R1(config)# ip nat inside source static 10.0.0.2 50.0.0.1
```
Breaking it down:
Part	Meaning
`ip nat inside source`	Translate the source address of traffic coming from the inside network
`static`	A permanent, manual one-to-one mapping (not dynamic or pooled)
`10.0.0.2`	Inside local address, the server's real private IP
`50.0.0.1`	Inside global address, the public IP that outsiders use to reach it
How it works: When a PC at 30.0.0.2 sends traffic to 50.0.0.1, R1 translates the destination to 10.0.0.2 and forwards it to the server. On the way back, R1 translates the server's source address from 10.0.0.2 to 50.0.0.1, so the PC only ever sees the public address.
Useful verification commands
```
R1# show ip nat translations
R1# show ip nat statistics
```
---
Entry 4: Testing and Results
What I did:
Pinged `50.0.0.1` from a PC on the 30.0.0.0/8 network.
Opened the web browser on the PC and went to `50.0.0.1`.
Result: The ping succeeded and the web page loaded, confirming that static NAT is working. Before NAT was configured, the server could not be reached from this side at all.
Screenshot: (insert screenshot of the PC browser showing the page at 50.0.0.1)
```
![PC viewing web page at 50.0.0.1](screenshots/pc-browser-50.0.0.1.png)
```
---
Reflection
Static NAT gives an internal host a fixed public address, which is useful for servers that outside users must reach consistently.
The most common mistakes are forgetting to mark the inside and outside interfaces, and missing the return route (R0 to 50.0.0.0/8).
The private address `10.0.0.2` is hidden from the outside, which is a small privacy benefit, though NAT is not a replacement for a firewall.
Troubleshooting Notes
If the ping fails, check that both interfaces are up (`show ip interface brief`) and that the serial link has a clock rate on the DCE side.
If the ping works but translation doesn't, run `show ip nat translations` and confirm the static entry is listed and the inside/outside interfaces are set correctly.