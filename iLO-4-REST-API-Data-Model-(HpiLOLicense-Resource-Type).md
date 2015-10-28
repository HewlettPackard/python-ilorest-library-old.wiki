# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpiLOLicense">
"HpiLOLicense" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/LicenseService/{item} ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Managers/{item}/LicenseService/{item})

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.


<div id="HpiLOLicense" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="HpiLOLicense">
<p>
You may install an iLO license by POSTing a JSON object containing {"LicenseKey": "key-string"}
to the license service collection. PATCHing an existing LicenseKey property does not alter
the license.
</p>
"HpiLOLicense" defines the following properties:
</p>
<h3 class="PropertyName">
"License"
</h3>

This property is a member of [HpiLOLicense](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOLicense-Resource-Type)#hpilolicense-resource-type)

<div class="PropertyDescription">The name of the license installed on this management processor.</div>
</div>
<div id="HpiLOLicense:License" class="ExternalDoc">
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
"LicenseExpire"
</h3>
This property is a member of [HpiLOLicense](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOLicense-Resource-Type)#hpilolicense-resource-type)

<div class="PropertyDescription">The expiration information of the installed management processor license.</div>
</div>
<div id="HpiLOLicense:LicenseExpire" class="ExternalDoc">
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
"LicenseKey"
</h3>
This property is a member of [HpiLOLicense](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOLicense-Resource-Type)#hpilolicense-resource-type)

<div class="PropertyDescription">The license key installed on this management processor. License keys are 25 characters in length and contain both letters and numbers.Use POST method to collection of membertype HpiLOLicense to install / update the license</div>
</div>
<div id="HpiLOLicense:LicenseKey" class="ExternalDoc">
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
"LicenseType"
</h3>
This property is a member of [HpiLOLicense](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOLicense-Resource-Type)#hpilolicense-resource-type)

<div class="PropertyDescription">The type of license installed on this management processor.</div>
</div>
<div id="HpiLOLicense:LicenseType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Unlicensed"
"Evaluation"
"Perpetual"
"Subscription"
"Internal"
"Duration"
"Expired"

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
