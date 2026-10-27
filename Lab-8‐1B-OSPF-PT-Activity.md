<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 8-1: Configuring OSPF (Tech Journal)</h1>
<h2>Goal</h2>
<p>Connect four routers with OSPF so that <strong>East-PC can ping West-PC</strong>, even though they're on different networks with a router in the middle.</p>
<h2>Topology</h2>
<pre><code>                Border-Router1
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
</code></pre>
<h2>Key Ideas in Simple Terms</h2>
<h3>What is OSPF?</h3>
<p>OSPF is a <strong>routing protocol</strong>. Routers use it to tell each other which networks they're connected to. Without it, each router only knows about the networks plugged directly into it. East-Router2 has no idea the West LAN exists, so the ping fails.</p>
<p>With OSPF, each router shares its networks with its neighbors, and they pass that info along. Eventually every router knows how to reach every network.</p>
<h3>What does "X" mean in the table?</h3>
<p>X is your birth <strong>day</strong> (1–31), not your birth year. It goes in an IP octet, and an octet can only be 0–255, so a year like 2005 won't fit. In this lab, X = 1.</p>
<h3>What's a wildcard mask?</h3>
<p>OSPF's <code>network</code> command uses a <strong>wildcard mask</strong> instead of a subnet mask. It's just the subnet mask flipped.</p>
<p><strong>How to get it:</strong> subtract each octet of the subnet mask from 255.</p>

Subnet Mask | Prefix | Wildcard
-- | -- | --
255.255.255.0 | /24 | 0.0.0.255
255.255.255.248 | /29 | 0.0.0.7
255.255.255.252 | /30 | 0.0.0.3


<h2>Summary</h2>
<ol>
<li>Address every router interface and turn it on with <code>no shutdown</code>.</li>
<li>Give each PC an IP, mask, and default gateway.</li>
<li>On every router: <code>router ospf 1</code>, then a <code>network</code> line with a <strong>wildcard mask</strong> for <strong>every directly connected network</strong>.</li>
<li>Verify with <code>show ip protocols</code> and <code>sh ip route</code> (look for <strong>O</strong>), then ping.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>