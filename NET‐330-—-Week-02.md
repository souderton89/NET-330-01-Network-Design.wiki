<img width="415" height="739" alt="643697567-e39e5132-91d3-4d0d-a08b-cc411dd67791" src="https://github.com/user-attachments/assets/5ec6d87a-9020-417b-ae3a-a09648d06355" />
<img width="387" height="516" alt="643695216-a32c1c61-c101-47e5-a23e-f46076c464cd" src="https://github.com/user-attachments/assets/279d8f03-10d2-4a21-84ac-dec0b2fa48b5" />









# Router Configuration Guide (Serial Connection)

A quick reference for configuring and resetting two FastEthernet interfaces on a Cisco router using Packet Tracer or real CLI.

## Table of Contents

- [[Configuring the Router](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#configuring-the-router)](#configuring-the-router)
  - [[1. Enter Config Mode](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#1-enter-config-mode)](#1-enter-config-mode)
  - [[2. Configure Interface 0/0](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#2-configure-interface-00)](#2-configure-interface-00)
  - [[3. Configure Interface 0/1](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#3-configure-interface-01)](#3-configure-interface-01)
  - [[4. Save and Exit](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#4-save-and-exit)](#4-save-and-exit)
  - [[5. Verify the Connection](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#5-verify-the-connection)](#5-verify-the-connection)
- [[Resetting the Router](https://claude.ai/chat/66d62306-168f-45f7-a331-e1b996276890#resetting-the-router)](#resetting-the-router)

---

## Configuring the Router

### 1. Enter Config Mode

```bash
enable
configure terminal
```

Puts the router into privileged mode so you can make changes.

### 2. Configure Interface 0/0

```bash
interface FastEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
```

Assigns an IP address to the interface and enables it.

### 3. Configure Interface 0/1

```bash
interface FastEthernet 0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
```

Same process, different interface and subnet.

### 4. Save and Exit

```bash
end
```

### 5. Verify the Connection

Check interface status:

```bash
show interfaces
```

Test connectivity:

```bash
ping 192.168.1.2
ping 192.168.2.2
```

---

## Resetting the Router

Use these steps to remove the configuration and return interfaces to their default state.

### 1. Enter Config Mode

```bash
enable
configure terminal
```

### 2. Unconfigure Interface 0/0

```bash
interface FastEthernet 0/0
no ip address
shutdown
exit
```

### 3. Unconfigure Interface 0/1

```bash
interface FastEthernet 0/1
no ip address
shutdown
exit
```

### 4. Save and Exit

```bash
end
```