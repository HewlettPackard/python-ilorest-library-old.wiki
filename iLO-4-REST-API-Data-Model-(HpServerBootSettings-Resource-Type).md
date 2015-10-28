# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpServerBootSettings">
"HpServerBootSettings" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Systems/{item}/Bios/Boot ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/Bios/Boot)

[/rest/v1/Systems/{item}/Bios/Boot/Settings ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/Bios/Boot/Settings)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<p>The schema definition of the server UEFI Boot Order.</p>
<div id="HpServerBootSettings" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpServerBootSettings" defines the following properties:
</p>
<h3 class="PropertyName">
"AttributeRegistry"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>
<div id="HpServerBootSettings:AttributeRegistry" class="ExternalDoc">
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
"BootSources[]/BootString"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">User-readable string that describes the UEFI boot option.</div>
</div>
<div id="HpServerBootSettings:BootSources[]/BootString" class="ExternalDoc">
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
"BootSources[]/CorrelatableID"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">Contains any CorrelatableIDs that represent this boot option. The correlatableID values can be JSON Pointers or UEFI identifiers.</div>
</div>
<div id="HpServerBootSettings:BootSources[]/CorrelatableID" class="ExternalDoc">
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
"BootSources[]/StructuredBootString"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">Uniquely identifies this boot option within the server.</div>
</div>
<div id="HpServerBootSettings:BootSources[]/StructuredBootString" class="ExternalDoc">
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
"BootSources[]/UEFIDevicePath"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">Standardized text representation of the UEFI device path for this boot option, in UTF-8 format.</div>
</div>
<div id="HpServerBootSettings:BootSources[]/UEFIDevicePath" class="ExternalDoc">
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
"DesiredBootDevices[]/CorrelatableID"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">Standardized text representation of the UEFI device path of the desired boot device, in UTF-8 format. For example 'PciRoot(0x0)/Pci(0x2,0x2)/Pci(0x0,0x0)'</div>
</div>
<div id="HpServerBootSettings:DesiredBootDevices[]/CorrelatableID" class="ExternalDoc">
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
<div class="Code">{"DesiredBootDevices": [{"CorrelatableID": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "DesiredBootDevices[]/CorrelatableID" on resource type <a href="#HpServerBootSettings">HpServerBootSettings</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"DesiredBootDevices[]/Lun"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">The Logical Unit Number (LUN) of the desired boot device. This value must be a hexadecimal string with an even number of 2 to 16 characters, excluding the first two characters, 0x (for example, '0x01').</div>
</div>
<div id="HpServerBootSettings:DesiredBootDevices[]/Lun" class="ExternalDoc">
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
<div class="Code">{"DesiredBootDevices": [{"Lun": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "DesiredBootDevices[]/Lun" on resource type <a href="#HpServerBootSettings">HpServerBootSettings</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"DesiredBootDevices[]/Wwn"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">The Fibre Channel World Wide Name (WWN) of the desired boot device. This value must be a hexadecimal string with an even number of 2 to 16 characters, excluding the first two characters, 0x (for example, '0x0001020304050607').</div>
</div>
<div id="HpServerBootSettings:DesiredBootDevices[]/Wwn" class="ExternalDoc">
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
<div class="Code">{"DesiredBootDevices": [{"Wwn": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "DesiredBootDevices[]/Wwn" on resource type <a href="#HpServerBootSettings">HpServerBootSettings</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"DesiredBootDevices[]/iScsiTargetName"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">The iSCSI node target name of the desired boot device. The value must be a string based on IETF RFC 3270, and can be up to 223 characters in length (for example, 'iqn.1991-05.com.microsoft:iscsitarget-iscsidisk-target').</div>
</div>
<div id="HpServerBootSettings:DesiredBootDevices[]/iScsiTargetName" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 223 characters in length.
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
<div class="Code">{"DesiredBootDevices": [{"iScsiTargetName": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "DesiredBootDevices[]/iScsiTargetName" on resource type <a href="#HpServerBootSettings">HpServerBootSettings</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SettingsResult/definitions/SettingsResult/ETag"
</h3>
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)

<div class="PropertyDescription">ETag of this resource after the settings have been applied.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/ETag" class="ExternalDoc">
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
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Human-readable message.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Messages[]/Message" class="ExternalDoc">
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
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)
<div class="PropertyDescription">Key for this message, which is used to look up the message in a message registry. The key is in the format &lt;registry&gt;.&lt;majorver&gt;.&lt;minorver&gt;:&lt;messagekey&gt;.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Messages[]/MessageID" class="ExternalDoc">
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
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)
<div class="PropertyDescription">Instructions for resolving the issue that caused the error.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Messages[]/Resolution" class="ExternalDoc">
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
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)
<div class="PropertyDescription">This is the severity of the errors.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Messages[]/Severity" class="ExternalDoc">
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
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)
<div class="PropertyDescription">Details about the results of applying the settings.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Operation" class="ExternalDoc">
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
This property is a member of [HpServerBootSettings](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type)
<div class="PropertyDescription">Time at which the settings were applied.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Time" class="ExternalDoc">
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
