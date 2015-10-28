# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="LogEntry">
"LogEntry" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item} ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item})

[/rest/v1/Systems/{item}/LogServices/IML/Entries/{item} ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/LogServices/IML/Entries/{item})

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="LogEntry" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="LogEntry">
Resources of type "LogEntry" are members of a log entry parent collection. For the Integrated Management Log (IML) a client may create a Maintenance Note log entry by performing a POST of a JSON object to the parent log entry collection with the following format: {"EntryCode": "Maintenance", "Message":"text message here"}
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p>
"LogEntry" defines the following properties:
</p>
<h3 class="PropertyName">
"Created"
</h3>

This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)

<div class="PropertyDescription">The date and time when the log entry was created, for example, 2014-04-15T00:38:00Z.</div>
</div>
<div id="LogEntry:Created" class="ExternalDoc">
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
"EntryType"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The log entry type.</div>
</div>
<div id="LogEntry:EntryType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Oem"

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
"Message"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The log entry details.</div>
</div>
<div id="LogEntry:Message" class="ExternalDoc">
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
"Number"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The number of duplicate log entries, with the possible exception of timestamps, that are not in the collection.</div>
</div>
<div id="LogEntry:Number" class="ExternalDoc">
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
"Oem/Hp/Class"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The IML event class.</div>
</div>
<div id="LogEntry:Oem/Hp/Class" class="ExternalDoc">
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
"Oem/Hp/Code"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The IML event code.</div>
</div>
<div id="LogEntry:Oem/Hp/Code" class="ExternalDoc">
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
"Oem/Hp/Repaired"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The repaired status of the IML event.</div>
</div>
<div id="LogEntry:Oem/Hp/Repaired" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"Repaired": true}}}</div>
<p>
The property "Oem/Hp/Repaired" on resource type <a href="#LogEntry">LogEntry</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/Updated"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The date and time of the latest log entry update, for example, 2014-04-15T00:38:00Z.</div>
</div>
<div id="LogEntry:Oem/Hp/Updated" class="ExternalDoc">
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
"OemRecordFormat"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The format of an OEM record.</div>
</div>
<div id="LogEntry:OemRecordFormat" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Hp-IML"
"Hp-iLOEventLog"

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
"RecordId"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The log entry ID.</div>
</div>
<div id="LogEntry:RecordId" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Severity"
</h3>
This property is a member of [LogEntry](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type)
<div class="PropertyDescription">The log entry severity.</div>
</div>
<div id="LogEntry:Severity" class="ExternalDoc">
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
<div></div>
