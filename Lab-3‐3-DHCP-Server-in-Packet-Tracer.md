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
show run | include ^ip routing
show ip route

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
</html># Tech Journal — DHCP in Packet Tracer

Lab 3-3. Covers building the DHCP server, configuring relay on the Layer 3 switch, and
switching clients to DHCP. Includes the CLI errors hit during this lab and what each meant.

**Topology:** `DHCP-01` (generic server) sits in VLAN 1. `East-Core-Switch` (`east-csw-01`)
is the router for all VLANs.

| VLAN | Name | Gateway (SVI on East-Core-Switch) | Mask |
|---|---|---|---|
| 1 | Management | 10.9.14.1 | `<from subnet table>` |
| 100 | FacStaff | 10.9.15.1 | `<from subnet table>` |
| 110 | Student | 10.9.12.1 | `<from subnet table>` |
| 130 | Lab1 | 10.9.16.129 | `<from subnet table>` |
| 140 | Lab2 | 10.9.16.1 | `<from subnet table>` |

> Gateways above are read back from the running config. **Verify every mask against your
> Subnet Table before building pools** — a wrong mask in a pool hands clients a broken address
> even though the lease succeeds.

---

## Table of Contents

- [[The One Address That Matters](https://claude.ai/chat/28393c6b-edb2-43a1-87de-4c9e1fc5e304#the-one-address-that-matters)](#the-one-address-that-matters)
- [[Part I — Configure the DHCP Server](https://claude.ai/chat/28393c6b-edb2-43a1-87de-4c9e1fc5e304#part-i--configure-the-dhcp-server)](#part-i--configure-the-dhcp-server)
- [[Part II — Test on VLAN 1](https://claude.ai/chat/28393c6b-edb2-43a1-87de-4c9e1fc5e304#part-ii--test-on-vlan-1)](#part-ii--test-on-vlan-1)
- [[Part III — Configure DHCP Relay](https://claude.ai/chat/28393c6b-edb2-43a1-87de-4c9e1fc5e304#part-iii--configure-dhcp-relay)](#part-iii--configure-dhcp-relay)
- [[Part IV — Switch Clients to DHCP](https://claude.ai/chat/28393c6b-edb2-43a1-87de-4c9e1fc5e304#part-iv--switch-clients-to-dhcp)](#part-iv--switch-clients-to-dhcp)
- [[Verification](https://claude.ai/chat/28393c6b-edb2-43a1-87de-4c9e1fc5e304#verification)](#verification)
- [[Issues Encountered](https://claude.ai/chat/28393c6b-edb2-43a1-87de-4c9e1fc5e304#issues-encountered)](#issues-encountered)
- [[Command Reference](https://claude.ai/chat/28393c6b-edb2-43a1-87de-4c9e1fc5e304#command-reference)](#command-reference)

---

## The One Address That Matters

Before anything else, write down the **static IP of DHCP-01**. Call it `<DHCP_SERVER_IP>`.

It lives in the VLAN 1 management subnet (10.9.14.0), and it is the single value that goes into
every `ip helper-address` line. Everything in this lab depends on getting it right.

Find it: click DHCP-01 → **Config** tab → **FastEthernet0** → read the IPv4 Address.

- It must be **static**, never DHCP.
- It must **not** collide with the serverPool range starting at 10.9.14.100. Put the server
  below that — something like 10.9.14.2 is typical.
- Its **default gateway must be 10.9.14.1** (the VLAN 1 SVI), or the server can receive relayed
  requests but its replies will never route back to the client VLANs.

---

## Part I — Configure the DHCP Server

### 1. Rename the server

Click the server → **Config** tab → **Display Name**: `DHCP-01`

### 2. Enable the service

**Services** tab → **DHCP** → set Service to **On**.

### 3. Working with serverPool (VLAN 1 Management)

`serverPool` is the built-in default pool. Every Packet Tracer server has one, and it behaves
differently from pools you create:

- **It can't be deleted or renamed.** The Remove button won't touch it.
- **It ships with placeholder values** — usually a 192.168.0.0 range that has nothing to do with
  your topology. Those must be overwritten.
- **Edits are saved with the Save button, not Add.** Clicking Add with the name `serverPool`
  won't create a second one.
- **It acts as the fallback pool.** A request that doesn't match any other pool gets answered
  from here, which is a useful debugging signal: a client in VLAN 130 that comes back with a
  10.9.14.x address means its giaddr didn't match the Lab1 pool.

This lab reuses it for VLAN 1 Management, so set:

| Field | Value |
|---|---|
| Pool Name | `serverPool` (leave it) |
| Default Gateway | `10.9.14.1` — the VLAN 1 SVI |
| DNS Server | `0.0.0.0` |
| Start IP Address | `10.9.14.100` — last octet changed to 100 per the lab |
| Subnet Mask | VLAN 1's mask from the Subnet Table |
| Maximum Users | Enough for your management devices |
| TFTP / WLC | `0.0.0.0` |

Then click **Save**.

> **Watch for a collision with the server's own address.** DHCP-01 has a static IP in this same
> subnet. Starting the pool at `.100` is what keeps the two apart — so the server itself must
> sit below `.100`. If DHCP-01 were at 10.9.14.100 or higher, it would eventually hand its own
> address to a client and both would break.

### 4. Create one pool per user VLAN

Repeat for FacStaff, Student, Lab1, Lab2:

| Field | Value |
|---|---|
| Pool Name | `FacStaff` (descriptive — match your VLAN names) |
| Default Gateway | The SVI address for **that** VLAN (see table above) |
| DNS Server | `0.0.0.0` |
| Start IP Address | First address to hand out (20, 50, or 100 in the last octet) |
| Subnet Mask | **That VLAN's mask from the Subnet Table** |
| Maximum Users | Close to the host requirement in your Subnet Table |
| TFTP / WLC | `0.0.0.0` |

Then click **Add**.

> **The Add vs. Save trap.** New pool = **Add**. Editing an existing pool = **Save**. Fill the
> fields and forget to click Add and the pool silently doesn't exist. After each one, confirm
> the pool name appears in the list on the left.

**Sanity check on Start IP + Maximum Users:** the two together must not run past the end of the
subnet. On a /25 like Lab1 (10.9.16.128–10.9.16.255), starting at `.150` with 100 max users
would run off the end of the subnet. Start low.

---

## Part II — Test on VLAN 1

Test *before* configuring relay. This isolates server problems from relay problems.

1. Drag a workstation into the topology, cable it to an open port on East-Core-Switch (FA0/4)
2. Confirm that port is in VLAN 1 (default access ports already are)
3. On the PC: **Desktop** → **IP Configuration** → select **DHCP**
4. Expect `DHCP request successful` and an address of 10.9.14.100 or higher

Or from **Desktop** → **Command Prompt**:

```
ipconfig /renew
```

This works with no helper-address because the client and server are in the **same broadcast
domain** — the DISCOVER reaches the server directly. That is exactly why the other four VLANs
need relay.

**If this fails, stop here.** The problem is the server or the pool, and relay won't fix it.

---

## Part III — Configure DHCP Relay

### Why it's needed

A client with no address can't send unicast — it broadcasts a DISCOVER to `255.255.255.255`.
Broadcasts stay inside their VLAN and **routers do not forward them**. A client in VLAN 100 can
never reach a server sitting in VLAN 1.

### What `ip helper-address` does

```
Client (VLAN 100)              SVI 100 on switch            DHCP-01 (VLAN 1)
      |                              |                            |
      |--- DISCOVER (broadcast) ---->|                            |
      |                              |  rewrite as UNICAST        |
      |                              |  giaddr = 10.9.15.1        |
      |                              |--------------------------->|
      |                              |                            |
      |                              |<--- OFFER (unicast) -------|
      |<--- OFFER -------------------|                            |
```

Two things happen at the SVI:

1. The broadcast is **rewritten as a unicast** aimed at the helper address.
2. The SVI's own IP is stamped into the **giaddr** field. The server reads giaddr to pick which
   pool to answer from — this is how it knows a request relayed by 10.9.15.1 gets a FacStaff
   address.

That second point is why the pool's **Default Gateway field must exactly match the SVI address**.
A typo there and the server can't match the request to a pool.

### The rule

> **`ip helper-address` takes the IP of the DHCP SERVER — not the gateway of the VLAN you're in.**

One server means **the same address on all four SVIs**. The switch already knows its own
interface addresses; what it doesn't know is where the server lives.

### Configuration

```
enable
configure terminal
!
interface vlan 100
 ip helper-address <DHCP_SERVER_IP>
interface vlan 110
 ip helper-address <DHCP_SERVER_IP>
interface vlan 130
 ip helper-address <DHCP_SERVER_IP>
interface vlan 140
 ip helper-address <DHCP_SERVER_IP>
!
end
copy running-config startup-config
```

**VLAN 1 does not need a helper-address.** The server is already in VLAN 1, so those broadcasts
reach it directly.

### Removing a wrong helper-address

The `no` form needs the old address spelled out or it won't match:

```
interface vlan 100
 no ip helper-address 10.9.15.1
 ip helper-address <DHCP_SERVER_IP>
```

---

## Part IV — Switch Clients to DHCP

For each Admin, Student, and Lab workstation and laptop:

**Desktop** → **IP Configuration** → select **DHCP**

Watch for `DHCP request successful`. If a device shows `APIPA` or a 169.254.x.x address, the
request failed — see below.

On laptops, confirm the wired NIC is the interface being configured.

---

## Verification

On the switch:

```
show ip interface brief                    ! all SVIs up/up with correct IPs?
show run | include ^ip routing             ! routing enabled?
show run | include helper-address          ! SAME server IP, four times?
show ip route                              ! connected route per VLAN subnet?
```

The helper-address check is the fastest catch — you should see **one identical address repeated
four times**, not four different ones.

On the server: **Services** → **DHCP** brings up a lease table showing which addresses were
handed out and to which MACs. Good confirmation that relay is working per-VLAN.

Final check per the lab: every device should ping every other device across all VLANs.

---

## Issues Encountered

### `% Invalid input detected at '^' marker.` on `ip address`

```
east-csw-01(config-if)#ip address 10.9.14.1
                                  ^
```

The caret points at the **address**, not at `ip` — so the command was recognized and the
argument was wrong. Two causes: the subnet mask was missing, and retyping fixed a bad pasted
character. Copying commands out of a PDF or Word doc inserts en-dashes and non-breaking spaces
that look correct on screen. **Retype by hand.**

Broader lesson: read where the `^` points, not the start of the line.

### `ip address` won't apply to a physical port

Switch ports are Layer 2 by default and have no concept of an IP address.

**What I did in this lab (correct):** left the physical port as Layer 2, assigned it to a VLAN,
and put the IP on the SVI.

```
! Physical port stays Layer 2 — puts the device into the VLAN
interface fastethernet 0/3
 switchport mode access
 switchport access vlan 100

! SVI carries the IP — this is the gateway for the whole VLAN
interface vlan 100
 ip address 10.9.15.1 <mask>
 no shutdown
```

**`no switchport` is NOT what this lab needs.** It appears in a lot of search results for this
error, but it solves a different problem.

| | SVI (`interface vlan 100`) | Routed port (`no switchport`) |
|---|---|---|
| Scope | The entire VLAN | One physical port |
| Serves | Every device in that VLAN | One device on the far end of the cable |
| VLAN membership | Is the VLAN's gateway | Belongs to no VLAN |
| Used for | Inter-VLAN routing, client gateways | Point-to-point links between routers/switches |

Twenty PCs in VLAN 100 all share one SVI as their gateway. A routed port serves exactly one
neighbor and can't be a gateway for a VLAN at all.

Applying `no switchport` to Fa0/3 with 10.9.14.1 would have been a dead end: that address would
sit on an isolated Layer 3 port, VLAN 1 would still have no gateway, and the address would
conflict as soon as the VLAN 1 SVI was created.

**Rule of thumb:** gateway for a VLAN full of clients → SVI. Link to exactly one other router
or switch → routed port.

### `% Incomplete command.`

```
east-csw-01(config-if)#ip helper-address
% Incomplete command.
```

Command recognized, required argument missing. Different from `Invalid input` — this one means
the syntax is right so far, just unfinished.

### Helper-addresses set to the wrong thing

First attempt used a **different** address on each SVI — each VLAN's own gateway rather than the
server. VLAN 1's line pointed at 10.9.14.1, telling the switch to relay to itself.

Symptom: clients in user VLANs get no address while VLAN 1 works fine.

Fix: same `<DHCP_SERVER_IP>` on all four user SVIs.

### `show vlan 100` is invalid

The number needs a keyword:

```
show vlan id 100
show vlan brief
```

And `show` is an exec command — from config mode, prefix with `do`:

```
east-csw-01(config)#do show vlan brief
```

If `show vlan` isn't recognized at all, the platform may use `show vlan-switch brief` instead.

### If a client still fails after relay is configured

Work through in order:

- [ ] Does the VLAN 1 test PC still get an address? (server is fine → problem is relay)
- [ ] `show run | include helper-address` — same IP four times?
- [ ] Is `ip routing` enabled on the switch?
- [ ] Does DHCP-01 have `10.9.14.1` as its **default gateway**? Without it the server receives
      the request but its reply can't route back.
- [ ] Does the pool's Default Gateway field **exactly** match the SVI address? Mismatch means
      the server can't match giaddr to a pool.
- [ ] Is the client's access port in the right VLAN? (`show vlan brief`)
- [ ] Is the pool's Start IP + Maximum Users inside the subnet?
- [ ] Did you click **Add** on each new pool?

---

## Command Reference

```
! --- Enable routing (required for relay) ---
configure terminal
 ip routing

! --- SVI with gateway address and relay ---
interface vlan 100
 ip address 10.9.15.1 <mask>
 ip helper-address <DHCP_SERVER_IP>
 no shutdown

! --- Remove a helper-address ---
interface vlan 100
 no ip helper-address <old-address>

! --- Verify ---
show ip interface brief
show vlan brief
show run | include helper-address
show run | include ^ip routing
show ip route

! --- From config mode ---
do show ip interface brief

! --- Save ---
copy running-config startup-config
```

### Notes for future labs

- Multiple helper-addresses per SVI are allowed for redundant servers — one line each, the
  switch sends a copy to all.
- `ip helper-address` also relays TFTP, DNS, TIME, NetBIOS, and TACACS broadcasts by default.
  Narrow with `no ip forward-protocol udp <port>` where it matters.
- VLAN 1 works for management in a lab but is avoided in production: it's the default for every
  unconfigured port, carries CDP/VTP/DTP, and can't be deleted. Real designs use a dedicated
  management VLAN pruned off trunks.