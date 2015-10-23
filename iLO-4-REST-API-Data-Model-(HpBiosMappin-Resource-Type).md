# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpBiosMapping">
"HpBiosMapping" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Mappings">/rest/v1/Systems/{item}/Bios/Mappings</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpBiosMapping" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpBiosMapping" defines the following properties:
</p>
<h3 class="PropertyName">
"AttributeRegistry"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>
<div id="HpBiosMapping:AttributeRegistry" class="ExternalDoc">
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
"BiosPciSettingsMappings[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">Contains any CorrelatableIDs that represent this PCI device. The CorrelatableID values can be JSON Pointers or UEFI identifiers.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/CorrelatableID" class="ExternalDoc">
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
"BiosPciSettingsMappings[]/Instance"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">The instance number of the parent PCI device for this association set.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/Instance" class="ExternalDoc">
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
"BiosPciSettingsMappings[]/Subinstances[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">Contains any CorrelatableIDs that represent this PCI device. The CorrelatableID values can be JSON Pointers or UEFI identifiers.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/Subinstances[]/CorrelatableID" class="ExternalDoc">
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
"BiosPciSettingsMappings[]/Subinstances[]/Subinstance"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">The sub-instance number of the child PCI device for this association set.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/Subinstances[]/Subinstance" class="ExternalDoc">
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
<div></div>
<h2 class="ResourceTypeName" id="HpESKM">
"HpESKM" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/SecurityService/ESKM">/rest/v1/Managers/{item}/SecurityService/ESKM</a>
</p>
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
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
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
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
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
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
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
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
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
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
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
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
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
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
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
