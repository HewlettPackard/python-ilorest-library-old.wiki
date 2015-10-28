# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="LogService">
"LogService" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/LogServices/IEL ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Managers/{item}/LogServices/IEL)
[/rest/v1/Systems/{item}/LogServices/IML](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/LogServices/IML)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="LogService" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"LogService" defines the following properties:
</p>
<h3 class="PropertyName">
"MaxNumberOfRecords"
</h3>

This property is a member of [LogService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogService-Resource-Type)#logservice-resource-type)

<div class="PropertyDescription">The maximum number of log entries.</div>
</div>
<div id="LogService:MaxNumberOfRecords" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
greater than or equal to 0.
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
"OverWritePolicy"
</h3>
This property is a member of [LogService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogService-Resource-Type)#logservice-resource-type)
<div class="PropertyDescription">When the log is full, the overwrite policy is enforced.</div>
</div>
<div id="LogService:OverWritePolicy" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Unknown"
"WrapsWhenFull"
"NeverOverwrites"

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
<h3 id="LogService:ClearLog" class="PropertyName">
POST Action "ClearLog"
</h3>
<div class="PropertyDescription"/>
<div id="LogService:ClearLog" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="LogService:ClearLog">
<p class="style1">
Clears the Integrated Management Log or iLO Event Log.

</code></pre>
<p><h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "ClearLog"}
</div>
