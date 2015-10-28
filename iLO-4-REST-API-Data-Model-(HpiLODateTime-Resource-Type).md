# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpiLODateTime">
"HpiLODateTime" Resource Type
</h2>

<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/DateTime](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Managers/{item}/DateTime)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<p>The management processor date and time.</p>

<div id="HpiLODateTime" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="HpiLODateTime">
<p>
<em>iLO 4 will respond with "ResetRequired" for some data-time and SNTP configuration changes, and iLO 4 must be reset for the settings to take effect. Specifically, changing the SNTP servers and the time zone will cause iLO 4 to indicate a reset is required.</em>
</p>
</div>

</div>

<p>
"HpiLODateTime" defines the following properties:
</p>

<h3 class="PropertyName">
"ConfigurationSettings"
</h3>


This property is a member of [HpiLODateTime](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type)

<div class="PropertyDescription">The state of the currently displayed configuration settings.</div>
</div>

<div id="HpiLODateTime:ConfigurationSettings" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"Current"
"SomePendingReset"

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
"DateTime"
</h3>
This property is a member of [HpiLODateTime](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type)

<div class="PropertyDescription">The date and time used by management processor.</div>
</div>
<div id="HpiLODateTime:DateTime" class="ExternalDoc">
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
"PropagateTimeToHost"
</h3>
This property is a member of [HpiLODateTime](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type)

<div class="PropertyDescription">Determines whether the server time is synchronized with the management processor time during the first POST after AC power is applied.</div>
</div>
<div id="HpiLODateTime:PropagateTimeToHost" class="ExternalDoc">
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
<div class="Code">{"PropagateTimeToHost": true}</div>
<p>
The property "PropagateTimeToHost" on resource type <a href="#HpiLODateTime">HpiLODateTime</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"TimeZone/Index"
</h3>
This property is a member of [HpiLODateTime](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type)

<div class="PropertyDescription">The index of the current time zone. To set a new time zone, specify a different time zone index. This property can be set only when DHCPv4 or DHCPv6 supplied time settings are disabled. Since the time zone list might vary from one firmware version to another (which often leads to differences in time zone indices), setting the time zone by name is recommended over setting by index, for better compatibility.</div>
</div>
<div id="HpiLODateTime:TimeZone/Index" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"TimeZone": {"Index": &lt;integer-value&gt;}}</div>
<p>
The property "TimeZone/Index" on resource type <a href="#HpiLODateTime">HpiLODateTime</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"TimeZone/UtcOffset"
</h3>
This property is a member of [HpiLODateTime](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type)

<div class="PropertyDescription">The UTC offset of the current time zone, in the format {+/-}hh:mm</div>
</div>
<div id="HpiLODateTime:TimeZone/UtcOffset" class="ExternalDoc">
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
"TimeZone/Value"
</h3>
This property is a member of [HpiLODateTime](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type)

<div class="PropertyDescription">The environment variable value.</div>
</div>
<div id="HpiLODateTime:TimeZone/Value" class="ExternalDoc">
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
"TimeZoneList[]/Index"
</h3>
This property is a member of [HpiLODateTime](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type)

<div class="PropertyDescription">The time zone index.</div>
</div>
<div id="HpiLODateTime:TimeZoneList[]/Index" class="ExternalDoc">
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
"TimeZoneList[]/UtcOffset"
</h3>
This property is a member of [HpiLODateTime](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type)

<div class="PropertyDescription">The UTC offset of the time zone, in the format {+/-}hh:mm</div>
</div>
<div id="HpiLODateTime:TimeZoneList[]/UtcOffset" class="ExternalDoc">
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
"TimeZoneList[]/Value"
</h3>
This property is a member of [HpiLODateTime](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type)

<div class="PropertyDescription">The environment variable value.</div>
</div>
<div id="HpiLODateTime:TimeZoneList[]/Value" class="ExternalDoc">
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
<div></div></p>