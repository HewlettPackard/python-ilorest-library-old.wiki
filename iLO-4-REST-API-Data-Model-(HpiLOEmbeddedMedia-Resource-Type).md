# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpiLOEmbeddedMedia">
"HpiLOEmbeddedMedia" Resource Type
</h2>

<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/EmbeddedMedia ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Managers/{item}/EmbeddedMedia)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="HpiLOEmbeddedMedia" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"HpiLOEmbeddedMedia" defines the following properties:
</p>

<h3 class="PropertyName">
"Controller/Firmware/Current/VersionString"
</h3>

This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">The current version of the embedded media controller.</div>
</div>

<div id="HpiLOEmbeddedMedia:Controller/Firmware/Current/VersionString" class="ExternalDoc">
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
"Controller/Status/Health"
</h3>

This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>

<div id="HpiLOEmbeddedMedia:Controller/Status/Health" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"OK"
"Warning"
"Critical"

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
"Controller/Status/HealthRollUp"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpiLOEmbeddedMedia:Controller/Status/HealthRollUp" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Controller/Status/HealthRollup"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpiLOEmbeddedMedia:Controller/Status/HealthRollup" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Controller/Status/State"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="HpiLOEmbeddedMedia:Controller/Status/State" class="ExternalDoc">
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
"SDCard/HpCertified"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">True if this is an HP-certified SD card.</div>
</div>
<div id="HpiLOEmbeddedMedia:SDCard/HpCertified" class="ExternalDoc">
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
"SDCard/LBACount"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">The LBA count.</div>
</div>
<div id="HpiLOEmbeddedMedia:SDCard/LBACount" class="ExternalDoc">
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
"SDCard/SizeString"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">The size of the SD card present in the server, in a readable format.</div>
</div>
<div id="HpiLOEmbeddedMedia:SDCard/SizeString" class="ExternalDoc">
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
"SDCard/Status/Health"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="HpiLOEmbeddedMedia:SDCard/Status/Health" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SDCard/Status/HealthRollUp"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpiLOEmbeddedMedia:SDCard/Status/HealthRollUp" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"OK"
"Warning"
;
"Critical"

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
"SDCard/Status/HealthRollup"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpiLOEmbeddedMedia:SDCard/Status/HealthRollup" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"SDCard/Status/State"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="HpiLOEmbeddedMedia:SDCard/Status/State" class="ExternalDoc">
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
"SDCard/WriteCount"
</h3>
This property is a member of [HpiLOEmbeddedMedia](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type)

<div class="PropertyDescription">The number of writes on the SD card. Rendered only if this is an HP-certified SD card. </div>
</div>
<div id="HpiLOEmbeddedMedia:SDCard/WriteCount" class="ExternalDoc">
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
<div></div></p>