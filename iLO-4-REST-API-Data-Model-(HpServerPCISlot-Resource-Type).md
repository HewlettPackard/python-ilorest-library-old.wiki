# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpServerPCISlot">
"HpServerPCISlot" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Systems/{item}/PCISlots/{item} ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/PCISlots/{item})

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="HpServerPCISlot" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpServerPCISlot" defines the following properties:
</p>
<h3 class="PropertyName">
"Length"
</h3>
This property is a member of [HpServerPCISlot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerPCISlot-Resource-Type)#hpserverpcislot-resource-type)

<div class="PropertyDescription">PCI slot length</div>
</div>
<div id="HpServerPCISlot:Length" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Short"
"Long"
"Other"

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
"LinkLanes"
</h3>
This property is a member of [HpServerPCISlot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerPCISlot-Resource-Type)#hpserverpcislot-resource-type)
<div class="PropertyDescription">Bandwidth capacity of the slot, measured by the number of PCI Express Lanes present. Also known as the slot width.</div>
</div>
<div id="HpServerPCISlot:LinkLanes" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"8 bit"
"16 bit"
"32 bit"
"64 bit"
"128 bit"
"x1"
"x2"
"x4"
"x8"
"x16"
"x32"
"Other"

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
"Status/EnabledState"
</h3>
This property is a member of [HpServerPCISlot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerPCISlot-Resource-Type)#hpserverpcislot-resource-type)
<div class="PropertyDescription">Specifies whether the slot is enabled or disabled.</div>
</div>
<div id="HpServerPCISlot:Status/EnabledState" class="ExternalDoc">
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
"Status/OperationalStatus[]/Status"
</h3>
This property is a member of [HpServerPCISlot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerPCISlot-Resource-Type)#hpserverpcislot-resource-type)
<div class="PropertyDescription">Current usage status of the slot: InUse or Empty</div>
</div>
<div id="HpServerPCISlot:Status/OperationalStatus[]/Status" class="ExternalDoc">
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
"SupportsHotPlug"
</h3>
This property is a member of [HpServerPCISlot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerPCISlot-Resource-Type)#hpserverpcislot-resource-type)
<div class="PropertyDescription">Specifies whether the slot supports hot-plug devices.</div>
</div>
<div id="HpServerPCISlot:SupportsHotPlug" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
Boolean ('true' or 'false')
</div>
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
"Technology"
</h3>
This property is a member of [HpServerPCISlot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerPCISlot-Resource-Type)#hpserverpcislot-resource-type)
<div class="PropertyDescription">PCI technology</div>
</div>
<div id="HpServerPCISlot:Technology" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"PCIExpressGen3"
"PCIExpressGen2"
"PCIExpress"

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
"UEFIDevicePath"
</h3>
This property is a member of [HpServerPCISlot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerPCISlot-Resource-Type)#hpserverpcislot-resource-type)
<div class="PropertyDescription">Standardized text representation of the UEFI device path, in UTF-8 format</div>
</div>
<div id="HpServerPCISlot:UEFIDevicePath" class="ExternalDoc">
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
<div></div>
