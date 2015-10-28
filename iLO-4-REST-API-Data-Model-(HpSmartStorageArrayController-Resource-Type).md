# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpSmartStorageArrayController">
"HpSmartStorageArrayController" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item} ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item})

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<p>HpSmartStorageArrayController</p>
<div id="HpSmartStorageArrayController" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpSmartStorageArrayController" defines the following properties:
</p>
<h3 class="PropertyName">
"AdapterType"
</h3>

This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)

<div class="PropertyDescription">Type of Smart controller</div>
</div>
<div id="HpSmartStorageArrayController:AdapterType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"SmartArray"
"SmartHBA"
"DynamicSmartArray"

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
"ArrayCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The number of arrays configured on this controller</div>
</div>
<div id="HpSmartStorageArrayController:ArrayCount" class="ExternalDoc">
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
"BackupPowerSourceStatus"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The current status of the backup power source (battery, capacitor, megacell etc.)</div>
</div>
<div id="HpSmartStorageArrayController:BackupPowerSourceStatus" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Present"
"NotPresent"
"PresentAndCharged"
"PresentAndCharging"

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
"BootVolumePrimary"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The primary boot volume of this controller</div>
</div>
<div id="HpSmartStorageArrayController:BootVolumePrimary" class="ExternalDoc">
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
"BootVolumeSecondary"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The secondary boot volume of this controller</div>
</div>
<div id="HpSmartStorageArrayController:BootVolumeSecondary" class="ExternalDoc">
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
"CacheArrayCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The number of cache arrays configured on this controller</div>
</div>
<div id="HpSmartStorageArrayController:CacheArrayCount" class="ExternalDoc">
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
"CacheLogicalDriveCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The number of cache logical drives configured on this controller</div>
</div>
<div id="HpSmartStorageArrayController:CacheLogicalDriveCount" class="ExternalDoc">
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
"CacheMemorySizeMiB"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The total cache memory size for the controller in MiB</div>
</div>
<div id="HpSmartStorageArrayController:CacheMemorySizeMiB" class="ExternalDoc">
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
"CachePhysicalDriveCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The number of physical drives assigned as cache drives attached to this controller</div>
</div>
<div id="HpSmartStorageArrayController:CachePhysicalDriveCount" class="ExternalDoc">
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
"CurrentOperatingMode"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The current operating mode of the controller.</div>
</div>
<div id="HpSmartStorageArrayController:CurrentOperatingMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"RAID"
"HBA"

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
"CurrentParallelSurfaceScanCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Number of disks the controller is scanning in parallel</div>
</div>
<div id="HpSmartStorageArrayController:CurrentParallelSurfaceScanCount" class="ExternalDoc">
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
"DataLogicalDriveCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The number of data logical drives configured on this controller</div>
</div>
<div id="HpSmartStorageArrayController:DataLogicalDriveCount" class="ExternalDoc">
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
"DataPhysicalDriveCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The number of physical drives assigned as data drives attached to this controller</div>
</div>
<div id="HpSmartStorageArrayController:DataPhysicalDriveCount" class="ExternalDoc">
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
"DegradedPerformanceOptimization"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Enables the controller to attempt to improve performance on RAID 5/50/6(ADG)/60 logical drives when one or more physical drives in the logical drive are failed</div>
</div>
<div id="HpSmartStorageArrayController:DegradedPerformanceOptimization" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Enabled"
"Disabled"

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
"DriveWriteCache"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Enables or disables the write cache of the physical drives attached to the controller</div>
</div>
<div id="HpSmartStorageArrayController:DriveWriteCache" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Enabled"
"Disabled"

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
"ElevatorSort"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Enables the controller to sort requests to a physical drive</div>
</div>
<div id="HpSmartStorageArrayController:ElevatorSort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Enabled"
"Disabled"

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
"EncryptionBootPasswordSet"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if there is a boot password set, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionBootPasswordSet" class="ExternalDoc">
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
"EncryptionCryptoOfficerPasswordSet"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if a password has been set for the Encryption Crypto Officer, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionCryptoOfficerPasswordSet" class="ExternalDoc">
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
"EncryptionEnabled"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if encryption is currently enabled for this controller, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionEnabled" class="ExternalDoc">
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
"EncryptionFwLocked"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller firmware has been locked, preventing firmware updates, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionFwLocked" class="ExternalDoc">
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
"EncryptionHasLockedVolumes"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller has one or more volumes that are locked, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionHasLockedVolumes" class="ExternalDoc">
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
"EncryptionHasLockedVolumesMissingBootPassword"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if there are locked drives due to a missing boot password, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionHasLockedVolumesMissingBootPassword" class="ExternalDoc">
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
"EncryptionHasSuspendedVolumes"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller password has been temporarily suspended, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionHasSuspendedVolumes" class="ExternalDoc">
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
"EncryptionKekSet"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the Master Key has been set, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionKekSet" class="ExternalDoc">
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
"EncryptionLocalKeyCacheEnabled"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller caches encryption keys locally when a remote key manager is being used, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionLocalKeyCacheEnabled" class="ExternalDoc">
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
"EncryptionMixedVolumesEnabled"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller will allow plaintext and encrypted volumes to exist simultaneously, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionMixedVolumesEnabled" class="ExternalDoc">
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
"EncryptionPhysicalDriveCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The number of encrypted physical drives attached to the controller</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionPhysicalDriveCount" class="ExternalDoc">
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
"EncryptionRecoveryParamsSet"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the encryption password recovery question and answer have been set, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionRecoveryParamsSet" class="ExternalDoc">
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
"EncryptionStandaloneModeEnabled"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller manages encryption keys locally, false if a remote key manager is being used</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionStandaloneModeEnabled" class="ExternalDoc">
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
"EncryptionUserPasswordSet"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if a password has been set for the Encryption User, false otherwise.</div>
</div>
<div id="HpSmartStorageArrayController:EncryptionUserPasswordSet" class="ExternalDoc">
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
"ExpandPriority"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The level of priority that transformations have over handling current operating system requests</div>
</div>
<div id="HpSmartStorageArrayController:ExpandPriority" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"High"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Medium"
"Low"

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
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">This string represents the version of the firmware image.</div>
</div>
<div id="HpSmartStorageArrayController:FirmwareVersion/Current/VersionString" class="ExternalDoc">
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
"FlexibleLatencySchedulerSetting"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">This allows the controller to process certain high-latency requests after a delay that may time out when elevator sorting</div>
</div>
<div id="HpSmartStorageArrayController:FlexibleLatencySchedulerSetting" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Default"
"Low250"
"Middle100"
"Middle50"
"Aggressive30"
"Aggressive10"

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
"HardwareRevision"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The hardware revision of the controller</div>
</div>
<div id="HpSmartStorageArrayController:HardwareRevision" class="ExternalDoc">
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
"InconsistencyRepairPolicy"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Enables the controller to update data on RAID 6(ADG) and 60 volumes based on parity information when an inconsistency is discovered during surface scan</div>
</div>
<div id="HpSmartStorageArrayController:InconsistencyRepairPolicy" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Enabled"
"Disabled"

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
"IsBootController"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if this controller is the OS boot controller, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:IsBootController" class="ExternalDoc">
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
"Location"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Location identifier</div>
</div>
<div id="HpSmartStorageArrayController:Location" class="ExternalDoc">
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
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Format for Location Identifier</div>
</div>
<div id="HpSmartStorageArrayController:LocationFormat" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"PCISlot"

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
"LogicalDriveCount"
</h3>
<div>
<h3 class="PropertyName">
"Manufacturer"
</h3>

This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The manufacturer of the controller</div>
</div>

<div id="HpSmartStorageArrayController:Manufacturer" class="ExternalDoc">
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
"MaxParallelSurfaceScanCount"
</h3>

This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Maximum number of disks that the controller supports scanning in parallel</div>
</div>

<div id="HpSmartStorageArrayController:MaxParallelSurfaceScanCount" class="ExternalDoc">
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
"Model"
</h3>

This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The model number for the controller</div>
</div>

<div id="HpSmartStorageArrayController:Model" class="ExternalDoc">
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
"OperatingModeAfterReboot"
</h3>

This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The operating mode the controller will be functioning in (RAID versus HBA) after a reboot</div>
</div>

<div id="HpSmartStorageArrayController:OperatingModeAfterReboot" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

"RAID"
"HBA"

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
"ParallelSurfaceScanSupported"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller supports scanning multiple disk surfaces</div>
</div>
<div id="HpSmartStorageArrayController:ParallelSurfaceScanSupported" class="ExternalDoc">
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
"PhysicalDriveCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The number of physical drives attached to this controller</div>
</div>
<div id="HpSmartStorageArrayController:PhysicalDriveCount" class="ExternalDoc">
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
"PowerModeAfterReboot"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The power mode of the controller after a reboot</div>
</div>
<div id="HpSmartStorageArrayController:PowerModeAfterReboot" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Invalid"
"Low"
"LowAutomated"
"Performant"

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
"PowerModeConfigured"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The current power mode of the controller</div>
</div>
<div id="HpSmartStorageArrayController:PowerModeConfigured" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Invalid"
"Low"

"LowAutomated"
"Performant"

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
"PowerModeWarningChangedDrive"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller's drive configuration has changed while using configuration based power settings, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:PowerModeWarningChangedDrive" class="ExternalDoc">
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
"PowerModeWarningChangedMode"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller has a new power mode configured, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:PowerModeWarningChangedMode" class="ExternalDoc">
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
"PowerModeWarningReboot"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if a reboot is required to change the active power mode on the controller, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:PowerModeWarningReboot" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"NotRequired"
"RequiredNoReason"
"RequiredPowerSavings"
"RequiredPerformance"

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
"PowerModeWarningTemperature"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">True if the controller has crossed a critical temperature threshold and performance has been reduced to prevent damage to the controller, false otherwise</div>
</div>
<div id="HpSmartStorageArrayController:PowerModeWarningTemperature" class="ExternalDoc">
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
"PredictiveSpareRebuild"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Enables or disables predictive spare rebuild mode</div>
</div>
<div id="HpSmartStorageArrayController:PredictiveSpareRebuild" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Enabled"
"Disabled"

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
"QueueDepth"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">This sets the maximum number of requests the controller will submit to a drive at any given time</div>
</div>
<div id="HpSmartStorageArrayController:QueueDepth" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"2"
"4"

"8"
"16"
"32"
"Automatic"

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
"RebuildPriority"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The level of priority that rebuilds have over handling current operating system requests</div>
</div>
<div id="HpSmartStorageArrayController:RebuildPriority" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"High"
"Medium"
"Low"
"RapidHigh"
"RapidMediumHigh"
"RapidMedium"
"RapidLow"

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
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The serial number for this controller</div>
</div>
<div id="HpSmartStorageArrayController:SerialNumber" class="ExternalDoc">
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
"SoftwareRaidHbaFirmwareRev"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The firmware version of the underlying HBA that is being used by the software RAID stack</div>
</div>
<div id="HpSmartStorageArrayController:SoftwareRaidHbaFirmwareRev" class="ExternalDoc">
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
"SoftwareRaidHbaModeOptionRomRev"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The option ROM firmware version used to bootstrap the software RAID stack</div>
</div>
<div id="HpSmartStorageArrayController:SoftwareRaidHbaModeOptionRomRev" class="ExternalDoc">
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
"SparePhysicalDriveCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">he number of physical drives assigned as spare drives attached to this controller</div>
</div>
<div id="HpSmartStorageArrayController:SparePhysicalDriveCount" class="ExternalDoc">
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
"Status/Health"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="HpSmartStorageArrayController:Status/Health" class="ExternalDoc">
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
"Status/HealthRollUp"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpSmartStorageArrayController:Status/HealthRollUp" class="ExternalDoc">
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
"Status/HealthRollup"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpSmartStorageArrayController:Status/HealthRollup" class="ExternalDoc">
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
"Status/State"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="HpSmartStorageArrayController:Status/State" class="ExternalDoc">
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
"SurfaceScanAnalysisPriority"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">Priority that the controller takes to find and correct disk surface errors</div>
</div>
<div id="HpSmartStorageArrayController:SurfaceScanAnalysisPriority" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Disabled"
"High"
"Medium"
"Low"
"Idle"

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
"UnassignedPhysicalDriveCount"
</h3>
This property is a member of [HpSmartStorageArrayController](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type)
<div class="PropertyDescription">The number of unassigned physical drives attached to this controller</div>
</div>
<div id="HpSmartStorageArrayController:UnassignedPhysicalDriveCount" class="ExternalDoc">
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
