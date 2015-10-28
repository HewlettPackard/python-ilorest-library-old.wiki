# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpBios">
"HpBios" Resource Type
</h2>
<h4>
Resource Instances
</h4>
[/rest/v1/Systems/{item}/Bios ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/Bios)

[/rest/v1/Systems/{item}/Bios/Settings ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/Bios/Settings)


See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="HpBios" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="HpBios">
<p>
BIOS configuration settings vary with the server model and firmware version. The
per-server settings are described with <a href="#HpBios Attributes">HpBios Attributes</a>.
A GET of the BIOS settings will include a combination of properties from "HpBios"
and "HpBios Attributes".
</p>
<p>
For the modifiyable settings resource, you may PATCH or PUT the property "BaseConfig"
with the value "default" to cause the BIOS to revert to default settings on the
next reboot. The BIOS will revert to default settings and override them with any
other properties specified in the request payload. For example:
</p>
<div class="Code">
PUT {"BaseConfig": "default", "Slot3NicBoot7": "PxeBoot"}
</div>
<p>
To cause the BIOS to revert to defaults and also set Slot 3 NIC to boot to PXE.
</p>

"HpBios" defines the following properties:
</p>
<h3 class="PropertyName">
"AutoPowerOn"
</h3>

This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">This defines whether the system will automatically power on when power is applied.</div>
</div>
<div id="HpBios:AutoPowerOn" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"AlwaysPowerOn"
"AlwaysPowerOff"
"RestoreLastState"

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
<div class="Code">{"AutoPowerOn": "AlwaysPowerOff"}</div>
<p>
The property "AutoPowerOn" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PowerOnDelay"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">This defines how long the system waits to power on after AC power is applied. Will be null if AutoPowerOn is set to AlwaysPowerOff.</div>
</div>
<div id="HpBios:PowerOnDelay" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"None"
"Random"
"15Sec"
"30Sec"
"45Sec"
"60Sec"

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
<div class="Code">{"PowerOnDelay": "30Sec"}</div>
<p>
The property "PowerOnDelay" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PowerRegulator"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">HP Power Regulator mode.</div>
</div>
<div id="HpBios:PowerRegulator" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"DynamicPowerSavings"
"StaticLowPower"
"StaticHighPerf"
"OsControl"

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
<div class="Code">{"PowerRegulator": "StaticHighPerf"}</div>
<p>
The property "PowerRegulator" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SwapROM"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">If true, ROM Selection will change from Current to Backup on next boot.</div>
</div>
<div id="HpBios:SwapROM" class="ExternalDoc">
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
<div class="Code">{"SwapROM": true}</div>
<p>
The property "SwapROM" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"TpmOpromMeasuring"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">This allows enabling/disabling of TPM Option ROM Measurement.</div>
</div>
<div id="HpBios:TpmOpromMeasuring" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Disabled"
"Enabled"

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
<div class="Code">{"TpmOpromMeasuring": "Enabled"}</div>
<p>
The property "TpmOpromMeasuring" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"TpmState"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">This indicates the current TPM state.</div>
</div>
<div id="HpBios:TpmState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"NotPresent"
"PresentDisabled"
"PresentEnabled"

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
<div class="Code">{"TpmState": "PresentDisabled"}</div>
<p>
The property "TpmState" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h2 class="ResourceTypeName" id="HpBios">
"HpBios" Resource Type
</h2>
<h4>
Resource Instances
</h4>
[/rest/v1/Systems/{item}/Bios ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/Bios)

[/rest/v1/Systems/{item}/Bios/Settings ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/Bios/Settings)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="HpBios" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpBios" defines the following properties:
</p>
<h3 class="PropertyName">
"AttributeRegistry"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>
<div id="HpBios:AttributeRegistry" class="ExternalDoc">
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
"SettingsResult/definitions/SettingsResult/ETag"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">ETag of this resource after the settings have been applied.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/ETag" class="ExternalDoc">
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
"SettingsResult/definitions/SettingsResult/Messages[]/Message"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Human-readable message.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/Message" class="ExternalDoc">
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
"SettingsResult/definitions/SettingsResult/Messages[]/MessageID"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">Key for this message, which is used to look up the message in a message registry. The key is in the format &lt;registry&gt;.&lt;majorver&gt;.&lt;minorver&gt;:&lt;messagekey&gt;.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/MessageID" class="ExternalDoc">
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
"SettingsResult/definitions/SettingsResult/Messages[]/Resolution"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">Instructions for resolving the issue that caused the error.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/Resolution" class="ExternalDoc">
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
"SettingsResult/definitions/SettingsResult/Messages[]/Severity"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">This is the severity of the errors.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/Severity" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SettingsResult/definitions/SettingsResult/Operation"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Details about the results of applying the settings.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Operation" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"SettingsApply"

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
"SettingsResult/definitions/SettingsResult/Time"
</h3>
This property is a member of [HpBios Attributes](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type)

<div class="PropertyDescription">Time at which the settings were applied.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Time" class="ExternalDoc">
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
