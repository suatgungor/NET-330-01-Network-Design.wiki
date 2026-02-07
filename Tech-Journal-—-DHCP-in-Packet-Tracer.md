### Purpose
This lab focused on configuring a centralized DHCP server in Packet Tracer and using DHCP relay to provide IP address assignment across multiple VLANs.

### DHCP Server Configuration
A generic server was configured and renamed to DHCP-01. DHCP service was enabled under the Services tab. The default serverPool was used for the management network (VLAN 1). The start IP address was adjusted to avoid conflicts with statically assigned infrastructure addresses.

Additional DHCP pools were created for each user VLAN:

- FacStaff (VLAN 100)
- Student (VLAN 110)
- Lab1 (VLAN 130)
- Lab2 (VLAN 140)

Each pool was configured with the correct subnet mask, default gateway, and an appropriate address range based on the subnet table. DNS and TFTP were left set to 0.0.0.0 as instructed.

### DHCP Relay Configuration
Because DHCP requests are broadcasts and cannot cross routing boundaries, DHCP relay was required. The East-Core-Switch acts as the Layer 3 device for the VLANs, so the ip helper-address command was applied to each user VLAN interface (100, 110, 130, and 140) pointing to the DHCP server IP. No helper address was configured on VLAN 1.

### Client Testing and Verification
Clients on VLAN 1 and all user VLANs were switched from static addressing to DHCP. Each device successfully received an IP address from the correct DHCP pool. Connectivity was verified by pinging between VLANs and to the DHCP server.

### Key Commands and Concepts

- DHCP pool creation in Packet Tracer
- Using serverPool for management VLAN
- ip helper-address on VLAN interfaces
- DHCP relay vs local DHCP
- Verifying DHCP with ipconfig and ping tests

### Conclusion
This lab demonstrated how centralized DHCP services can be deployed in a multi-VLAN environment using DHCP relay. Proper subnet planning and correct placement of helper addresses are critical for DHCP to function across routed networks.