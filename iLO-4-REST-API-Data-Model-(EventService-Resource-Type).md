# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)


<h2 class="ResourceTypeName" id="EventService">
"EventService" Resource Type
</h2>

<h4>
Resource Instances
</h4>

[/rest/v1/EventService](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/EventService)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<p>This is the schema definition for the Event Service. It represents the properties for the service itself and has links to the actual list of subscriptions.</p>

<div id="EventService" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"EventService" defines the following properties:
</p>

<h3 class="PropertyName">
"DeliveryRetryAttempts"
</h3>

This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This is the number of attempts an event posting is retried before the subscription is terminated.</div>
</div>

<div id="EventService:DeliveryRetryAttempts" class="ExternalDoc">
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
"DeliveryRetryIntervalInSeconds"
</h3>

This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This represents the number of seconds between retry attempts for sending any given Event</div>
</div>

<div id="EventService:DeliveryRetryIntervalInSeconds" class="ExternalDoc">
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
"DeliveryRetryIntervalSeconds"
</h3>

This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This represents the number of seconds between retry attempts for sending any given Event</div>
</div>

<div id="EventService:DeliveryRetryIntervalSeconds" class="ExternalDoc">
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
"Oem/Hp/RequestedMaxEventsToQueueDefault"
</h3>

This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This represents the default number of events the service should queue.</div>
</div>

<div id="EventService:Oem/Hp/RequestedMaxEventsToQueueDefault" class="ExternalDoc">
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
"Oem/Hp/RetireOldEventInMinutesDefault"
</h3>

This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This represents the default number of minutes until an event is expired.</div>
</div>

<div id="EventService:Oem/Hp/RetireOldEventInMinutesDefault" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>

<h3 class="PropertyName">
"Oem/Hp/TTLCountDefault"
</h3>

This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">The default number of TTLUnits until this listener destination subscription expires. It may be renewed prior to expire to reset the Time to Live counter. The value 999999 is reserved to mean a perpetual subscription.</div>
</div>

<div id="EventService:Oem/Hp/TTLCountDefault" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 999999.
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
"Oem/Hp/TTLUnitsDefault"
</h3>

This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">The default time unit used to measure the subscription time of this listener destination. This is the units for TTLCount and is used to express the subscription lifetime of the listener destination.</div>
</div>

<div id="EventService:Oem/Hp/TTLUnitsDefault" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"seconds"
"minutes"
"days"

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
"Status/Health"
</h3>
This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="EventService:Status/Health" class="ExternalDoc">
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
This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="EventService:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="EventService:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="EventService:Status/State" class="ExternalDoc">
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
"Absent"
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
"SubscriptionRemovalAction"
</h3>
This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This property indicates what the service will do to an event subscription after the number of delivery retry attempts has been exhausted.</div>
</div>
<div id="EventService:SubscriptionRemovalAction" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Remove"
"Disable"
"Ignore"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SubscriptionRemovalTimeIntervalInMinutes"
</h3>
This property is a member of [EventService](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type)

<div class="PropertyDescription">This is the minimum amount of time after the failed events that the service will wait before doing the SubscriptionRemovalAction.</div>
</div>
<div id="EventService:SubscriptionRemovalTimeIntervalInMinutes" class="ExternalDoc">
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
<h3 id="EventService:SubmitTestEvent" class="PropertyName">
POST Action "SubmitTestEvent"
</h3>
<div class="PropertyDescription"/>
<div id="EventService:SubmitTestEvent" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="EventService:SubmitTestEvent">
<p class="style1">
Causes iLO 4 to submit a test event to any subscribed event recievers.
</code></pre>
<p><h4 class="PropertyName">
Parameter "EventType"
</h4>
<p>
"EventType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"StatusChange"
</td>
</tr>
<tr>
<td class="EnumValue">
"ResourceUpdated"
</td>
</tr>
<tr>
<td class="EnumValue">
"ResourceAdded"
</td>
</tr>
<tr>
<td class="EnumValue">
"ResourceRemoved"
</td>
</tr>
<tr>
<td class="EnumValue">
"Alert"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "EventID"
</h4>
<p>
"EventID" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "EventTimestamp"
</h4>
<p>
"EventTimestamp" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;date-time&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "Severity"
</h4>
<p>
"Severity" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"OK"
</td>
</tr>
<tr>
<td class="EnumValue">
"Warning"
</td>
</tr>
<tr>
<td class="EnumValue">
"Critical"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "Message"
</h4>
<p>
"Message" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "MessageID"
</h4>
<p>
"MessageID" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "MessageArgs"
</h4>
<p>
"MessageArgs" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
An array of string values
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "OriginOfCondition"
</h4>
<p>
"OriginOfCondition" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "SubmitTestEvent", 
"EventType": "StatusChange", 
"EventID": "&lt;string&gt;", 
"EventTimestamp": "&lt;date-time&gt;", 
"Severity": "OK", 
"Message": "&lt;string&gt;", 
"MessageID": "&lt;string&gt;", 
"MessageArgs": [&lt;"string"&gt;], 
"OriginOfCondition": "&lt;string&gt;"}
</div>
