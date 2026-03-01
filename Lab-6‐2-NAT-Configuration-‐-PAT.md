# Configuration Steps

- Set NAT interfaces on R1:

FastEthernet0/0 → ip nat inside

Serial0/0/0 → ip nat outside

- Create a NAT pool with one public IP:

```
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```
- Create an access list for internal network:
```
access-list 1 permit 192.168.0.0 0.0.0.255
```
- Enable PAT (overload):
```
ip nat inside source list 1 pool test overload
```
- Configure default route on R1:
```
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```
---
# Verification

After generating traffic by pinging 20.0.0.2 from multiple PCs, I ran:
```
show ip nat translations
```