# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="AccountService">
"AccountService" Resource Type
</h2>

<h4>
Resource Instances
</h4>

[/rest/v1/AccountService ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/AccountService)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<p>This is the schema definition for the Account service. It represents the properties for this service and has links to the list of accounts.</p>

You may create an iLO account by building a request JSON object of type [ManagerAccount](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#ManagerAccount) and POSTing it to the Collection pointed to by the "Accounts" link. For Example:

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

This property is a member of [AccountService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(AccountServiceType)#accountservice-resource-type)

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
HTTP PATCH to resource with request JSON:
<div class="Code">{"Oem": {"Hp": {"AuthFailureLoggingThreshold": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/AuthFailureLoggingThreshold" on resource type <a href="#AccountService">AccountService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.


<h3 class="PropertyName">
"Oem/Hp/AuthFailureLoggingThreshold"
</h3>

This property is a member of [AccountService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(AccountServiceType)#accountservice-resource-type)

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

This property is a member of [AccountService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(AccountServiceType)#accountservice-resource-type)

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

This property is a member of [AccountService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(AccountServiceType)#accountservice-resource-type)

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

