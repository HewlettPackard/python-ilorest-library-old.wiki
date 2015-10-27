# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="Chassis">
"Chassis" Resource Type
</h2>

<h4>
Resource Instances
</h4>

[/rest/v1/Chassis/{item}](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Chassis/{item})

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.


<p>The schema definition for the Chassis resource represents the properties for physical components for any system. This object represents racks, rack mount servers, blades, standalone, modular systems, enclosures, and all other containers. The non-CPU/device-centric parts of the schema are accessed either directly or indirectly through this resource.</p>

<div id="Chassis" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="Chassis">
Chassis resources are members of the Chassis collection at /rest/v1/Chassis. Each
Chassis contains an OEM section with HP-specific properties.
</div>

</div>

<p>
"Chassis" defines the following properties:
</p>

<h3 class="PropertyName">
"AssetTag"
</h3>

This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div id="Chassis:AssetTag" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"AssetTag": "&lt;string-value&gt;"}</div>
<p>
The property "AssetTag" on resource type <a href="#Chassis">Chassis</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"ChassisType"
</h3>

This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">This property indicates the physical form factor type of this resource.</div>
</div>

<div id="Chassis:ChassisType" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:  
"Rack"
"Blade"
"Enclosure"
"StandAlone"
"RackMount"
"Card"
"Cartridge"
"Row"
"Pod"
"Expansion"
"Sidecar"
"Zone"
"Sled"
"Shelf"
"Other"

<p></div>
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
"IndicatorLED"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis indicator LED that is used to identify the chassis. The user can manipulate this LED.</div>
</div>
<div id="Chassis:IndicatorLED" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"Unknown"
"Lit"
"Blinking"
"Off"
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"IndicatorLED": "Lit"}</div>
<p>
The property "IndicatorLED" on resource type <a href="#Chassis">Chassis</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Manufacturer"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis manufacturer.</div>
</div>
<div id="Chassis:Manufacturer" class="ExternalDoc">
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
"Model"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis model number.</div>
</div>
<div id="Chassis:Model" class="ExternalDoc">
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
"Oem/Hp/BayNumber"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The position of the chassis inside an enclosure.</div>
</div>
<div id="Chassis:Oem/Hp/BayNumber" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/BayNumber">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div>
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/BaysConsumedHeight"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The number of enclosure bays this chassis consumes in height.</div>
</div>
<div id="Chassis:Oem/Hp/BaysConsumedHeight" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/BaysConsumedHeight">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div>
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
greater than or equal to 1.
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
"Oem/Hp/BaysConsumedWidth"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The number of enclosure bays this chassis consumes in width.</div>
</div>
<div id="Chassis:Oem/Hp/BaysConsumedWidth" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/BaysConsumedWidth">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div>
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
greater than or equal to 1.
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
"Oem/Hp/Firmware/PlatformDefinitionTable/Current/VersionString"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The version of the Intelligent Platform Abstraction Data.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/PlatformDefinitionTable/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/PowerManagementController/Current/VersionString"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The firmware version of the Power Monitor.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/PowerManagementController/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/Family"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The family type of the Power Monitor hardware.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/Family" class="ExternalDoc">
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
"Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/VersionString"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The firmware version of the Power Monitor boot loader.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/SASProgrammableLogicDevice/Current/VersionString"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The firmware version of the SAS controller.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/SASProgrammableLogicDevice/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/SPSFirmwareVersionData/Current/VersionString"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The SPS FW Version number, aka ME FW Version, AAAA.BBBB.CCCC.DDDD.E</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/SPSFirmwareVersionData/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/SystemProgrammableLogicDevice/Current/VersionString"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The firmware version of the CPLD.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/SystemProgrammableLogicDevice/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Images/Front/extref"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The URI of an external resource.</div>
</div>
<div id="Chassis:Oem/Hp/Images/Front/extref" class="ExternalDoc">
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
"Oem/Hp/Images/Model/extref"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The URI of an external resource.</div>
</div>
<div id="Chassis:Oem/Hp/Images/Model/extref" class="ExternalDoc">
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
"Oem/Hp/Location/GeographicLocation/RackName"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The name of the chassis enclosure.</div>
<div id="Chassis:Oem/Hp/Location/GeographicLocation/RackName" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/GeographicLocation/RackName">
<p>
<em>This property is only available on blade servers.</em>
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
"Oem/Hp/Location/LocationInRack/RackLdsPartNumber"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis rack part number.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsPartNumber" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsPartNumber">
<p>
<em>This property is only available on blade servers.</em>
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
"Oem/Hp/Location/LocationInRack/RackLdsProductDescription"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription"> The chassis rack product description.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsProductDescription" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsProductDescription">
<p>
<em>This property is only available on blade servers.</em>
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
"Oem/Hp/Location/LocationInRack/RackUHeight"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis rack U height.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackUHeight" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackUHeight">
<p>
<em>This property is only available on blade servers.</em>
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/Location/LocationInRack/RackUUID"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis rack UUID.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackUUID" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackUUID">
<p>
<em>This property is only available on blade servers.</em>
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
"Oem/Hp/Location/LocationInRack/TagVersion"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis rack tag version.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/TagVersion" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/TagVersion">
<p>
<em>This property is only available on blade servers.</em>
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/Location/LocationInRack/ULocation"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis rack U location.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/ULocation" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/ULocation">
<p>
<em>This property is only available on blade servers.</em>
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
"Oem/Hp/Location/LocationInRack/UPosition"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis U position in the rack.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/UPosition" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/UPosition">
<p>
<em>This property is only available on blade servers.</em>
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/Location/LocationOfChassis/UUID"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis UUID provided by SMBIOS.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationOfChassis/UUID" class="ExternalDoc">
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
"Oem/Hp/PowerAlertMode/Activated"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The power alert mode activation state.</div>
</div>
<div id="Chassis:Oem/Hp/PowerAlertMode/Activated" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/PowerAlertMode/Activated">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div>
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
"Oem/Hp/PowerAlertMode/AlertPowerWatts"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The power consumption of the system when operating in alert mode.</div>
</div>
<div id="Chassis:Oem/Hp/PowerAlertMode/AlertPowerWatts" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/PowerAlertMode/AlertPowerWatts">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div>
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PartNumber"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis part number.</div>
</div>
<div id="Chassis:PartNumber" class="ExternalDoc">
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
"SKU"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis SKU.</div>
</div>
<div id="Chassis:SKU" class="ExternalDoc">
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
"SerialNumber"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis serial number.</div>
</div>
<div id="Chassis:SerialNumber" class="ExternalDoc">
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
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="Chassis:Status/Health" class="ExternalDoc">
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
"Status/HealthRollUp"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="Chassis:Status/HealthRollUp" class="ExternalDoc">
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
"Status/HealthRollup"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="Chassis:Status/HealthRollup" class="ExternalDoc">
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
"Status/State"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="Chassis:Status/State" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Enabled"
"Disabled"
"Offline"
"InTest"
"Starting"
"Absent"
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
"Version"
</h3>
This property is a member of [Chassis](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type)

<div class="PropertyDescription">The chassis version.</div>
</div>
<div id="Chassis:Version" class="ExternalDoc">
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
<div></div>
