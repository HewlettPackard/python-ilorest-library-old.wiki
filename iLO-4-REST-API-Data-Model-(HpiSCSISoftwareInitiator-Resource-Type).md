# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpiSCSISoftwareInitiator">
"HpiSCSISoftwareInitiator" Resource Type
</h2>

<h4>
Resource Instances
</h4>

[/rest/v1/Systems/{item}/Bios/iScsi ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/Bios/iScsi)

[/rest/v1/Systems/{item}/Bios/iScsi/Settings ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/Bios/iScsi/Settings)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.


<p>The schema definition of UEFI iSCSI Software Initiator boot configuration.</p>

<div id="HpiSCSISoftwareInitiator" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"HpiSCSISoftwareInitiator" defines the following properties:
</p>

<h3 class="PropertyName">
"AttributeRegistry"
</h3>

<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>

<div id="HpiSCSISoftwareInitiator:AttributeRegistry" class="ExternalDoc">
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

<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">ETag of this resource after the settings have been applied.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/ETag" class="ExternalDoc">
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


This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Human-readable message.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Messages[]/Message" class="ExternalDoc">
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

This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Key for this message, which is used to look up the message in a message registry. The key is in the format &lt;registry&gt;.&lt;majorver&gt;.&lt;minorver&gt;:&lt;messagekey&gt;.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Messages[]/MessageID" class="ExternalDoc">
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

This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Instructions for resolving the issue that caused the error.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Messages[]/Resolution" class="ExternalDoc">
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

This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">This is the severity of the errors.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Messages[]/Severity" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"OK"
"Warning"
"Critical"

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
"SettingsResult/definitions/SettingsResult/Operation"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Details about the results of applying the settings.</div>
</div>
<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Operation" class="ExternalDoc">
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
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Time at which the settings were applied.</div>
</div>
<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Time" class="ExternalDoc">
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
"iSCSIBootSources[]/StructuredBootString"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Identifies this iSCSI UEFI boot option within the server.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/StructuredBootString" class="ExternalDoc">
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
"iSCSIBootSources[]/UEFIDevicePath"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Standardized text representation of the UEFI device path for this boot option, in UTF-8 format.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/UEFIDevicePath" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIAuthenticationMethod"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The iSCSI connection authentication method.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIAuthenticationMethod" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"None"
"CHAP"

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
"iSCSIBootSources[]/iSCSIBootAttemptInstance"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Uniquely identifies this iSCSI boot attempt within iSCSIBootSources array. If set to zero, all other properties in the boot option object are ignored (which will delete an existing boot attempt).</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIBootAttemptInstance" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 4.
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
"iSCSIBootSources[]/iSCSIBootAttemptName"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Human readable descriptive name for this iSCSI boot attempt configuration</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIBootAttemptName" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIBootEnable"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">Enables or Disables iSCSI Boot for a selected iSCSI boot attempt.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIBootEnable" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Disabled"
"Enabled"
"EnabledMpio"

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
"iSCSIBootSources[]/iSCSIBootLUN"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The iSCSI boot target Logical Unit Number (LUN), if not obtained from DHCP. This value must follow the SAM-2 spec. E.g. 0001-1234-5678-9ABC. If the digit number is less then 5 characters, a dash character is not required. E.g. 0001. If the lun number is 12345, input 1234-5</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIBootLUN" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIChapSecret"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The password needed for CHAP authentication. This is applicable only when the Authentication Method is set to CHAP, and the CHAP Type is set to Mutual.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIChapSecret" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIChapType"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The CHAP authentication type. This is applicable only when the Authentication Method is set to CHAP.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIChapType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"OneWay"
"Mutual"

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
"iSCSIBootSources[]/iSCSIChapUsername"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The password needed for CHAP authentication. This is applicable only when the Authentication Method is set to CHAP.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIChapUsername" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIConnectRetry"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The number of times to retry the iSCSI connection. Zero means no retries.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIConnectRetry" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 16.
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
"iSCSIBootSources[]/iSCSIConnectTimeoutMS"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The iSCSI connection timeout value in milliseconds.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIConnectTimeoutMS" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 100 to 20000.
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
"iSCSIBootSources[]/iSCSIInitiatorGateway"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The gateway address of the iSCSI Initiator, if not configured via DHCP. The address must be an IPv4 or IPv6 address, depending on the IP Address Type.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIInitiatorGateway" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIInitiatorInfoViaDHCP"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">If enabled, the iSCSI Initiator information is configured from DHCP. Otherwise, the iSCSI initiator information must be statically configured.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIInitiatorInfoViaDHCP" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIInitiatorIpAddress"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The IP Address of the iSCSI Initiator, if not configured via DHCP. The Initiator IP Address is always auto-assigned if IP address type is IPv6. The address must be an IPv4 or IPv6 address, depending on the IP Address Type.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIInitiatorIpAddress" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIInitiatorNetmask"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The subnet mask of the iSCSI Initiator, if not configured via DHCP. The address must be an IPv4.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIInitiatorNetmask" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIIpAddressType"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The iSCSI IP Address type. If set to Auto, IPv4 will be attempted first, followed by IPv6.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIIpAddressType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"IPv4"
"IPv6"
"Auto"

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
"iSCSIBootSources[]/iSCSINicSource"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">A BIOS Attribute that describes this selected NIC instance. This must match one of the possible values listed in the iSCSINicSources array.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSINicSource" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIReverseChapSecret"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The password needed for reverse CHAP authentication (from the target to the initiator). This is applicable only when the Authentication Method is set to CHAP, and the CHAP Type is set to Mutual.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIReverseChapSecret" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIReverseChapUsername"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">User Name for reverse CHAP authentication (from the target to the initiator). This is applicable only when the Authentication Method is set to CHAP, and the CHAP Type is set to Mutual.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIReverseChapUsername" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSITargetInfoViaDHCP"
</h3>
<div>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">If enabled, the iSCSI target information are configured from DHCP. Otherwise, the iSCSI target information must be statically configured.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSITargetInfoViaDHCP" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSITargetIpAddress"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The IP Address of the iSCSI Target, if not obtained from DHCP. The address must be an IPv4 or IPv6 address, depending on the IP Address Type.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSITargetIpAddress" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSITargetName"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The worldwide unique iSCSI Qualified Name (IQN) of this iSCSI target. Only the IQN format is accepted. EUI format is not supported (for example, 'iqn.1991-05.com.microsoft:iscsitarget-iscsidisk-target').</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSITargetName" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSITargetTcpPort"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The iSCSI Target TCP Port number, if not obtained from DHCP.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSITargetTcpPort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 65535.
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
"iSCSIInitiatorName"
</h3>
This property is a member of [HpiSCSISoftwareInitiator](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type)

<div class="PropertyDescription">The worldwide unique iSCSI Qualified Name (IQN) of this iSCSI Initiator. Only IQN format is accepted. EUI format is not supported (for example, 'iqn.1986-03.com.hp:init.sn-123456').</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIInitiatorName" class="ExternalDoc">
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
