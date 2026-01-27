<html>
<body>
<!--StartFragment--><h1 data-start="547" data-end="569"><strong data-start="549" data-end="569">1. Lab Objective</strong></h1>
<p data-start="571" data-end="686">In this lab I designed and configured a multi-VLAN campus-style network using Cisco Packet Tracer. The goal was to:</p>
<ul data-start="688" data-end="944">
<li data-start="688" data-end="735">
<p data-start="690" data-end="735">Subnet a given <code data-start="705" data-end="710">/16</code> address space into VLANs</p>
</li>
<li data-start="736" data-end="782">
<p data-start="738" data-end="782">Configure edge switches for user VLAN access</p>
</li>
<li data-start="783" data-end="833">
<p data-start="785" data-end="833">Configure core switches for trunking and routing</p>
</li>
<li data-start="834" data-end="880">
<p data-start="836" data-end="880">Connect East &amp; West segments of the topology</p>
</li>
<li data-start="881" data-end="944">
<p data-start="883" data-end="944">Verify full end-to-end connectivity across VLANs and switches</p>
</li>
</ul>
<p data-start="946" data-end="1095">The final network allowed devices in different VLANs and physical locations to communicate through a multilayer core switch using inter-VLAN routing.</p>
<hr data-start="1097" data-end="1100">
<h1 data-start="1102" data-end="1128"><strong data-start="1104" data-end="1128">2. Addressing Design</strong></h1>
<p data-start="1130" data-end="1149">Assigned network:</p>
<pre class="overflow-visible! px-0!" data-start="1150" data-end="1206"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-number">10.</span></span><span>x</span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.0</span></span><span>/</span><span><span class="hljs-number">16</span></span><span>  (x = </span><span><span class="hljs-type">birth</span></span><span> </span><span><span class="hljs-variable">day</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-number">24</span></span><span> → </span><span><span class="hljs-number">10.24</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.0</span></span><span>/</span><span><span class="hljs-number">16</span></span><span>)
</span></span></code></div></div></pre>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
VLAN | Name | Hosts | Network | Gateway | Subnet Mask
-- | -- | -- | -- | -- | --
100 | FacStaff | 250 | 10.24.10.0/24 | 10.24.10.1 | /24
110 | Student | 450 | 10.24.8.0/23 | 10.24.8.1 | /23
130 | Lab1 | 35 | 10.24.12.0/26 | 10.24.12.1 | /26
140 | Lab2 | 35 | 10.24.12.64/26 | 10.24.12.65 | /26
1 | Default | — | — | — | —

</div></div>
<hr data-start="3338" data-end="3341">
<h1 data-start="3343" data-end="3365"><strong data-start="3345" data-end="3365">6. Final Results</strong></h1>
<p data-start="3367" data-end="3504">✔ VLAN isolation working<br data-start="3391" data-end="3394">
✔ Inter-VLAN routing working<br data-start="3422" data-end="3425">
✔ East ↔ West connectivity verified<br data-start="3460" data-end="3463">
✔ All devices successfully pinged across:</p>
<ul data-start="3506" data-end="3600">
<li data-start="3506" data-end="3537">
<p data-start="3508" data-end="3537">same VLAN, different switches</p>
</li>
<li data-start="3538" data-end="3566">
<p data-start="3540" data-end="3566">different VLANs, same side</p>
</li>
<li data-start="3567" data-end="3600">
<p data-start="3569" data-end="3600">different VLANs, different side</p>
</li>
</ul>
<p data-start="3602" data-end="3669">Network achieved full end-to-end communication through routed core.</p>
<hr data-start="3671" data-end="3674">
<h1 data-start="3676" data-end="3719"><strong data-start="3678" data-end="3719">7. Commands Learned (Quick Reference)</strong></h1>
<pre class="overflow-visible! px-0!" data-start="3721" data-end="4051"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>enable
config t

show vlan brief
show interfaces trunk
show cdp neighbors
show ip interface brief

vlan </span><span><span class="hljs-attribute">X</span></span><span>
name NAME

interface range fa0/</span><span><span class="hljs-attribute">x</span></span><span>-</span><span><span class="hljs-attribute">y</span></span><span>
 switchport mode access
 switchport access vlan </span><span><span class="hljs-attribute">X</span></span><span>

interface fa0/</span><span><span class="hljs-attribute">x</span></span><span>
 switchport mode trunk
 switchport trunk allowed vlan </span><span><span class="hljs-attribute">X</span></span><span>,</span><span><span class="hljs-attribute">Y</span></span><span>,Z

interface vlan </span><span><span class="hljs-attribute">X</span></span><span>
 ip </span><span><span class="hljs-selector-tag">address</span></span><span> </span><span><span class="hljs-selector-tag">A</span></span><span><span class="hljs-selector-class">.B</span></span><span><span class="hljs-selector-class">.C</span></span><span><span class="hljs-selector-class">.D</span></span><span> </span><span><span class="hljs-attribute">MASK</span></span><span>

ip routing
</span></span></code></div></div></pre>
<hr data-start="4053" data-end="4056">
<h1 data-start="4058" data-end="4077"><strong data-start="4060" data-end="4077">8. Reflection</strong></h1>
<p data-start="4079" data-end="4105">This lab helped reinforce:</p>
<ul data-start="4107" data-end="4260">
<li data-start="4107" data-end="4132">
<p data-start="4109" data-end="4132">practical subnet sizing</p>
</li>
<li data-start="4133" data-end="4158">
<p data-start="4135" data-end="4158">VLAN access vs trunking</p>
</li>
<li data-start="4159" data-end="4186">
<p data-start="4161" data-end="4186">multilayer switch routing</p>
</li>
<li data-start="4187" data-end="4224">
<p data-start="4189" data-end="4224">physical topology vs logical design</p>
</li>
<li data-start="4225" data-end="4260">
<p data-start="4227" data-end="4260">troubleshooting via show commands</p>
</li>
</ul>
<p data-start="4262" data-end="4453">The most important lesson was that VLAN + trunk consistency across all switches is critical, and missing VLANs or wrong ports will break communication even if routing is configured correctly.</p>
<!--EndFragment-->
</body>
</html>