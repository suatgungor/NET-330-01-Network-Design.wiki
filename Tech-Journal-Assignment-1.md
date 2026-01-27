# Tech Journal — Lab 2-1  
**Subnet Design + VLANs + Trunking + Inter-VLAN Routing**

---

## Date  
`01/27/2026`

## Student  
**Suat Gungor**

## Course  
**NET-330 — Switching & Routing**

---

## 1. Objective

Design and implement a multi-VLAN campus-style network with:

- Subnetting from a `/16` block
- VLAN assignments for different user groups
- Trunking between edge and core switches
- Inter-VLAN routing using a multilayer switch
- Cross-campus connectivity between East and West segments

Outcome: full end-to-end routing between all devices across all VLANs.

---

## 2. Addressing & Subnet Design

Assigned network:

10.x.0.0/16 (x = day of birth = 24 → 10.24.0.0/16)


| VLAN | Name       | Hosts | Network          | Gateway         | Mask      |
|------|------------|-------|------------------|-----------------|-----------|
| 100  | FacStaff   | 250   | 10.24.10.0/24    | 10.24.10.1      | /24       |
| 110  | Student    | 450   | 10.24.8.0/23     | 10.24.8.1       | /23       |
| 130  | Lab1       | 35    | 10.24.12.0/26    | 10.24.12.1      | /26       |
| 140  | Lab2       | 35    | 10.24.12.64/26   | 10.24.12.65     | /26       |
| 1    | Default    | —     | —                | —               | —         |

Subnetting chosen using “closest fit” strategy to meet host counts efficiently.

---

## 3. Switch Configuration Summary

### 3.1 VLAN Creation (Edge + Core)

```bash
vlan 100
vlan 110
vlan 130
vlan 140

3.2 Access Ports (Edge Switches)

interface range fa0/4-12
 switchport mode access
 switchport access vlan 100

Additional ranges used for Student and Lab VLANs depending on side (East/West).

3.3 Trunk Links (Edge <-> Core + Core <-> Core)

interface fa0/1
 switchport mode trunk
 switchport trunk allowed vlan 1,100,110,130,140

Core-to-core used Gi0/1 with same VLAN allowances.
<html>
<body>
<!--StartFragment--><h2 data-start="2179" data-end="2215">4. Multilayer Routing (East-Core)</h2>
<p data-start="2217" data-end="2233">Enabled routing:</p>
<pre class="overflow-visible! px-0!" data-start="2235" data-end="2257"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>ip routing
</span></span></code></div></div></pre>
<p data-start="2259" data-end="2275">SVIs configured:</p>
<pre class="overflow-visible! px-0!" data-start="2277" data-end="2519"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>interface vlan 100
 ip address 10.24.10.1 255.255.255.0

interface vlan 110
 ip address 10.24.8.1 255.255.254.0

interface vlan 130
 ip address 10.24.12.1 255.255.255.192

interface vlan 140
 ip address 10.24.12.65 255.255.255.192
</span></span></code></div></div></pre>
<p data-start="2521" data-end="2563">These became default gateways for devices.</p>
<hr data-start="2565" data-end="2568">
<h2 data-start="2570" data-end="2606">5. Verification &amp; Troubleshooting</h2>
<h3 data-start="2608" data-end="2633">5.1 Key Commands Used</h3>
<pre class="overflow-visible! px-0!" data-start="2635" data-end="2732"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>show vlan brief
show interfaces trunk
show cdp neighbors
show ip interface brief
ping
</span></span></code></div></div></pre>
<h3 data-start="2734" data-end="2774">5.2 Issues Encountered + Resolutions</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Issue | Cause | Fix
-- | -- | --
PCs stuck in VLAN 1 | default VLAN access | reassigned to correct VLAN
West side routing failure | VLANs missing on West-Core | created VLANs + trunk allowed
Student pings failed | wrong switchport VLAN | moved to VLAN 110 ports
Trunk not forwarding | VLANs not allowed | updated allowed vlan list
Cross-campus pings failed | missing core-to-core trunk | configured Gi0/1 trunk

</div></div>
<hr data-start="3225" data-end="3228">
<h2 data-start="3230" data-end="3249">6. Final Results</h2>
<p data-start="3251" data-end="3387">✔ Same-VLAN, same-side traffic works<br data-start="3287" data-end="3290">
✔ Same-VLAN, cross-campus works<br data-start="3321" data-end="3324">
✔ Inter-VLAN routing works<br data-start="3350" data-end="3353">
✔ All devices can ping all devices</p>
<p data-start="3389" data-end="3511">The network achieved full end-to-end routing through the East-Core multilayer switch and West-Core pass-through switching.</p>
<hr data-start="3513" data-end="3516">
<h2 data-start="3518" data-end="3549">7. Useful Reference Commands</h2>
<pre class="overflow-visible! px-0!" data-start="3551" data-end="3885"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">enable</span></span><span>
config t

show vlan brief
show interfaces trunk
show cdp neighbors
show ip interface brief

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
</span></span></code></div></div></pre>
<hr data-start="3887" data-end="3890">
<h2 data-start="3892" data-end="3908">8. Reflection</h2>
<p data-start="3910" data-end="3947">This lab reinforced understanding of:</p>
<ul data-start="3949" data-end="4174">
<li data-start="3949" data-end="3984">
<p data-start="3951" data-end="3984">Subnet sizing &amp; host requirements</p>
</li>
<li data-start="3985" data-end="4017">
<p data-start="3987" data-end="4017">VLAN segmentation and security</p>
</li>
<li data-start="4018" data-end="4060">
<p data-start="4020" data-end="4060">Trunking behavior and allowed VLAN lists</p>
</li>
<li data-start="4061" data-end="4092">
<p data-start="4063" data-end="4092">Layer 2 vs Layer 3 boundaries</p>
</li>
<li data-start="4093" data-end="4138">
<p data-start="4095" data-end="4138">Multilayer switching and inter-VLAN routing</p>
</li>
<li data-start="4139" data-end="4174">
<p data-start="4141" data-end="4174">Troubleshooting via show commands</p>
</li>
</ul>
<p data-start="4176" data-end="4337">Biggest lesson: VLAN consistency across core and edge switches is critical — a single missing VLAN or wrong port breaks communication even if routing is correct.</p><!--EndFragment-->
</body>
</html>