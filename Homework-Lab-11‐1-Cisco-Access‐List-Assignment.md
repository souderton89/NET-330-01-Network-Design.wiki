<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Cisco ACL Lab Guide (Packet Tracer: EXT-ACL.pka)</h1>
<p>A beginner-friendly walkthrough of configuring <strong>standard</strong> and <strong>extended named Access Control Lists (ACLs)</strong> in Cisco Packet Tracer. It explains what each command does and why, so you can repeat the lab from scratch.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#1-what-is-an-acl-plain-english">What Is an ACL? (Plain English)</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#2-key-concepts-you-need">Key Concepts You Need</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#3-the-network-in-this-lab">The Network in This Lab</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#4-router-cli-basics">Router CLI Basics</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#5-task-1-check-connectivity">Task 1: Check Connectivity</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#6-task-2-standard-acl-on-r3-stnd-1">Task 2: Standard ACL on R3 (STND-1)</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#7-task-3-extended-acl-on-r2-extend-1">Task 3: Extended ACL on R2 (EXTEND-1)</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#8-task-4-optional-vty-acl-on-r1-stnd-2">Task 4 (Optional): VTY ACL on R1 (STND-2)</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#9-task-5-bonus-server-acl-on-r1-server-acl">Task 5: Bonus Server ACL on R1 (SERVER-ACL)</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#10-save-your-work">Save Your Work</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#11-check-results-and-submission">Check Results and Submission</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#12-mistakes-i-made-and-how-to-fix-them">Mistakes I Made and How to Fix Them</a></li>
<li><a href="https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#13-command-cheat-sheet">Command Cheat Sheet</a></li>
</ol>
<hr>
<h2>1. What Is an ACL? (Plain English)</h2>
<p>Think of an ACL as a <strong>bouncer with a checklist</strong> standing at a door (a router interface).</p>
<ul>
<li>Every packet that walks through the door gets checked against the list, <strong>top to bottom</strong>.</li>
<li>When the bouncer finds the <strong>first line that matches</strong>, he follows it (let in or kick out) and <strong>stops reading</strong>.</li>
<li>If no line matches, the packet is <strong>kicked out</strong>. This is called the <strong>implicit deny</strong>: an invisible <code>deny any</code> at the bottom of every ACL.</li>
</ul>
<p>Because of that invisible deny, almost every ACL that blocks something specific must end with a <strong>permit everything else</strong> line. Otherwise you block <em>all</em> traffic.</p>
<hr>
<h2>2. Key Concepts You Need</h2>
<h3>Standard vs. Extended ACLs</h3>

  | Standard ACL | Extended ACL
-- | -- | --
Looks at | Source IP only ("who is sending?") | Source and destination IP, protocol, port ("who, to where, what kind?")
Where to place it | Close to the destination (since it can't tell where traffic is going, placing it early would block too much) | Close to the source (it's precise, so stop bad traffic early)
Example use | "Block network X from reaching this LAN" | "Block network X from reaching only host Y on web port 80"


<hr>
<h2>10. Save Your Work</h2>
<p>On <strong>every</strong> router you changed (R1, R2, R3):</p>
<pre><code>copy running-config startup-config
</code></pre>
<p>Press <strong>Enter</strong> to accept the filename. Without this, a router reload loses your config.</p>
<hr>
<h2>11. Check Results and Submission</h2>
<ol>
<li>In Packet Tracer, click <strong>Check Results</strong> → <strong>Assessment Items</strong> tab.</li>
<li>Everything should have green checks (the VTY items may be red if you skipped Task 4; that's allowed).</li>
<li>Screenshot it <strong>with your name visible</strong> (e.g., open a Command Prompt or text editor showing your name beside it).</li>
<li>On R1, run <code>show access-lists</code> (or <code>show running-config</code>) and screenshot the <strong>SERVER-ACL</strong> section.</li>
</ol>
<hr>
<h2>12. Mistakes I Made and How to Fix Them</h2>
<h3>Wrong router</h3>
<p>I typed STND-1 on R2 and STND-2 ended up on the ISP router. <strong>Always check the prompt name</strong> (<code>R1#</code>, <code>R2#</code>, <code>R3#</code>, <code>ISP#</code>) before pasting.</p>
<p>Fix: delete it on the wrong router, then redo it on the right one.</p>
<pre><code>configure terminal
no ip access-list standard STND-1
end
</code></pre>
<p>If it was already applied, remove that first:</p>
<pre><code>interface serial 0/0/0
 no ip access-group STND-1 in
</code></pre>
<p>For VTY:</p>
<pre><code>line vty 0 4
 no access-class STND-2 in
</code></pre>
<h3><code>% Invalid input detected</code> on a <code>show</code> command</h3>
<p>You're either in config mode (type <code>end</code> or use <code>do show ...</code>) or at the <code>&gt;</code> prompt (type <code>enable</code>).</p>
<h3>Finding which router owns a network</h3>
<pre><code>show ip interface brief
</code></pre>
<p>Look for the interface whose IP is in the network you care about (e.g., 192.168.20.1 means the server LAN is on that router).</p>
<h3>Grader says an ACL is "Incorrect" even though it works</h3>
<p>The grader compares your ACL to its answer key line by line. Extra lines (like an explicit <code>deny any</code>) or a different name/case will fail it. Match the expected entries exactly.</p>
<hr>
<h2>13. Command Cheat Sheet</h2>
<pre><code>! Getting in
enable                                  ! go to privileged mode (password: cisco)
configure terminal                      ! go to config mode
end                                     ! back to R#

! Standard named ACL (source only)
ip access-list standard NAME
 deny &lt;network&gt; &lt;wildcard&gt;
 permit any

! Extended named ACL (source + destination + protocol/port)
ip access-list extended NAME
 deny ip &lt;src&gt; &lt;src-wildcard&gt; &lt;dst&gt; &lt;dst-wildcard&gt;
 permit tcp any host &lt;ip&gt; eq &lt;port&gt;
 permit ip any any

! Apply to an interface
interface &lt;name&gt;
 ip access-group NAME in|out

! Apply to VTY (remote login) lines
line vty 0 4
 access-class NAME in

! Verify
show access-lists
show ip interface &lt;name&gt;
show ip interface brief
show running-config

! Undo
no ip access-list standard|extended NAME
no ip access-group NAME in|out

! Save
copy running-config startup-config
</code></pre>
<h3>Quick rules to remember</h3>
<ul>
<li><strong>First match wins.</strong> Order your lines from most specific to least specific.</li>
<li><strong>Invisible <code>deny any</code> at the end.</strong> Add a permit line if you only want to block some traffic.</li>
<li><strong>Standard → near destination. Extended → near source.</strong></li>
<li><strong>One ACL per interface per direction.</strong></li>
<li><strong>Wildcard = 255.255.255.255 − subnet mask.</strong></li>
<li><strong>Check the prompt before you type.</strong></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Cisco ACL Lab Guide (Packet Tracer: EXT-ACL.pka)

A beginner-friendly walkthrough of configuring **standard** and **extended named Access Control Lists (ACLs)** in Cisco Packet Tracer. It explains what each command does and why, so you can repeat the lab from scratch.

---

## Table of Contents
1. [[What Is an ACL? (Plain English)](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#1-what-is-an-acl-plain-english)](#1-what-is-an-acl-plain-english)
2. [[Key Concepts You Need](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#2-key-concepts-you-need)](#2-key-concepts-you-need)
3. [[The Network in This Lab](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#3-the-network-in-this-lab)](#3-the-network-in-this-lab)
4. [[Router CLI Basics](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#4-router-cli-basics)](#4-router-cli-basics)
5. [[Task 1: Check Connectivity](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#5-task-1-check-connectivity)](#5-task-1-check-connectivity)
6. [[Task 2: Standard ACL on R3 (STND-1)](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#6-task-2-standard-acl-on-r3-stnd-1)](#6-task-2-standard-acl-on-r3-stnd-1)
7. [[Task 3: Extended ACL on R2 (EXTEND-1)](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#7-task-3-extended-acl-on-r2-extend-1)](#7-task-3-extended-acl-on-r2-extend-1)
8. [[Task 4 (Optional): VTY ACL on R1 (STND-2)](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#8-task-4-optional-vty-acl-on-r1-stnd-2)](#8-task-4-optional-vty-acl-on-r1-stnd-2)
9. [[Task 5: Bonus Server ACL on R1 (SERVER-ACL)](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#9-task-5-bonus-server-acl-on-r1-server-acl)](#9-task-5-bonus-server-acl-on-r1-server-acl)
10. [[Save Your Work](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#10-save-your-work)](#10-save-your-work)
11. [[Check Results and Submission](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#11-check-results-and-submission)](#11-check-results-and-submission)
12. [[Mistakes I Made and How to Fix Them](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#12-mistakes-i-made-and-how-to-fix-them)](#12-mistakes-i-made-and-how-to-fix-them)
13. [[Command Cheat Sheet](https://claude.ai/chat/d855c3ae-28b3-47d1-90ad-36b8a36bcd7f#13-command-cheat-sheet)](#13-command-cheat-sheet)

---

## 1. What Is an ACL? (Plain English)

Think of an ACL as a **bouncer with a checklist** standing at a door (a router interface).

- Every packet that walks through the door gets checked against the list, **top to bottom**.
- When the bouncer finds the **first line that matches**, he follows it (let in or kick out) and **stops reading**.
- If no line matches, the packet is **kicked out**. This is called the **implicit deny**: an invisible `deny any` at the bottom of every ACL.

Because of that invisible deny, almost every ACL that blocks something specific must end with a **permit everything else** line. Otherwise you block *all* traffic.

---

## 2. Key Concepts You Need

### Standard vs. Extended ACLs

| | Standard ACL | Extended ACL |
|---|---|---|
| Looks at | **Source** IP only ("who is sending?") | Source **and** destination IP, protocol, port ("who, to where, what kind?") |
| Where to place it | **Close to the destination** (since it can't tell where traffic is going, placing it early would block too much) | **Close to the source** (it's precise, so stop bad traffic early) |
| Example use | "Block network X from reaching this LAN" | "Block network X from reaching only host Y on web port 80" |

### Named ACLs
Instead of numbers (like `access-list 10`), we give ACLs **names** like `STND-1`. Names are **case-sensitive**, and the lab grader checks them, so type them exactly.

### Wildcard Masks (the confusing part)
ACLs use **wildcard masks**, which are the *opposite* of subnet masks:
- `0` = "this bit must match exactly"
- `255` = "I don't care about this part"

| Subnet mask | Wildcard mask | Meaning |
|---|---|---|
| 255.255.255.0 (/24) | `0.0.0.255` | Match the first 3 numbers, any last number (a whole /24 network) |
| 255.255.255.252 (/30) | `0.0.0.3` | Match a 4-address network |
| 255.255.255.255 (one host) | `0.0.0.0` or the word `host` | Match exactly one IP |

**Shortcut:** wildcard = `255.255.255.255` minus the subnet mask.
Example: 255.255.255.255 − 255.255.255.252 = **0.0.0.3**

### Direction: `in` vs. `out`
You apply an ACL to an interface in one direction, from the **router's point of view**:
- `in` = traffic **coming into** the router through that interface
- `out` = traffic **leaving** the router through that interface

**Rule:** only **one ACL per interface, per direction**. If you need several rules on the same interface and direction, put them all in **one** ACL.

### Ports (for extended ACLs)
| Service | Protocol | Port |
|---|---|---|
| Web (HTTP) | TCP | 80 |
| Mail (SMTP) | TCP | 25 |
| Ping | ICMP | (no port) |

---

## 3. The Network in This Lab

> Confirm your own addresses with `show ip interface brief` on each router. The layout below is what my copy of the activity used.

```
                         ISP (200.200.200.2)
                              |
                       S0/2/0 | 200.200.200.1
   Servers ---- Fa0/0 ---- [ R1 ] ---- S0/1/0 10.2.2.1 ---- [ R3 ] ---- 192.168.30.0/24 (PC5)
 192.168.20.0/24           |                                 S0/0/0
  .200 Mail         S0/0/0 | 10.1.1.2
  .201 Web                 |
  .210 File         S0/0/0 | 10.1.1.1
                         [ R2 ]
                           |
              192.168.10.0/24 (PC1)  and  192.168.11.0/24 (PC3)
```

| Device | Important info |
|---|---|
| R1 | Center router. Fa0/0 = 192.168.20.1 (server LAN), S0/2/0 = 200.200.200.1 (toward ISP) |
| R2 | S0/0/0 = 10.1.1.1 (toward R1) |
| R3 | S0/0/0 (toward R1), LAN 192.168.30.0/24 |
| ISP network | 200.200.200.0/24 |
| PC1 | 192.168.10.x |
| PC3 | 192.168.11.10 |
| PC5 | **192.168.30.10** (the activity has a typo that says 192.**169**; fix it on PC5) |
| Mail Server | 192.168.20.200 |
| Web Server | 192.168.20.201 |
| File Server | 192.168.20.210 |
| Enable password | `cisco` |

---

## 4. Router CLI Basics

Click a router → **CLI** tab. The prompt tells you **which router you're on** and **which mode you're in**. Always look at it before typing.

| Prompt | Mode | What you can do |
|---|---|---|
| `R1>` | User mode | Very little. Type `enable` |
| `R1#` | Privileged mode | `show` commands, saving |
| `R1(config)#` | Global config | Create ACLs, enter interfaces |
| `R1(config-ext-nacl)#` | Inside an extended ACL | Add permit/deny lines |
| `R1(config-std-nacl)#` | Inside a standard ACL | Add permit/deny lines |
| `R1(config-if)#` | Inside an interface | Apply ACLs |

Useful moves:
- `exit` goes **back one level**.
- `end` goes **straight back to `R1#`**.
- `show` commands **don't work in config mode** (you get `% Invalid input`). Either type `end` first, or put `do` in front: `do show access-lists`.
- `show` commands also **don't work at the `>` prompt** in this lab. Type `enable` first.
- If you see `--More--`, press **Space** for more or **q** to quit.
- Put `no` in front of a command to **undo** it.

---

## 5. Task 1: Check Connectivity

Before adding any ACL, make sure everything can talk. Otherwise you won't know whether a failure later is your ACL or a broken network.

On a PC: **Desktop → Command Prompt**:
```
ping 192.168.30.10
ping 192.168.20.201
ping 200.200.200.1
```
All should reply. (The first ping or two may time out while the network "warms up." That's normal.)

---

## 6. Task 2: Standard ACL on R3 (STND-1)

**Goal:** Stop network **192.168.11.0/24** (PC3) from reaching R3's network. PC1 should still get through.

**Why R3?** Standard ACLs only know the *source*, so we put it **near the destination** (R3) to avoid blocking PC3 from everything else.

**Why `in` on S0/0/0?** That's the interface where traffic from the rest of the network **enters** R3.

On **R3**:
```
enable
configure terminal
ip access-list standard STND-1
 deny 192.168.11.0 0.0.0.255
 permit any
 exit
interface serial 0/0/0
 ip access-group STND-1 in
end
```

What each line means:
| Line | Meaning |
|---|---|
| `ip access-list standard STND-1` | Create a standard ACL named STND-1 |
| `deny 192.168.11.0 0.0.0.255` | Block anything from 192.168.11.x |
| `permit any` | Let everyone else through (beats the invisible deny) |
| `ip access-group STND-1 in` | Attach it to this interface for incoming traffic |

**Test:**
- PC3 → `ping 192.168.30.10` → **fails**
- PC1 → `ping 192.168.30.10` → **works**

---

## 7. Task 3: Extended ACL on R2 (EXTEND-1)

**Goal:** Stop network **192.168.10.0/24** (PC1) from reaching **200.200.200.1** (the ISP side). PC1 can still reach everything else.

**Why R2?** Extended ACLs are precise, so we place them **near the source**. PC1's network is on R2.

**Why `out` on S0/0/0?** That's where PC1's traffic **leaves** R2 heading toward R1 and the ISP.

On **R2**:
```
enable
configure terminal
ip access-list extended EXTEND-1
 deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
 permit ip any any
 exit
interface serial 0/0/0
 ip access-group EXTEND-1 out
end
```

Reading the deny line left to right:
```
deny   ip      192.168.10.0 0.0.0.255     host 200.200.200.1
 |      |              |                          |
block  any       FROM this network          TO this one IP
     protocol
```

**Verify it's attached:**
```
show ip interface serial 0/0/0
```
Look for: `Outgoing access list is EXTEND-1`

**Test:**
- PC1 → `ping 200.200.200.1` → **fails**
- PC1 → `ping 192.168.30.10` → **works**

---

## 8. Task 4 (Optional): VTY ACL on R1 (STND-2)

> My class said to **skip** this step. I did it anyway to get 10/10 in Packet Tracer.

**What are VTY lines?** They're the "virtual doors" used for remote login (Telnet/SSH) into the router. This ACL controls **who can remotely log in** to R1.

**Goal:** Only 10.2.2.0/30 and 192.168.30.0/24 may Telnet into R1.

On **R1**:
```
enable
configure terminal
ip access-list standard STND-2
 permit 10.2.2.0 0.0.0.3
 permit 192.168.30.0 0.0.0.255
 exit
line vty 0 4
 access-class STND-2 in
end
```

Two things are different here:
- On VTY lines you use **`access-class`**, not `ip access-group`.
- **Do NOT add `deny any` at the end.** It's already implied, and the Packet Tracer grader marked my STND-2 **incorrect** when I typed it explicitly. Removing it (`no deny any` inside the ACL) fixed it.

---

## 9. Task 5: Bonus Server ACL on R1 (SERVER-ACL)

The bonus tasks in the activity:
1. Deny all access from the **ISP** to the **File Server** (192.168.20.210). Allow everyone else.
2. Allow **only Mail** to the Mail Server (192.168.20.200).
3. Allow **only Web** to the Web Server (192.168.20.201).

You need 2 of 3; this config does all three.

**Where?** All three servers sit behind **R1's Fa0/0** (192.168.20.1). If we filter traffic going **out** of Fa0/0 toward the servers, we catch traffic from **every** source in one place. That's why it's **one ACL, outbound, on Fa0/0**.

On **R1**:
```
enable
configure terminal
ip access-list extended SERVER-ACL
 deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
 permit tcp any host 192.168.20.200 eq 25
 deny ip any host 192.168.20.200
 permit tcp any host 192.168.20.201 eq 80
 deny ip any host 192.168.20.201
 permit ip any any
 exit
interface fastethernet 0/0
 ip access-group SERVER-ACL out
end
```

Line by line:
| # | Line | Meaning |
|---|---|---|
| 1 | `deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210` | ISP network can't reach the File Server (Bonus 1) |
| 2 | `permit tcp any host 192.168.20.200 eq 25` | Anyone may send **mail** to the Mail Server |
| 3 | `deny ip any host 192.168.20.200` | ...but nothing else to the Mail Server (Bonus 2) |
| 4 | `permit tcp any host 192.168.20.201 eq 80` | Anyone may browse the **web** on the Web Server |
| 5 | `deny ip any host 192.168.20.201` | ...but nothing else to the Web Server (Bonus 3) |
| 6 | `permit ip any any` | Everything else is allowed |

**Order matters.** Each `permit` must come **before** its matching `deny`. If the deny came first, it would match the mail/web traffic and block it before the permit is ever read (remember: first match wins).

**Test from a PC:**
| Test | How | Expected |
|---|---|---|
| Web works | Desktop → **Web Browser** → `192.168.20.201` | Page loads |
| Ping to web server blocked | `ping 192.168.20.201` | Fails |
| Mail works | `telnet 192.168.20.200 25` | `Trying 192.168.20.200 ...Open` (press **Ctrl + ]** to exit) |
| Ping to mail server blocked | `ping 192.168.20.200` | Fails |
| File server still reachable from PCs | `ping 192.168.20.210` | Works |

---

## 10. Save Your Work

On **every** router you changed (R1, R2, R3):
```
copy running-config startup-config
```
Press **Enter** to accept the filename. Without this, a router reload loses your config.

---

## 11. Check Results and Submission

1. In Packet Tracer, click **Check Results** → **Assessment Items** tab.
2. Everything should have green checks (the VTY items may be red if you skipped Task 4; that's allowed).
3. Screenshot it **with your name visible** (e.g., open a Command Prompt or text editor showing your name beside it).
4. On R1, run `show access-lists` (or `show running-config`) and screenshot the **SERVER-ACL** section.

---

## 12. Mistakes I Made and How to Fix Them

### Wrong router
I typed STND-1 on R2 and STND-2 ended up on the ISP router. **Always check the prompt name** (`R1#`, `R2#`, `R3#`, `ISP#`) before pasting.

Fix: delete it on the wrong router, then redo it on the right one.
```
configure terminal
no ip access-list standard STND-1
end
```
If it was already applied, remove that first:
```
interface serial 0/0/0
 no ip access-group STND-1 in
```
For VTY:
```
line vty 0 4
 no access-class STND-2 in
```

### `% Invalid input detected` on a `show` command
You're either in config mode (type `end` or use `do show ...`) or at the `>` prompt (type `enable`).

### Finding which router owns a network
```
show ip interface brief
```
Look for the interface whose IP is in the network you care about (e.g., 192.168.20.1 means the server LAN is on that router).

### Grader says an ACL is "Incorrect" even though it works
The grader compares your ACL to its answer key line by line. Extra lines (like an explicit `deny any`) or a different name/case will fail it. Match the expected entries exactly.

---

## 13. Command Cheat Sheet

```
! Getting in
enable                                  ! go to privileged mode (password: cisco)
configure terminal                      ! go to config mode
end                                     ! back to R#

! Standard named ACL (source only)
ip access-list standard NAME
 deny <network> <wildcard>
 permit any

! Extended named ACL (source + destination + protocol/port)
ip access-list extended NAME
 deny ip <src> <src-wildcard> <dst> <dst-wildcard>
 permit tcp any host <ip> eq <port>
 permit ip any any

! Apply to an interface
interface <name>
 ip access-group NAME in|out

! Apply to VTY (remote login) lines
line vty 0 4
 access-class NAME in

! Verify
show access-lists
show ip interface <name>
show ip interface brief
show running-config

! Undo
no ip access-list standard|extended NAME
no ip access-group NAME in|out

! Save
copy running-config startup-config
```

### Quick rules to remember
- **First match wins.** Order your lines from most specific to least specific.
- **Invisible `deny any` at the end.** Add a permit line if you only want to block some traffic.
- **Standard → near destination. Extended → near source.**
- **One ACL per interface per direction.**
- **Wildcard = 255.255.255.255 − subnet mask.**
- **Check the prompt before you type.**