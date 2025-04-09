<html>
<body>
<!--StartFragment--><h3 data-start="373" data-end="414" class=""><strong data-start="380" data-end="414">1. VCN Peering (Local Peering)</strong></h3>
<p data-start="415" data-end="499" class=""><strong data-start="415" data-end="428">Use Case:</strong><br data-start="428" data-end="431">
To connect <strong data-start="442" data-end="477">two VCNs within the same region</strong> and <strong data-start="482" data-end="498">same tenancy</strong>.</p>
<p data-start="501" data-end="520" class=""><strong data-start="501" data-end="518">Service Used:</strong></p>
<ul data-start="521" data-end="554">
<li data-start="521" data-end="554" class="">
<p data-start="523" data-end="554" class=""><strong data-start="523" data-end="554">Local Peering Gateway (LPG)</strong></p>
</li>
</ul>
<p data-start="556" data-end="571" class=""><strong data-start="556" data-end="571">Key Points:</strong></p>
<ul data-start="572" data-end="739">
<li data-start="572" data-end="609" class="">
<p data-start="574" data-end="609" class="">Low-latency, private communication.</p>
</li>
<li data-start="610" data-end="690" class="">
<p data-start="612" data-end="690" class="">Each VCN must have an LPG and a route rule to direct traffic to the other VCN.</p>
</li>
<li data-start="691" data-end="739" class="">
<p data-start="693" data-end="739" class="">Security list or NSG rules must allow traffic.</p>
</li>
</ul>
<hr data-start="741" data-end="744" class="">
<h3 data-start="746" data-end="778" class="">🔹 <strong data-start="753" data-end="778">2. Remote VCN Peering</strong></h3>
<p data-start="779" data-end="857" class=""><strong data-start="779" data-end="792">Use Case:</strong><br data-start="792" data-end="795">
To connect <strong data-start="806" data-end="835">VCNs in different regions</strong> but <strong data-start="840" data-end="856">same tenancy</strong>.</p>
<p data-start="859" data-end="878" class=""><strong data-start="859" data-end="876">Service Used:</strong></p>
<ul data-start="879" data-end="955">
<li data-start="879" data-end="955" class="">
<p data-start="881" data-end="955" class=""><strong data-start="881" data-end="916">Remote Peering Connection (RPC)</strong> with <strong data-start="922" data-end="955">Dynamic Routing Gateway (DRG)</strong></p>
</li>
</ul>
<p data-start="957" data-end="972" class=""><strong data-start="957" data-end="972">Key Points:</strong></p>
<ul data-start="973" data-end="1087">
<li data-start="973" data-end="1012" class="">
<p data-start="975" data-end="1012" class="">Enables cross-region private traffic.</p>
</li>
<li data-start="1013" data-end="1087" class="">
<p data-start="1015" data-end="1087" class="">Requires DRGs in both VCNs and a remote peering connection between them.</p>
</li>
</ul>
<hr data-start="1089" data-end="1092" class="">
<h3 data-start="1094" data-end="1136" class="">🔹 <strong data-start="1101" data-end="1136">3. VCN Peering Across Tenancies</strong></h3>
<p data-start="1137" data-end="1224" class=""><strong data-start="1137" data-end="1150">Use Case:</strong><br data-start="1150" data-end="1153">
To connect <strong data-start="1164" data-end="1195">VCNs in different tenancies</strong> (e.g., B2B, partner access).</p>
<p data-start="1226" data-end="1243" class=""><strong data-start="1226" data-end="1243">Service Used:</strong></p>
<ul data-start="1244" data-end="1372">
<li data-start="1244" data-end="1297" class="">
<p data-start="1246" data-end="1297" class=""><strong data-start="1246" data-end="1273">Local or Remote Peering</strong>, depending on location.</p>
</li>
<li data-start="1298" data-end="1372" class="">
<p data-start="1300" data-end="1372" class=""><strong data-start="1300" data-end="1321">Identity policies</strong> (IAM) must be configured for cross-tenancy access.</p>
</li>
</ul>
<p data-start="1374" data-end="1389" class=""><strong data-start="1374" data-end="1389">Key Points:</strong></p>
<ul data-start="1390" data-end="1484">
<li data-start="1390" data-end="1427" class="">
<p data-start="1392" data-end="1427" class="">More secure and controlled sharing.</p>
</li>
<li data-start="1428" data-end="1484" class="">
<p data-start="1430" data-end="1484" class="">Requires collaboration between tenancy administrators.</p>
</li>
</ul>
<hr data-start="1486" data-end="1489" class="">
<h3 data-start="1491" data-end="1531" class="">🔹 <strong data-start="1498" data-end="1531">4. Hub-and-Spoke Architecture</strong></h3>
<p data-start="1532" data-end="1658" class=""><strong data-start="1532" data-end="1545">Use Case:</strong><br data-start="1545" data-end="1548">
To manage <strong data-start="1558" data-end="1585">multiple VCNs centrally</strong>, often in complex environments with many applications or business units.</p>
<p data-start="1660" data-end="1677" class=""><strong data-start="1660" data-end="1677">Service Used:</strong></p>
<ul data-start="1678" data-end="1784">
<li data-start="1678" data-end="1704" class="">
<p data-start="1680" data-end="1704" class=""><strong data-start="1680" data-end="1704">DRG as a transit hub</strong></p>
</li>
<li data-start="1705" data-end="1737" class="">
<p data-start="1707" data-end="1737" class=""><strong data-start="1707" data-end="1726">VCN attachments</strong> to the DRG</p>
</li>
<li data-start="1738" data-end="1784" class="">
<p data-start="1740" data-end="1784" class=""><strong data-start="1740" data-end="1760">DRG Route Tables</strong> and <strong data-start="1765" data-end="1784">DRG Attachments</strong></p>
</li>
</ul>
<p data-start="1786" data-end="1801" class=""><strong data-start="1786" data-end="1801">Key Points:</strong></p>
<ul data-start="1802" data-end="1935">
<li data-start="1802" data-end="1841" class="">
<p data-start="1804" data-end="1841" class="">Centralizes connectivity and routing.</p>
</li>
<li data-start="1842" data-end="1866" class="">
<p data-start="1844" data-end="1866" class="">Simplifies management.</p>
</li>
<li data-start="1867" data-end="1935" class="">
<p data-start="1869" data-end="1935" class="">Supports inspection, logging, or security appliances between VCNs.</p>
</li>
</ul>
<hr data-start="1937" data-end="1940" class="">
<h3 data-start="1942" data-end="1987" class="">🔹 <strong data-start="1949" data-end="1987">5. VPN or FastConnect Between VCNs</strong></h3>
<p data-start="1988" data-end="2082" class=""><strong data-start="1988" data-end="2001">Use Case:</strong><br data-start="2001" data-end="2004">
Less common, but sometimes used for special security controls or segmentation.</p>
<p data-start="2084" data-end="2101" class=""><strong data-start="2084" data-end="2101">Service Used:</strong></p>
<ul data-start="2102" data-end="2175">
<li data-start="2102" data-end="2136" class="">
<p data-start="2104" data-end="2136" class=""><strong data-start="2104" data-end="2117">IPSec VPN</strong> or <strong data-start="2121" data-end="2136">FastConnect</strong></p>
</li>
<li data-start="2137" data-end="2175" class="">
<p data-start="2139" data-end="2175" class="">Could use on-prem as an intermediary</p>
</li>
</ul>
<p data-start="2177" data-end="2192" class=""><strong data-start="2177" data-end="2192">Key Points:</strong></p>
<ul data-start="2193" data-end="2274">
<li data-start="2193" data-end="2214" class="">
<p data-start="2195" data-end="2214" class="">More complex setup.</p>
</li>
<li data-start="2215" data-end="2274" class="">
<p data-start="2217" data-end="2274" class="">Usually not recommended for intra-region VCN connections.</p>
</li>
</ul>
<hr data-start="2276" data-end="2279" class="">
<h3 data-start="2281" data-end="2301" class="">🔹 Summary Table</h3>
<div class="pointer-events-none relative left-[50%] flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
Scenario | Same Region? | Same Tenancy? | Service Used
-- | -- | -- | --
Local Peering | Yes | Yes | Local Peering Gateway (LPG)
Remote Peering | No | Yes | DRG + Remote Peering
Cross-Tenancy Peering | Yes/No | No | LPG or DRG + IAM Policies
Hub-and-Spoke (Transit Routing) | Yes/No | Yes/No | DRG + Attachments
VPN/FastConnect Between VCNs | Optional | Optional | IPSec VPN / FastConnect

</div></div><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3 data-start="2281" data-end="2301" class="">Summary Table</h3>
<div class="pointer-events-none relative left-[50%] flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
Scenario | Same Region? | Same Tenancy? | Service Used
-- | -- | -- | --
Local Peering | Yes | Yes | Local Peering Gateway (LPG)
Remote Peering | No | Yes | DRG + Remote Peering
Cross-Tenancy Peering | Yes/No | No | LPG or DRG + IAM Policies
Hub-and-Spoke (Transit Routing) | Yes/No | Yes/No | DRG + Attachments
VPN/FastConnect Between VCNs | Optional | Optional | IPSec VPN / FastConnect

</div></div><!--EndFragment-->
</body>
</html>