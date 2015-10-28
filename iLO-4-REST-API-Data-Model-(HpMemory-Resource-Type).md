# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpMemory">
"HpMemory" Resource Type
</h2>

<h4>
Resource Instances
</h4>

[/rest/v1/Systems/{item}/Memory/{item} ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/Memory/{item})

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<p>The schema definition for the properties of Memory DIMMs.</p>

<div id="HpMemory" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"HpMemory" defines the following properties:
</p>

<h3 class="PropertyName">
"AssetTag"
</h3>

This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The asset tag for this memory device.</div>
</div>

<div id="HpMemory:AssetTag" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>

<h3 class="PropertyName">
"BankLocator"
</h3>

This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">Identifies the physically labeled bank, where the memory device is located.</div>
</div>

<div id="HpMemory:BankLocator" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>

<h3 class="PropertyName">
"DIMMStatus"
</h3>

This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">Specifies memory module status and whether the module in use.</div>
</div>

<div id="HpMemory:DIMMStatus" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"Unknown"
"Other"
"NotPresent"
"PresentUnused"
"GoodInUse"
"AddedButUnused"
"UpgradedButUnused"
"ExpectedButMissing"
"DoesNotMatch"
"NotSupported"
"ConfigurationError"
"Degraded"
"PresentSpare"
"GoodPartiallyInUse"

<p></div>
<div>
<!-- tag5 -->
<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"DIMMTechnology"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The memory module technology type.</div>
</div>
<div id="HpMemory:DIMMTechnology" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"BurstEDO"
"FastPage"
"Synchronous"
"EDO"
"LRDIMM"
"RDRAM"
"RDIMM"
"UDIMM"
"NVDIMM"
"RNVDIMM"
"LRNVDIMM"
</code></pre>
<p></div>
<div>
<!-- tag5 -->
<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"DIMMType"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The type of memory DIMM used in this system.</div>
</div>
<div id="HpMemory:DIMMType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"DDR"
"DDR2"
"DDR3"
"DDR4"
"FBD2"
"LPDD3"
"LPDDR"
"LPDDR2"
"LPDDR4"

<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"DataWidth"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The data width, in bits, of this memory device. A Data Width value of 0 and a Total Width value of 8 indicates that the device is being used solely to provide 8 error-correction bits. If the width is unknown, the field is set to null.</div>
</div>
<div id="HpMemory:DataWidth" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"ErrorCorrection"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The error correction used for this DIMM. If the value is null, the error correction is unknown.</div>
</div>
<div id="HpMemory:ErrorCorrection" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"None"
"Parity"
"SingleBitECC"
"MultiBitECC"
"CRC"

<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"HPMemoryType"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">Indicates whether or not HP SmartMemory is present.</div>
</div>
<div id="HpMemory:HPMemoryType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"HPSmartMemory"
"HPStandard"
"Unknown"

<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Manufacturer"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">Identifies the manufacturer of this memory device.</div>
</div>
<div id="HpMemory:Manufacturer" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"MaximumFrequencyMHz"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">Identifies the maximum, capable speed of the device in megahertz (MHz). If the value is null, the speed is unknown.</div>
</div>
<div id="HpMemory:MaximumFrequencyMHz" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"MinimumVoltageVoltsX10"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The minimum DIMM voltage multiplied by 10, for example, 1.2v = 12.</div>
</div>
<div id="HpMemory:MinimumVoltageVoltsX10" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
greater than or equal to 0.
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PartNumber"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The part number for this memory device.</div>
</div>
<div id="HpMemory:PartNumber" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Rank"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">Specifies the DIMM rank. A value of null indicates the rank is unknown.</div>
</div>
<div id="HpMemory:Rank" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SerialNumber"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The serial number for this memory device.</div>
</div>
<div id="HpMemory:SerialNumber" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SizeMB"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The size of the memory device in megabytes.</div>
</div>
<div id="HpMemory:SizeMB" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SocketLocator"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">Identifies the physically labeled socket or board position, where the memory device is located.</div>
</div>
<div id="HpMemory:SocketLocator" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Status/Health"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="HpMemory:Status/Health" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"OK"
"Warning"
"Critical"

<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Status/HealthRollUp"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpMemory:Status/HealthRollUp" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"OK"
"Warning"
"Critical"

<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Status/HealthRollup"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpMemory:Status/HealthRollup" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>

"OK"
"Warning"
"Critical"

<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div></p>
<h3 class="PropertyName">
"Status/State"
</h3>

This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>

<div id="HpMemory:Status/State" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"Enabled"
"Disabled"
"Offline"
"InTest"
"Starting"
"Absent"

<p></div>
<div>
<!-- tag5 -->
<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"TotalWidth"
</h3>
This property is a member of [HpMemory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type)

<div class="PropertyDescription">The total width, in bits, of this memory device, including any check or error-correction bits. If there are no error-correction bits, this value should be equal to Data Width. If the width is unknown, the field is set to null.</div>
</div>
<div id="HpMemory:TotalWidth" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<div></div>
