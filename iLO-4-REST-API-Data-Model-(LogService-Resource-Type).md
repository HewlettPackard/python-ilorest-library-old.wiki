# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="LogService">
"LogService" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/LogServices/IEL">/rest/v1/Managers/{item}/LogServices/IEL</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/LogServices/IML">/rest/v1/Systems/{item}/LogServices/IML</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="LogService" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"LogService" defines the following properties:
</p>
<h3 class="PropertyName">
"MaxNumberOfRecords"
</h3>
<div>
<p>
This property is a member of <a href="#LogService">LogService</a></p>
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
"OverWritePolicy"
</h3>
<div>
<p>
This property is a member of <a href="#LogService">LogService</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unknown"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WrapsWhenFull"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NeverOverwrites"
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
<div></div>
<h3 id="LogService:ClearLog" class="PropertyName">
POST Action "ClearLog"
</h3>
<div class="PropertyDescription"/>
<div id="LogService:ClearLog" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="LogService:ClearLog">
<p class="style1">
Clears the Integrated Management Log or iLO Event Log.
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "ClearLog"}
</div>
