# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="ManagerNetworkService">
"ManagerNetworkService" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/NetworkService](/rest/v1/Managers/{item}/NetworkService)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.
<p>This resource is used to obtain or modify the network services managed by this manager.</p>
<div id="ManagerNetworkService" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="ManagerNetworkService">
<p class="style1">
<em><i>iLO 4 automatically resets when the following properties are PATCHed:</i></em>
</p>
<ul>
<li>"HTTP/Port"</li>
<li>"HTTPS/Port"</li>
<li>"SSH/Enabled"</li>
<li>"SSH/Port"</li>
</ul>
<p>
Client software should PATCH these properties together in one PATCH operation at
a time where an iLO reset is best accomodated.
</p>
<p class="style1">
<em><i>iLO 4 responds with "ResetRequired" when the following properties are PATCHed:</i></em>
</p>
<ul>
<li>"VirtualMedia/Port"</li>
<li>"KVMIP/Port"</li>
<li>"SNMP/Enabled"</li>
<li>"SNMP/Port"</li>
<li>"Oem/Hp/SNMPTrapPort"</li>
<li>"HostName"</li>
</ul>
<p>
Client software must reset iLO 4 for these changes to take effect.
</p>
</div>
</div>
<p>
"ManagerNetworkService" defines the following properties:
</p>
<h3 class="PropertyName">
"FQDN"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)

<div class="PropertyDescription">The fully-qualified domain name of the manager that is obtained by DNS and includes the host name and top-level domain name.</div>
</div>
<div id="ManagerNetworkService:FQDN" class="ExternalDoc">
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
"HTTP/Enabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether HTTP is enabled or disabled.</div>
</div>
<div id="ManagerNetworkService:HTTP/Enabled" class="ExternalDoc">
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
"HTTP/Port"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The HTTP port number. NOTE: When this field is modified, the Manager will reset automatically.</div>
</div>
<div id="ManagerNetworkService:HTTP/Port" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ManagerNetworkService:HTTP/Port">
<p class="style1">
<em><i>iLO 4 automatically resets when this property is PATCHed.</i></em>&#160;&#160;
Client software should PATCH this property together with other properties that cause
an iLO reset as the last operation before iLO becomes unavailable for a few seconds
as it reboots. A new session must be created after iLO resets.
</p>
</div>
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"HTTP": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "HTTP/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"HTTPS/Enabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether HTTPS/SSL is enabled or disabled.</div>
</div>
<div id="ManagerNetworkService:HTTPS/Enabled" class="ExternalDoc">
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
"HTTPS/Port"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The HTTPS/SSL port number. NOTE: When this field is modified, the Manager will reset automatically.</div>
</div>
<div id="ManagerNetworkService:HTTPS/Port" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ManagerNetworkService:HTTPS/Port">
<p class="style1">
<em><i>iLO 4 automatically resets when this property is PATCHed.</i></em>&#160;&#160;
Client software should PATCH this property together with other properties that cause
an iLO reset as the last operation before iLO becomes unavailable for a few seconds
as it reboots. A new session must be created after iLO resets.
</p>
</div>
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
</div>
</div>
<div>
<!-- tag5 --></p>
<h4>HTTP Operations</h4>

<p><table>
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
<div class="Code">{"HTTPS": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "HTTPS/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"HostName"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The host name of the manager that is obtained by DNS and does not include any domain information.</div>
</div>
<div id="ManagerNetworkService:HostName" class="ExternalDoc">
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
<div class="Code">{"HostName": "&lt;string-value&gt;"}</div>
<p>
The property "HostName" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPMI/Enabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether IPMI over LAN is enabled for the manager.</div>
</div>
<div id="ManagerNetworkService:IPMI/Enabled" class="ExternalDoc">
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
<div class="Code">{"IPMI": {"Enabled": true}}</div>
<p>
The property "IPMI/Enabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPMI/Port"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The IPMI over LAN port number.</div>
</div>
<div id="ManagerNetworkService:IPMI/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
"KVMIP/Enabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether KVM-IP is enabled for the manager.</div>
</div>
<div id="ManagerNetworkService:KVMIP/Enabled" class="ExternalDoc">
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
"KVMIP/Port"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The KVM-IP port number.</div>
</div>
<div id="ManagerNetworkService:KVMIP/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"KVMIP": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "KVMIP/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailEmail"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The destination email address for email alerts.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailEmail" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"AlertMailEmail": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/AlertMailEmail" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailEnabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether AlertMail is enabled. This can be enabled only when the properties AlertMailEmail, AlertMailSenderDomain and AlertMailSMTPServer are set or not empty.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"AlertMailEnabled": true}}}</div>
<p>
The property "Oem/Hp/AlertMailEnabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailSMTPPort"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The SMTP server port number.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailSMTPPort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"Oem": {"Hp": {"AlertMailSMTPPort": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/AlertMailSMTPPort" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailSMTPServer"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The IP address or DNS name of the SMTP server or the Mail Submission Agent (MSA).</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailSMTPServer" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"AlertMailSMTPServer": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/AlertMailSMTPServer" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailSenderDomain"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The domain name for the sender email address.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailSenderDomain" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"AlertMailSenderDomain": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/AlertMailSenderDomain" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/ConfigurationSettings"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">State of the currently displayed configuration settings.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/ConfigurationSettings" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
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
"Oem/Hp/EnforceAES3DESEncryption"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether AES/3DES encryption is enforced for the management processor. When enabled, the management processor accepts only those connections that use AES or 3DES ciphers. The management processor will automatically reset when this field is modified.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/EnforceAES3DESEncryption" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"EnforceAES3DESEncryption": true}}}</div>
<p>
The property "Oem/Hp/EnforceAES3DESEncryption" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/FederationEnabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether management processor federation management is enabled or disabled.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/FederationEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"FederationEnabled": true}}}</div>
<p>
The property "Oem/Hp/FederationEnabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/FederationSupported"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether management processor federation is supported.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/FederationSupported" class="ExternalDoc">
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
"Oem/Hp/HPSystemManagementHomepageAddress"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The IP address or FQDN of the HP System Management Homepage (HP SMH) server.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/HPSystemManagementHomepageAddress" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"HPSystemManagementHomepageAddress": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/HPSystemManagementHomepageAddress" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/RemoteSyslogEnabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether Remote Syslog is enabled. When enabled, management processor sends notification messages to the specified Syslog server. This can be enabled only when the property RemoteSyslogServer is set or not empty.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/RemoteSyslogEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"RemoteSyslogEnabled": true}}}</div>
<p>
The property "Oem/Hp/RemoteSyslogEnabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/RemoteSyslogPort"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The port number through which the Syslog server is listening.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/RemoteSyslogPort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"Oem": {"Hp": {"RemoteSyslogPort": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/RemoteSyslogPort" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/RemoteSyslogServer"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The IP address, FQDN, IPv6 name, or short name of the server running the Syslog service.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/RemoteSyslogServer" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"RemoteSyslogServer": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/RemoteSyslogServer" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SNMPTrapPort"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The SNMP trap port number.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/SNMPTrapPort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"Oem": {"Hp": {"SNMPTrapPort": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/SNMPTrapPort" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SerialOverLanLogging"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether Serial Over LAN (SOL) or Virtual Serial Port (VSP) logging is enabled.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/SerialOverLanLogging" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"SerialOverLanLogging": true}}}</div>
<p>
The property "Oem/Hp/SerialOverLanLogging" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/XMLResponseEnabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Determines whether management processor responds to anonymous XML discovery requests.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/XMLResponseEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"XMLResponseEnabled": true}}}</div>
<p>
The property "Oem/Hp/XMLResponseEnabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SNMP/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether SNMP is enabled for the manager.</div>
</div>
<div id="ManagerNetworkService:SNMP/Enabled" class="ExternalDoc">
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
<div class="Code">{"SNMP": {"Enabled": true}}</div>
<p>
The property "SNMP/Enabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SNMP/Port"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The SNMP port number.</div>
</div>
<div id="ManagerNetworkService:SNMP/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"SNMP": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "SNMP/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/Enabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
</div>
<div id="ManagerNetworkService:SSDP/Enabled" class="ExternalDoc">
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
<div class="Code">{"SSDP": {"Enabled": true}}</div>
<p>
The property "SSDP/Enabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/NotifyIPv6Scope"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The scope for IPv6 Notify messages for SSDP.</div>
</div>
<div id="ManagerNetworkService:SSDP/NotifyIPv6Scope" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Link"
"Site"
"Organization"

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
<div class="Code">{"SSDP": {"NotifyIPv6Scope": "Site"}}</div>
<p>
The property "SSDP/NotifyIPv6Scope" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/NotifyMulticastIntervalSeconds"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates how often multicast is performed for SSDP.</div>
</div>
<div id="ManagerNetworkService:SSDP/NotifyMulticastIntervalSeconds" class="ExternalDoc">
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
<div class="Code">{"SSDP": {"NotifyMulticastIntervalSeconds": &lt;integer-value&gt;}}</div>
<p>
The property "SSDP/NotifyMulticastIntervalSeconds" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/NotifyTTL"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The Time to Live (TTL) hop count for SSDP Notify messages.</div>
</div>
<div id="ManagerNetworkService:SSDP/NotifyTTL" class="ExternalDoc">
<!-- tag3 -->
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
<div class="Code">{"SSDP": {"NotifyTTL": &lt;integer-value&gt;}}</div>
<p>
The property "SSDP/NotifyTTL" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/Port"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The SSDP port number.</div>
</div>
<div id="ManagerNetworkService:SSDP/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
"SSH/Enabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether SSH is enabled for the manager. NOTE: When this field is modified, the Manager will reset automatically.</div>
</div>
<div id="ManagerNetworkService:SSH/Enabled" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ManagerNetworkService:SSH/Enabled">
<p class="style1">
<em><i>iLO 4 automatically resets when this property is PATCHed.</i></em>&#160;&#160;
Client software should PATCH this property together with other properties that cause
an iLO reset as the last operation before iLO becomes unavailable for a few seconds
as it reboots. A new session must be created after iLO resets.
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
<div class="Code">{"SSH": {"Enabled": true}}</div>
<p>
The property "SSH/Enabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSH/Port"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The SSH port number. NOTE: When this field is modified, the Manager will reset automatically.</div>
</div>
<div id="ManagerNetworkService:SSH/Port" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ManagerNetworkService:SSH/Port">
<p class="style1">
<em><i>iLO 4 automatically resets when this property is PATCHed.</i></em>&#160;&#160;
Client software should PATCH this property together with other properties that cause
an iLO reset as the last operation before iLO becomes unavailable for a few seconds
as it reboots. A new session must be created after iLO resets.
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"SSH": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "SSH/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SessionTimeoutMinutes"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The session timeout (minutes). A zero value indicates infinite timeout.</div>
</div>
<div id="ManagerNetworkService:SessionTimeoutMinutes" class="ExternalDoc">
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
<div class="Code">{"SessionTimeoutMinutes": &lt;integer-value&gt;}</div>
<p>
The property "SessionTimeoutMinutes" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Status/Health"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates the health state of this resource without considering its dependent resources.</div>
</div>
<div id="ManagerNetworkService:Status/Health" class="ExternalDoc">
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
"Status/HealthRollUp"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates the overall health state of this resource and its dependent resources.</div>
</div>
<div id="ManagerNetworkService:Status/HealthRollUp" class="ExternalDoc">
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
"Status/State"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.</div>
</div>
<div id="ManagerNetworkService:Status/State" class="ExternalDoc">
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
"VirtualMedia/Enabled"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">Indicates whether Virtual Media is enabled for the manager.</div>
</div>
<div id="ManagerNetworkService:VirtualMedia/Enabled" class="ExternalDoc">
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
"VirtualMedia/Port"
</h3>
This property is a member of [ManagerNetworkService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type)
<div class="PropertyDescription">The Virtual Media port number.</div>
</div>
<div id="ManagerNetworkService:VirtualMedia/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"VirtualMedia": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "VirtualMedia/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h3 id="ManagerNetworkService:SendTestSyslog" class="PropertyName">
POST Action "SendTestSyslog"
</h3>
<div class="PropertyDescription"/>
<div id="ManagerNetworkService:SendTestSyslog" class="ExternalDoc">
<!-- tag3 -->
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
"Action": "SendTestSyslog", 
"Target": "/Oem/Hp"}
</div>
<h3 id="ManagerNetworkService:SendTestAlertMail" class="PropertyName">
POST Action "SendTestAlertMail"
</h3>
<div class="PropertyDescription">Sends test alert mail to configured AlertMail email address.</div>
<div id="ManagerNetworkService:SendTestAlertMail" class="ExternalDoc">
<!-- tag3 -->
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
"Action": "SendTestAlertMail", 
"Target": "/Oem/Hp"}
</div>
