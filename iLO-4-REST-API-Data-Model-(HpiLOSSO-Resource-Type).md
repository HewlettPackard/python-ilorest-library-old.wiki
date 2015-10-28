# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpiLOSSO">
"HpiLOSSO" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/SecurityService/SSO ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Managers/{item}/SecurityService/SSO)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<p>This is the schema definition for the HP SSO Trusted Server.</p>
<div id="HpiLOSSO" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpiLOSSO" defines the following properties:
</p>
<h3 class="PropertyName">
"ManagerTrustedCertificates[]/Certificate"
</h3>

This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Contains PEM formatted X509 certificate (Base64 encoded).</div>
</div>
<div id="HpiLOSSO:ManagerTrustedCertificates[]/Certificate" class="ExternalDoc">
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
"ManagerTrustedCertificates[]/SerialNumber"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Contains the Serial number for the SSO records.</div>
</div>
<div id="HpiLOSSO:ManagerTrustedCertificates[]/SerialNumber" class="ExternalDoc">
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
"ManagerTrustedCertificates[]/ServerName"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">The Server name (or certificate subject).</div>
</div>
<div id="HpiLOSSO:ManagerTrustedCertificates[]/ServerName" class="ExternalDoc">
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
"ManagerTrustedCertificates[]/Status"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription"/>
</div>
<div id="HpiLOSSO:ManagerTrustedCertificates[]/Status" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"OK"
"Degraded"
"Failed"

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
"SSOsettings/AdminPrivilege/LoginPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Login Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/LoginPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"LoginPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/LoginPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/PowerandResetPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Power and Reset Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/PowerandResetPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"PowerandResetPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/PowerandResetPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/RemoteConsolePriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Remote Console Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/RemoteConsolePriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"RemoteConsolePriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/RemoteConsolePriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/UserConfigPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">User Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/UserConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"UserConfigPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/UserConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/VirtualMediaPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Power and Reset Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/VirtualMediaPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"VirtualMediaPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/VirtualMediaPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/iLOConfigPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">iLO Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/iLOConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"iLOConfigPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/iLOConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/LoginPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Login Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/LoginPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"LoginPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/LoginPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/PowerandResetPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Power and Reset Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/PowerandResetPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"PowerandResetPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/PowerandResetPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/RemoteConsolePriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Remote Console Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/RemoteConsolePriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"RemoteConsolePriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/RemoteConsolePriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/UserConfigPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">User Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/UserConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"UserConfigPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/UserConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/VirtualMediaPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Virtual Media Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/VirtualMediaPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"VirtualMediaPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/VirtualMediaPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/iLOConfigPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">iLO Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/iLOConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"iLOConfigPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/iLOConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/SSOTrustMode"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Represents the SSO Trust Mode.</div>
</div>
<div id="HpiLOSSO:SSOsettings/SSOTrustMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"TrustNone"
"TrustAll"
"TrustbyName"
"TrustbyCert"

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
<div class="Code">{"SSOsettings": {"SSOTrustMode": "TrustbyName"}}</div>
<p>
The property "SSOsettings/SSOTrustMode" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/LoginPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Login Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/LoginPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"LoginPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/LoginPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/PowerandResetPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Power and Reset Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/PowerandResetPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"PowerandResetPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/PowerandResetPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/RemoteConsolePriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Remote Console Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/RemoteConsolePriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"RemoteConsolePriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/RemoteConsolePriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/UserConfigPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">User Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/UserConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"UserConfigPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/UserConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/VirtualMediaPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">Virtual Media Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/VirtualMediaPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"VirtualMediaPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/VirtualMediaPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/iLOConfigPriv"
</h3>
This property is a member of [HpiLOSSO](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type)

<div class="PropertyDescription">iLO Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/iLOConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"iLOConfigPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/iLOConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h3 id="HpiLOSSO:ImportCertificate" class="PropertyName">
POST Action "ImportCertificate"
</h3>
<div class="PropertyDescription">Import the HP SSO Certificate.</div>
<div id="HpiLOSSO:ImportCertificate" class="ExternalDoc">
<!-- tag3 -->
</div>
<h4 class="PropertyName">
Parameter "CertType"
</h4>
<p>
"CertType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"DirectImportCert"
</td>
</tr>
<tr>
<td class="EnumValue">
"ImportCertUri"
</td>
</tr>
<tr>
<td class="EnumValue">iLO directly imports the Certificate.</td>
</tr>
<tr>
<td class="EnumValue">iLO imports the certificate from the HP SSO compliant application over the network.</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "CertInput"
</h4>
<p>
"CertInput" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;text&gt;"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "ImportCertificate", 
"CertType": "DirectImportCert", 
"CertInput": "&lt;text&gt;"}
</div>
<h3 id="HpiLOSSO:ImportDNSName" class="PropertyName">
POST Action "ImportDNSName"
</h3>
<div class="PropertyDescription">Add DNS Name to the record list.</div>
<div id="HpiLOSSO:ImportDNSName" class="ExternalDoc">
<!-- tag3 -->
</div></p>
<h4 class="PropertyName">
Parameter "DNSName"
</h4>

<p>
"DNSName" must be one of the following value(s):
</p>

<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>

<h4>Example</h4>

<p>HTTP POST to resource with request JSON:</p>

<div class="Code">
{
"Action": "ImportDNSName", 
"DNSName": "&lt;string&gt;"}
</div>

<h3 id="HpiLOSSO:DeleteAllSSORecords" class="PropertyName">
POST Action "DeleteAllSSORecords"
</h3>

<div class="PropertyDescription">Delete all the SSO records.</div>

<div id="HpiLOSSO:DeleteAllSSORecords" class="ExternalDoc">
<!-- tag3 -->
</div>

<h4>Example</h4>

<p>HTTP POST to resource with request JSON:</p>

<div class="Code">
{
"Action": "DeleteAllSSORecords"}
</div>

<h3 id="HpiLOSSO:DeleteSSORecordbyNumber" class="PropertyName">
POST Action "DeleteSSORecordbyNumber"
</h3>

<div class="PropertyDescription">Delete SSO record by record number.</div>

<div id="HpiLOSSO:DeleteSSORecordbyNumber" class="ExternalDoc">
<!-- tag3 -->
</div>

<h4 class="PropertyName">
Parameter "RecordNumber"
</h4>

<p>
"RecordNumber" must be one of the following value(s):
</p>

<table>
<tr>
<td class="EnumValue">&lt;integer&gt;</td>
</tr>
</table>

<h4>Example</h4>

<p>HTTP POST to resource with request JSON:</p>

<div class="Code">
{
"Action": "DeleteSSORecordbyNumber", 
"RecordNumber": &lt;integer&gt;}
</div>
