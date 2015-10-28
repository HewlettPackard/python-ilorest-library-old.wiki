# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="FwSwVersionInventory">
"FwSwVersionInventory" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Systems/{item}/FirmwareInventory ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/FirmwareInventory)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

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
</code></pre>
<p><p>
"FwSwVersionInventory" defines the following properties:
</p>
<h3 class="PropertyName">
"Current/{FirmwareItem}[]/0/AuthenticationRequired"
</h3>
<div>
<p>
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
This property is a member of [FwSwVersionInventory](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type)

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
