<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Journal — DHCP in Packet Tracer</h1>
<p>Lab 3-3. Covers building the DHCP server, configuring relay on the Layer 3 switch, and
switching clients to DHCP. Includes the CLI errors hit during this lab and what each meant.</p>
<p><strong>Topology:</strong> <code>DHCP-01</code> (generic server) sits in VLAN 1. <code>East-Core-Switch</code> (<code>east-csw-01</code>)
is the router for all VLANs.</p>

VLAN | Name | Gateway (SVI on East-Core-Switch) | Mask
-- | -- | -- | --
1 | Management | 10.9.14.1 | <from subnet table>
100 | FacStaff | 10.9.15.1 | <from subnet table>
110 | Student | 10.9.12.1 | <from subnet table>
130 | Lab1 | 10.9.16.129 | <from subnet table>
140 | Lab2 | 10.9.16.1 | <from subnet table>


<p>Twenty PCs in VLAN 100 all share one SVI as their gateway. A routed port serves exactly one
neighbor and can't be a gateway for a VLAN at all.</p>
<p>Applying <code>no switchport</code> to Fa0/3 with 10.9.14.1 would have been a dead end: that address would
sit on an isolated Layer 3 port, VLAN 1 would still have no gateway, and the address would
conflict as soon as the VLAN 1 SVI was created.</p>
<p><strong>Rule of thumb:</strong> gateway for a VLAN full of clients → SVI. Link to exactly one other router
or switch → routed port.</p>
<h3><code>% Incomplete command.</code></h3>
<pre><code>east-csw-01(config-if)#ip helper-address
% Incomplete command.
</code></pre>
<p>Command recognized, required argument missing. Different from <code>Invalid input</code> — this one means
the syntax is right so far, just unfinished.</p>
<h3>Helper-addresses set to the wrong thing</h3>
<p>First attempt used a <strong>different</strong> address on each SVI — each VLAN's own gateway rather than the
server. VLAN 1's line pointed at 10.9.14.1, telling the switch to relay to itself.</p>
<p>Symptom: clients in user VLANs get no address while VLAN 1 works fine.</p>
<p>Fix: same <code>&lt;DHCP_SERVER_IP&gt;</code> on all four user SVIs.</p>
<h3><code>show vlan 100</code> is invalid</h3>
<p>The number needs a keyword:</p>
<pre><code>show vlan id 100
show vlan brief
</code></pre>
<p>And <code>show</code> is an exec command — from config mode, prefix with <code>do</code>:</p>
<pre><code>east-csw-01(config)#do show vlan brief
</code></pre>
<p>If <code>show vlan</code> isn't recognized at all, the platform may use <code>show vlan-switch brief</code> instead.</p>
<h3>If a client still fails after relay is configured</h3>
<p>Work through in order:</p>
<ul>
<li>[ ] Does the VLAN 1 test PC still get an address? (server is fine → problem is relay)</li>
<li>[ ] <code>show run | include helper-address</code> — same IP four times?</li>
<li>[ ] Is <code>ip routing</code> enabled on the switch?</li>
<li>[ ] Does DHCP-01 have <code>10.9.14.1</code> as its <strong>default gateway</strong>? Without it the server receives
the request but its reply can't route back.</li>
<li>[ ] Does the pool's Default Gateway field <strong>exactly</strong> match the SVI address? Mismatch means
the server can't match giaddr to a pool.</li>
<li>[ ] Is the client's access port in the right VLAN? (<code>show vlan brief</code>)</li>
<li>[ ] Is the pool's Start IP + Maximum Users inside the subnet?</li>
<li>[ ] Did you click <strong>Add</strong> on each new pool?</li>
</ul>
<hr>
<h2>Command Reference</h2>
<pre><code>! --- Enable routing (required for relay) ---
configure terminal
 ip routing

! --- SVI with gateway address and relay ---
interface vlan 100
 ip address 10.9.15.1 &lt;mask&gt;
 ip helper-address &lt;DHCP_SERVER_IP&gt;
 no shutdown

! --- Remove a helper-address ---
interface vlan 100
 no ip helper-address &lt;old-address&gt;

! --- Verify ---
show ip interface brief
show vlan brief
show run | include helper-address
show run | include ip routing
show ip route
show running-config                 ! fallback if PT ignores the pipe filters

! --- From config mode ---
do show ip interface brief

! --- Save ---
copy running-config startup-config
</code></pre>
<h3>Notes for future labs</h3>
<ul>
<li>Multiple helper-addresses per SVI are allowed for redundant servers — one line each, the
switch sends a copy to all.</li>
<li><code>ip helper-address</code> also relays TFTP, DNS, TIME, NetBIOS, and TACACS broadcasts by default.
Narrow with <code>no ip forward-protocol udp &lt;port&gt;</code> where it matters.</li>
<li>VLAN 1 works for management in a lab but is avoided in production: it's the default for every
unconfigured port, carries CDP/VTP/DTP, and can't be deleted. Real designs use a dedicated
management VLAN pruned off trunks.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>