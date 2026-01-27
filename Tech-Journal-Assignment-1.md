# Tech Journal — Lab 2-1  
Subnet Design + VLANs + Trunking + Inter-VLAN Routing

---

## Date  
01/27/2026 *(fill in)*

## Student  
Suat Gungor

## Course  
NET-330 — Switching & Routing

---

## 1. Objective

Design and implement a multi-VLAN campus-style network with:
- Subnetting from a /16 block
- VLAN assignments for different user groups
- Trunking between edge and core switches
- Inter-VLAN routing via multilayer core switch
- Cross-campus connectivity between East and West segments

Outcome: full end-to-end routing between all devices across all VLANs.

---

## 2. Addressing & Subnet Plan

Assigned network:  
`10.24.0.0/16`  (x = birth day = 24)

| VLAN | Name      | Hosts | Network          | Gateway         | Mask |
|------|-----------|-------|------------------|-----------------|------|
| 100  | FacStaff  | 250   | 10.24.10.0/24    | 10.24.10.1      | /24  |
| 110  | Student   | 450   | 10.24.8.0/23     | 10.24.8.1       | /23  |
| 130  | Lab1      | 35    | 10.24.12.0/26    | 10.24.12.1      | /26  |
| 140  | Lab2      | 35    | 10.24.12.64/26   | 10.24.12.65     | /26  |
| 1    | Default   | —     | —                | —               | —    |

Subnetting was chosen based on "closest fit" to host requirements to minimize wasted space.

---

## 3. Switch Configuration Summary

### 3.1 VLAN Creation (Core + Edge)
vlan 100
vlan 110
vlan 130
vlan 140


### 3.2 Access Port Configuration (Edge Switches)
Example pattern used across East/West:
interface range fa0/4-12
switchport mode access
switchport access vlan 100


Student VLAN:
```
interface range fa0/13-20
switchport mode access
switchport access vlan 110
```

Lab VLANs:
```
interface range fa0/21-24
switchport mode access
switchport access vlan 130 (East)
switchport access vlan 140 (West)
```

### 3.3 Trunk Ports (Edge <-> Core + Core <-> Core)
```
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 1,100,110,130,140
```

Core-to-core trunk:

```
interface gi0/1
switchport mode trunk
switchport trunk allowed vlan 1,100,110,130,140
```

---

## 4. Multilayer Routing on East-Core

Enable L3 routing:
ip routing


SVI configuration:
```
interface vlan 100
ip address 10.24.10.1 255.255.255.0
```
```
interface vlan 110
ip address 10.24.8.1 255.255.254.0
```
```
interface vlan 130
ip address 10.24.12.1 255.255.255.192
```
```
interface vlan 140
ip address 10.24.12.65 255.255.255.192
```

Default gateways for PCs matched these SVI interfaces.

---

## 5. Verification & Troubleshooting

### 5.1 Useful Commands
```
show vlan brief
show interfaces trunk
show cdp neighbors
show ip interface brief
ping
```

### 5.2 Issues Encountered + Resolutions

| Issue | Cause | Fix |
|-------|-------|-----|
| PCs stuck in VLAN 1 | default VLAN on ports | changed to correct VLAN |
| West side no routing | West-Core missing VLANs | created VLANs + allowed on trunk |
| Student pings failed | wrong port VLAN | reassigned to VLAN 110 |
| Trunk dropping traffic | VLAN not in allowed list | updated allowed vlans |
| Cross-campus failure | no core-to-core trunk | configured Gi0/1 trunk |

---

## 6. Final Results

- Same VLAN, same side: working
- Same VLAN, cross-campus: working
- Inter-VLAN routing: working
- All PCs can ping all PCs

Network achieved full end-to-end routing via East-Core.

---

## 7. Reference Command List
```
enable
config t

vlan X
name NAME

interface range fa0/x-y
switchport mode access
switchport access vlan X

interface fa0/x
switchport mode trunk
switchport trunk allowed vlan X,Y,Z

interface vlan X
ip address A.B.C.D MASK

ip routing

show vlan brief
show interfaces trunk
show ip interface brief
show cdp neighbors
```

---

## 8. Reflection

This lab reinforced:
- VLAN segmentation
- trunking behavior + allowed VLAN lists
- subnetting based on host counts
- multilayer switching + inter-VLAN routing
- using "show" commands to troubleshoot L2/L3 separation

Biggest takeaway: VLAN consistency across edge and core switches is critical — a single missing VLAN or wrong port breaks communication even if routing is correct.

---

## End of Entry