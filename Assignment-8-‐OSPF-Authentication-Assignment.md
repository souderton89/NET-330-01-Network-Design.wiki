# Lab 8-2: OSPF Authentication (Tech Journal)

## Goal

Add a password to OSPF on all four routers from the Lab 8-1 network, so routers only share routes with neighbors that know the password.

## Key Ideas in Simple Terms

### Why do we need OSPF authentication?
Without authentication, OSPF trusts any router that shows up. Someone could plug in their own router, start OSPF, and inject fake routes, sending traffic somewhere it shouldn't go.

With authentication, every OSPF message carries a password check. If a router doesn't have the right password, the others ignore it and never become its neighbor.

### What is MD5 authentication?
MD5 is the method we use. The password is never sent across the network in plain text. Instead, each router uses the password to create a "fingerprint" (a hash) of each OSPF message. The neighbor does the same calculation with its own copy of the password. If the fingerprints match, the message is trusted.

### The two pieces you need
1. **Turn authentication on** for area 0. This goes under `router ospf 1`.
2. **Set the password (key)** on each interface that faces another router.

### The rules that matter
- The **password must match on both ends** of a link.
- The **key ID** (the `1` in `message-digest-key 1`) must also match on both ends. Use 1 everywhere to keep it simple.
- Only interfaces that face **other routers** need a key. LAN interfaces that face PCs don't, because there are no OSPF neighbors there.

## Which Interfaces Need a Key

| Router | Router-facing interface(s) | Connects to |
|---|---|---|
| Border-Router1 | G0/0 | Data Center |
| DataCenter-Router3 | G0/0 | East |
| DataCenter-Router3 | G0/1 | West |
| DataCenter-Router3 | G0/2 | Border |
| East-Router2 | G0/0 | Data Center |
| West-Router4 | G0/0 | Data Center |

**Quick trick:** count the cables going to other routers. That's how many keys the router needs.

## Configuration Lines for Each Router

Password used: `Network_design`

### Border-Router1
```
conf t
router ospf 1
 area 0 authentication message-digest
exit
interface gigabitethernet 0/0
 ip ospf message-digest-key 1 md5 Network_design
end
```

### DataCenter-Router3
```
conf t
router ospf 1
 area 0 authentication message-digest
exit
interface gigabitethernet 0/0
 ip ospf message-digest-key 1 md5 Network_design
interface gigabitethernet 0/1
 ip ospf message-digest-key 1 md5 Network_design
interface gigabitethernet 0/2
 ip ospf message-digest-key 1 md5 Network_design
end
```

### East-Router2
```
conf t
router ospf 1
 area 0 authentication message-digest
exit
interface gigabitethernet 0/0
 ip ospf message-digest-key 1 md5 Network_design
end
```

### West-Router4
```
conf t
router ospf 1
 area 0 authentication message-digest
exit
interface gigabitethernet 0/0
 ip ospf message-digest-key 1 md5 Network_design
end
```

### What each line does

| Command | What it does |
|---|---|
| `router ospf 1` | Enters the OSPF settings you made in Lab 8-1 |
| `area 0 authentication message-digest` | Turns on MD5 authentication for area 0 on this router |
| `interface gigabitethernet 0/0` | Goes into the interface facing another router |
| `ip ospf message-digest-key 1 md5 Network_design` | Sets key ID 1, using MD5, with password `Network_design` |

## What Happens While You Configure

This part is normal, not an error:

1. After you turn on `area 0 authentication message-digest`, neighbors **drop to DOWN**. Authentication is on, but there's no password yet, so routers stop trusting each other.
2. When **both ends** of a link have the same key, that neighbor comes back: you'll see `LOADING to FULL, Loading Done`.
3. If only one side has the key, that link stays down until the other side matches.

## Verify It Works

### 1. Check neighbors
On the Data Center (it connects to everyone):
```
show ip ospf neighbor
```
You should see **three neighbors, all FULL**: Border, East, and West. On the other routers you should see one neighbor (the Data Center), FULL.

Since OSPF only forms a neighbor when passwords match, all FULL means authentication is working on every link.

### 2. Check authentication is on
```
show ip ospf interface gigabitethernet 0/0
```
Look for: **"Message digest authentication enabled"**.

### 3. Ping
From East-PC, ping West-PC. It should still work, which proves routing survived adding authentication.

### Reading the neighbor table
- **Neighbor ID** is the neighbor's **router ID**, not the IP on that link. OSPF picks the router ID from the highest interface IP. That's why the Data Center shows up as `10.1.1.33` on every router, even on links where its address is different.
- **Address** is the neighbor's actual IP on that link.
- **DR/BDR** (designated router / backup) is an OSPF role on each link. It doesn't affect this lab.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Neighbor stuck DOWN after adding the key | Password doesn't match the other side | Re-enter the key so both ends are identical |
| Two routers both typed the password wrong but still work | The same typo on both sides still "matches" | Fix it on both, or other links will fail |
| Typed `md5 md5 Network_design` | The second `md5` becomes part of the password | `md5` appears only once: `md5 Network_design` |
| Neighbor DOWN after configuring one side | Other end of the link has no key yet | Add the key on the other router's interface |
| `% Invalid input` on `interface g0/X` | `X` is a placeholder | Use the real port number, like `g0/0` |
| `% Invalid input` on `ip ospf message-digest-key` | You're at `(config)#`, not `(config-if)#` | Enter the interface first |
| `% Invalid input` on `interface gigaethernet 0/0` | Misspelled | `gigabitethernet` or just `g0/0` |

### How to replace a wrong key
```
interface gigabitethernet 0/0
 no ip ospf message-digest-key 1
 ip ospf message-digest-key 1 md5 Network_design
```
The `no` line removes the old key, then the next line adds the correct one.

## Summary

1. On every router: `router ospf 1`, then `area 0 authentication message-digest`.
2. On every **router-facing** interface: `ip ospf message-digest-key 1 md5 <password>`.
3. Same password and same key ID on both ends of each link.
4. Verify with `show ip ospf neighbor` (all FULL) and ping East-PC to West-PC.