# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="Chassis">
"Chassis" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis/{item}">/rest/v1/Chassis/{item}</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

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

<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis user-assigned asset tag.</div>
</div>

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

<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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

<table><tr><td class="EnumValue">
"Rack"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Blade"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Enclosure"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"StandAlone"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"RackMount"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Card"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Cartridge"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Row"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Pod"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Expansion"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Sidecar"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Zone"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Sled"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Shelf"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Other"
</td><td class="EnumDescription"><!-- tag4 --></td></tr></table></div>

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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis indicator LED that is used to identify the chassis. The user can manipulate this LED.</div>
</div>
<div id="Chassis:IndicatorLED" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unknown"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Lit"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Blinking"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Off"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The name of the chassis enclosure.</div>
</div>
<div id="Chassis:Oem/Hp/Location/GeographicLocation/RackName" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/GeographicLocation/RackName">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/RackLdsPartNumber"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack part number.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsPartNumber" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsPartNumber">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/RackLdsProductDescription"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription"> The chassis rack product description.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsProductDescription" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsProductDescription">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/RackUHeight"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack U height.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackUHeight" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackUHeight">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/RackUUID"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack UUID.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackUUID" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackUUID">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/TagVersion"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack tag version.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/TagVersion" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/TagVersion">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/ULocation"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack U location.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/ULocation" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/ULocation">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/UPosition"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis U position in the rack.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/UPosition" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/UPosition">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationOfChassis/UUID"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Warning"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Critical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Warning"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Critical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Warning"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Critical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Offline"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"InTest"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Starting"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Absent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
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
<h2 class="ResourceTypeName" id="Collection">
"Collection" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/AccountService/Accounts">/rest/v1/AccountService/Accounts</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis">/rest/v1/Chassis</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/EventService/EventSubscriptions">/rest/v1/EventService/EventSubscriptions</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers">/rest/v1/Managers</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/EthernetInterfaces">/rest/v1/Managers/{item}/EthernetInterfaces</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/FederationGroups">/rest/v1/Managers/{item}/FederationGroups</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/FederationPeers">/rest/v1/Managers/{item}/FederationPeers</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/LicenseService">/rest/v1/Managers/{item}/LicenseService</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/LogServices">/rest/v1/Managers/{item}/LogServices</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/LogServices/IEL/Entries">/rest/v1/Managers/{item}/LogServices/IEL/Entries</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/VirtualMedia">/rest/v1/Managers/{item}/VirtualMedia</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Registries">/rest/v1/Registries</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Schemas">/rest/v1/Schemas</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/SessionService/Sessions">/rest/v1/SessionService/Sessions</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems">/rest/v1/Systems</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/LogServices">/rest/v1/Systems/{item}/LogServices</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/LogServices/IML/Entries">/rest/v1/Systems/{item}/LogServices/IML/Entries</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Memory">/rest/v1/Systems/{item}/Memory</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/NetworkAdapters">/rest/v1/Systems/{item}/NetworkAdapters</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/PCIDevices">/rest/v1/Systems/{item}/PCIDevices</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/PCISlots">/rest/v1/Systems/{item}/PCISlots</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters">/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="Collection" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"Collection" defines the following properties:
</p>
<h3 class="PropertyName">
"MemberType"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">This property has the type of members in this collection. All of the members of a collection have the same value for their Type property, thus they are all the same kind of resource.</div>
</div>
<div id="Collection:MemberType" class="ExternalDoc">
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
"Members@odata.count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The total number of collection members.</div>
</div>
<div id="Collection:Members@odata.count" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Total"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The total number of collection members.</div>
</div>
<div id="Collection:Total" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/FirstPage/0/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/FirstPage/0/count" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/FirstPage/0/page"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of the first page.</div>
</div>
<div id="Collection:links/FirstPage/0/page" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/FirstPage/1/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/FirstPage/1/count" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/FirstPage/1/start"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The start item index of the first page.</div>
</div>
<div id="Collection:links/FirstPage/1/start" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/LastPage/0/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/LastPage/0/count" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/LastPage/0/page"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of the last page.</div>
</div>
<div id="Collection:links/LastPage/0/page" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/LastPage/1/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/LastPage/1/count" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/LastPage/1/start"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The start item index of the last page.</div>
</div>
<div id="Collection:links/LastPage/1/start" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/Member[]/frag"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">A JSON path fragment to a member of the items array.</div>
</div>
<div id="Collection:links/Member[]/frag" class="ExternalDoc">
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
"links/Member[]/id"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The identifier value of the linked resource.</div>
</div>
<div id="Collection:links/Member[]/id" class="ExternalDoc">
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
"links/NextPage/0/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/NextPage/0/count" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/NextPage/0/page"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of the next page.</div>
</div>
<div id="Collection:links/NextPage/0/page" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/NextPage/1/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of items on the next page.</div>
</div>
<div id="Collection:links/NextPage/1/count" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/NextPage/1/start"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The start value can be used in a query on the URI to get the next page.</div>
</div>
<div id="Collection:links/NextPage/1/start" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/PrevPage/0/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/PrevPage/0/count" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/PrevPage/0/page"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of the previous page.</div>
</div>
<div id="Collection:links/PrevPage/0/page" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/PrevPage/1/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/PrevPage/1/count" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"links/PrevPage/1/start"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The start item index of the previous page.</div>
</div>
<div id="Collection:links/PrevPage/1/start" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<div></div>
