# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpSecureBoot">
"HpSecureBoot" Resource Type
</h2>
<h4>
Resource Instances
</h4>


[/rest/v1/Systems/{item}/SecureBoot ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/SecureBoot)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="HpSecureBoot" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpSecureBoot" defines the following properties:
</p>
<h3 class="PropertyName">
"ResetAllKeys"
</h3>

This property is a member of [HpSecureBoot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSecureBoot-Resource-Type)#hpsecureboot-resource-type)

<div class="PropertyDescription">If true, clear all Secure Boot keys on next boot.</div>
</div>
<div id="HpSecureBoot:ResetAllKeys" class="ExternalDoc">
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
<div class="Code">{"ResetAllKeys": true}</div>
<p>
The property "ResetAllKeys" on resource type <a href="#HpSecureBoot">HpSecureBoot</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"ResetToDefaultKeys"
</h3>
This property is a member of [HpSecureBoot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSecureBoot-Resource-Type)#hpsecureboot-resource-type)
<div class="PropertyDescription">If true, reset to default Secure Boot keys on next boot.</div>
</div>
<div id="HpSecureBoot:ResetToDefaultKeys" class="ExternalDoc">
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
<div class="Code">{"ResetToDefaultKeys": true}</div>
<p>
The property "ResetToDefaultKeys" on resource type <a href="#HpSecureBoot">HpSecureBoot</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SecureBootCurrentState"
</h3>
This property is a member of [HpSecureBoot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSecureBoot-Resource-Type)#hpsecureboot-resource-type)
<div class="PropertyDescription">Current enabled state of Secure Boot</div>
</div>
<div id="HpSecureBoot:SecureBootCurrentState" class="ExternalDoc">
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
"SecureBootEnable"
</h3>
This property is a member of [HpSecureBoot](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSecureBoot-Resource-Type)#hpsecureboot-resource-type)
<div class="PropertyDescription">Enable or disable UEFI Secure Boot (takes effect on next boot).</div>
</div>
<div id="HpSecureBoot:SecureBootEnable" class="ExternalDoc">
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
<div class="Code">{"SecureBootEnable": true}</div>
<p>
The property "SecureBootEnable" on resource type <a href="#HpSecureBoot">HpSecureBoot</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
