Tech Journal Entry for Lab 2-1 Subnet Design

<img width="602" height="290" alt="image" src="https://github.com/user-attachments/assets/07034888-5763-452e-a29e-7bc7e2b7177b" />


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>NET-330 — Lab 2-1: Subnet Design &amp; VLAN Configuration</h1>
<p>Tech journal notes for building a school network in Packet Tracer — covers switch/router modes, VLAN creation, port assignment, and trunking.</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#navigating-cisco-modes">Navigating Cisco Modes</a></li>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#creating-vlans">Creating VLANs</a></li>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#assigning-ports-to-a-vlan">Assigning Ports to a VLAN</a></li>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#configuring-trunk-ports">Configuring Trunk Ports</a></li>
<li><a href="https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#verifying-your-work">Verifying Your Work</a></li>
</ul>
<hr>
<h2>Navigating Cisco Modes</h2>

Prompt | Mode | How to Get There
-- | -- | --
Switch> | User EXEC | Default on login
Switch# | Privileged EXEC | enable
Switch(config)# | Global Config | configure terminal
Switch(config-if)# | Interface Config | interface [type][number]
Switch(config-if-range)# | Interface Range Config | interface range [type][x] - [y]
Switch(config-vlan)# | VLAN Config | vlan [number]


<p><strong>Save your config so it survives a reboot:</strong></p>
<pre><code class="language-bash">end
copy running-config startup-config
</code></pre>
<p>Note: <code>copy</code> must be run from privileged EXEC (<code>#</code>), not global config (<code>(config)#</code>).</p></body></html><!--EndFragment-->
</body>
</html># NET-330 — Lab 2-1: Subnet Design & VLAN Configuration

Tech journal notes for building a school network in Packet Tracer — covers switch/router modes, VLAN creation, port assignment, and trunking.

## Table of Contents

- [[Navigating Cisco Modes](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#navigating-cisco-modes)](#navigating-cisco-modes)
- [[Creating VLANs](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#creating-vlans)](#creating-vlans)
- [[Assigning Ports to a VLAN](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#assigning-ports-to-a-vlan)](#assigning-ports-to-a-vlan)
- [[Configuring Trunk Ports](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#configuring-trunk-ports)](#configuring-trunk-ports)
- [[Verifying Your Work](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#verifying-your-work)](#verifying-your-work)

---

## Navigating Cisco Modes

| Prompt | Mode | How to Get There |
|---|---|---|
| `Switch>` | User EXEC | Default on login |
| `Switch#` | Privileged EXEC | `enable` |
| `Switch(config)#` | Global Config | `configure terminal` |
| `Switch(config-if)#` | Interface Config | `interface [type][number]` |
| `Switch(config-if-range)#` | Interface Range Config | `interface range [type][x] - [y]` |
| `Switch(config-vlan)#` | VLAN Config | `vlan [number]` |

The prompt itself tells you what mode you're in — `(config-if-range)` means you're configuring a group of interfaces at once, `(config-vlan)` means you're inside a specific VLAN's settings, and so on.

To back out one level at a time, use `exit`. To jump straight back to privileged EXEC from anywhere, use `end`.

---

## Creating VLANs

```bash
enable
configure terminal
vlan 100
name FacStaff
exit
vlan 110
name Student
exit
```

Repeat `vlan [number]` / `name [name]` / `exit` for each VLAN needed.

**Notes:**
- VLAN 1 exists by default and can't be deleted.
- VLAN names can't contain spaces.
- Creating the VLAN and naming it does **not** assign any ports — that's a separate step.

---

## Assigning Ports to a VLAN

Use `interface range` to configure a group of ports at once instead of doing them one by one.

```bash
interface range fastethernet0/4 - 12
switchport mode access
switchport access vlan 100
exit
```

**Key points:**
- `switchport mode access` sets the port as a regular (non-trunk) port. Run this once per new range.
- `switchport access vlan [number]` assigns that range to the VLAN.
- Starting a **new** `interface range` command automatically moves you out of the previous range — no need to `exit` first, but you do need to re-enter `switchport mode access` and `switchport access vlan` for the new range since it's a different set of ports.
- Skipping `switchport access vlan` for a range leaves those ports on the default VLAN 1 — always double check with `show vlan brief`.

**Example — assigning multiple ranges to different VLANs:**
```bash
interface range fastethernet0/4 - 12
switchport mode access
switchport access vlan 100
exit

interface range fastethernet0/13 - 20
switchport mode access
switchport access vlan 110
exit

interface range fastethernet0/21 - 24
switchport mode access
switchport access vlan 130
exit
```

---

## Configuring Trunk Ports

Trunk ports carry traffic for multiple VLANs — used for switch-to-switch or switch-to-router links, not end devices.

```bash
interface gigabitethernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
exit
```

**Notes:**
- Some switches reject `switchport mode trunk` with the error:
  ```
  Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
  ```
  This means encapsulation must be set manually first — add `switchport trunk encapsulation dot1q` before `switchport mode trunk`.
- `dot1q` (802.1Q) is the standard trunking protocol — use this unless told otherwise.
- By default, a trunk allows all VLANs. To restrict it:
  ```bash
  switchport trunk allowed vlan 100,110,130,140
  ```
- Interface names can be abbreviated (`g0/1` for `gigabitethernet0/1`, `fa0/1` for `fastethernet0/1`).

---

## Verifying Your Work

| Command | What It Shows |
|---|---|
| `show vlan brief` | All VLANs, their names, and which ports belong to each |
| `show interfaces status` | Port status and VLAN membership |
| `show interfaces trunk` | Which ports are trunks and what VLANs they carry |
| `show running-config interface [name]` | Exact config applied to one interface |
| `show ip interface brief` | Lists interfaces by name (Fast/Gigabit) and their IPs |

**Save your config so it survives a reboot:**
```bash
end
copy running-config startup-config
```
Note: `copy` must be run from privileged EXEC (`#`), not global config (`(config)#`).