# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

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
