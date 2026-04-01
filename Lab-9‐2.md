# Lab 9-2 — BGP (Challenge 2)
Quick reference: Foster 202 **OSPF** internally, **BGP** to Vermont → Pacific → Partner / Customer. **Only BTV-Router** uses static default to ISP.
---
## Topology snapshot
| Link | Subnet | Notes |
|------|--------|--------|
| Vermont ↔ Pacific | `192.168.1.0/30` | `.1` Vermont, `.2` Pacific |
| Vermont ↔ BTV | `192.168.2.0/30` | `.1` Vermont, `.2` BTV |
| Pacific ↔ Partner WAN | `192.168.3.0/30` | `.1` Pacific, `.2` Partner |
| Pacific ↔ Customer WAN | `192.168.4.0/30` | `.1` Pacific, `.2` Customer |
| AS | Organization |
|----|----------------|
| 3033 | Foster 202 (BTV) |
| 1010 | Vermont ISP |
| 2054 | Pacific ISP |
| 34908 | Partner |
| 5132 | Customer |
---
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
> **Note:** `Fa0/1` = link to Vermont if that matches your `.pkt`. **Challenge 1** OSPF on `Fa0/0` / serial stays as built in Lab 9-1.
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
> If **`clock rate`** fails on Pacific, set **`clock rate 128000`** on the **DCE** side of the serial link (often Customer).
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
## End hosts (Desktop → IP Configuration)
| Host | Address | Gateway |
|------|---------|---------|
| Data Center station | `172.16.6.2/24` | `172.16.6.1` |
| Customer PC | `10.200.24.2/24` | `10.200.24.1` |
---
## Verification
```text
show ip bgp summary
show ip bgp
show ip route
```
**Lab check:** Customer PC → `ping 172.16.6.2`
---
## Concepts (one-liners)
| Item | Purpose |
|------|---------|
| `ip route 0.0.0.0 0.0.0.0 192.168.2.1` | Default to Vermont (only on BTV per lab) |
| `default-information originate` | Inject default into OSPF for Foster internal routers |
| `neighbor x.x.x.x remote-as` | eBGP peer |
| `redistribute ospf 1 subnets` | Bring OSPF prefixes into BGP (subnets often required in PT) |
| `network … mask …` | Advertise prefix that exists in RIB; use for `172.16.5/6/20` if redistribution misses LANs |
| `neighbor … next-hop-self` | Fix unreachable next-hop for downstream eBGP peers |
---
## Troubleshooting
| Symptom | What to check |
|---------|----------------|
| BGP neighbor down | Ping peer IP; `no shutdown`; correct **remote-as** |
| `network` not in BGP | Prefix + mask must match **`show ip route`** exactly |
| Customer cannot ping `172.16.6.2` | **`show ip bgp`** on BTV: include **`172.16.6.0/24`**; add **`network`** lines; **`next-hop-self`** on Vermont / Pacific |
| Pipe fails in PT | Avoid `\|`; use full **`show ip bgp`** |
