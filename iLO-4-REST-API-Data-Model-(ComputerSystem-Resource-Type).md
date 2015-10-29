# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="ComputerSystem">
"ComputerSystem" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Systems/{item} ](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#/rest/v1/Systems/%7Bitem%7D)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.


<p>The schema definition of a computer system and its properties. A computer system represents a physical or virtual machine and the local resources, such as memory, CPU, and other devices that can be accessed from that machine.</p>
<div id="ComputerSystem" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="ComputerSystem">
ComputerSystem resources are members of the Systems collection at /rest/v1/Systems.
Each ComputerSystem contains an OEM section with HP-specific properties. Because
resource types are used in multiple implementations, not all instances of the ComputerSystem
type will contain all the properties listed below.
</div>
</div>
<p>
"ComputerSystem" defines the following properties:
</p>
<h3 class="PropertyName">
"AssetTag"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)

<div class="PropertyDescription">A user-definable tag that is used to track this system for inventory or other client purposes.</div>
</div>
<div id="ComputerSystem:AssetTag" class="ExternalDoc">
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
The property "AssetTag" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"BIOSPOSTCode"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The BIOS Power on Self Test code from the last system boot.</div>
</div>
<div id="ComputerSystem:BIOSPOSTCode" class="ExternalDoc">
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
"Bios/Current/VersionString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This string represents the version of the firmware image.</div>
</div>
<div id="ComputerSystem:Bios/Current/VersionString" class="ExternalDoc">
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
"BiosVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The version of the system BIOS or primary system firmware.</div>
</div>
<div id="ComputerSystem:BiosVersion" class="ExternalDoc">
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
"Boot/BootSourceOverrideEnabled"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">BootSourceOverrideTarget must be specified before BootSourceOverrideEnabled can be used.</div>
</div>
<div id="ComputerSystem:Boot/BootSourceOverrideEnabled" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Disabled"
"Once"
"Continuous"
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
<div class="Code">{"Boot": {"BootSourceOverrideEnabled": "Once"}}</div>
<p>
The property "Boot/BootSourceOverrideEnabled" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Boot/BootSourceOverrideTarget"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The current boot source to be used at next boot instead of the normal boot device, if BootSourceOverrideEnabled is not Disabled.</div>
</div>
<div id="ComputerSystem:Boot/BootSourceOverrideTarget" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"None"
"Pxe"
"Floppy"
"Cd"
"Usb"
"Hdd"
"BiosSetup"
"Utilities"
"Diags"
"UefiShell"
"UefiTarget"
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
<div class="Code">{"Boot": {"BootSourceOverrideTarget": "Hdd"}}</div>
<p>
The property "Boot/BootSourceOverrideTarget" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Boot/UefiTargetBootSourceOverride"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The UEFI device path of the device to boot from when BootSourceOverrideTarget is UefiTarget.</div>
</div>
<div id="ComputerSystem:Boot/UefiTargetBootSourceOverride" class="ExternalDoc">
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
<div class="Code">{"Boot": {"UefiTargetBootSourceOverride": "&lt;string-value&gt;"}}</div>
<p>
The property "Boot/UefiTargetBootSourceOverride" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"HostCorrelation/HostFQDN"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription"/>
</div>
<div id="ComputerSystem:HostCorrelation/HostFQDN" class="ExternalDoc">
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
"HostCorrelation/HostName"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription"/>
</div>
<div id="ComputerSystem:HostCorrelation/HostName" class="ExternalDoc">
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
"HostName"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The DNS Host Name, without any domain information</div>
</div>
<div id="ComputerSystem:HostName" class="ExternalDoc">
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
"IndicatorLED"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The state of the indicator LED.</div>
</div>
<div id="ComputerSystem:IndicatorLED" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Unknown"
"Lit"
"Blinking"
"Off"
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
The property "IndicatorLED" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Manufacturer"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The manufacturer or OEM of this system.</div>
</div>
<div id="ComputerSystem:Manufacturer" class="ExternalDoc">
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
"Memory/Status/Health"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:Memory/Status/Health" class="ExternalDoc">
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
"Memory/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Memory/Status/HealthRollUp" class="ExternalDoc">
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
"Memory/Status/HealthRollup"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Memory/Status/HealthRollup" class="ExternalDoc">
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
"Memory/Status/State"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:Memory/Status/State" class="ExternalDoc">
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
"Memory/TotalSystemMemoryGB"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The total amount of memory (GB) in the system.</div>
</div>
<div id="ComputerSystem:Memory/TotalSystemMemoryGB" class="ExternalDoc">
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
"MemorySummary/Status/Health"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:MemorySummary/Status/Health" class="ExternalDoc">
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
"MemorySummary/Status/HealthRollUp"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:MemorySummary/Status/HealthRollUp" class="ExternalDoc">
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
"MemorySummary/Status/HealthRollup"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:MemorySummary/Status/HealthRollup" class="ExternalDoc">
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
"MemorySummary/Status/State"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:MemorySummary/Status/State" class="ExternalDoc">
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
"MemorySummary/TotalSystemMemoryGiB"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This is the total amount of memory in the system measured in GiB.</div>
</div>
<div id="ComputerSystem:MemorySummary/TotalSystemMemoryGiB" class="ExternalDoc">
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
"Model"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The model information that the manufacturer uses to refer to this system.</div>
</div>
<div id="ComputerSystem:Model" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Condition"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Condition of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Condition" class="ExternalDoc">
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
"Oem/Hp/Battery[]/ErrorCode"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Error Code of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/ErrorCode" class="ExternalDoc">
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
"Oem/Hp/Battery[]/FirmwareVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Firmware Version of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/FirmwareVersion" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Index"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Index of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Index" class="ExternalDoc">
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
"Oem/Hp/Battery[]/MaxCapWatts"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Maximum Capacity of battery in watts.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/MaxCapWatts" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Model"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Model of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Model" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Present"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Presence of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Present" class="ExternalDoc">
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
"Oem/Hp/Battery[]/ProductName"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Product Name of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/ProductName" class="ExternalDoc">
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
"Oem/Hp/Battery[]/SerialNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Serial Number of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/SerialNumber" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Spare"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Spare of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Spare" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/BuildNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/BuildNumberString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/Date"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/Date" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/DebugBuild"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/Family"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/Family" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/MajorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/MinorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/Time"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/Time" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/VersionString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/VersionString" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/BuildNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/BuildNumberString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/Date"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/Date" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/DebugBuild"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/Family"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/Family" class="ExternalDoc">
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
</div></p>

<h3 class="PropertyName">
"Oem/Hp/Bios/Bootblock/MajorVersion"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The major version of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/MinorVersion"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/Time"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build time of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/Time" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/VersionString"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/VersionString" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/BuildNumber"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build number of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/BuildNumberString"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/Date"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build date of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/Date" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/DebugBuild"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/Family"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The family of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/Family" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/MajorVersion"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The major version of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/MinorVersion"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/Time"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build time of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/Time" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/VersionString"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Bios/UefiClass"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The UEFI BIOS Class value defined in the UEFI specification.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/UefiClass" class="ExternalDoc">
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
"Oem/Hp/DeviceDiscoveryComplete/AMSDeviceDiscovery"
</h3>

This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This property indicates the current AMS Device Discovery Status.</div>
</div>

<div id="ComputerSystem:Oem/Hp/DeviceDiscoveryComplete/AMSDeviceDiscovery" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"Busy"
"Complete"
"NoAMS"
"Initial"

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
"Oem/Hp/DeviceDiscoveryComplete/DeviceDiscovery"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This property indicates the current device discovery status of devices that are not Smart Array or AMS related.</div>
</div>
<div id="ComputerSystem:Oem/Hp/DeviceDiscoveryComplete/DeviceDiscovery" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Busy"
"vAuxDeviceDiscoveryComplete"
"vMainDeviceDiscoveryComplete"
"DataIncomplete"
"Initial"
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
"Oem/Hp/DeviceDiscoveryComplete/SmartArrayDiscovery"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This property indicates the current Smart Array Storage Device Discovery Status</div>
</div>
<div id="ComputerSystem:Oem/Hp/DeviceDiscoveryComplete/SmartArrayDiscovery" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Busy"
"PendingSoftwareRAID"
"Complete"
"Initial"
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
"Oem/Hp/EndOfPostDelaySeconds"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Supported on UEFI based systems only. The number of seconds to delay before finalizing POST with the Mode action (e.g. delay before shutdown).</div>
</div>
<div id="ComputerSystem:Oem/Hp/EndOfPostDelaySeconds" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"EndOfPostDelaySeconds": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/EndOfPostDelaySeconds" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IntelligentProvisioningIndex"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription"> Index in the Firmware Version Table for Intelligent Provisioning.</div>
</div>
<div id="ComputerSystem:Oem/Hp/IntelligentProvisioningIndex" class="ExternalDoc">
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
"Oem/Hp/IntelligentProvisioningLocation"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription"> Location string of Intelligent Provisioning in Firmware Version Table.</div>
</div>
<div id="ComputerSystem:Oem/Hp/IntelligentProvisioningLocation" class="ExternalDoc">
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
"Oem/Hp/IntelligentProvisioningVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription"> Intelligent Provisioning Version.</div>
</div>
<div id="ComputerSystem:Oem/Hp/IntelligentProvisioningVersion" class="ExternalDoc">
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
"Oem/Hp/PostMode"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Supported on UEFI based systems only. The manner in which the system will operate durring and at completion of POST.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PostMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Normal"
"PostToShutdown"
"PostToReboot"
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
<div class="Code">{"Oem": {"Hp": {"PostMode": "PostToShutdown"}}}</div>
<p>
The property "Oem/Hp/PostMode" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/PostState"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The current state of system POST.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PostState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Unknown"
"Reset"
"PowerOff"
"InPost"
"InPostDiscoveryComplete"
"FinishedPost"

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
"Oem/Hp/PowerAllocationLimit"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The total amount of power allocated to the system.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PowerAllocationLimit" class="ExternalDoc">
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
"Oem/Hp/PowerAutoOn"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Auto Power-On mode defines what occurs when the AC power is applied to the system.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PowerAutoOn" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"RemainOff"
"PowerOn"
"Restore"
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
</td>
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
<div class="Code">{"Oem": {"Hp": {"PowerAutoOn": "PowerOn"}}}</div>
<p>
The property "Oem/Hp/PowerAutoOn" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/PowerOnDelay"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The PowerAutoOn policy delay that can also be found in the HpBios::PowerOnDelay object. Will be null if PowerAutoOn is set to RemainOff.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PowerOnDelay" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Minimum"
"15Sec"
"30Sec"
"45Sec"
"60Sec"
"RandomUpTo120Sec"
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
<div class="Code">{"Oem": {"Hp": {"PowerOnDelay": "45Sec"}}}</div>
<p>
The property "Oem/Hp/PowerOnDelay" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/PowerRegulatorMode"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">HP Power Regulator mode.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PowerRegulatorMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"OSControl"
"Dynamic"
"Max"
"Min"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/ServerSignature"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription"> The CRC32 of: All Device Signatures combined together, Blade Slot Location in Enclosure, Enclosure UUID, and OneView Domain IP Address</div>
</div>
<div id="ComputerSystem:Oem/Hp/ServerSignature" class="ExternalDoc">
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
"Oem/Hp/ServerSignatureStatus"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The current state of Server Signature.</div>
</div>
<div id="ComputerSystem:Oem/Hp/ServerSignatureStatus" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Initial"
"Busy"
"Invalid"
"Complete"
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumberString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/Date"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/DebugBuild"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/Family"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/MajorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/MinorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/Time"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/VersionString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumberString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Date"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/DebugBuild"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Family"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MajorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MinorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Time"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/VersionString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumberString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/Date"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/DebugBuild"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/Family"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/MajorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/MinorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/Time"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/VersionString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumberString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/Date"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/DebugBuild"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/Family"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/MajorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/MinorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/Time"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/VersionString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumberString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Date"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/DebugBuild"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Family"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MajorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MinorVersion"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Time"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/VersionString"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/ModuleType"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This property indicates the type of TPM or TM.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/ModuleType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Unspecified"
"TPM1.2"
"TPM2.0"
"TM1.0"
"Unknown"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/TrustedModules[]/Status"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This property indicates the TPM or TM status.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/Status" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"NotPresent"
"PresentEnabled"
"PresentDisabled"
"Unknown"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/VirtualProfile"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The current state of the systems virtual profile. This profile is the one that, when the server is rebooted, will set the Virtual properties. Intent is to use this state to determine whether the server needs to be rebooted so these values are set. Additional informaiton about the profile will be considered later.</div>
</div>
<div id="ComputerSystem:Oem/Hp/VirtualProfile" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Active"
"Busy"
"Inactive"
"Unknown"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/VirtualUUID"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Used in conjunction with the UUID (Logical) value.</div>
</div>
<div id="ComputerSystem:Oem/Hp/VirtualUUID" class="ExternalDoc">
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
"PartNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The manufacturer's system part number.</div>
</div>
<div id="ComputerSystem:PartNumber" class="ExternalDoc">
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
"Power"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The current power state of the system.</div>
</div>
<div id="ComputerSystem:Power" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"On"
"Off"
"Unknown"
"Reset"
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
"PowerState"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This is the current power state of the system</div>
</div>
<div id="ComputerSystem:PowerState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"On"
"Off"
"Unknown"
"Reset"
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
"ProcessorSummary/Count"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The number of processors in the system.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Count" class="ExternalDoc">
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
"ProcessorSummary/Model"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The processor model for the primary or majority of processors in this system.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Model" class="ExternalDoc">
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
"ProcessorSummary/Status/Health"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Status/Health" class="ExternalDoc">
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
"ProcessorSummary/Status/HealthRollUp"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Status/HealthRollUp" class="ExternalDoc">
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
"ProcessorSummary/Status/HealthRollup"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Status/HealthRollup" class="ExternalDoc">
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
"ProcessorSummary/Status/State"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Status/State" class="ExternalDoc">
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
"Processors/Count"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The number of processors in the system.</div>
</div>
<div id="ComputerSystem:Processors/Count" class="ExternalDoc">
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
"Processors/ProcessorFamily"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The processor family for the processors in the system.</div>
</div>
<div id="ComputerSystem:Processors/ProcessorFamily" class="ExternalDoc">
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
"Processors/Status/Health"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:Processors/Status/Health" class="ExternalDoc">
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
"Processors/Status/HealthRollUp"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Processors/Status/HealthRollUp" class="ExternalDoc">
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
"Processors/Status/HealthRollup"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Processors/Status/HealthRollup" class="ExternalDoc">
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
"Processors/Status/State"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:Processors/Status/State" class="ExternalDoc">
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
"SKU"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">SKU for this system.</div>
</div>
<div id="ComputerSystem:SKU" class="ExternalDoc">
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
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The system serial number.</div>
</div>
<div id="ComputerSystem:SerialNumber" class="ExternalDoc">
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
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:Status/Health" class="ExternalDoc">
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
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:Status/State" class="ExternalDoc">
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
"SystemType"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The type of computer system that this resource represents.</div>
</div>
<div id="ComputerSystem:SystemType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Physical"
"Virtual"
"OS"
"PhysicallyPartitioned"
"VirtuallyPartitioned"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"UUID"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The universal unique identifier for this system.</div>
</div>
<div id="ComputerSystem:UUID" class="ExternalDoc">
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
"Version"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The manufacturer's system version.</div>
</div>
<div id="ComputerSystem:Version" class="ExternalDoc">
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
"VirtualSerialNumber"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The system virtual serial number.</div>
</div>
<div id="ComputerSystem:VirtualSerialNumber" class="ExternalDoc">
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
<h3 id="ComputerSystem:Reset" class="PropertyName">
POST Action "Reset"
</h3>
<div class="PropertyDescription"/>
<div id="ComputerSystem:Reset" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ComputerSystem:Reset">
<p class="style1">
Resets the computer system using one of the listed methods below:
</p>
</div>
</div>
<h4 class="PropertyName">
Parameter "ResetType"
</h4>
<p>
"ResetType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"On"
</td>
</tr>
<tr>
<td class="EnumValue">
"ForceOff"
</td>
</tr>
<tr>
<td class="EnumValue">
"ForceRestart"
</td>
</tr>
<tr>
<td class="EnumValue">
"Nmi"
</td>
</tr>
<tr>
<td class="EnumValue">
"PushPowerButton"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "Reset", 
"ResetType": "On"}
</div>
<h3 id="ComputerSystem:PowerButton" class="PropertyName">
POST Action "PowerButton"
</h3>
<div class="PropertyDescription">The Action to be performed.</div>
<div id="ComputerSystem:PowerButton" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ComputerSystem:PowerButton">
<p class="style1">
Simulates pressing the power button. The PushType parameter simulates a quick button press or a press and hold operation.
</p>
</div>
</div>
<h4 class="PropertyName">
Parameter "PushType"
</h4>
<p>
"PushType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"Press"
</td>
</tr>
<tr>
<td class="EnumValue">
"PressAndHold"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "Target"
</h4>
<p>
"Target" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"/Oem/Hp"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "PowerButton", 
"PushType": "Press", 
"Target": "/Oem/Hp"}
</div>
<h3 id="ComputerSystem:SystemReset" class="PropertyName">
POST Action "SystemReset"
</h3>
<div class="PropertyDescription">The Action to be performed.</div>
<div id="ComputerSystem:SystemReset" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ComputerSystem:SystemReset">
<p class="style1">
Resets the computer system using a cold boot operation.
</p>
</div>
</div>
<h4 class="PropertyName">
Parameter "ResetType"
</h4>
<p>
"ResetType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"ColdBoot"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "Target"
</h4>
<p>
"Target" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"/Oem/Hp"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "SystemReset", 
"ResetType": "ColdBoot", 
"Target": "/Oem/Hp"}
</div>
<h3 id="ComputerSystem:ServerSigRecompute" class="PropertyName">
POST Action "ServerSigRecompute"
</h3>
<div class="PropertyDescription">The Action to be performed.</div>
<div id="ComputerSystem:ServerSigRecompute" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ComputerSystem:ServerSigRecompute">
<p class="style1">
Causes iLO 4 to recalculate the signature of the computer's configuration. This affects the "ServerSignature" and "ServerSignatureStatus" properties.
</p>
</div>
</div>
<h4 class="PropertyName">
Parameter "Target"
</h4>
<p>
"Target" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"/Oem/Hp"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "ServerSigRecompute", 
"Target": "/Oem/Hp"}
</div>
<h2 class="ResourceTypeName" id="EthernetNetworkInterface">
"EthernetNetworkInterface" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/EthernetInterfaces/{item}">/rest/v1/Managers/{item}/EthernetInterfaces/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>The schema definition of a simple Ethernet NIC resource.</p>
<div id="EthernetNetworkInterface" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"EthernetNetworkInterface" defines the following properties:
</p>
<h3 class="PropertyName">
"Autosense"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The autosense speed/duplex enabled or disabled. Autosense can only be disabled if the SpeedMbps and FullDuplex values are specified. Autosense is only applicable and modifiable for a dedicated network port and cannot be modified for blade servers.</div>
</div>
<div id="EthernetNetworkInterface:Autosense" class="ExternalDoc">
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
<div class="Code">{"Autosense": true}</div>
<p>
The property "Autosense" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"FQDN"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The complete, fully qualified domain name obtained by DNS for this NIC.</div>
</div>
<div id="EthernetNetworkInterface:FQDN" class="ExternalDoc">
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
"FactoryMacAddress"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The MAC address assigned to the NIC at the factory.</div>
</div>
<div id="EthernetNetworkInterface:FactoryMacAddress" class="ExternalDoc">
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
"FrameSize"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The MAC frame size (bytes).</div>
</div>
<div id="EthernetNetworkInterface:FrameSize" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"FrameSize": &lt;integer-value&gt;}</div>
<p>
The property "FrameSize" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"FullDuplex"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The connection duplex status. If Autosense is enabled, this property cannot be modified. Autosense is only applicable and modifiable for a dedicated network port and cannot be modified for blade servers.</div>
</div>
<div id="EthernetNetworkInterface:FullDuplex" class="ExternalDoc">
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
<div class="Code">{"FullDuplex": true}</div>
<p>
The property "FullDuplex" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"HostName"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The DNS Host Name, without any domain information.</div>
</div>
<div id="EthernetNetworkInterface:HostName" class="ExternalDoc">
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
"IPv4Addresses[]/Address"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The IPv4 Address.</div>
</div>
<div id="EthernetNetworkInterface:IPv4Addresses[]/Address" class="ExternalDoc">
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
<div class="Code">{"IPv4Addresses": [{"Address": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv4Addresses[]/Address" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv4Addresses[]/AddressOrigin"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">How the address was determined.</div>
</div>
<div id="EthernetNetworkInterface:IPv4Addresses[]/AddressOrigin" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"DHCP"
"Static"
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
"IPv4Addresses[]/Gateway"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The IPv4 gateway for this address.</div>
</div>
<div id="EthernetNetworkInterface:IPv4Addresses[]/Gateway" class="ExternalDoc">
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
<div class="Code">{"IPv4Addresses": [{"Gateway": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv4Addresses[]/Gateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv4Addresses[]/SubnetMask"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The IPv4 Subnet mask.</div>
</div>
<div id="EthernetNetworkInterface:IPv4Addresses[]/SubnetMask" class="ExternalDoc">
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
<div class="Code">{"IPv4Addresses": [{"SubnetMask": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv4Addresses[]/SubnetMask" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6AddressPolicyTable[]/Label"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The label value for this table entry, as defined in RFC3484 section 2.1.</div>
</div>
<div id="EthernetNetworkInterface:IPv6AddressPolicyTable[]/Label" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 100.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"IPv6AddressPolicyTable": [{"Label": &lt;integer-value&gt;}|null, ...]}</div>
<p>
The property "IPv6AddressPolicyTable[]/Label" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6AddressPolicyTable[]/Precedence"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The precedence value for this table entry as defined in RFC3484 section 2.1.</div>
</div>
<div id="EthernetNetworkInterface:IPv6AddressPolicyTable[]/Precedence" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 100.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"IPv6AddressPolicyTable": [{"Precedence": &lt;integer-value&gt;}|null, ...]}</div>
<p>
The property "IPv6AddressPolicyTable[]/Precedence" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6AddressPolicyTable[]/Prefix"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The IPv6 Address Prefix for this table entry as defined in RFC3484 section 2.1.</div>
</div>
<div id="EthernetNetworkInterface:IPv6AddressPolicyTable[]/Prefix" class="ExternalDoc">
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
<div class="Code">{"IPv6AddressPolicyTable": [{"Prefix": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv6AddressPolicyTable[]/Prefix" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6Addresses[]/Address"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv6 Address.</div>
</div>
<div id="EthernetNetworkInterface:IPv6Addresses[]/Address" class="ExternalDoc">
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
"IPv6Addresses[]/AddressOrigin"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">How the address was determined.</div>
</div>
<div id="EthernetNetworkInterface:IPv6Addresses[]/AddressOrigin" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"DHCP"
"Static"
"SLAAC"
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
"IPv6Addresses[]/AddressState"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The current state of this address as defined in RFC 4862.</div>
</div>
<div id="EthernetNetworkInterface:IPv6Addresses[]/AddressState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Preferred"
"Deprecated"
"Tentative"
"Failed"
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
"IPv6Addresses[]/PrefixLength"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The IPv6 Address Prefix Length.</div>
</div>
<div id="EthernetNetworkInterface:IPv6Addresses[]/PrefixLength" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 128.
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
"IPv6DefaultGateway"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The IPv6 default gateway address that is currently in use on this interface.</div>
</div>
<div id="EthernetNetworkInterface:IPv6DefaultGateway" class="ExternalDoc">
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
"IPv6StaticAddresses[]/Address"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">A valid IPv6 address.</div>
</div>
<div id="EthernetNetworkInterface:IPv6StaticAddresses[]/Address" class="ExternalDoc">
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
<div class="Code">{"IPv6StaticAddresses": [{"Address": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv6StaticAddresses[]/Address" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6StaticAddresses[]/PrefixLength"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The Prefix Length of this IPv6 address.</div>
</div>
<div id="EthernetNetworkInterface:IPv6StaticAddresses[]/PrefixLength" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 128.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"IPv6StaticAddresses": [{"PrefixLength": &lt;integer-value&gt;}|null, ...]}</div>
<p>
The property "IPv6StaticAddresses[]/PrefixLength" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"LinkTechnology"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The link technology, such as Ethernet, for this NIC.</div>
</div>
<div id="EthernetNetworkInterface:LinkTechnology" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Ethernet"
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
"MacAddress"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The effective current MAC address. If the assignable MAC address is not supported, this is a read-only alias of FactoryMacAddress.</div>
</div>
<div id="EthernetNetworkInterface:MacAddress" class="ExternalDoc">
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
<div class="Code">{"MacAddress": "&lt;string-value&gt;"}</div>
<p>
The property "MacAddress" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"MaxIPv6StaticAddresses"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The maximum number of IPv6 static addresses that can be configured on this interface.</div>
</div>
<div id="EthernetNetworkInterface:MaxIPv6StaticAddresses" class="ExternalDoc">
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
"Oem/Hp/ConfigurationSettings"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The state of the currently displayed configuration settings.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/ConfigurationSettings" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Current"
"SomePendingReset"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/Enabled"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether DHCPv4 is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/Enabled" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"Enabled": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/Enabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseDNSServers"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use DHCPv4-supplied DNS servers. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseDNSServers" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseDNSServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseDNSServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseDomainName"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use a DHCPv4-supplied domain name. Can only be enabled when DHCPv4 is also enabled; otherwis,e this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseDomainName" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseDomainName": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseDomainName" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseGateway"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use a DHCPv4-supplied gateway. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseGateway" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseGateway": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseGateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseNTPServers"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use DHCPv4-supplied NTP servers. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseNTPServers" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseNTPServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseNTPServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseStaticRoutes"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use DHCPv4-supplied static routes. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseStaticRoutes" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseStaticRoutes": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseStaticRoutes" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseWINSServers"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use DHCPv4-supplied WINS servers. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseWINSServers" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseWINSServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseWINSServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/StatefulModeEnabled"
</h3>
<div>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether DHCPv6 Stateful mode is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/StatefulModeEnabled" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"StatefulModeEnabled": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/StatefulModeEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/StatelessModeEnabled"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether DHCPv6 Stateless mode is enabled. Always enabled by default whenever DHCPv6 Stateful mode is also enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/StatelessModeEnabled" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"StatelessModeEnabled": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/StatelessModeEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/UseDNSServers"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use DHCPv6-supplied DNS servers. Can only be enabled when DHCPv6 Stateless mode is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/UseDNSServers" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"UseDNSServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/UseDNSServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/UseDomainName"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use a DHCPv6-supplied domain name. Can only be enabled when DHCPv6 Stateless mode is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/UseDomainName" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"UseDomainName": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/UseDomainName" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/UseNTPServers"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use DHCPv6-supplied NTP servers. Can only be enabled when DHCPv6 Stateless mode is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/UseNTPServers" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"UseNTPServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/UseNTPServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/UseRapidCommit"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to use DHCPv6 rapid commit mode. Can only be enabled when DHCPv6 Stateful mode is also enabled; otherwise, this property will be set to false and will be read-only. Do not enable in networks where more than one DHCPv6 server is configured to provide address assignments.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/UseRapidCommit" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"UseRapidCommit": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/UseRapidCommit" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DomainName"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Domain name of the network to which this management processor belongs. This property can only be modified when the management processor is not configured to use a DHCP supplied domain name; otherwise this property is read-only indicating the value is provided by DHCP.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DomainName" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"DomainName": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/DomainName" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/HostName"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The management processor host name.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/HostName" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"HostName": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/HostName" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/DDNSRegistration"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether DDNS registration is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/DDNSRegistration" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv4": {"DDNSRegistration": true}}}}</div>
<p>
The property "Oem/Hp/IPv4/DDNSRegistration" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/StaticRoutes[]/Destination"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">An IPv4 static route destination. Only writeable when use of DHCPv4-supplied static routes is disabled; otherwise this property is read-only indicating the value is provided by DHCPv4.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/StaticRoutes[]/Destination" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv4": {"StaticRoutes": [{"Destination": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv4/StaticRoutes[]/Destination" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/StaticRoutes[]/Gateway"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">An IPv4 static route gateway. Only writeable when use of DHCPv4-supplied static routes is disabled; otherwise this property is read-only indicating the value is provided by DHCPv4.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/StaticRoutes[]/Gateway" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv4": {"StaticRoutes": [{"Gateway": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv4/StaticRoutes[]/Gateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/StaticRoutes[]/SubnetMask"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">An IPv4 static route subnet mask. Only writeable when use of DHCPv4-supplied static routes is disabled; otherwise this property is read-only indicating the value is provided by DHCPv4.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/StaticRoutes[]/SubnetMask" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv4": {"StaticRoutes": [{"SubnetMask": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv4/StaticRoutes[]/SubnetMask" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/WINSRegistration"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether WINS registration is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/WINSRegistration" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv4": {"WINSRegistration": true}}}}</div>
<p>
The property "Oem/Hp/IPv4/WINSRegistration" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/DDNSRegistration"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether IPv6 DDNS registration is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/DDNSRegistration" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv6": {"DDNSRegistration": true}}}}</div>
<p>
The property "Oem/Hp/IPv6/DDNSRegistration" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/SLAACEnabled"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether StateLess Address Auto-Configuration is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/SLAACEnabled" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv6": {"SLAACEnabled": true}}}}</div>
<p>
The property "Oem/Hp/IPv6/SLAACEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticDefaultGateway"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The IPv6 static default gateway entry.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticDefaultGateway" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv6": {"StaticDefaultGateway": "&lt;string-value&gt;"}}}}</div>
<p>
The property "Oem/Hp/IPv6/StaticDefaultGateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticRoutes[]/Destination"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The IPv6 static route destination address.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticRoutes[]/Destination" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv6": {"StaticRoutes": [{"Destination": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv6/StaticRoutes[]/Destination" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticRoutes[]/Gateway"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv6 static route gateway.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticRoutes[]/Gateway" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv6": {"StaticRoutes": [{"Gateway": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv6/StaticRoutes[]/Gateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticRoutes[]/PrefixLength"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The prefix length of the IPv6 static route destination address.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticRoutes[]/PrefixLength" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 128.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"IPv6": {"StaticRoutes": [{"PrefixLength": &lt;integer-value&gt;}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv6/StaticRoutes[]/PrefixLength" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticRoutes[]/Status"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Status of this static route entry.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticRoutes[]/Status" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Unknown"
"Pending"
"Active"
"Failed"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/NICEnabled"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether this NIC is enabled or disabled. Enabling one NIC will disable the others. If no NIC is enabled, this management processor is not accessible over the network.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/NICEnabled" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"NICEnabled": true}}}</div>
<p>
The property "Oem/Hp/NICEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/NICSupportsIPv6"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Indicates whether or not this NIC can support the IPv6 protocol.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/NICSupportsIPv6" class="ExternalDoc">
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
"Oem/Hp/PingGatewayOnStartup"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether to ping the IPv4 gateway on startup.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/PingGatewayOnStartup" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"PingGatewayOnStartup": true}}}</div>
<p>
The property "Oem/Hp/PingGatewayOnStartup" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SharedNetworkPortOptions/NIC"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Selects the system NIC that is to be shared with this management processor.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/SharedNetworkPortOptions/NIC" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"LOM"
"FlexibleLOM"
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
</td>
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
<div class="Code">{"Oem": {"Hp": {"SharedNetworkPortOptions": {"NIC": "FlexibleLOM"}}}}</div>
<p>
The property "Oem/Hp/SharedNetworkPortOptions/NIC" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SharedNetworkPortOptions/Port"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The network adapter port number that is used for sharing. This feature is only applicable on systems and network adapters that support it.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/SharedNetworkPortOptions/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 2.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"SharedNetworkPortOptions": {"Port": &lt;integer-value&gt;}}}}</div>
<p>
The property "Oem/Hp/SharedNetworkPortOptions/Port" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SupportsFlexibleLOM"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Indicates whether this system supports FlexibleLOM. Only applies to Shared Network Port.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/SupportsFlexibleLOM" class="ExternalDoc">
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
"Oem/Hp/SupportsLOM"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Indicates whether this system supports LOM. Only applies to Shared Network Port.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/SupportsLOM" class="ExternalDoc">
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
"Oem/Hp/VLANEnabled"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Determines whether VLAN is enabled. Only applies to Shared Network Port.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/VLANEnabled" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"VLANEnabled": true}}}</div>
<p>
The property "Oem/Hp/VLANEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/VLANId"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The VLAN ID/tag. Only applies to Shared Network Port.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/VLANId" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 4094.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"VLANId": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/VLANId" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SettingsResult/ETag"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">ETag of this resource after the settings have been applied.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/ETag" class="ExternalDoc">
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
"SettingsResult/Messages[]/Message"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Human-readable message.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Messages[]/Message" class="ExternalDoc">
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
"SettingsResult/Messages[]/MessageID"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Key for this message, which is used to look up the message in a message registry. The key is in the format &lt;registry&gt;.&lt;majorver&gt;.&lt;minorver&gt;:&lt;messagekey&gt;.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Messages[]/MessageID" class="ExternalDoc">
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
"SettingsResult/Messages[]/Resolution"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Instructions for resolving the issue that caused the error.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Messages[]/Resolution" class="ExternalDoc">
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
"SettingsResult/Messages[]/Severity"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">This is the severity of the errors.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Messages[]/Severity" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SettingsResult/Operation"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Details about the results of applying the settings.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Operation" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"SettingsApply"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SettingsResult/Time"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Time at which the settings were applied.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Time" class="ExternalDoc">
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
"SpeedMbps"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The link speed of the Ethernet interface. If Autosense is enabled, this property cannot be modified. This property can only be modified on a dedicated network port. It cannot be modified for blade servers.</div>
</div>
<div id="EthernetNetworkInterface:SpeedMbps" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"SpeedMbps": &lt;integer-value&gt;}</div>
<p>
The property "SpeedMbps" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Status/Health"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Indicates the health state of this resource without considering its dependent resources.</div>
</div>
<div id="EthernetNetworkInterface:Status/Health" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Status/HealthRollUp"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Indicates the overall health state of this resource and its dependent resources.</div>
</div>
<div id="EthernetNetworkInterface:Status/HealthRollUp" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Status/State"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.</div>
</div>
<div id="EthernetNetworkInterface:Status/State" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"UEFIDevicePath"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The UEFI device path for this NIC.</div>
</div>
<div id="EthernetNetworkInterface:UEFIDevicePath" class="ExternalDoc">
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
"VLANEnable"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">Indicates if VLANs are enabled. If this NIC supports more than one VLAN, this property will not be present and the client should look for VLANs collection in the link section of this resource.</div>
</div>
<div id="EthernetNetworkInterface:VLANEnable" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"VLANId"
</h3>
This property is a member of [ComputerSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type)
<div class="PropertyDescription">The VLAN identifier for this NIC. The VLANId is only present when the VLANEnable is used and when the NIC supports only a single VLAN.</div>
</div>
<div id="EthernetNetworkInterface:VLANId" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 4095.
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
<div></div></p>

