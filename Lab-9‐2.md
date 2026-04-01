# Lab 9-2 — BGP (Challenge 2)

## BTV-Dist (multilayer switch)
```text
configure terminal
ip routing
end
copy running-config startup-config
```
---
## BTV-Router
**Default + OSPF default into area + BGP + OSPF redistribution**
```text
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
 default-information originate
interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
 redistribute ospf 1 subnets
 network 192.168.2.0 mask 255.255.255.252
 network 172.16.5.0 mask 255.255.255.0
 network 172.16.6.0 mask 255.255.255.0
 network 172.16.20.0 mask 255.255.255.0
end
copy running-config startup-config
```
---
## Vermont ISP (AS 1010)
```text
configure terminal
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
router bgp 1010
 neighbor 192.168.2.2 remote-as 3033
 neighbor 192.168.1.2 remote-as 2054
 neighbor 192.168.1.2 next-hop-self
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
end
copy running-config startup-config
```
---
## Pacific ISP (AS 2054)
```text
configure terminal
interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.252
 no shutdown
interface Serial0/1/0
 ip address 192.168.4.1 255.255.255.252
 clock rate 128000
 no shutdown
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 neighbor 192.168.3.2 next-hop-self
 neighbor 192.168.4.2 next-hop-self
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
end
copy running-config startup-config
```
---
## Partner router (AS 34908)
```text
configure terminal
interface FastEthernet0/0
 ip address 192.168.3.2 255.255.255.252
 no shutdown
interface FastEthernet0/1
 ip address 10.15.6.1 255.255.255.0
 no shutdown
router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 10.15.6.0 mask 255.255.255.0
end
copy running-config startup-config
```
---
## Customer router (AS 5132)
```text
configure terminal
interface FastEthernet0/0
 ip address 10.200.24.1 255.255.255.0
 no shutdown
interface Serial0/1/0
 ip address 192.168.4.2 255.255.255.252
 no shutdown
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 10.200.24.0 mask 255.255.255.0
end
copy running-config startup-config
```
---
## Verification
```text
show ip bgp summary
show ip bgp
show ip route
```
---
## Troubleshooting
| Symptom | What to check |
|---------|----------------|
| BGP neighbor down | Ping peer IP; `no shutdown`; correct **remote-as** |
| `network` not in BGP | Prefix + mask must match **`show ip route`** exactly |
| Customer cannot ping `172.16.6.2` | **`show ip bgp`** on BTV: include **`172.16.6.0/24`**; add **`network`** lines; **`next-hop-self`** on Vermont / Pacific |
| Pipe fails in PT | Avoid `\|`; use full **`show ip bgp`** |
