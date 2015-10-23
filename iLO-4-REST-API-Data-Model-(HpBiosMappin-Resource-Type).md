# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpBiosMapping">
"HpBiosMapping" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Mappings">/rest/v1/Systems/{item}/Bios/Mappings</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpBiosMapping" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpBiosMapping" defines the following properties:
</p>
<h3 class="PropertyName">
"AttributeRegistry"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>
<div id="HpBiosMapping:AttributeRegistry" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String</div>
</div>
<div>
<!-- tag5 -->
<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"BiosPciSettingsMappings[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">Contains any CorrelatableIDs that represent this PCI device. The CorrelatableID values can be JSON Pointers or UEFI identifiers.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/CorrelatableID" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String</div>
</div>
<div>
<!-- tag5 -->
<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"BiosPciSettingsMappings[]/Instance"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">The instance number of the parent PCI device for this association set.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/Instance" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer</div>
</div>
<div>
<!-- tag5 -->
<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"BiosPciSettingsMappings[]/Subinstances[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">Contains any CorrelatableIDs that represent this PCI device. The CorrelatableID values can be JSON Pointers or UEFI identifiers.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/Subinstances[]/CorrelatableID" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String</div>
</div>
<div>
<!-- tag5 -->
<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"BiosPciSettingsMappings[]/Subinstances[]/Subinstance"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">The sub-instance number of the child PCI device for this association set.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/Subinstances[]/Subinstance" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer</div>
</div>
<div>
<!-- tag5 -->
<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
</td>
</tr>
</table>
</div>
<div></div>
