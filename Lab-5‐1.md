# Multi-VLAN Campus Network (Packet Tracer)

## Purpose
Design and implement a multi-VLAN campus-style network with subnetting, trunking, inter-VLAN routing via a multilayer core switch, and cross-campus connectivity between East and West segments.

---

## Addressing & Subnet Plan

| VLAN | Name | Hosts | Network | Gateway | Mask |
|------|------|-------|---------|---------|------|
| 100 | FacStaff | 250 | 10.24.10.0 | 10.24.10.1 | /24 |
| 110 | Student | 450 | 10.24.8.0 | 10.24.8.1 | /23 |
| 130 | Lab1 | 35 | 10.24.12.0 | 10.24.12.1 | /26 |
| 140 | Lab2 | 35 | 10.24.12.64 | 10.24.12.65 | /26 |
| 1 | Default | — | — | — | — |

> Subnets chosen by the closest fit to host requirements to minimize wasted address space.

---

## Switch Configuration

### VLAN Creation (Core + Edge)
```cisco
vlan 100
 name FacStaff
vlan 110
 name Student
vlan 130
 name Lab1
vlan 140
 name Lab2
```

### Access Ports (Edge Switches)
```cisco
! FacStaff
interface range fa0/4-12
 switchport mode access
 switchport access vlan 100

! Student
interface range fa0/13-20
 switchport mode access
 switchport access vlan 110

! Lab1 (East) or Lab2 (West)
interface range fa0/21-24
 switchport mode access
 switchport access vlan 130
```

### Trunk Ports (Edge to Core)
```cisco
interface fa0/1
 switchport mode trunk
 switchport trunk allowed vlan 1,100,110,130,140
```

### Trunk Ports (Core to Core)
```cisco
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 1,100,110,130,140
```

---

## Inter-VLAN Routing (East-Core MLS)
```cisco
! Enable Layer 3 routing
ip routing

! SVI interfaces as default gateways
interface vlan 100
 ip address 10.24.10.1 255.255.255.0
 no shutdown

interface vlan 110
 ip address 10.24.8.1 255.255.254.0
 no shutdown

interface vlan 130
 ip address 10.24.12.1 255.255.255.192
 no shutdown

interface vlan 140
 ip address 10.24.12.65 255.255.255.192
 no shutdown
```

---

## Packet Tracer Tips

| Tip | Detail |
|-----|--------|
| VLANs don't propagate | Must create VLANs manually on every switch — they don't sync automatically |
| SVIs won't come up | VLAN must exist AND at least one access port in that VLAN must be active |
| Simulation Mode | Use it to trace packet flow step-by-step when pings fail |
| PT CLI = real IOS | Commands behave like real Cisco hardware — good for practice |
| Save your work | PT can crash — `copy run start` often and save the .pkt file |

---

## Verification Commands

| Command | Purpose |
|---------|---------|
| `show vlan brief` | Confirm VLANs exist and ports are assigned |
| `show interfaces trunk` | Confirm trunk is up and VLANs are in allowed list |
| `show ip interface brief` | Check SVI status — must show `up/up` |
| `show cdp neighbors` | Verify physical connections between devices |
| `ping [ip]` | Test end-to-end connectivity |
| `show run` | View full running configuration |

---

## Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| PCs stuck in VLAN 1 | Ports left on default VLAN | Reassigned with `switchport access vlan X` |
| West side not routing | West-Core missing VLANs | Created VLANs and added to trunk allowed list |
| Student pings failing | Ports assigned to wrong VLAN | Reassigned to VLAN 110 |
| Trunk dropping traffic | VLAN not in allowed list | Updated `switchport trunk allowed vlan` |
| Cross-campus failure | No core-to-core trunk configured | Configured `gi0/1` as trunk between East and West core |

---

## Final Results

| Test | Result |
|------|--------|
| Same VLAN, same side | ✅ Working |
| Same VLAN, cross-campus | ✅ Working |
| Inter-VLAN routing | ✅ Working |
| All PCs ping all PCs | ✅ Working |

> Full end-to-end routing achieved via East-Core MLS acting as the central routing point for all VLANs.

---

## Key Takeaway
VLAN consistency across edge and core switches is critical — a single missing VLAN or wrong port assignment breaks communication even if routing is otherwise correctly configured.