<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 4-1: Small Enterprise Class Lab (NET-330)</h1>
<h2>Goal</h2>
<p>Build three hospital networks (West, Central, East) in Packet Tracer using 3560 multilayer switches (MLS) and 2960 edge switches. Deliverable: the <strong>West Clinic PC</strong> can ping the <strong>East Admin PC</strong>.</p>
<h2>Topology</h2>
<pre><code>     West-MLS ──────── Central-MLS ──────── East-MLS      (Backbone VLAN 50)
     /      \           /       \           /      \
 North-W   South-W  North-C   South-C   North-E   South-E  (2960 edge switches)
    |         |        |         |         |         |
 W-Clinic  W-Admin  C-Clinic  C-Admin  E-Clinic  E-Admin   (PCs)
</code></pre>
<h2>VLAN Assignments</h2>

VLAN Name | VLAN # | Network | Default Gateway
-- | -- | -- | --
West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1
West Admin | 110 | 192.168.11.0/24 | 192.168.11.1
Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1
Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1
East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1
East Admin | 310 | 192.168.31.0/24 | 192.168.31.1
Backbone | 50 | 192.168.50.0/24 | West .1 / Central .2 / East .3


<h2>Troubleshooting Notes</h2>
<ul>
<li><strong>VLAN names can't have spaces.</strong> <code>name West Clinic</code> failed; used <code>West-Clinic</code> instead.</li>
<li><strong>Can't assign a network address to an interface.</strong> <code>192.168.10.0</code> gave "Bad mask"; the gateway needs a host address like <code>192.168.10.1</code>.</li>
<li><strong>Slash notation isn't accepted.</strong> <code>ip address 192.168.10.0/24</code> failed; the full mask <code>255.255.255.0</code> is required.</li>
<li><strong><code>no shutdown</code> doesn't work in VLAN config mode.</strong> VLANs are active once created; <code>no shutdown</code> is only for interfaces.</li>
<li><strong>Exporting a config copies MAC addresses.</strong> Loading one MLS's exported config onto another copied its SVI MAC addresses and IPs, which would cause conflicts. Rebuilt the second switch from commands instead.</li>
<li><strong>Duplicate gateways across MLSs.</strong> All three MLSs originally had SVIs for every VLAN. Fixed so each MLS is only the <code>.1</code> gateway for its own hospital's VLANs.</li>
<li><strong>No path between hospitals.</strong> The lab doesn't define a link between the MLSs, so the West → East ping had no route. Used the Backbone VLAN 50 (192.168.50.0/24) to connect the MLSs and added static routes.</li>
<li><strong>Ports showing "Down."</strong> Normal until a device is cabled to the port.</li>
<li><strong>Vlan1 shut down on edge switches.</strong> Normal; edge switches don't need an IP.</li>
<li><strong>Trunk ports don't appear in <code>show vlan brief</code>.</strong> Expected, since that command only lists access ports.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>