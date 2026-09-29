<html>
<body>
<!--StartFragment--><html><head></head><body><h1>NET-330 Lab 5-1: Small Enterprise-Class Network (Healthcare Facility)</h1>
<p>Design and build of a small enterprise network in Cisco Packet Tracer for a community healthcare facility, using VLANs, inter-VLAN routing on a multilayer switch, DHCP, and DNS.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Pre-Lab</li>
<li>IP Addressing Plan</li>
<li>Topology</li>
<li>Build Guide</li>
<li>Verification</li>
<li>Issues and Fixes</li>
<li>Lessons Learned</li>
</ol>
<hr>
<h2>Pre-Lab</h2>
<ul>
<li><strong>Options → Preferences → Miscellaneous</strong> → set Auto File Backup Interval to <strong>1 minute</strong>.</li>
<li><strong>File → Save As</strong> → <code>NET-330-Lab-5-1-name.pkt</code>.</li>
<li>The file must be saved once before auto backup works, because Packet Tracer needs a file location to back up to.</li>
</ul>
<hr>
<h2>IP Addressing Plan</h2>
<p>Base network: <strong>10.20.0.0/16</strong>. Subnets were allocated largest-first (VLSM) so each one lands on a clean boundary.</p>
<ul>
<li>300 hosts → <strong>/23</strong> (510 usable). A /24 only has 254.</li>
<li>150 hosts → <strong>/24</strong> (254 usable). A /25 only has 126.</li>
</ul>

VLAN | Name | Hosts Needed | Network | Subnet Mask | Usable Host Range | Default Gateway | DHCP Pool Range
-- | -- | -- | -- | -- | -- | -- | --
10 | Clinic | 300 | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 – 10.20.1.254 | 10.20.0.1 | 10.20.0.11 – 10.20.1.254
20 | Visitor | 300 | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 – 10.20.3.254 | 10.20.2.1 | 10.20.2.11 – 10.20.3.254
30 | Office | 300 | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 – 10.20.5.254 | 10.20.4.1 | 10.20.4.11 – 10.20.5.254
1 | Default (Services) | 150 | 10.20.6.0/24 | 255.255.255.0 | 10.20.6.1 – 10.20.6.254 | 10.20.6.1 | 10.20.6.11 – 10.20.6.254
40 | Counseling | 150 | 10.20.7.0/24 | 255.255.255.0 | 10.20.7.1 – 10.20.7.254 | 10.20.7.1 | 10.20.7.11 – 10.20.7.254


<p><img src="https://claude.ai/chat/images/dhcp.png" alt="DHCP Address">
<img src="https://claude.ai/chat/images/ping-intervlan.png" alt="Inter-VLAN Ping">
<img src="https://claude.ai/chat/images/ping-north-south.png" alt="North to South Ping">
<img src="https://claude.ai/chat/images/dns.png" alt="DNS Resolution"></p>
<hr>
<h2>Issues and Fixes</h2>
<h3>1. Trunk commands rejected on the router</h3>
<p><strong>Problem:</strong> <code>interface range gi1/0/1 - 2</code> returned <code>interface range not validated - command rejected</code>, and every <code>switchport</code> command after it failed with <code>% Invalid input detected</code>.
<strong>Cause:</strong> The device placed was a <strong>3560-24PS</strong>, not a 3650. Its ports are named <code>FastEthernet0/x</code>, not <code>GigabitEthernet1/0/x</code>. Once the interface command failed, the CLI stayed in global config, so the following commands had nowhere to apply.
<strong>Fix:</strong> Ran <code>show ip interface brief</code> to find the real port names and re-entered the trunk config using <code>fa0/1 - 2</code> and <code>fa0/3</code>.</p>
<h3>2. <code>show interfaces trunk</code> returned nothing</h3>
<p><strong>Problem:</strong> No trunks listed after configuring the router.
<strong>Cause:</strong> No cables were connected yet. <code>show ip interface brief</code> showed every port as down/down. A trunk only appears once the link is up.
<strong>Fix:</strong> Cabled the router to the three core switches. The ports came up and the trunks appeared.</p>
<h3>3. North-Wing uplink plugged into an access port</h3>
<p><strong>Problem:</strong> North-Wing showed Fa0/1 <strong>Up</strong> and Fa0/24 (the trunk) <strong>Down</strong>.
<strong>Cause:</strong> The cable from North-Core was plugged into Fa0/1, which is an access port in VLAN 10 (Clinic). Only Clinic traffic could pass.
<strong>Fix:</strong> Moved the cable from North-Wing Fa0/1 to Fa0/24.</p>
<h3>4. South-Wing spanning tree error</h3>
<p><strong>Problem:</strong></p>
<pre><code>%SPANTREE-2-RECV_PVID_ERR: Received 802.1Q BPDU on non trunk FastEthernet0/1 VLAN1.
%SPANTREE-2-BLOCK_PVID_LOCAL: Blocking FastEthernet0/1 on VLAN0001. Inconsistent port type.
</code></pre>
<p><strong>Cause:</strong> Same as Issue 3. The uplink from South-Core (a trunk) was on South-Wing's Fa0/1 (an access port). Spanning tree blocked the port because of the trunk/access mismatch.
<strong>Fix:</strong> Moved the cable to South-Wing Fa0/24.</p>
<h3>5. Counseling switch connected to the wrong core switch</h3>
<p><strong>Problem:</strong> The Counseling switch was cabled to Data-Center-Core.
<strong>Cause:</strong> Data-Center-Core's link to the router is VLAN 1 only, so VLAN 40 traffic could never reach the router.
<strong>Fix:</strong> Moved the cable to South-Core Fa0/4 and made that port a trunk. The Counseling Center is located in the South Wing, so it belongs under South-Core.</p>
<h3>6. Command entered on the wrong device</h3>
<p><strong>Problem:</strong> The trunk command meant for South-Core Fa0/4 was entered on Data-Center-Core.
<strong>Fix:</strong> Reverted it on Data-Center-Core with <code>switchport mode access</code>, then applied it on South-Core.
<strong>Takeaway:</strong> Always check the prompt (<code>Device-Name#</code>) before typing, especially with several CLI windows open.</p>
<h3>7. PC received a 169.254.x.x address</h3>
<p><strong>Problem:</strong> PC0 was set to DHCP but got 169.254.17.118 / 255.255.0.0 (APIPA).
<strong>Troubleshooting:</strong> PC0's port on North-Wing was up, and the router could ping the DHCP server (100% success), so the network path was fine. That pointed to the server.
<strong>Cause:</strong> No DHCP pools had been added. Only the default serverPool existed.
<strong>Fix:</strong> Added the four pools (clicking <strong>Add</strong>, not Save) and renewed DHCP on the PC. It received 10.20.0.11.</p>
<h3>8. Wrong subnet mask in the DHCP pool</h3>
<p><strong>Problem:</strong> The Clinic pool was being entered with mask 255.255.255.0.
<strong>Cause:</strong> Clinic is a /23, so the mask is 255.255.<strong>254</strong>.0. A /24 mask would only cover half the subnet.
<strong>Fix:</strong> Corrected the third octet to 254 before adding the pool. Same for Visitor and Office.</p>
<h3>9. Inter-VLAN ping timing out</h3>
<p><strong>Problem:</strong> <code>ping 10.20.2.11</code> from PC0 returned "Request timed out."
<strong>Troubleshooting:</strong> PC0 could ping its own gateway (10.20.0.1) and the Visitor gateway (10.20.2.1), so routing was working. The problem was on the destination side.
<strong>Cause:</strong> The Visitor PC had not been added/configured yet, so nothing existed at 10.20.2.11.
<strong>Fix:</strong> Added a PC on a Visitor port (Fa0/7 – 10), set it to DHCP, and the ping succeeded.</p>
<h3>10. No station number for DNS records</h3>
<p><strong>Problem:</strong> The lab asks for <code>ns.station-number-word.com</code>, but no station number was assigned.
<strong>Fix:</strong> Used <code>Home.com</code> as the domain (<code>ns.Home.com</code>, <code>dhcp.Home.com</code>).</p>
<hr>
<h2>Lessons Learned</h2>
<ul>
<li><strong>Check the device model first.</strong> Interface names differ between models, and one wrong name causes every command after it to fail.</li>
<li><strong>Physical cabling matters as much as config.</strong> Three of the problems were caused by cables in the wrong port or on the wrong switch, not by bad commands.</li>
<li><strong>Trunk on both ends, access on the edge.</strong> An uplink landing on an access port breaks VLAN traffic and can trigger spanning tree blocking.</li>
<li><strong>Troubleshoot one hop at a time.</strong> Pinging the local gateway, then the remote gateway, then the remote host quickly shows where traffic stops.</li>
<li><strong>169.254.x.x means DHCP failed.</strong> Check the path to the server, the helper address, and whether the pools exist.</li>
<li><strong>Watch the prompt.</strong> Verify you're on the right device before entering commands.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>