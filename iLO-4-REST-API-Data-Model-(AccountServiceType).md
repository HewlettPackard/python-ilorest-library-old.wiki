# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="AccountService">
"AccountService" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/AccountService">/rest/v1/AccountService</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p>This is the schema definition for the Account service. It represents the properties for this service and has links to the list of accounts.</p>

<div id="AccountService" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="AccountService">
<p>
You may create an iLO account by building a request JSON object of type <a href="#ManagerAccount">
ManagerAccount
</a> and POSTing it to the Collection pointed to by the "Accounts"
link. For Example:
</p>
<div class="Code">
POST {"UserName": "newuser", "Password": "newpassword", "Oem": {"Hp": {"Privileges":
{"RemoteConsolePriv": true, "VirtualMediaPriv": true, "UserConfigPriv": true, "iLOConfigPriv":
true, "VirtualPowerAndResetPriv": true}, "LoginName": "newuser"}}}
</div>
</div>
</div>

<p>
"AccountService" defines the following properties:
</p>

<h3 class="PropertyName">
"Oem/Hp/AuthFailureDelayTimeSeconds"
</h3>

<div>
<p>
This property is a member of <a href="#AccountService">AccountService</a></p>
<div class="PropertyDescription">The time in seconds to delay after AuthFailuresBeforeDelay+1 authentication attempts have failed. Values of 2, 5, 10, and 30 seconds are valid.</div>
</div>

<div id="AccountService:Oem/Hp/AuthFailureDelayTimeSeconds" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"AuthFailureDelayTimeSeconds": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/AuthFailureDelayTimeSeconds" on resource type <a href="#AccountService">AccountService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"Oem/Hp/AuthFailureLoggingThreshold"
</h3>

<div>
<p>
This property is a member of <a href="#AccountService">AccountService</a></p>
<div class="PropertyDescription">This property enables you to view and configure logging criteria for failed authentications. A failed login log entry is recorded after the configured number of attempts. 0 = feature disabled; 1-3 and 5 are allowable values.</div>
</div>

<div id="AccountService:Oem/Hp/AuthFailureLoggingThreshold" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="AccountService:Oem/Hp/AuthFailureLoggingThreshold">
<p>
"AuthFailureLoggingThreshold" may be PATCHed to the values 0, 1, 2, 3, or 5. The
value of 4 is not supported by iLO 4.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"AuthFailureLoggingThreshold": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/AuthFailureLoggingThreshold" on resource type <a href="#AccountService">AccountService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"Oem/Hp/AuthFailuresBeforeDelay"
</h3>

<div>
<p>
This property is a member of <a href="#AccountService">AccountService</a></p>
<div class="PropertyDescription">The number of failed authentication attempts allowed before authentication is delayed by AuthFailureDelayTimeSeconds. Values of 0, 1, 3, and 5 are valid, with 0 indicating delay after each authentication failure.</div>
</div>

<div id="AccountService:Oem/Hp/AuthFailuresBeforeDelay" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"AuthFailuresBeforeDelay": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/AuthFailuresBeforeDelay" on resource type <a href="#AccountService">AccountService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"Oem/Hp/MinPasswordLength"
</h3>

<div>
<p>
This property is a member of <a href="#AccountService">AccountService</a></p>
<div class="PropertyDescription">This property specifies the minimum number of characters allowed when a user password is set or changed. It must be a value from 0 to 39.</div>
</div>

<div id="AccountService:Oem/Hp/MinPasswordLength" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 39.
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
<div class="Code">{"Oem": {"Hp": {"MinPasswordLength": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/MinPasswordLength" on resource type <a href="#AccountService">AccountService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<div></div>

<h2 class="ResourceTypeName" id="BaseNetworkAdapter">
"BaseNetworkAdapter" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/NetworkAdapters/{item}">/rest/v1/Systems/{item}/NetworkAdapters/{item}</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p></p>

<div id="BaseNetworkAdapter" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"BaseNetworkAdapter" defines the following properties:
</p>

<h3 class="PropertyName">
"Firmware/Current/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This string represents the version of the firmware image.</div>
</div>

<div id="BaseNetworkAdapter:Firmware/Current/VersionString" class="ExternalDoc">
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

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">The device part number.</div>
</div>

<div id="BaseNetworkAdapter:PartNumber" class="ExternalDoc">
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
"PhysicalPorts[]/FullDuplex"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">Full-duplex data transmission means that data can be transmitted in both directions on a signal carrier at the same time.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/FullDuplex" class="ExternalDoc">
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
"PhysicalPorts[]/IPv4Addresses[]/Address"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This is the IPv4 Address.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/IPv4Addresses[]/Address" class="ExternalDoc">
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
"PhysicalPorts[]/IPv6Addresses[]/Address"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This is the IPv6 Address.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/IPv6Addresses[]/Address" class="ExternalDoc">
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
"PhysicalPorts[]/MacAddress"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">The port MAC address.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/MacAddress" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/BadReceives"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">A count of frames that were received by the adapter but which had an error. This counter is the sum of mib items cpqNicIfPhysAdapterAlignmentErrors, cpqNicIfPhysAdapterFCSErrors, cpqNicIfPhysAdapterFrameTooLongs, and cpqNicIfPhysAdapterInternalMacReceiveErrors. If this counter increments frequently, check the more detailed error statistics and take appropriate action.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/BadReceives" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/BadTransmits"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">A count of frames that were not transmitted by the adapter because of an error. This counter is the sum of MIB items cpqNicIfPhysAdapterDeferredTransmissions, cpqNicIfPhysAdapterLateCollisions, cpqNicIfPhysAdapterExcessiveCollisions, cpqNicIfPhysAdapterCarrierSenseErrors, and cpqNicIfPhysAdapterInternalMacTransmitErrors. If this counter increments frequently, check the more detailed error statistics and take appropriate action.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/BadTransmits" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/GoodReceives"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">A count of frames successfully received by the physical adapter.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/GoodReceives" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/GoodTransmits"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">A count of frames successfully transmitted by the physical adapter.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/GoodTransmits" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/StructuredName"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">PCI device structured name in UTF-8 format (e.g. 'NIC.LOM.1.1' - see PCIDevices in /rest/v1/Systems/x/PCIDevices - this comes from SMBIOS</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/StructuredName" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/Team"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">If a port is configured for NIC teaming, the name of the configured link between the physical ports that form a logical network adapter. This value is displayed for system NICs only (embedded and stand-up).</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/Team" class="ExternalDoc">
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
"PhysicalPorts[]/SpeedMbps"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">An estimate of the interface's current bandwidth in Megabits per second. For interfaces which do not vary in bandwidth or for those where no accurate estimation can be made, this object should contain the nominal bandwidth.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/SpeedMbps" class="ExternalDoc">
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
"PhysicalPorts[]/Status/Health"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Status/Health" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"OK"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Warning"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Critical"
</td><td class="EnumDescription"><!-- tag4 --></td></tr></table></div>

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
"PhysicalPorts[]/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="BaseNetworkAdapter:PhysicalPorts[]/Status/HealthRollUp" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Warning"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Critical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"PhysicalPorts[]/Status/HealthRollup"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="BaseNetworkAdapter:PhysicalPorts[]/Status/HealthRollup" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Warning"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Critical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"PhysicalPorts[]/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="BaseNetworkAdapter:PhysicalPorts[]/Status/State" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Offline"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"InTest"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Starting"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Absent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"PhysicalPorts[]/UEFIDevicePath"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">UEFIDevice Path for correlation purposes</div>
</div>
<div id="BaseNetworkAdapter:PhysicalPorts[]/UEFIDevicePath" class="ExternalDoc">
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
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">The device serial number.</div>
</div>
<div id="BaseNetworkAdapter:SerialNumber" class="ExternalDoc">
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
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="BaseNetworkAdapter:Status/Health" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Warning"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Critical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="BaseNetworkAdapter:Status/HealthRollUp" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Warning"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Critical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="BaseNetworkAdapter:Status/HealthRollup" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Warning"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Critical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="BaseNetworkAdapter:Status/State" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Offline"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"InTest"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Starting"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Absent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"StructuredName"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">PCI device structured name in UTF-8 format (e.g. 'NIC.LOM.1.1' - see PCIDevices in /rest/v1/Systems/x/PCIDevices - this comes from SMBIOS</div>
</div>
<div id="BaseNetworkAdapter:StructuredName" class="ExternalDoc">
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
"UEFIDevicePath"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">UEFIDevice Path for correlation purposes</div>
</div>
<div id="BaseNetworkAdapter:UEFIDevicePath" class="ExternalDoc">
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
<div></div></p>
