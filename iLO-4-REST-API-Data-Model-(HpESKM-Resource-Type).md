# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpESKM">
"HpESKM" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/SecurityService/ESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#/rest/v1/Managers/%7Bitem%7D/SecurityService/ESKM)

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>ESKM (Enterprise Security Key Manager) object enables user to connect to an operational key manager, change redundancy settings, view the key manager connection settings, test the connection, and view key management events.</p>
<div id="HpESKM" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpESKM" defines the following properties:
</p>
<h3 class="PropertyName">
"ESKMEvents[]/Event"
</h3>

This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">ESKM event description.</div>
</div>
<div id="HpESKM:ESKMEvents[]/Event" class="ExternalDoc">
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
"ESKMEvents[]/Timestamp"
</h3>
This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">Time of ESKM event.</div>
</div>
<div id="HpESKM:ESKMEvents[]/Timestamp" class="ExternalDoc">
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
"KeyManagerConfig/AccountGroup"
</h3>
This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">Account group on ESKM.</div>
</div>
<div id="HpESKM:KeyManagerConfig/AccountGroup" class="ExternalDoc">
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
<div class="Code">{"KeyManagerConfig": {"AccountGroup": "&lt;string-value&gt;"}}</div>
<p>
The property "KeyManagerConfig/AccountGroup" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"KeyManagerConfig/AccountName"
</h3>
This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">Account name on ESKM.</div>
</div>
<div id="HpESKM:KeyManagerConfig/AccountName" class="ExternalDoc">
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
"KeyManagerConfig/ESKMLocalCACertificateName"
</h3>
This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">This is the name of Local CA (Certificate Authority) in ESKM that is used to sign the ESKM server certificate. iLO will retrieve this certificate from the ESKM server.</div>
</div>
<div id="HpESKM:KeyManagerConfig/ESKMLocalCACertificateName" class="ExternalDoc">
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
<div class="Code">{"KeyManagerConfig": {"ESKMLocalCACertificateName": "&lt;string-value&gt;"}}</div>
<p>
The property "KeyManagerConfig/ESKMLocalCACertificateName" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"KeyManagerConfig/ImportedCertificateIssuer"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Imported certificate issuer.</div>
</div>
<div id="HpESKM:KeyManagerConfig/ImportedCertificateIssuer" class="ExternalDoc">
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
"KeyManagerConfig/ImportedCertificateSubject"
</h3>
This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">Imported certificate subject.</div>
</div>
<div id="HpESKM:KeyManagerConfig/ImportedCertificateSubject" class="ExternalDoc">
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
"KeyManagerConfig/LoginName"
</h3>
This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">ESKM administrator account login name. This property always returns null on GET.</div>
</div>
<div id="HpESKM:KeyManagerConfig/LoginName" class="ExternalDoc">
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
<div class="Code">{"KeyManagerConfig": {"LoginName": "&lt;string-value&gt;"}}</div>
<p>
The property "KeyManagerConfig/LoginName" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div></p>
<h3 class="PropertyName">
"KeyManagerConfig/Password"
</h3>

This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">ESKM administrator account password. This property always returns null on GET.</div>
</div>

<div id="HpESKM:KeyManagerConfig/Password" class="ExternalDoc">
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
<div class="Code">{"KeyManagerConfig": {"Password": "&lt;string-value&gt;"}}</div>
<p>
The property "KeyManagerConfig/Password" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"KeyServerRedundancyReq"
</h3>

This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">If true encryption keys will be maintained on both the configured key servers. When this option is disabled, iLO will not verify that encryption keys are copied to both of the configured key servers.</div>
</div>

<div id="HpESKM:KeyServerRedundancyReq" class="ExternalDoc">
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
<div class="Code">{"KeyServerRedundancyReq": true}</div>
<p>
The property "KeyServerRedundancyReq" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"PrimaryKeyServerAddress"
</h3>

This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">Primary key server IP address or FQDN. Set to null to clear the value.</div>
</div>

<div id="HpESKM:PrimaryKeyServerAddress" class="ExternalDoc">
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
<div class="Code">{"PrimaryKeyServerAddress": "&lt;string-value&gt;"}</div>
<p>
The property "PrimaryKeyServerAddress" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"PrimaryKeyServerPort"
</h3>

This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">Primary key server port number. Set to null to clear the value.</div>
</div>

<div id="HpESKM:PrimaryKeyServerPort" class="ExternalDoc">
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
<div class="Code">{"PrimaryKeyServerPort": &lt;integer-value&gt;}</div>
<p>
The property "PrimaryKeyServerPort" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"SecondaryKeyServerAddress"
</h3>

This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">Secondary key server IP address or FQDN. Set to null to clear the value.</div>
</div>

<div id="HpESKM:SecondaryKeyServerAddress" class="ExternalDoc">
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
<div class="Code">{"SecondaryKeyServerAddress": "&lt;string-value&gt;"}</div>
<p>
The property "SecondaryKeyServerAddress" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"SecondaryKeyServerPort"
</h3>

This property is a member of [HpESKM](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type)

<div class="PropertyDescription">Secondary key server port number. Set to null to clear the value.</div>
</div>

<div id="HpESKM:SecondaryKeyServerPort" class="ExternalDoc">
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
<div class="Code">{"SecondaryKeyServerPort": &lt;integer-value&gt;}</div>
<p>
The property "SecondaryKeyServerPort" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<div></div>

<h3 id="HpESKM:TestESKMConnections" class="PropertyName">
POST Action "TestESKMConnections"
</h3>

<div class="PropertyDescription">Test ESKM connections.</div>

<div id="HpESKM:TestESKMConnections" class="ExternalDoc">
<!-- tag3 -->
</div>

<h4>Example</h4>

<p>HTTP POST to resource with request JSON:</p>

<div class="Code">
{
"Action": "TestESKMConnections"}
</div>

<h3 id="HpESKM:ClearESKMLog" class="PropertyName">
POST Action "ClearESKMLog"
</h3>

<div class="PropertyDescription">Clears ESKM log.</div>

<div id="HpESKM:ClearESKMLog" class="ExternalDoc">
<!-- tag3 -->
</div>

<h4>Example</h4>

<p>HTTP POST to resource with request JSON:</p>

<div class="Code">
{
"Action": "ClearESKMLog"}
</div>

