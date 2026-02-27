# Lab 4-1

## Purpose
Build a multi-site enterprise network in Packet Tracer with VLANs for Clinic and Admin groups across West, Central, and East segments. Goal: inter-VLAN routing so a Clinic PC on one edge switch can ping an Admin PC on another.

---

## VLAN Reference Table

| VLAN | Name | Network | Gateway |
|------|------|---------|---------|
| 100 | West Clinic | 192.168.10.0/24 | 192.168.10.1 |
| 110 | West Admin | 192.168.11.0/24 | 192.168.11.1 |
| 200 | Central Clinic | 192.168.20.0/24 | 192.168.20.1 |
| 210 | Central Admin | 192.168.21.0/24 | 192.168.21.1 |
| 300 | East Clinic | 192.168.30.0/24 | 192.168.30.1 |
| 310 | East Admin | 192.168.31.0/24 | 192.168.31.1 |
| 50 | Backbone (future) | 192.168.50.0/24 | — |

---

## MLS (MultiLayer Switch) Configuration
```cisco
hostname West-MLS

! Enable Layer 3 routing
ip routing

! Create VLANs (must use CLI, no GUI)
vlan 100
 name West-Clinic
vlan 110
 name West-Admin

! SVI interfaces act as default gateways for each VLAN
interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown

! Trunk port to edge switch
! NOTE: Must set encapsulation BEFORE trunk mode on MLS or it will error
interface fa0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 100,110

! Save config
copy run start
```

> ⚠️ **Key difference from regular switches:** MLS requires `switchport trunk encapsulation dot1q` before `switchport mode trunk`. Skipping this will throw an error.

---

## Edge Switch Configuration
```cisco
hostname North-West-Wing-SW

! Create VLANs
vlan 100
 name West-Clinic
vlan 110
 name West-Admin

! Access ports - assign to VLANs
interface range fa0/2-5
 switchport mode access
 switchport access vlan 100

interface range fa0/6-10
 switchport mode access
 switchport access vlan 110

! Trunk uplink to MLS
interface fa0/1
 switchport mode trunk
 switchport trunk allowed vlan 100,110

! Save config
copy run start
```

---

## PC Configuration
Set manually (no DHCP in this lab):

| Field | Value |
|-------|-------|
| IP Address | Any available address in the VLAN subnet |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | Matching SVI on MLS (e.g. `192.168.10.1` for VLAN 100) |

---

## Verification Commands

| Command | Purpose |
|---------|---------|
| `show vlan brief` | Confirm VLANs exist and ports are assigned |
| `show interfaces trunk` | Confirm trunk is up and VLANs are allowed |
| `show ip interface brief` | Check SVI status — must show `up/up` |
| `show run` | View full running configuration |
| `do show run` | Same as above, from within config mode |
| `ping [ip]` | Test end-to-end connectivity |

---

## Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| Error setting trunk mode on MLS | Missing encapsulation command | Run `switchport trunk encapsulation dot1q` first |
| SVI not routing traffic | `ip routing` not enabled | Run `ip routing` in global config |
| PC can't ping its gateway | Wrong VLAN on access port | Reassign with `switchport access vlan X` |
| Cross-VLAN ping fails | VLAN not in trunk allowed list | Update `switchport trunk allowed vlan X,Y,Z` |

---

## Saving Configuration
```cisco
copy running-configuration startup-configuration
! shorthand:
copy run start
```

> ⚠️ Cisco applies changes immediately but they are **lost on reboot** unless saved. Always `