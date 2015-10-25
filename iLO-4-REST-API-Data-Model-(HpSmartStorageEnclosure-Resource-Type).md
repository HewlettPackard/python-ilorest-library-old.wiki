# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpSmartStorageStorageEnclosure">
"HpSmartStorageStorageEnclosure" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures/{item}</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p>HpSmartStorageStorageEnclosure</p>

<div id="HpSmartStorageStorageEnclosure" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"HpSmartStorageStorageEnclosure" defines the following properties:
</p>

<h3 class="PropertyName">
"DriveBayCount"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">Number of drive bays supported within the storage enclosure</div>
</div>

<div id="HpSmartStorageStorageEnclosure:DriveBayCount" class="ExternalDoc">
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
"EnclosureLogicalID"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">Unique ID for the storage enclosure</div>
</div>

<div id="HpSmartStorageStorageEnclosure:EnclosureLogicalID" class="ExternalDoc">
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
"FirmwareVersion/Current/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">This string represents the version of the firmware image.</div>
</div>

<div id="HpSmartStorageStorageEnclosure:FirmwareVersion/Current/VersionString" class="ExternalDoc">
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
"Location"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">Location identifier</div>
</div>

<div id="HpSmartStorageStorageEnclosure:Location" class="ExternalDoc">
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
"LocationFormat"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">Format for Location Identifier</div>
</div>

<div id="HpSmartStorageStorageEnclosure:LocationFormat" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Controller:Box"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"SwitchPort:Box"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"SwitchPort:SwitchBay"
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
"Manufacturer"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">The manufacturer of the storage enclosure</div>
</div>
<div id="HpSmartStorageStorageEnclosure:Manufacturer" class="ExternalDoc">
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
"Model"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">The model string for the storage enclosure</div>
</div>
<div id="HpSmartStorageStorageEnclosure:Model" class="ExternalDoc">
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
"PartNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">Part number of this storage enclosure</div>
</div>
<div id="HpSmartStorageStorageEnclosure:PartNumber" class="ExternalDoc">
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
"SKU"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">SKU for the storage enclosure</div>
</div>
<div id="HpSmartStorageStorageEnclosure:SKU" class="ExternalDoc">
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
"SerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">The serial number for this storage enclosure</div>
</div>
<div id="HpSmartStorageStorageEnclosure:SerialNumber" class="ExternalDoc">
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
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="HpSmartStorageStorageEnclosure:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpSmartStorageStorageEnclosure:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpSmartStorageStorageEnclosure:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="HpSmartStorageStorageEnclosure:Status/State" class="ExternalDoc">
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
"SubEnclosureLocation"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a></p>
<div class="PropertyDescription">Location within the chassis if this storage enclosure is part of a larger chassis hosting multiple storage enclosures</div>
</div>
<div id="HpSmartStorageStorageEnclosure:SubEnclosureLocation" class="ExternalDoc">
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
<div></div></p>