# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)


<h2 class="ResourceTypeName" id="EventService">
"EventService" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/EventService">/rest/v1/EventService</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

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

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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

<table><tr><td class="EnumValue">
"seconds"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"minutes"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"days"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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
This property is a member of <a href="#EventService">EventService</a></p>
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
This property is a member of <a href="#EventService">EventService</a></p>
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
This property is a member of <a href="#EventService">EventService</a></p>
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
"SubscriptionRemovalAction"
</h3>
<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Remove"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disable"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Ignore"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SubscriptionRemovalTimeIntervalInMinutes"
</h3>
<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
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
</p>
</div></p>
<pre><code>&lt;/div&gt;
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
<h2 class="ResourceTypeName" id="ExtendedInfo">
"ExtendedInfo" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This is the schema definition for the Extended Error. Extended errors can be returned in the body of operation responses. They augment the HTTP error codes with more meaningful information about why the error occurred.</p>
<div id="ExtendedInfo" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"ExtendedInfo" defines the following properties:
</p>
<h3 class="PropertyName">
"Messages[]/Message"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The human readable message, if provided.</div>
</div>
<div id="ExtendedInfo:Messages[]/Message" class="ExternalDoc">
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
"Messages[]/MessageID"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The key for this message that can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:Messages[]/MessageID" class="ExternalDoc">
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
"Messages[]/MessageId"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The key for this message that can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:Messages[]/MessageId" class="ExternalDoc">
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
"Messages[]/Resolution"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">Provides suggestions for how to resolve the situation that caused the error.</div>
</div>
<div id="ExtendedInfo:Messages[]/Resolution" class="ExternalDoc">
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
"Messages[]/Severity"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The severity of the errors.</div>
</div>
<div id="ExtendedInfo:Messages[]/Severity" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"error/@Message.ExtendedInfo[]/Message"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The human readable message, if provided.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/Message" class="ExternalDoc">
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
"error/@Message.ExtendedInfo[]/MessageID"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The key for this message that can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/MessageID" class="ExternalDoc">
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
"error/@Message.ExtendedInfo[]/MessageId"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The key for this message that can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/MessageId" class="ExternalDoc">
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
"error/@Message.ExtendedInfo[]/Resolution"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">Provides suggestions for how to resolve the situation that caused the error.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/Resolution" class="ExternalDoc">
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
"error/@Message.ExtendedInfo[]/Severity"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The severity of the errors.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/Severity" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"error/code"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">This is the key for this message which can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:error/code" class="ExternalDoc">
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
"error/message"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">This is the human readable message, if provided.</div>
</div>
<div id="ExtendedInfo:error/message" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="FwSwVersionInventory">
"FwSwVersionInventory" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/FirmwareInventory">/rest/v1/Systems/{item}/FirmwareInventory</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="FwSwVersionInventory" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="FwSwVersionInventory">
The FwSwVersionInventory resource publishes an inventory of current firmware versions on a specific ComputerSystem.&#160; The list of firmware items will vary by server model and configuration, but some common items include:<br/>
<ul>
<li>SystemRomActive:&#160; The currently active BIOS image</li>
<li>SystemRomBackup:&#160; The backup BIOS image</li>
<li>SystemBMC:&#160; The iLO 4 firmware version</li>
<li>&lt;PCI-ID&gt;:&#160; PCI Devices are represented by PCI vendor/device/sub-vendor/sub-device ID (e.g. "14e416a2103c22fa" for HP FlexFabric 10Gb 2-port 536FLB Adapter)</li>
</ul>
The "Name" property contains the user-readable firmware item name.
&#160;
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p>
"FwSwVersionInventory" defines the following properties:
</p>
<h3 class="PropertyName">
"Current/{FirmwareItem}[]/0/AuthenticationRequired"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">Determines if the item requires authentication to update.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/AuthenticationRequired" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/ImageSizeBytes"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The size of the item's firmware image in bytes.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/ImageSizeBytes" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/InUse"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">Determines if the item is in use.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/InUse" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/Key"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The family-specific key of the firmware item used for correlation to a component database.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/Key" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/Location"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The location of the item.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/Location" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/ResetRequired"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">An update of this item requires a device reset to become active.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/ResetRequired" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/UEFIDevicePaths"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The UEFI Device Path of the item.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/UEFIDevicePaths" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Array</div>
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
"Current/{FirmwareItem}[]/0/UEFIImage"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">Determines if the item uses a UEFI firmware image.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/UEFIImage" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/Updateable"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">Determines if the item is updatable.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/Updateable" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/Version"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">A version number used for greater-than, less-than, equality comparison.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/Version" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The user-displayable version of the firmware item in string format</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/VersionString" class="ExternalDoc">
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
<div></div>
<h2 class="ResourceTypeName" id="HPPowerMeter">
"HPPowerMeter" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis/{item}/Power/FastPowerMeter">/rest/v1/Chassis/{item}/Power/FastPowerMeter</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis/{item}/Power/PowerMeter">/rest/v1/Chassis/{item}/Power/PowerMeter</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HPPowerMeter" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HPPowerMeter" defines the following properties:
</p>
<h3 class="PropertyName">
"Average"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Average power across all samples, over the last 24 hours.</div>
</div>
<div id="HPPowerMeter:Average" class="ExternalDoc">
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
"Maximum"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Maximum power across all samples, taken from the 24 hour history.</div>
</div>
<div id="HPPowerMeter:Maximum" class="ExternalDoc">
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
"Minimum"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Minimum power across all samples, taken from the 24 hour history.</div>
</div>
<div id="HPPowerMeter:Minimum" class="ExternalDoc">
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
"PowerDetail[]/AmbTemp"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Ambient temperature, in degrees Celsius.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/AmbTemp" class="ExternalDoc">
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
"PowerDetail[]/Average"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Average power over the sample time.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Average" class="ExternalDoc">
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
"PowerDetail[]/Cap"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Overall power cap for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Cap" class="ExternalDoc">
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
"PowerDetail[]/CpuAvgFreq"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU average frequency of the power supply.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuAvgFreq" class="ExternalDoc">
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
"PowerDetail[]/CpuCapLim"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU cap limit for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuCapLim" class="ExternalDoc">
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
"PowerDetail[]/CpuMax"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU maximum power consumed by the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuMax" class="ExternalDoc">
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
"PowerDetail[]/CpuPwrSavLim"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU power-saving limit for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuPwrSavLim" class="ExternalDoc">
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
"PowerDetail[]/CpuUtil"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU power utilization.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuUtil" class="ExternalDoc">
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
"PowerDetail[]/Minimum"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Minimum power over the sample time.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Minimum" class="ExternalDoc">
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
"PowerDetail[]/Peak"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Peak power over the sample time.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Peak" class="ExternalDoc">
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
"PowerDetail[]/PrMode"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Power regulator mode, which can be OS Control, Static High, Static Low or Dynamic.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/PrMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"dyn"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"min"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"max"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"osc"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerDetail[]/PunCap"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Punitive cap for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/PunCap" class="ExternalDoc">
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
"PowerDetail[]/Time"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Time at which the power detail was captured.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Time" class="ExternalDoc">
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
"PowerDetail[]/UnachCap"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Unachievable cap for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/UnachCap" class="ExternalDoc">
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
"Samples"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Number of samples in the array.</div>
</div>
<div id="HPPowerMeter:Samples" class="ExternalDoc">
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
<div></div>
<h2 class="ResourceTypeName" id="HpBaseConfigs">
"HpBaseConfigs" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/BaseConfigs">/rest/v1/Systems/{item}/Bios/BaseConfigs</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs">/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs">/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpBaseConfigs" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpBaseConfigs" defines the following properties:
</p>
<h3 class="PropertyName">
"Capabilities/BaseConfig"
</h3>
<div>
<p>
This property is a member of <a href="#HpBaseConfigs">HpBaseConfigs</a></p>
<div class="PropertyDescription">True if the provider supports PUT/PATCH of the named BaseConfig.</div>
</div>
<div id="HpBaseConfigs:Capabilities/BaseConfig" class="ExternalDoc">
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
"Capabilities/BaseConfigs"
</h3>
<div>
<p>
This property is a member of <a href="#HpBaseConfigs">HpBaseConfigs</a></p>
<div class="PropertyDescription">True if the provider supports PUT/PATCH of the named BaseConfigs.</div>
</div>
<div id="HpBaseConfigs:Capabilities/BaseConfigs" class="ExternalDoc">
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
<div></div>
<h2 class="ResourceTypeName" id="HpBios">
"HpBios" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios">/rest/v1/Systems/{item}/Bios</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Settings">/rest/v1/Systems/{item}/Bios/Settings</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpBios" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="HpBios">
<p>
BIOS configuration settings vary with the server model and firmware version. The
per-server settings are described with <a href="#HpBios Attributes">HpBios Attributes</a>.
A GET of the BIOS settings will include a combination of properties from "HpBios"
and "HpBios Attributes".
</p>
<p>
For the modifiyable settings resource, you may PATCH or PUT the property "BaseConfig"
with the value "default" to cause the BIOS to revert to default settings on the
next reboot. The BIOS will revert to default settings and override them with any
other properties specified in the request payload. For example:
</p>
<div class="Code">
PUT {"BaseConfig": "default", "Slot3NicBoot7": "PxeBoot"}
</div>
<p>
To cause the BIOS to revert to defaults and also set Slot 3 NIC to boot to PXE.
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p>
"HpBios" defines the following properties:
</p>
<h3 class="PropertyName">
"AutoPowerOn"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This defines whether the system will automatically power on when power is applied.</div>
</div>
<div id="HpBios:AutoPowerOn" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AlwaysPowerOn"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AlwaysPowerOff"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RestoreLastState"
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
<div class="Code">{"AutoPowerOn": "AlwaysPowerOff"}</div>
<p>
The property "AutoPowerOn" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PowerOnDelay"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This defines how long the system waits to power on after AC power is applied. Will be null if AutoPowerOn is set to AlwaysPowerOff.</div>
</div>
<div id="HpBios:PowerOnDelay" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"None"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Random"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"15Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"30Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"45Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"60Sec"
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"PowerOnDelay": "30Sec"}</div>
<p>
The property "PowerOnDelay" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PowerRegulator"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">HP Power Regulator mode.</div>
</div>
<div id="HpBios:PowerRegulator" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DynamicPowerSavings"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"StaticLowPower"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"StaticHighPerf"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OsControl"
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
<div class="Code">{"PowerRegulator": "StaticHighPerf"}</div>
<p>
The property "PowerRegulator" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SwapROM"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">If true, ROM Selection will change from Current to Backup on next boot.</div>
</div>
<div id="HpBios:SwapROM" class="ExternalDoc">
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
<div class="Code">{"SwapROM": true}</div>
<p>
The property "SwapROM" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"TpmOpromMeasuring"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This allows enabling/disabling of TPM Option ROM Measurement.</div>
</div>
<div id="HpBios:TpmOpromMeasuring" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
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
<div class="Code">{"TpmOpromMeasuring": "Enabled"}</div>
<p>
The property "TpmOpromMeasuring" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"TpmState"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This indicates the current TPM state.</div>
</div>
<div id="HpBios:TpmState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NotPresent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentDisabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentEnabled"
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
<div class="Code">{"TpmState": "PresentDisabled"}</div>
<p>
The property "TpmState" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h2 class="ResourceTypeName" id="HpBios">
"HpBios" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios">/rest/v1/Systems/{item}/Bios</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Settings">/rest/v1/Systems/{item}/Bios/Settings</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpBios" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpBios" defines the following properties:
</p>
<h3 class="PropertyName">
"AttributeRegistry"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>
<div id="HpBios:AttributeRegistry" class="ExternalDoc">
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
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">ETag of this resource after the settings have been applied.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/ETag" class="ExternalDoc">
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
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Human-readable message.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/Message" class="ExternalDoc">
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
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Key for this message, which is used to look up the message in a message registry. The key is in the format &lt;registry&gt;.&lt;majorver&gt;.&lt;minorver&gt;:&lt;messagekey&gt;.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/MessageID" class="ExternalDoc">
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
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Instructions for resolving the issue that caused the error.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/Resolution" class="ExternalDoc">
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
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This is the severity of the errors.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/Severity" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SettingsResult/definitions/SettingsResult/Operation"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Details about the results of applying the settings.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Operation" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SettingsApply"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SettingsResult/definitions/SettingsResult/Time"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Time at which the settings were applied.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Time" class="ExternalDoc">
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
<div></div>
<h2 class="ResourceTypeName" id="HpBios Attributes">
"HpBios Attributes" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios">/rest/v1/Systems/{item}/Bios</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Settings">/rest/v1/Systems/{item}/Bios/Settings</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This registry defines a representation of HP BIOS Attribute instances</p>
<div id="HpBios Attributes" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpBios Attributes" defines the following properties:
</p>
<h3 class="PropertyName">
"AcpiRootBridgePxm"</p>
<pre><code> : Memory Proximity Reporting for I/O&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When enabled, the System ROM reports the proximity relationship between I/O devices and system memory to the operating system. Most operating systems can use this information to efficiently assign memory resources for devices, such as network controllers and storage devices. Additionally, certain I/O devices might not be able to take advantage of I/O handling benefits if their OS drivers are not properly optimized to support this feature. See your operating system and I/O device documentation for more details.</div>
</div>
<div id="HpBios Attributes:AcpiRootBridgePxm" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"AcpiSlit"</p>
<pre><code> : ACPI SLIT&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">The ACPI SLIT (System Locality Information Table) defines the relative access times between processors, memory subsystems, and I/O subsystems. Operating systems that support the SLIT can use this information to improve performance by allocating resources and workloads more efficiently.</div>
</div>
<div id="HpBios Attributes:AcpiSlit" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"AdjSecPrefetch"</p>
<pre><code> : Adjacent Sector Prefetch&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable the processor Adjacent Sector Prefetch feature. In some cases, setting this option to disabled can improve performance. Typically, setting this option to enabled provides better performance. Only disable this option after performing application benchmarking to verify improved performance in the environment.</div>
</div>
<div id="HpBios Attributes:AdjSecPrefetch" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"AdminEmail"</p>
<pre><code> : Administrator E-mail Address&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Enter the server administrator's e-mail address.</div>
</div>
<div id="HpBios Attributes:AdminEmail" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 28 characters in length.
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
</div>
<h3 class="PropertyName">
"AdminName"</p>
<pre><code> : Administrator Name&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Enter the server administrator's name text.</div>
</div>
<div id="HpBios Attributes:AdminName" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 28 characters in length.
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
</div>
<h3 class="PropertyName">
"AdminOtherInfo"</p>
<pre><code> : Administrator Other Information&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Enter the server administrator's information text.</div>
</div>
<div id="HpBios Attributes:AdminOtherInfo" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 28 characters in length.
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
</div>
<h3 class="PropertyName">
"AdminPassword"</p>
<pre><code> : Set Admin Password&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enter the administrator password to protect the server configuration. When this option is enabled, you are prompted for this password before being allowed to modify the configuration.</div>
</div>
<div id="HpBios Attributes:AdminPassword" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Password</div>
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
</div>
<h3 class="PropertyName">
"AdminPhone"</p>
<pre><code> : Administrator Phone Number&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Enter the server administrator's phone number text.</div>
</div>
<div id="HpBios Attributes:AdminPhone" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 28 characters in length.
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
</div>
<h3 class="PropertyName">
"AdvancedMemProtection"</p>
<pre><code> : Advanced Memory Protection&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure additional memory protection with ECC (Error Checking and Correcting). Options and support vary per system. Advanced ECC keeps all installed memory available for use while still protecting the system against all single-bit failures and certain multi-bit failures. Online Spare Memory enables a system to automatically map out a group of memory that is detected to be at an increased risk of receiving uncorrected memory errors based on an advanced analysis of corrected memory errors. The mapped out memory is automatically replaced by a spare group of memory without interrupting the system. Mirrored Memory provides the maximum protection against uncorrected memory errors that might otherwise result in a system failure. Lockstep Mode with DDDC Support keeps all installed memory available for use while error corrections are performed in cases of multiple DRAM device failures. This support enables protection beyond Advanced ECC. Enabling this option might impact memory performance.</div>
</div>
<div id="HpBios Attributes:AdvancedMemProtection" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AdvancedEcc"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Advanced ECC Support&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OnlineSpareAdvancedEcc"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Online Spare with Advanced ECC Support&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MirroredAdvancedEcc"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Mirrored Memory with Advanced ECC Support&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"AsrStatus"</p>
<pre><code> : ASR Status&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure the Automatic Server Recovery option, which enables the system to automatically reboot if the server locks up.</div>
</div>
<div id="HpBios Attributes:AsrStatus" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"AsrTimeoutMinutes"</p>
<pre><code> : ASR Timeout&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Automatic Server Recovery is enabled, you can use this option to set the time to wait before rebooting the server in the event of an operating system crash or server lockup.</div>
</div>
<div id="HpBios Attributes:AsrTimeoutMinutes" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"10"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;10 Minutes&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"15"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;15 Minutes&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"20"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;20 Minutes&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"30"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;30 Minutes&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"5"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;5 Minutes&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"AssetTagProtection"</p>
<pre><code> : Asset Tag Protection&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to lock Asset Tag information. When set to lock, the Asset Tag is not erased if the default system settings are restored.</div>
</div>
<div id="HpBios Attributes:AssetTagProtection" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Locked"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Locked&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unlocked"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Unlocked&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"AutoPowerOn"</p>
<pre><code> : Automatic Power-On&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure the server to automatically power on when AC power is applied to the system. By default, the system returns to its previous power state when AC power is restored after an AC power loss. This option causes the system to always returns to the "on" state whenever power is applied, even if the system is in the "off" state when power is lost.</div>
</div>
<div id="HpBios Attributes:AutoPowerOn" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AlwaysPowerOn"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Always Power on&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AlwaysPowerOff"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Always Power Off&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RestoreLastState"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Restore Last Power State&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"BootMode"</p>
<pre><code> : Boot Mode&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to select the boot mode of the system. Selecting UEFI Mode configures the system to boot Unified Extensible Firmware Interface (UEFI) compatible operating systems. Selecting Legacy BIOS Mode configures the system to boot traditional operating systems in Legacy BIOS compatibility mode. The operating system can only boot in the mode in which it is installed. The following options require booting in UEFI Boot Mode: Secure Boot, IPv6 PXE Boot, boot &gt; 2.2 TB Disks in AHCI SATA Mode, and Dynamic Smart Array RAID.</div>
</div>
<div id="HpBios Attributes:BootMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Uefi"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UEFI Mode&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LegacyBios"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Legacy BIOS Mode&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"BootOrderPolicy"</p>
<pre><code> : Boot Order Policy&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure how the system attempts to boot devices per the Boot Order when no bootable device is found. If configured to "Retry Boot Order Indefinitely," the system continuously attempts to process the Boot Order until a bootable device is found. If configured to "Attempt Boot Order Once," the system attempts to process all items in the Boot Order once. If configured for "Reset After Failed Boot Attempt," the system attempts to process all items in the Boot Order once, and then reboots the system.</div>
</div>
<div id="HpBios Attributes:BootOrderPolicy" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RetryIndefinitely"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Retry Boot Order Indefinitely&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AttemptOnce"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Attempt Boot Order Once&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ResetAfterFailed"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Reset After Failed Boot Attempt&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"ChannelInterleaving"</p>
<pre><code> : Channel Interleaving&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">You can only configure this option if the Power Profile is set to Custom. Use this option to modify the level of interleaving for which the memory system is configured. Typically, higher levels of memory interleaving result in maximum performance. However, reducing the level of interleaving can result in power savings.</div>
</div>
<div id="HpBios Attributes:ChannelInterleaving" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"CollabPowerControl"</p>
<pre><code> : Collaborative Power Control&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">For operating systems that support the Processor Clocking Control (PCC) Interface, enabling this option enables the Operating System to request processor frequency changes even if the Power Regulator option on the server configured for Dynamic Power Savings Mode. For Operating Systems that do not support the PCC Interface, or when the Power Regulator Mode is not configured for Dynamic Power Savings Mode, this option has no effect on system operation.</div>
</div>
<div id="HpBios Attributes:CollabPowerControl" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"ConsistentDevNaming"</p>
<pre><code> : Consistent Device Naming&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to select the level of Consistent Device Naming. On supported operating systems, NIC ports are named based on their location in the system. CDN Support for LOMs Only names Embedded NICs and FlexibleLOMs. Existing NIC connections retain their name until reinstalled under the OS environment.</div>
</div>
<div id="HpBios Attributes:ConsistentDevNaming" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LomsOnly"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;CDN Support for LOMs Only&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"CustomPostMessage"</p>
<pre><code> : Custom POST Message&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Enter a message to be displayed during system startup.</div>
</div>
<div id="HpBios Attributes:CustomPostMessage" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 62 characters in length.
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
</div>
<h3 class="PropertyName">
"DaylightSavingsTime"</p>
<pre><code> : Daylight Savings Time&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">This option controls the Daylight Savings Time (DST) adjustment to the displayed Local time. If this option is disabled, the displayed local time will not be adjusted for DST. If this option is enabled, the displayed local time will be advanced by one hour.</div>
</div>
<div id="HpBios Attributes:DaylightSavingsTime" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"DcuIpPrefetcher"</p>
<pre><code> : DCU IP Prefetcher&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable the processor DCU IP Prefetcher feature. In some cases, setting this option to disabled can improve performance. In most cases, the default value of enabled provides optimal performance. Only disable this option after performing application benchmarking to verify improved performance in the environment. </div>
</div>
<div id="HpBios Attributes:DcuIpPrefetcher" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"DcuStreamPrefetcher"
: DCU Stream Prefetcher</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable the processor DCU Stream Prefetcher feature. In some cases, setting this option to disabled can improve performance. Typically, setting this option to enabled provides better performance. Only disable this option after performing application benchmarking to verify improved performance in your environment.</div>
</div>

<div id="HpBios Attributes:DcuStreamPrefetcher" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Enabled"
</td><td class="EnumDescription"><!-- tag4 -->Enabled</td></tr><tr><td class="EnumValue">
"Disabled"
</td><td class="EnumDescription"><!-- tag4 -->Disabled</td></tr></table></div>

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
</div>

<h3 class="PropertyName">
"Dhcpv4"
: DHCPv4</h3>
<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When enabled, this option enables obtaining the pre-boot network IPv4 configuration from a DHCP server. Individual settings are not available.  When disa
