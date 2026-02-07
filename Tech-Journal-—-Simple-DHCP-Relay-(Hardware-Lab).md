
### Objective
The goal of this lab was to configure a router to act as a DHCP relay, allowing a client on one subnet to receive an IP address from a DHCP server located on a different subnet.

### Network Setup
Two networks were created: Skiff (192.168.1.0/24) and Foster (192.168.3.0/24). An 1841 router connected the two networks using FastEthernet interfaces. The DHCP server was placed on the Skiff network, while the DHCP client (Foster PC) was located on the Foster network.

### Router Configuration
The router interfaces were configured with static IP addresses. FastEthernet0/0 was assigned 192.168.1.1/24 for the Skiff network, and FastEthernet0/1 was assigned 192.168.3.1/24 for the Foster network. The ip helper-address 192.168.1.100 command was applied to the Foster interface to enable DHCP relay.

### DHCP Server Configuration
The DHCP server was configured with a static IP address of 192.168.1.100. Two DHCP pools were created: one for the Skiff subnet and one for the Foster subnet. Each pool defined a gateway, DNS server, and a limited IP address range.

### Verification
The Foster PC successfully obtained an IP address in the 192.168.3.200 range via DHCP. Connectivity was verified by successfully pinging the DHCP server at 192.168.1.100 from the Foster PC.

### Key Commands Used

```
- ip address
- no shutdown
- ip helper-address
- show ip interface brief
- ipconfig
- ping
```

### Conclusion
This lab demonstrated how DHCP relay allows centralized DHCP services across multiple networks by forwarding DHCP requests through a router.