# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpiLOFirmwareUpdate">
"HpiLOFirmwareUpdate" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/UpdateService](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Managers/{item}/UpdateService)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="HpiLOFirmwareUpdate" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpiLOFirmwareUpdate" defines the following properties:
</p>
<h3 class="PropertyName">
"Bootleg"
</h3>

This property is a member of [/rest/v1/Managers/{item}/UpdateService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/UpdateService)

<div class="PropertyDescription">Supplied bootleg text, if any, otherwise blank.</div>
</div>
<div id="HpiLOFirmwareUpdate:Bootleg" class="ExternalDoc">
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
</div></p>
<h3 class="PropertyName">
"Copyright"
</h3>

This property is a member of [/rest/v1/Managers/{item}/UpdateService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/UpdateService)


<div class="PropertyDescription">The copyright date of the firmware image.</div>
</div>

<div id="HpiLOFirmwareUpdate:Copyright" class="ExternalDoc">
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
"Details"
</h3>

This property is a member of [/rest/v1/Managers/{item}/UpdateService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/UpdateService)


<div class="PropertyDescription">Details about the current firmware flash status.</div>
</div>

<div id="HpiLOFirmwareUpdate:Details" class="ExternalDoc">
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
"Flags"
</h3>

This property is a member of [/rest/v1/Managers/{item}/UpdateService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/UpdateService)


<div class="PropertyDescription">Other flags.</div>
</div>

<div id="HpiLOFirmwareUpdate:Flags" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"NONE"
"RESET_ILO"
"REQUEST_SYSTEM_COLD_BOOT"
"REQUEST_SYSTEM_WARM_BOOT"
"DEFERRED_AUX_PWR_CYCLE"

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
"ImageSizeInBytes"
</h3>
This property is a member of [/rest/v1/Managers/{item}/UpdateService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/UpdateService)


<div class="PropertyDescription">The size of the firmware image (including any signatures) in bytes.</div>
</div>
<div id="HpiLOFirmwareUpdate:ImageSizeInBytes" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="HpiLOFirmwareUpdate:ImageSizeInBytes">
<p>
<em>Compatibility Note: "ImageSizeInBytes" is being removed from a future version of iLO firmware.</em>
</p>
</div>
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
"ImageType"
</h3>
This property is a member of [/rest/v1/Managers/{item}/UpdateService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/UpdateService)


<div class="PropertyDescription">Firmware flash image type.</div>
</div>
<div id="HpiLOFirmwareUpdate:ImageType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"NO_DEVICE"
"ILO_DEVICE"
"ILO_DEVICE_FIRMWARE"
"ILO_DEVICE_LANGPK"
"ILO_DEVICE_DEBUGGER"
"BIOS_DEVICE"
"SCD_DEVICE"
"CPLD_DEVICE"
"CARB_DEVICE"
"PM_DEVICE"
"UNKNOWN"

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
"ProgressPercent"
</h3>
This property is a member of [/rest/v1/Managers/{item}/UpdateService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/UpdateService)


<div class="PropertyDescription">Firmware flash progress.</div>
</div>
<div id="HpiLOFirmwareUpdate:ProgressPercent" class="ExternalDoc">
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
"State"
</h3>
This property is a member of [/rest/v1/Managers/{item}/UpdateService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/UpdateService)


<div class="PropertyDescription">Current state of the firmware flash.</div>
</div>
<div id="HpiLOFirmwareUpdate:State" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"IDLE"
"UPLOADING"
"PROGRESSING"
"COMPLETED"
"ERROR"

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
"links/UpdateUri/extref"
</h3>
This property is a member of [/rest/v1/Managers/{item}/UpdateService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/UpdateService)


<div class="PropertyDescription">The URI of an external resource.</div>
</div>
<div id="HpiLOFirmwareUpdate:links/UpdateUri/extref" class="ExternalDoc">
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
<h3 id="HpiLOFirmwareUpdate:InstallFromURI" class="PropertyName">
POST Action "InstallFromURI"
</h3>
<div class="PropertyDescription"/>
<div id="HpiLOFirmwareUpdate:InstallFromURI" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="HpiLOFirmwareUpdate:InstallFromURI">
<p class="style1">
Causes iLO 4 to GET and flash the firmware image indicated by FirmwareURI.
<p><h4 class="PropertyName">
Parameter "FirmwareURI"
</h4>
<p>
"FirmwareURI" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;uri&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "TPMOverrideFlag"
</h4>
<p>
"TPMOverrideFlag" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">true</td>
</tr>
<tr>
<td class="EnumValue">false</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "InstallFromURI", 
"FirmwareURI": "&lt;uri&gt;", 
"TPMOverrideFlag": true}
</div>
