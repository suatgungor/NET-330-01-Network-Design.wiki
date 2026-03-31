# TECH Journal Entry - Lab 8-1 (OSPF)

## Student
- **Name:** Suat Gungor
- **Course/Lab:** NET-330 Lab 8-1
- **Topic:** Configuring OSPF in Packet Tracer

## Objective
Configure OSPF for a 4-router enterprise topology so the East PC can successfully communicate with the West PC.

## Addressing Used (`X = 24`)

| Network | Address/Mask | Gateway |
|---|---|---|
| Border-DataCenter | `10.24.1.0/29` | `10.24.1.1` |
| East-DataCenter | `10.24.1.20/30` | `10.24.1.21` |
| DataCenter-West | `10.24.1.32/30` | `10.24.1.33` |
| East LAN | `10.24.20.0/24` | `10.24.20.1` |
| West LAN | `10.24.40.0/24` | `10.24.40.1` |

## Configuration Steps (What I Did)

1. Opened the starter `.pkt` file and saved it with my name.
2. Brought router interfaces up (`no shutdown`) and confirmed links.
3. Assigned router interface IP addresses based on the lab table.
4. Set PC addressing:
   - East PC: `10.24.20.10 /24`, GW `10.24.20.1`
   - West PC: `10.24.40.10 /24`, GW `10.24.40.1`
5. Configured OSPF process `1` on all routers in **Area 0**.
6. Verified OSPF neighbors reached `FULL` state.
7. Verified route tables with `show ip route` on DataCenter, East, and West routers.
8. Verified successful end-to-end ping (East PC -> West PC).
9. Added my name to each router hostname and saved configs.

## OSPF Commands Summary

Configured `router ospf 1` and advertised directly connected networks in `area 0`.

- Border advertised the Border-DataCenter subnet.
- DataCenter advertised all three transit links.
- East advertised transit + East LAN.
- West advertised transit + West LAN.

## Verification (Professor Requirements)

- [x] **Successful ping** from East PC to West PC  
- [x] `show ip route` on **DataCenter Router** (includes East/West LAN via OSPF)  
- [x] `show ip route` on **East Router**  
- [x] `show ip route` on **West Router**

## Brief Explanation (So I Can Repeat This)

OSPF is a link-state routing protocol. Each router advertises its connected networks to neighbors in the same area. After adjacencies form, routers calculate best paths and install learned routes (marked with `O`) into the routing table. Once East and West LAN routes appeared as OSPF routes, inter-LAN ping succeeded.

## Troubleshooting Notes

- If routes are missing, check:
  - interface status (`show ip interface brief`)
  - OSPF neighbors (`show ip ospf neighbor`)
  - OSPF network statements/wildcard masks
- Rebuild OSPF process if needed:
  - `no router ospf 1`
  - recreate with correct `network ... area 0` commands
