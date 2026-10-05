<img width="639" height="531" alt="{A7746437-9866-49D9-B851-55A88BF9CFFE}" src="https://github.com/user-attachments/assets/4d3db9cc-e051-4a29-a436-5bf38f652c3e" />


<img width="669" height="491" alt="{011FA821-6761-4A93-8DB9-03D68A9753E6}" src="https://github.com/user-attachments/assets/3a946aef-6c6c-4db1-a4a9-98f2069e682c" />

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 6-1: Static NAT Configuration – Tech Journal</h1>
<p><strong>Course:</strong> Networking
<strong>Lab:</strong> 6-1 NAT Configuration – Static NAT
<strong>Due:</strong> October 12, 11:59 PM
<strong>Tool:</strong> Cisco Packet Tracer (starting file: <code>NAT-Static-Lab1.pkt</code>)</p>
<hr>
<h2>Objective</h2>
<p>Configure static NAT on Router 1 (R1) so that an internal web server using the private address <code>10.0.0.2</code> is reachable from the outside as the public address <code>50.0.0.1</code>. The test is that a PC on the <code>30.0.0.0/8</code> network (30.0.0.2) can browse to <code>50.0.0.1</code>.</p>
<h2>Topology and Addressing</h2>

Device | Interface | IP Address | Subnet Mask
-- | -- | -- | --
R1 | FastEthernet 0/0 (inside) | 10.0.0.1 | 255.0.0.0
R1 | Serial 0/0/0 (outside) | 20.0.0.2 | 255.0.0.0
R0 | Serial 0/0/0 | 20.0.0.1 | 255.0.0.0
R0 | FastEthernet 0/0 | 30.0.0.1 | 255.0.0.0
Web Server | NIC | 10.0.0.2 (private) | 255.0.0.0
Web Server | NAT address | 50.0.0.1 (public) | n/a
PC | NIC | 30.0.0.2 | 255.0.0.0


<p><strong>How it works:</strong> When a PC at 30.0.0.2 sends traffic to 50.0.0.1, R1 translates the destination to 10.0.0.2 and forwards it to the server. On the way back, R1 translates the server's source address from 10.0.0.2 to 50.0.0.1, so the PC only ever sees the public address.</p>
<p><strong>Useful verification commands</strong></p>
<pre><code>R1# show ip nat translations
R1# show ip nat statistics
</code></pre>
<hr>
<h2>Entry 4: Testing and Results</h2>
<p><strong>What I did:</strong></p>
<ol>
<li>Pinged <code>50.0.0.1</code> from a PC on the 30.0.0.0/8 network.</li>
<li>Opened the web browser on the PC and went to <code>50.0.0.1</code>.</li>
</ol>
<p><strong>Result:</strong> The ping succeeded and the web page loaded, confirming that static NAT is working. Before NAT was configured, the server could not be reached from this side at all.</p>
<p><strong>Screenshot:</strong> <em>(insert screenshot of the PC browser showing the page at 50.0.0.1)</em></p>
<pre><code>![PC viewing web page at 50.0.0.1](screenshots/pc-browser-50.0.0.1.png)
</code></pre>
<hr>
<h2>Reflection</h2>
<ul>
<li>Static NAT gives an internal host a fixed public address, which is useful for servers that outside users must reach consistently.</li>
<li>The most common mistakes are forgetting to mark the inside and outside interfaces, and missing the return route (R0 to 50.0.0.0/8).</li>
<li>The private address <code>10.0.0.2</code> is hidden from the outside, which is a small privacy benefit, though NAT is not a replacement for a firewall.</li>
</ul>
<h2>Troubleshooting Notes</h2>
<ul>
<li>If the ping fails, check that both interfaces are up (<code>show ip interface brief</code>) and that the serial link has a clock rate on the DCE side.</li>
<li>If the ping works but translation doesn't, run <code>show ip nat translations</code> and confirm the static entry is listed and the inside/outside interfaces are set correctly.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>