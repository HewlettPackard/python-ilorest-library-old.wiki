# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpSmartStorageArrayController">
"HpSmartStorageArrayController" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SmartArray"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SmartHBA"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DynamicSmartArray"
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
"ArrayCount"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Present"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NotPresent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentAndCharged"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentAndCharging"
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
"BootVolumePrimary"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RAID"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HBA"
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
"CurrentParallelSurfaceScanCount"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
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
"DriveWriteCache"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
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
"ElevatorSort"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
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
"EncryptionBootPasswordSet"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"High"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Medium"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Low"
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
"FirmwareVersion/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Default"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Low250"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Middle100"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Middle50"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Aggressive30"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Aggressive10"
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
"HardwareRevision"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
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
"IsBootController"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PCISlot"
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
"LogicalDriveCount"
</h3>
<div>
<h3 class="PropertyName">
"Manufacturer"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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

<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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

<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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

<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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

<table><tr><td class="EnumValue">
"RAID"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"HBA"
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
"ParallelSurfaceScanSupported"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Invalid"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Low"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LowAutomated"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Performant"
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
"PowerModeConfigured"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Invalid"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Low"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LowAutomated"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Performant"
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
"PowerModeWarningChangedDrive"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NotRequired"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RequiredNoReason"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RequiredPowerSavings"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RequiredPerformance"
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
"PowerModeWarningTemperature"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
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
"QueueDepth"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"8"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"16"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"32"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Automatic"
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
"RebuildPriority"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"High"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Medium"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Low"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RapidHigh"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RapidMediumHigh"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RapidMedium"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RapidLow"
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
"SerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
"SurfaceScanAnalysisPriority"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"High"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Medium"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Low"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Idle"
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
"UnassignedPhysicalDriveCount"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a></p>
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
<h2 class="ResourceTypeName" id="HpiLOEmbeddedMedia">
"HpiLOEmbeddedMedia" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/EmbeddedMedia">/rest/v1/Managers/{item}/EmbeddedMedia</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p></p>

<div id="HpiLOEmbeddedMedia" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"HpiLOEmbeddedMedia" defines the following properties:
</p>

<h3 class="PropertyName">
"Controller/Firmware/Current/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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

<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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

<table><tr><td class="EnumValue">
"OK"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Warning"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Critical"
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Controller/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
"Controller/Status/HealthRollup"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
"Controller/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
"SDCard/HpCertified"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
"SDCard/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
"SDCard/Status/HealthRollup"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
"SDCard/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
"SDCard/WriteCount"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a></p>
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
<div></div>
<h2 class="ResourceTypeName" id="HpiLOFederatedGroupCapping">
"HpiLOFederatedGroupCapping" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis/{item}/Power/FederatedGroupCapping">/rest/v1/Chassis/{item}/Power/FederatedGroupCapping</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpiLOFederatedGroupCapping" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpiLOFederatedGroupCapping" defines the following properties:
</p>
<h3 class="PropertyName">
"CapWatts"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederatedGroupCapping">HpiLOFederatedGroupCapping</a></p>
<div class="PropertyDescription">The configured power cap for all servers in a group. This value is 0 if the power cap is not configured.</div>
</div>
<div id="HpiLOFederatedGroupCapping:CapWatts" class="ExternalDoc">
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
"CapacityWatts"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederatedGroupCapping">HpiLOFederatedGroupCapping</a></p>
<div class="PropertyDescription">The total power supply capacity for all servers in a group.</div>
</div>
<div id="HpiLOFederatedGroupCapping:CapacityWatts" class="ExternalDoc">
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
"Throttle"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederatedGroupCapping">HpiLOFederatedGroupCapping</a></p>
<div class="PropertyDescription">High, Med, or Low based on the percentage of power usage.</div>
</div>
<div id="HpiLOFederatedGroupCapping:Throttle" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HpiLOFederationGroup">
"HpiLOFederationGroup" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/FederationGroups/{item}">/rest/v1/Managers/{item}/FederationGroups/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpiLOFederationGroup" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpiLOFederationGroup" defines the following properties:
</p>
<h3 class="PropertyName">
"Key"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a></p>
<div class="PropertyDescription">The password used by the Federation Group.</div>
</div>
<div id="HpiLOFederationGroup:Key" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Key": "&lt;string-value&gt;"}</div>
<p>
The property "Key" on resource type <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Privileges/LoginPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a></p>
<div class="PropertyDescription">Login privileges.</div>
</div>
<div id="HpiLOFederationGroup:Privileges/LoginPriv" class="ExternalDoc">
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
<div class="Code">{"Privileges": {"LoginPriv": true}}</div>
<p>
The property "Privileges/LoginPriv" on resource type <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Privileges/RemoteConsolePriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a></p>
<div class="PropertyDescription">Remote console privileges.</div>
</div>
<div id="HpiLOFederationGroup:Privileges/RemoteConsolePriv" class="ExternalDoc">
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
<div class="Code">{"Privileges": {"RemoteConsolePriv": true}}</div>
<p>
The property "Privileges/RemoteConsolePriv" on resource type <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Privileges/UserConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a></p>
<div class="PropertyDescription">User configuration privileges.</div>
</div>
<div id="HpiLOFederationGroup:Privileges/UserConfigPriv" class="ExternalDoc">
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
<div class="Code">{"Privileges": {"UserConfigPriv": true}}</div>
<p>
The property "Privileges/UserConfigPriv" on resource type <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Privileges/VirtualMediaPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a></p>
<div class="PropertyDescription">Virtual media privileges.</div>
</div>
<div id="HpiLOFederationGroup:Privileges/VirtualMediaPriv" class="ExternalDoc">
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
<div class="Code">{"Privileges": {"VirtualMediaPriv": true}}</div>
<p>
The property "Privileges/VirtualMediaPriv" on resource type <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Privileges/VirtualPowerAndResetPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a></p>
<div class="PropertyDescription">Virtual power and reset privileges.</div>
</div>
<div id="HpiLOFederationGroup:Privileges/VirtualPowerAndResetPriv" class="ExternalDoc">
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
<div class="Code">{"Privileges": {"VirtualPowerAndResetPriv": true}}</div>
<p>
The property "Privileges/VirtualPowerAndResetPriv" on resource type <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Privileges/iLOConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a></p>
<div class="PropertyDescription">The management processor configuration privileges.</div>
</div>
<div id="HpiLOFederationGroup:Privileges/iLOConfigPriv" class="ExternalDoc">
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
<div class="Code">{"Privileges": {"iLOConfigPriv": true}}</div>
<p>
The property "Privileges/iLOConfigPriv" on resource type <a href="#HpiLOFederationGroup">HpiLOFederationGroup</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h2 class="ResourceTypeName" id="HpiLOFederationPeers">
"HpiLOFederationPeers" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/FederationPeers/{item}">/rest/v1/Managers/{item}/FederationPeers/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpiLOFederationPeers" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpiLOFederationPeers" defines the following properties:
</p>
<h3 class="PropertyName">
"Peers[]/HttpErrorCode"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationPeers">HpiLOFederationPeers</a></p>
<div class="PropertyDescription">Error code for success or failure.</div>
</div>
<div id="HpiLOFederationPeers:Peers[]/HttpErrorCode" class="ExternalDoc">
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
"Peers[]/ManagerIPAddress"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationPeers">HpiLOFederationPeers</a></p>
<div class="PropertyDescription">Manager IP address of the federation peer.</div>
</div>
<div id="HpiLOFederationPeers:Peers[]/ManagerIPAddress" class="ExternalDoc">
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
"Peers[]/Time"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationPeers">HpiLOFederationPeers</a></p>
<div class="PropertyDescription">Time when the federation peer was added.</div>
</div>
<div id="HpiLOFederationPeers:Peers[]/Time" class="ExternalDoc">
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
"Peers[]/URL"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationPeers">HpiLOFederationPeers</a></p>
<div class="PropertyDescription">URL of the federation peer.</div>
</div>
<div id="HpiLOFederationPeers:Peers[]/URL" class="ExternalDoc">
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
"Peers[]/UUID"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFederationPeers">HpiLOFederationPeers</a></p>
<div class="PropertyDescription">UUID peers that are part of the federation group.</div>
</div>
<div id="HpiLOFederationPeers:Peers[]/UUID" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HpiLOFirmwareUpdate">
"HpiLOFirmwareUpdate" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/UpdateService">/rest/v1/Managers/{item}/UpdateService</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpiLOFirmwareUpdate" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpiLOFirmwareUpdate" defines the following properties:
</p>
<h3 class="PropertyName">
"Bootleg"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a></p>
<div class="PropertyDescription">Supplied bootleg text, if any, otherwise blank.</div>
</div>
<div id="HpiLOFirmwareUpdate:Bootleg" class="ExternalDoc">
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
</div></p>
<h3 class="PropertyName">
"Copyright"
</h3>

<div>
<p>
This property is a member of <a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a></p>
<div class="PropertyDescription">The copyright date of the firmware image.</div>
</div>

<div id="HpiLOFirmwareUpdate:Copyright" class="ExternalDoc">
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
"Details"
</h3>

<div>
<p>
This property is a member of <a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a></p>
<div class="PropertyDescription">Details about the current firmware flash status.</div>
</div>

<div id="HpiLOFirmwareUpdate:Details" class="ExternalDoc">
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
"Flags"
</h3>

<div>
<p>
This property is a member of <a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a></p>
<div class="PropertyDescription">Other flags.</div>
</div>

<div id="HpiLOFirmwareUpdate:Flags" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"NONE"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"RESET_ILO"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"REQUEST_SYSTEM_COLD_BOOT"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"REQUEST_SYSTEM_WARM_BOOT"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"DEFERRED_AUX_PWR_CYCLE"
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
"ImageSizeInBytes"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a></p>
<div class="PropertyDescription">The size of the firmware image (including any signatures) in bytes.</div>
</div>
<div id="HpiLOFirmwareUpdate:ImageSizeInBytes" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="HpiLOFirmwareUpdate:ImageSizeInBytes">
<p>
<em>Compatibility Note: "ImageSizeInBytes" is being removed from a future version of iLO firmware.</em>
</p>
</div>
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
"ImageType"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a></p>
<div class="PropertyDescription">Firmware flash image type.</div>
</div>
<div id="HpiLOFirmwareUpdate:ImageType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NO_DEVICE"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ILO_DEVICE"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ILO_DEVICE_FIRMWARE"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ILO_DEVICE_LANGPK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ILO_DEVICE_DEBUGGER"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BIOS_DEVICE"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SCD_DEVICE"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPLD_DEVICE"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CARB_DEVICE"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PM_DEVICE"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UNKNOWN"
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
"ProgressPercent"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a></p>
<div class="PropertyDescription">Firmware flash progress.</div>
</div>
<div id="HpiLOFirmwareUpdate:ProgressPercent" class="ExternalDoc">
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
"State"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a></p>
<div class="PropertyDescription">Current state of the firmware flash.</div>
</div>
<div id="HpiLOFirmwareUpdate:State" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IDLE"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UPLOADING"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PROGRESSING"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"COMPLETED"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ERROR"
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
"links/UpdateUri/extref"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a></p>
<div class="PropertyDescription">The URI of an external resource.</div>
</div>
<div id="HpiLOFirmwareUpdate:links/UpdateUri/extref" class="ExternalDoc">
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
<h3 id="HpiLOFirmwareUpdate:InstallFromURI" class="PropertyName">
POST Action "InstallFromURI"
</h3>
<div class="PropertyDescription"/>
<div id="HpiLOFirmwareUpdate:InstallFromURI" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="HpiLOFirmwareUpdate:InstallFromURI">
<p class="style1">
Causes iLO 4 to GET and flash the firmware image indicated by FirmwareURI.
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><h4 class="PropertyName">
Parameter "FirmwareURI"
</h4>
<p>
"FirmwareURI" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;uri&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "TPMOverrideFlag"
</h4>
<p>
"TPMOverrideFlag" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">true</td>
</tr>
<tr>
<td class="EnumValue">false</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "InstallFromURI", 
"FirmwareURI": "&lt;uri&gt;", 
"TPMOverrideFlag": true}
</div>
<h2 class="ResourceTypeName" id="HpiLOLicense">
"HpiLOLicense" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/LicenseService/{item}">/rest/v1/Managers/{item}/LicenseService/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpiLOLicense" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="HpiLOLicense">
<p>
You may install an iLO license by POSTing a JSON object containing {"LicenseKey": "key-string"}
to the license service collection. PATCHing an existing LicenseKey property does not alter
the license.
</p>
<p>
</p></div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p>
"HpiLOLicense" defines the following properties:
</p>
<h3 class="PropertyName">
"License"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOLicense">HpiLOLicense</a></p>
<div class="PropertyDescription">The name of the license installed on this management processor.</div>
</div>
<div id="HpiLOLicense:License" class="ExternalDoc">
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
"LicenseExpire"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOLicense">HpiLOLicense</a></p>
<div class="PropertyDescription">The expiration information of the installed management processor license.</div>
</div>
<div id="HpiLOLicense:LicenseExpire" class="ExternalDoc">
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
"LicenseKey"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOLicense">HpiLOLicense</a></p>
<div class="PropertyDescription">The license key installed on this management processor. License keys are 25 characters in length and contain both letters and numbers.Use POST method to collection of membertype HpiLOLicense to install / update the license</div>
</div>
<div id="HpiLOLicense:LicenseKey" class="ExternalDoc">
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
"LicenseType"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOLicense">HpiLOLicense</a></p>
<div class="PropertyDescription">The type of license installed on this management processor.</div>
</div>
<div id="HpiLOLicense:LicenseType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unlicensed"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Evaluation"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Perpetual"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Subscription"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Internal"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Duration"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Expired"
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
<h2 class="ResourceTypeName" id="HpiLOResourceDirectory">
"HpiLOResourceDirectory" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/ResourceDirectory">/rest/v1/ResourceDirectory</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpiLOResourceDirectory" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpiLOResourceDirectory" defines the following properties:
</p>
<h3 class="PropertyName">
"Instances[]/ETag"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOResourceDirectory">HpiLOResourceDirectory</a></p>
<div class="PropertyDescription">This is the last known etag of the resource. The property is omitted if not known.</div>
</div>
<div id="HpiLOResourceDirectory:Instances[]/ETag" class="ExternalDoc">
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
"Instances[]/MemberType"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOResourceDirectory">HpiLOResourceDirectory</a></p>
<div class="PropertyDescription">This property has the type of members for collection resources.</div>
</div>
<div id="HpiLOResourceDirectory:Instances[]/MemberType" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HpiLOSSO">
"HpiLOSSO" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/SecurityService/SSO">/rest/v1/Managers/{item}/SecurityService/SSO</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This is the schema definition for the HP SSO Trusted Server.</p>
<div id="HpiLOSSO" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpiLOSSO" defines the following properties:
</p>
<h3 class="PropertyName">
"ManagerTrustedCertificates[]/Certificate"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Contains PEM formatted X509 certificate (Base64 encoded).</div>
</div>
<div id="HpiLOSSO:ManagerTrustedCertificates[]/Certificate" class="ExternalDoc">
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
"ManagerTrustedCertificates[]/SerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Contains the Serial number for the SSO records.</div>
</div>
<div id="HpiLOSSO:ManagerTrustedCertificates[]/SerialNumber" class="ExternalDoc">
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
"ManagerTrustedCertificates[]/ServerName"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">The Server name (or certificate subject).</div>
</div>
<div id="HpiLOSSO:ManagerTrustedCertificates[]/ServerName" class="ExternalDoc">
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
"ManagerTrustedCertificates[]/Status"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription"/>
</div>
<div id="HpiLOSSO:ManagerTrustedCertificates[]/Status" class="ExternalDoc">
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
"Degraded"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Failed"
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
"SSOsettings/AdminPrivilege/LoginPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Login Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/LoginPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"LoginPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/LoginPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/PowerandResetPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Power and Reset Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/PowerandResetPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"PowerandResetPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/PowerandResetPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/RemoteConsolePriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Remote Console Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/RemoteConsolePriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"RemoteConsolePriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/RemoteConsolePriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/UserConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">User Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/UserConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"UserConfigPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/UserConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/VirtualMediaPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Power and Reset Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/VirtualMediaPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"VirtualMediaPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/VirtualMediaPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/AdminPrivilege/iLOConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">iLO Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/AdminPrivilege/iLOConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"AdminPrivilege": {"iLOConfigPriv": true}}}</div>
<p>
The property "SSOsettings/AdminPrivilege/iLOConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/LoginPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Login Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/LoginPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"LoginPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/LoginPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/PowerandResetPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Power and Reset Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/PowerandResetPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"PowerandResetPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/PowerandResetPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/RemoteConsolePriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Remote Console Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/RemoteConsolePriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"RemoteConsolePriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/RemoteConsolePriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/UserConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">User Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/UserConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"UserConfigPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/UserConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/VirtualMediaPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Virtual Media Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/VirtualMediaPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"VirtualMediaPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/VirtualMediaPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/OperatorPrivilege/iLOConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">iLO Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/OperatorPrivilege/iLOConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"OperatorPrivilege": {"iLOConfigPriv": true}}}</div>
<p>
The property "SSOsettings/OperatorPrivilege/iLOConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/SSOTrustMode"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Represents the SSO Trust Mode.</div>
</div>
<div id="HpiLOSSO:SSOsettings/SSOTrustMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"TrustNone"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"TrustAll"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"TrustbyName"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"TrustbyCert"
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
<div class="Code">{"SSOsettings": {"SSOTrustMode": "TrustbyName"}}</div>
<p>
The property "SSOsettings/SSOTrustMode" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/LoginPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Login Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/LoginPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"LoginPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/LoginPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/PowerandResetPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Power and Reset Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/PowerandResetPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"PowerandResetPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/PowerandResetPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/RemoteConsolePriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Remote Console Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/RemoteConsolePriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"RemoteConsolePriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/RemoteConsolePriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/UserConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">User Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/UserConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"UserConfigPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/UserConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/VirtualMediaPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">Virtual Media Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/VirtualMediaPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"VirtualMediaPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/VirtualMediaPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSOsettings/UserPrivilege/iLOConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#HpiLOSSO">HpiLOSSO</a></p>
<div class="PropertyDescription">iLO Configuration Privileges.</div>
</div>
<div id="HpiLOSSO:SSOsettings/UserPrivilege/iLOConfigPriv" class="ExternalDoc">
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
<div class="Code">{"SSOsettings": {"UserPrivilege": {"iLOConfigPriv": true}}}</div>
<p>
The property "SSOsettings/UserPrivilege/iLOConfigPriv" on resource type <a href="#HpiLOSSO">HpiLOSSO</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h3 id="HpiLOSSO:ImportCertificate" class="PropertyName">
POST Action "ImportCertificate"
</h3>
<div class="PropertyDescription">Import the HP SSO Certificate.</div>
<div id="HpiLOSSO:ImportCertificate" class="ExternalDoc">
<!-- tag3 -->
</div>
<h4 class="PropertyName">
Parameter "CertType"
</h4>
<p>
"CertType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"DirectImportCert"
</td>
</tr>
<tr>
<td class="EnumValue">
"ImportCertUri"
</td>
</tr>
<tr>
<td class="EnumValue">iLO directly imports the Certificate.</td>
</tr>
<tr>
<td class="EnumValue">iLO imports the certificate from the HP SSO compliant application over the network.</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "CertInput"
</h4>
<p>
"CertInput" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;text&gt;"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "ImportCertificate", 
"CertType": "DirectImportCert", 
"CertInput": "&lt;text&gt;"}
</div>
<h3 id="HpiLOSSO:ImportDNSName" class="PropertyName">
POST Action "ImportDNSName"
</h3>
<div class="PropertyDescription">Add DNS Name to the record list.</div>
<div id="HpiLOSSO:ImportDNSName" class="ExternalDoc">
<!-- tag3 -->
</div></p>
<h4 class="PropertyName">
Parameter "DNSName"
</h4>

<p>
"DNSName" must be one of the following value(s):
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
"Action": "ImportDNSName", 
"DNSName": "&lt;string&gt;"}
</div>

<h3 id="HpiLOSSO:DeleteAllSSORecords" class="PropertyName">
POST Action "DeleteAllSSORecords"
</h3>

<div class="PropertyDescription">Delete all the SSO records.</div>

<div id="HpiLOSSO:DeleteAllSSORecords" class="ExternalDoc">
<!-- tag3 -->
</div>

<h4>Example</h4>

<p>HTTP POST to resource with request JSON:</p>

<div class="Code">
{
"Action": "DeleteAllSSORecords"}
</div>

<h3 id="HpiLOSSO:DeleteSSORecordbyNumber" class="PropertyName">
POST Action "DeleteSSORecordbyNumber"
</h3>

<div class="PropertyDescription">Delete SSO record by record number.</div>

<div id="HpiLOSSO:DeleteSSORecordbyNumber" class="ExternalDoc">
<!-- tag3 -->
</div>

<h4 class="PropertyName">
Parameter "RecordNumber"
</h4>

<p>
"RecordNumber" must be one of the following value(s):
</p>

<table>
<tr>
<td class="EnumValue">&lt;integer&gt;</td>
</tr>
</table>

<h4>Example</h4>

<p>HTTP POST to resource with request JSON:</p>

<div class="Code">
{
"Action": "DeleteSSORecordbyNumber", 
"RecordNumber": &lt;integer&gt;}
</div>

<h2 class="ResourceTypeName" id="HpiSCSISoftwareInitiator">
"HpiSCSISoftwareInitiator" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/iScsi">/rest/v1/Systems/{item}/Bios/iScsi</a>
</p>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/iScsi/Settings">/rest/v1/Systems/{item}/Bios/iScsi/Settings</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p>The schema definition of UEFI iSCSI Software Initiator boot configuration.</p>

<div id="HpiSCSISoftwareInitiator" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"HpiSCSISoftwareInitiator" defines the following properties:
</p>

<h3 class="PropertyName">
"AttributeRegistry"
</h3>

<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>

<div id="HpiSCSISoftwareInitiator:AttributeRegistry" class="ExternalDoc">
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
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">ETag of this resource after the settings have been applied.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/ETag" class="ExternalDoc">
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
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Human-readable message.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Messages[]/Message" class="ExternalDoc">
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
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Key for this message, which is used to look up the message in a message registry. The key is in the format &lt;registry&gt;.&lt;majorver&gt;.&lt;minorver&gt;:&lt;messagekey&gt;.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Messages[]/MessageID" class="ExternalDoc">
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
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Instructions for resolving the issue that caused the error.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Messages[]/Resolution" class="ExternalDoc">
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
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">This is the severity of the errors.</div>
</div>

<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Messages[]/Severity" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"OK"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Warning"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Critical"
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
"SettingsResult/definitions/SettingsResult/Operation"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Details about the results of applying the settings.</div>
</div>
<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Operation" class="ExternalDoc">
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
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Time at which the settings were applied.</div>
</div>
<div id="HpiSCSISoftwareInitiator:SettingsResult/definitions/SettingsResult/Time" class="ExternalDoc">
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
"iSCSIBootSources[]/StructuredBootString"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Identifies this iSCSI UEFI boot option within the server.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/StructuredBootString" class="ExternalDoc">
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
"iSCSIBootSources[]/UEFIDevicePath"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Standardized text representation of the UEFI device path for this boot option, in UTF-8 format.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/UEFIDevicePath" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIAuthenticationMethod"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The iSCSI connection authentication method.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIAuthenticationMethod" class="ExternalDoc">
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
"CHAP"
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
"iSCSIBootSources[]/iSCSIBootAttemptInstance"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Uniquely identifies this iSCSI boot attempt within iSCSIBootSources array. If set to zero, all other properties in the boot option object are ignored (which will delete an existing boot attempt).</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIBootAttemptInstance" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 4.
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
"iSCSIBootSources[]/iSCSIBootAttemptName"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Human readable descriptive name for this iSCSI boot attempt configuration</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIBootAttemptName" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIBootEnable"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">Enables or Disables iSCSI Boot for a selected iSCSI boot attempt.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIBootEnable" class="ExternalDoc">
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
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"EnabledMpio"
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
"iSCSIBootSources[]/iSCSIBootLUN"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The iSCSI boot target Logical Unit Number (LUN), if not obtained from DHCP. This value must follow the SAM-2 spec. E.g. 0001-1234-5678-9ABC. If the digit number is less then 5 characters, a dash character is not required. E.g. 0001. If the lun number is 12345, input 1234-5</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIBootLUN" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIChapSecret"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The password needed for CHAP authentication. This is applicable only when the Authentication Method is set to CHAP, and the CHAP Type is set to Mutual.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIChapSecret" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIChapType"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The CHAP authentication type. This is applicable only when the Authentication Method is set to CHAP.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIChapType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OneWay"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Mutual"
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
"iSCSIBootSources[]/iSCSIChapUsername"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The password needed for CHAP authentication. This is applicable only when the Authentication Method is set to CHAP.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIChapUsername" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIConnectRetry"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The number of times to retry the iSCSI connection. Zero means no retries.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIConnectRetry" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 16.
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
"iSCSIBootSources[]/iSCSIConnectTimeoutMS"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The iSCSI connection timeout value in milliseconds.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIConnectTimeoutMS" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 100 to 20000.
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
"iSCSIBootSources[]/iSCSIInitiatorGateway"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The gateway address of the iSCSI Initiator, if not configured via DHCP. The address must be an IPv4 or IPv6 address, depending on the IP Address Type.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIInitiatorGateway" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIInitiatorInfoViaDHCP"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">If enabled, the iSCSI Initiator information is configured from DHCP. Otherwise, the iSCSI initiator information must be statically configured.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIInitiatorInfoViaDHCP" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIInitiatorIpAddress"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The IP Address of the iSCSI Initiator, if not configured via DHCP. The Initiator IP Address is always auto-assigned if IP address type is IPv6. The address must be an IPv4 or IPv6 address, depending on the IP Address Type.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIInitiatorIpAddress" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIInitiatorNetmask"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The subnet mask of the iSCSI Initiator, if not configured via DHCP. The address must be an IPv4.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIInitiatorNetmask" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIIpAddressType"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The iSCSI IP Address type. If set to Auto, IPv4 will be attempted first, followed by IPv6.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIIpAddressType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IPv4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IPv6"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Auto"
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
"iSCSIBootSources[]/iSCSINicSource"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">A BIOS Attribute that describes this selected NIC instance. This must match one of the possible values listed in the iSCSINicSources array.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSINicSource" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIReverseChapSecret"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The password needed for reverse CHAP authentication (from the target to the initiator). This is applicable only when the Authentication Method is set to CHAP, and the CHAP Type is set to Mutual.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIReverseChapSecret" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSIReverseChapUsername"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">User Name for reverse CHAP authentication (from the target to the initiator). This is applicable only when the Authentication Method is set to CHAP, and the CHAP Type is set to Mutual.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSIReverseChapUsername" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSITargetInfoViaDHCP"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">If enabled, the iSCSI target information are configured from DHCP. Otherwise, the iSCSI target information must be statically configured.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSITargetInfoViaDHCP" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSITargetIpAddress"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The IP Address of the iSCSI Target, if not obtained from DHCP. The address must be an IPv4 or IPv6 address, depending on the IP Address Type.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSITargetIpAddress" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSITargetName"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The worldwide unique iSCSI Qualified Name (IQN) of this iSCSI target. Only the IQN format is accepted. EUI format is not supported (for example, 'iqn.1991-05.com.microsoft:iscsitarget-iscsidisk-target').</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSITargetName" class="ExternalDoc">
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
"iSCSIBootSources[]/iSCSITargetTcpPort"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The iSCSI Target TCP Port number, if not obtained from DHCP.</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIBootSources[]/iSCSITargetTcpPort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 65535.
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
"iSCSIInitiatorName"
</h3>
<div>
<p>
This property is a member of <a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a></p>
<div class="PropertyDescription">The worldwide unique iSCSI Qualified Name (IQN) of this iSCSI Initiator. Only IQN format is accepted. EUI format is not supported (for example, 'iqn.1986-03.com.hp:init.sn-123456').</div>
</div>
<div id="HpiSCSISoftwareInitiator:iSCSIInitiatorName" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="LogEntry">
"LogEntry" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item}">/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item}</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/LogServices/IML/Entries/{item}">/rest/v1/Systems/{item}/LogServices/IML/Entries/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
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
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Oem"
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
"Message"
</h3>
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Hp-IML"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Hp-iLOEventLog"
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
"RecordId"
</h3>
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<div>
<p>
This property is a member of <a href="#LogEntry">LogEntry</a></p>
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
<div></div>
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
<h2 class="ResourceTypeName" id="Manager">
"Manager" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}">/rest/v1/Managers/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This is the schema definition for a manager. Examples of managers are BMCs, Enclosure Managers, Management Controllers and other subsystems assigned manageability functions.</p>
<div id="Manager" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"Manager" defines the following properties:
</p>
<h3 class="PropertyName">
"CommandShell/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Indicates if the Command Shell service is enabled for this manager.</div>
</div>
<div id="Manager:CommandShell/Enabled" class="ExternalDoc">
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
<div class="Code">{"CommandShell": {"Enabled": true}}</div>
<p>
The property "CommandShell/Enabled" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"CommandShell/MaxConcurrentSessions"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This is the maximum number of Command Shell sessions, regardless of protocol, that this manager supports.</div>
</div>
<div id="Manager:CommandShell/MaxConcurrentSessions" class="ExternalDoc">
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
"CommandShell/ServiceEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Indicates if the Command Shell service is enabled for this manager.</div>
</div>
<div id="Manager:CommandShell/ServiceEnabled" class="ExternalDoc">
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
<div class="Code">{"CommandShell": {"ServiceEnabled": true}}</div>
<p>
The property "CommandShell/ServiceEnabled" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Firmware/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This string represents the version of the firmware image.</div>
</div>
<div id="Manager:Firmware/Current/VersionString" class="ExternalDoc">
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
"FirmwareVersion"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The firmware version of this Manager</div>
</div>
<div id="Manager:FirmwareVersion" class="ExternalDoc">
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
"GraphicalConsole/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Indicates if the Graphical Console service is enabled for this manager.</div>
</div>
<div id="Manager:GraphicalConsole/Enabled" class="ExternalDoc">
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
<div class="Code">{"GraphicalConsole": {"Enabled": true}}</div>
<p>
The property "GraphicalConsole/Enabled" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"GraphicalConsole/MaxConcurrentSessions"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Indicates the maximum number of Graphical Console sessions, regardless of protocol, this manager supports.</div>
</div>
<div id="Manager:GraphicalConsole/MaxConcurrentSessions" class="ExternalDoc">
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
"GraphicalConsole/ServiceEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Indicates if the Command Shell service is enabled for this manager.</div>
</div>
<div id="Manager:GraphicalConsole/ServiceEnabled" class="ExternalDoc">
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
<div class="Code">{"GraphicalConsole": {"ServiceEnabled": true}}</div>
<p>
The property "GraphicalConsole/ServiceEnabled" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"ManagerType"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This property is the manager type for this resource.</div>
</div>
<div id="Manager:ManagerType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ManagementController"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"EnclosureManager"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BMC"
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
"Model"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Model name of the manager.</div>
</div>
<div id="Manager:Model" class="ExternalDoc">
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
"Oem/Hp/ClearRestApiStatus"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Status of external provider data in NVRAM.</div>
</div>
<div id="Manager:Oem/Hp/ClearRestApiStatus" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DataPresent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DataCleared"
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
"Oem/Hp/FederationConfig/IPv6MulticastScope"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The IPv6 network scope of multicast announcements.</div>
</div>
<div id="Manager:Oem/Hp/FederationConfig/IPv6MulticastScope" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Link"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Site"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Organization"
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
<div class="Code">{"Oem": {"Hp": {"FederationConfig": {"IPv6MulticastScope": "Site"}}}}</div>
<p>
The property "Oem/Hp/FederationConfig/IPv6MulticastScope" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/FederationConfig/MulticastAnnouncementInterval"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The frequency in Seconds at which the iLO system announces itself on the network. A value of 0 disables multicast announcments.</div>
</div>
<div id="Manager:Oem/Hp/FederationConfig/MulticastAnnouncementInterval" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 1800.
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
<div class="Code">{"Oem": {"Hp": {"FederationConfig": {"MulticastAnnouncementInterval": &lt;integer-value&gt;}}}}</div>
<p>
The property "Oem/Hp/FederationConfig/MulticastAnnouncementInterval" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/FederationConfig/MulticastDiscovery"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Enables or Disables Multicast Discovery for the local iLO system.</div>
</div>
<div id="Manager:Oem/Hp/FederationConfig/MulticastDiscovery" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"FederationConfig": {"MulticastDiscovery": "Disabled"}}}}</div>
<p>
The property "Oem/Hp/FederationConfig/MulticastDiscovery" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/FederationConfig/MulticastTimeToLive"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The maximum number of switches a multicast announcement will traverse before being discarded.</div>
</div>
<div id="Manager:Oem/Hp/FederationConfig/MulticastTimeToLive" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"FederationConfig": {"MulticastTimeToLive": &lt;integer-value&gt;}}}}</div>
<p>
The property "Oem/Hp/FederationConfig/MulticastTimeToLive" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/FederationConfig/iLOFederationManagement"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Enables or Disables iLO Federation features for the local iLO system.</div>
</div>
<div id="Manager:Oem/Hp/FederationConfig/iLOFederationManagement" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"FederationConfig": {"iLOFederationManagement": "Disabled"}}}}</div>
<p>
The property "Oem/Hp/FederationConfig/iLOFederationManagement" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/Firmware/Backup/BuildNumber"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Backup/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Firmware/Backup/BuildNumberString"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Backup/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Firmware/Backup/Date"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Backup/Date" class="ExternalDoc">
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
"Oem/Hp/Firmware/Backup/DebugBuild"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Backup/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Firmware/Backup/Family"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Backup/Family" class="ExternalDoc">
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
"Oem/Hp/Firmware/Backup/MajorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Backup/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/Backup/MinorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Backup/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/Backup/Time"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Backup/Time" class="ExternalDoc">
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
"Oem/Hp/Firmware/Backup/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Backup/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/Bootblock/BuildNumber"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Bootblock/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Firmware/Bootblock/BuildNumberString"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="Manager:Oem/Hp/Firmware/Bootblock/BuildNumberString" class="ExternalDoc">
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
</div></p>
<h3 class="PropertyName">
"Oem/Hp/Firmware/Bootblock/Date"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Bootblock/Date" class="ExternalDoc">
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
"Oem/Hp/Firmware/Bootblock/DebugBuild"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Bootblock/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Firmware/Bootblock/Family"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Bootblock/Family" class="ExternalDoc">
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
"Oem/Hp/Firmware/Bootblock/MajorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Bootblock/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/Bootblock/MinorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Bootblock/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/Bootblock/Time"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Bootblock/Time" class="ExternalDoc">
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
"Oem/Hp/Firmware/Bootblock/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Bootblock/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/Current/BuildNumber"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Current/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Firmware/Current/BuildNumberString"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Current/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Firmware/Current/Date"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Current/Date" class="ExternalDoc">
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
"Oem/Hp/Firmware/Current/DebugBuild"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Current/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Firmware/Current/Family"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Current/Family" class="ExternalDoc">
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
"Oem/Hp/Firmware/Current/MajorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Current/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/Current/MinorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Current/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/Current/Time"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Current/Time" class="ExternalDoc">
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
"Oem/Hp/Firmware/Current/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/Pending/BuildNumber"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Pending/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Firmware/Pending/BuildNumberString"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Pending/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Firmware/Pending/Date"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Pending/Date" class="ExternalDoc">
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
"Oem/Hp/Firmware/Pending/DebugBuild"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Pending/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Firmware/Pending/Family"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Pending/Family" class="ExternalDoc">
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
"Oem/Hp/Firmware/Pending/MajorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Pending/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/Pending/MinorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Pending/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/Pending/Time"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Pending/Time" class="ExternalDoc">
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
"Oem/Hp/Firmware/Pending/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/Pending/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/definitions/HpFWVersion/BuildNumber"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/definitions/HpFWVersion/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Firmware/definitions/HpFWVersion/BuildNumberString"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/definitions/HpFWVersion/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Firmware/definitions/HpFWVersion/Date"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/definitions/HpFWVersion/Date" class="ExternalDoc">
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
"Oem/Hp/Firmware/definitions/HpFWVersion/DebugBuild"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/definitions/HpFWVersion/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Firmware/definitions/HpFWVersion/Family"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/definitions/HpFWVersion/Family" class="ExternalDoc">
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
"Oem/Hp/Firmware/definitions/HpFWVersion/MajorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/definitions/HpFWVersion/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/definitions/HpFWVersion/MinorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/definitions/HpFWVersion/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Firmware/definitions/HpFWVersion/Time"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/definitions/HpFWVersion/Time" class="ExternalDoc">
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
"Oem/Hp/Firmware/definitions/HpFWVersion/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>

<div id="Manager:Oem/Hp/Firmware/definitions/HpFWVersion/VersionString" class="ExternalDoc">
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
"Oem/Hp/License/LicenseKey"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The installed license key.</div>
</div>

<div id="Manager:Oem/Hp/License/LicenseKey" class="ExternalDoc">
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
"Oem/Hp/License/LicenseString"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Describes the type of license installed on management processor.</div>
</div>

<div id="Manager:Oem/Hp/License/LicenseString" class="ExternalDoc">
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
"Oem/Hp/License/LicenseType"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Indicates whether the license is Perpetual or Evaluation.</div>
</div>

<div id="Manager:Oem/Hp/License/LicenseType" class="ExternalDoc">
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
"Oem/Hp/RequiredLoginForiLORBSU"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Determines whether a user-credential prompt is displayed when a user accesses the iLO RBSU or the iLO 4 Configuration Utility. The following settings are valid: Enabled-A login dialog box opens when a user accesses the iLO RBSU or the iLO 4 Configuration Utility. Disabled (default)-No login is required when a user accesses the iLO RBSU or the iLO 4 Configuration Utility.</div>
</div>

<div id="Manager:Oem/Hp/RequiredLoginForiLORBSU" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"RequiredLoginForiLORBSU": true}}}</div>
<p>
The property "Oem/Hp/RequiredLoginForiLORBSU" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"Oem/Hp/SerialCLISpeed"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Serial command line interface speed in bits/second.</div>
</div>

<div id="Manager:Oem/Hp/SerialCLISpeed" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"SerialCLISpeed": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/SerialCLISpeed" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"Oem/Hp/SerialCLIStatus"
</h3>

<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Status of serial command line interface.</div>
</div>

<div id="Manager:Oem/Hp/SerialCLIStatus" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Disabled"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"EnabledNoAuth"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"EnabledAuthReq"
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
<div class="Code">{"Oem": {"Hp": {"SerialCLIStatus": "EnabledNoAuth"}}}</div>
<p>
The property "Oem/Hp/SerialCLIStatus" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/VSPLogDownloadEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This property enables or disables download of Virtual Serial Port (VSP) log.</div>
</div>
<div id="Manager:Oem/Hp/VSPLogDownloadEnabled" class="ExternalDoc">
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
<!-- tag5 --></p>
<h4>HTTP Operations</h4>

<p><table>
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
<div class="Code">{"Oem": {"Hp": {"VSPLogDownloadEnabled": true}}}</div>
<p>
The property "Oem/Hp/VSPLogDownloadEnabled" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/iLOFunctionalityRequired"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">iLO is required and can't be disabled on this platform (usually blades).</div>
</div>
<div id="Manager:Oem/Hp/iLOFunctionalityRequired" class="ExternalDoc">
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
"Oem/Hp/iLORBSUEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Enables or disables the iLO RBSU or the iLO 4 Configuration Utility. The following settings are valid: Enabled (default)-On servers that support the iLO RBSU, pressing F8 during POST starts the iLO RBSU. On servers that support UEFI, the iLO 4 Configuration Utility is available when you access the UEFI System Utilities. Disabled-On servers that support the iLO RBSU, pressing F8 during POST will not start the iLO RBSU. On servers that support UEFI, the iLO 4 Configuration Utility is not available when you access the UEFI System Utilities.</div>
</div>
<div id="Manager:Oem/Hp/iLORBSUEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"iLORBSUEnabled": true}}}</div>
<p>
The property "Oem/Hp/iLORBSUEnabled" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/iLOSelfTestResults[]/Notes"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Additional Information (if any) about the Self Test.</div>
</div>
<div id="Manager:Oem/Hp/iLOSelfTestResults[]/Notes" class="ExternalDoc">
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
"Oem/Hp/iLOSelfTestResults[]/SelfTestName"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">iLO Self Test Name.</div>
</div>
<div id="Manager:Oem/Hp/iLOSelfTestResults[]/SelfTestName" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CryptographicHardware"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Memory"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WebServerCryptography"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MiscCryptography"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UART"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NVRAMInterface"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NVRAMData"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NIC"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"EmbeddedFlash/SDCard"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"StaticRAM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"EEPROM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"I2C"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BootBlock"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ThreadInit"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Infrastructure"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HostRom"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SupportedHost"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"EEPROMContent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PowerManagementController"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPLDPAL0"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPLDPAL1"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPLDPAL2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPLDPAL3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPLDPAL4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPLDPAL5"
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
"Oem/Hp/iLOSelfTestResults[]/Status"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Status of the Self Test.</div>
</div>
<div id="Manager:Oem/Hp/iLOSelfTestResults[]/Status" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NA"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OK"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Informational"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Degraded"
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
"Oem/Hp/links/FederationDispatch/extref"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The URI of an external resource.</div>
</div>
<div id="Manager:Oem/Hp/links/FederationDispatch/extref" class="ExternalDoc">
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
"Oem/Hp/links/VSPLogLocation/extref"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">The URI of an external resource.</div>
</div>
<div id="Manager:Oem/Hp/links/VSPLogLocation/extref" class="ExternalDoc">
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
"Redundancy/MaxNumSupported"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This is the maximum number of members allowable for this particular managers redundancy, including this manager.</div>
</div>
<div id="Manager:Redundancy/MaxNumSupported" class="ExternalDoc">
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
"Redundancy/MemberId"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This is the identifier for the member within the collection.</div>
</div>
<div id="Manager:Redundancy/MemberId" class="ExternalDoc">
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
"Redundancy/MinNumNeeded"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This is the minumum number of managers needed for this manager to be redundant.</div>
</div>
<div id="Manager:Redundancy/MinNumNeeded" class="ExternalDoc">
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
"Redundancy/Mode"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This is the redundancy mode of the group.</div>
</div>
<div id="Manager:Redundancy/Mode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Failover"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"N+1"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LoadBalanced"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Sparing"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LimitedSparing"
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
"Redundancy/Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="Manager:Redundancy/Status/Health" class="ExternalDoc">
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
"Redundancy/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="Manager:Redundancy/Status/HealthRollUp" class="ExternalDoc">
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
"Redundancy/Status/HealthRollup"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="Manager:Redundancy/Status/HealthRollup" class="ExternalDoc">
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
"Redundancy/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="Manager:Redundancy/Status/State" class="ExternalDoc">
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
"SerialConsole/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Indicates if the Serial Console service is enabled for this manager.</div>
</div>
<div id="Manager:SerialConsole/Enabled" class="ExternalDoc">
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
<div class="Code">{"SerialConsole": {"Enabled": true}}</div>
<p>
The property "SerialConsole/Enabled" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SerialConsole/MaxConcurrentSessions"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This is the maximum number of Serial Console sessions, regardless of protocol, that this manager supports.</div>
</div>
<div id="Manager:SerialConsole/MaxConcurrentSessions" class="ExternalDoc">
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
"SerialConsole/ServiceEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">Indicates if the Command Shell service is enabled for this manager.</div>
</div>
<div id="Manager:SerialConsole/ServiceEnabled" class="ExternalDoc">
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
<div class="Code">{"SerialConsole": {"ServiceEnabled": true}}</div>
<p>
The property "SerialConsole/ServiceEnabled" on resource type <a href="#Manager">Manager</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="Manager:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="Manager:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="Manager:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="Manager:Status/State" class="ExternalDoc">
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
"UUID"
</h3>
<div>
<p>
This property is a member of <a href="#Manager">Manager</a></p>
<div class="PropertyDescription">This is a universally unique identifier that software (for example, HP SIM) uses to uniquely identify this manager. The UUID is assigned when the system is manufactured.</div>
</div>
<div id="Manager:UUID" class="ExternalDoc">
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
<h3 id="Manager:Reset" class="PropertyName">
POST Action "Reset"
</h3>
<div class="PropertyDescription"/>
<div id="Manager:Reset" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Manager:Reset">
<p class="style1">
Resets iLO 4. iLO 4 will be unresponsive during the reset process and the client should expect to wait for up to a minute for functionality to be restored.
</p>
</div>
</div>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "Reset"}
</div>
<h3 id="Manager:ClearRestApiState" class="PropertyName">
POST Action "ClearRestApiState"
</h3>
<div class="PropertyDescription">Clears the persistent state of the REST API. Some portions of the API may not be available until after the server reboots.</div>
<div id="Manager:ClearRestApiState" class="ExternalDoc">
<!-- tag3 -->
</div>
<h4 class="PropertyName">
Parameter "Target"
</h4>
<p>
"Target" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"/Oem/Hp"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "ClearRestApiState", 
"Target": "/Oem/Hp"}
</div>
<h3 id="Manager:iLOFunctionality" class="PropertyName">
POST Action "iLOFunctionality"
</h3>
<div class="PropertyDescription">Specifies whether iLO functionality is available. The following settings are valid: Enabled (default)-The iLO network is available and communications with operating system drivers are active. Disabled-The iLO network and communications with operating system drivers are terminated when iLO Functionality is disabled. For ProLiant Gen8 servers only: To re-enable iLO functionality, disable iLO security with the system maintenance switch, and then use the iLO RBSU to set iLO Functionality to Enabled. For more information about using the system maintenance switch, see the Maintenance and Service Guide for your server model. For ProLiant Gen9 servers only: To re-enable iLO functionality, use the iLO 4 Configuration Utility (in the UEFI System Utilities) to set iLO Functionality to Enabled. For more information see the HP UEFI System Utilities User Guide. The action resets/reboots the manager. iLO functionality cannot be disabled on server blades.</div>
<div id="Manager:iLOFunctionality" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Manager:iLOFunctionality">
<p class="style1">
<em>The "iLOFunctionality" action disables iLO 4's accessibility via the network and resets iLO 4. This should be used with caution as it will render iLO unable to respond to further network operations (including REST operations) until iLO 4 is re-enabled using the RBSU menu.</em>
</p>
</div>
</div>
<h4 class="PropertyName">
Parameter "Target"
</h4>
<p>
"Target" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"/Oem/Hp"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "iLOFunctionality", 
"Target": "/Oem/Hp"}
</div>
<h3 id="Manager:ResetToFactoryDefaults" class="PropertyName">
POST Action "ResetToFactoryDefaults"
</h3>
<div class="PropertyDescription">Resets the iLO to Factory Defaults.</div>
<div id="Manager:ResetToFactoryDefaults" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Manager:ResetToFactoryDefaults">
<p class="style1">
ResetToFactoryDefaults performs the following:
</p><ul>
<li>Removes Language Packs</li>
<li>Erases all customized settings</li>
<li>Removes user accounts and restores iLO 4's default username and password</li>
<li>Removes all certificates and user licenses</li>
<li>Restores iLO 4 network settings to defaults</li>
<li>Clears event logs</li>
<li>Resets iLO 4 upon completion</li>
</ul></p>
<pre><code>&lt;/div&gt;
&lt;/div&gt;
</code></pre>
<p><h4 class="PropertyName">
Parameter "Target"
</h4>
<p>
"Target" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"/Oem/Hp"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "ResetType"
</h4>
<p>
"ResetType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"Default"
</td>
</tr>
<tr>
<td class="EnumValue">Reset iLO to defaults, clear logs and reboot iLO.</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "ResetToFactoryDefaults", 
"Target": "/Oem/Hp", 
"ResetType": "Default"}
</div>
<h2 class="ResourceTypeName" id="ManagerAccount">
"ManagerAccount" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/AccountService/Accounts/{item}">/rest/v1/AccountService/Accounts/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="ManagerAccount" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"ManagerAccount" defines the following properties:
</p>
<h3 class="PropertyName">
"Oem/Hp/LoginName"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerAccount">ManagerAccount</a></p>
<div class="PropertyDescription">Descriptive login name that helps to easily identify the owner of each user name. The login name does not have to be the same as the user name and must use printable characters. The maximum length for a user name is 39 characters.</div>
</div>
<div id="ManagerAccount:Oem/Hp/LoginName" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"LoginName": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/LoginName" on resource type <a href="#ManagerAccount">ManagerAccount</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/Privileges/LoginPriv"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerAccount">ManagerAccount</a></p>
<div class="PropertyDescription">This privilege enables a user to log in to management processor. All local accounts have the login privilege. This privilege is added automatically if it is not specified.</div>
</div>
<div id="ManagerAccount:Oem/Hp/Privileges/LoginPriv" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"Privileges": {"LoginPriv": true}}}}</div>
<p>
The property "Oem/Hp/Privileges/LoginPriv" on resource type <a href="#ManagerAccount">ManagerAccount</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/Privileges/RemoteConsolePriv"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerAccount">ManagerAccount</a></p>
<div class="PropertyDescription">This privilege enables a user to remotely access the host system Remote Console, including video, keyboard, and mouse control.</div>
</div>
<div id="ManagerAccount:Oem/Hp/Privileges/RemoteConsolePriv" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"Privileges": {"RemoteConsolePriv": true}}}}</div>
<p>
The property "Oem/Hp/Privileges/RemoteConsolePriv" on resource type <a href="#ManagerAccount">ManagerAccount</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/Privileges/UserConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerAccount">ManagerAccount</a></p>
<div class="PropertyDescription">This privilege enables a user to add, edit, and delete local management processor user accounts. A user with this privilege can change privileges for all users.</div>
</div>
<div id="ManagerAccount:Oem/Hp/Privileges/UserConfigPriv" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"Privileges": {"UserConfigPriv": true}}}}</div>
<p>
The property "Oem/Hp/Privileges/UserConfigPriv" on resource type <a href="#ManagerAccount">ManagerAccount</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/Privileges/VirtualMediaPriv"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerAccount">ManagerAccount</a></p>
<div class="PropertyDescription">This privilege enables a user to use the Virtual Media feature on the host system.</div>
</div>
<div id="ManagerAccount:Oem/Hp/Privileges/VirtualMediaPriv" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"Privileges": {"VirtualMediaPriv": true}}}}</div>
<p>
The property "Oem/Hp/Privileges/VirtualMediaPriv" on resource type <a href="#ManagerAccount">ManagerAccount</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/Privileges/VirtualPowerAndResetPriv"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerAccount">ManagerAccount</a></p>
<div class="PropertyDescription">This privilege enables a user to power-cycle or reset the host system. These activities interrupt system availability. A user with this privilege can diagnose the system by using the Generate NMI to System button.</div>
</div>
<div id="ManagerAccount:Oem/Hp/Privileges/VirtualPowerAndResetPriv" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"Privileges": {"VirtualPowerAndResetPriv": true}}}}</div>
<p>
The property "Oem/Hp/Privileges/VirtualPowerAndResetPriv" on resource type <a href="#ManagerAccount">ManagerAccount</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/Privileges/iLOConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerAccount">ManagerAccount</a></p>
<div class="PropertyDescription">This privilege enables a user to configure most management processor settings, including security settings, and to remotely update the management processor firmware. This privilege does not enable local user account administration.</div>
</div>
<div id="ManagerAccount:Oem/Hp/Privileges/iLOConfigPriv" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"Privileges": {"iLOConfigPriv": true}}}}</div>
<p>
The property "Oem/Hp/Privileges/iLOConfigPriv" on resource type <a href="#ManagerAccount">ManagerAccount</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Password"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerAccount">ManagerAccount</a></p>
<div class="PropertyDescription">The password used to log in to the management processor. The maximum length for a password is 39 characters. The minimum length for a password is specified in the MinPasswordLength property of the AccountService schema.</div>
</div>
<div id="ManagerAccount:Password" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Password": "&lt;string-value&gt;"}</div>
<p>
The property "Password" on resource type <a href="#ManagerAccount">ManagerAccount</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"UserName"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerAccount">ManagerAccount</a></p>
<div class="PropertyDescription">The name used to log in to the management processor. The user name does not have to be the same as the login name. The maximum length for the user name is 39 characters. The user name must use printable characters.</div>
</div>
<div id="ManagerAccount:UserName" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"UserName": "&lt;string-value&gt;"}</div>
<p>
The property "UserName" on resource type <a href="#ManagerAccount">ManagerAccount</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h2 class="ResourceTypeName" id="ManagerNetworkService">
"ManagerNetworkService" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/NetworkService">/rest/v1/Managers/{item}/NetworkService</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This resource is used to obtain or modify the network services managed by this manager.</p>
<div id="ManagerNetworkService" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="ManagerNetworkService">
<p class="style1">
<em><i>iLO 4 automatically resets when the following properties are PATCHed:</i></em>
</p>
<ul>
<li>"HTTP/Port"</li>
<li>"HTTPS/Port"</li>
<li>"SSH/Enabled"</li>
<li>"SSH/Port"</li>
</ul>
<p>
Client software should PATCH these properties together in one PATCH operation at
a time where an iLO reset is best accomodated.
</p>
<p class="style1">
<em><i>iLO 4 responds with "ResetRequired" when the following properties are PATCHed:</i></em>
</p>
<ul>
<li>"VirtualMedia/Port"</li>
<li>"KVMIP/Port"</li>
<li>"SNMP/Enabled"</li>
<li>"SNMP/Port"</li>
<li>"Oem/Hp/SNMPTrapPort"</li>
<li>"HostName"</li>
</ul>
<p>
Client software must reset iLO 4 for these changes to take effect.
</p>
</div>
</div>
<p>
"ManagerNetworkService" defines the following properties:
</p>
<h3 class="PropertyName">
"FQDN"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The fully-qualified domain name of the manager that is obtained by DNS and includes the host name and top-level domain name.</div>
</div>
<div id="ManagerNetworkService:FQDN" class="ExternalDoc">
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
"HTTP/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether HTTP is enabled or disabled.</div>
</div>
<div id="ManagerNetworkService:HTTP/Enabled" class="ExternalDoc">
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
"HTTP/Port"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The HTTP port number. NOTE: When this field is modified, the Manager will reset automatically.</div>
</div>
<div id="ManagerNetworkService:HTTP/Port" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ManagerNetworkService:HTTP/Port">
<p class="style1">
<em><i>iLO 4 automatically resets when this property is PATCHed.</i></em>&#160;&#160;
Client software should PATCH this property together with other properties that cause
an iLO reset as the last operation before iLO becomes unavailable for a few seconds
as it reboots. A new session must be created after iLO resets.
</p>
</div>
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"HTTP": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "HTTP/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"HTTPS/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether HTTPS/SSL is enabled or disabled.</div>
</div>
<div id="ManagerNetworkService:HTTPS/Enabled" class="ExternalDoc">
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
"HTTPS/Port"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The HTTPS/SSL port number. NOTE: When this field is modified, the Manager will reset automatically.</div>
</div>
<div id="ManagerNetworkService:HTTPS/Port" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ManagerNetworkService:HTTPS/Port">
<p class="style1">
<em><i>iLO 4 automatically resets when this property is PATCHed.</i></em>&#160;&#160;
Client software should PATCH this property together with other properties that cause
an iLO reset as the last operation before iLO becomes unavailable for a few seconds
as it reboots. A new session must be created after iLO resets.
</p>
</div>
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
</div>
</div>
<div>
<!-- tag5 --></p>
<h4>HTTP Operations</h4>

<p><table>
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
<div class="Code">{"HTTPS": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "HTTPS/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"HostName"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The host name of the manager that is obtained by DNS and does not include any domain information.</div>
</div>
<div id="ManagerNetworkService:HostName" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"HostName": "&lt;string-value&gt;"}</div>
<p>
The property "HostName" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPMI/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether IPMI over LAN is enabled for the manager.</div>
</div>
<div id="ManagerNetworkService:IPMI/Enabled" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"IPMI": {"Enabled": true}}</div>
<p>
The property "IPMI/Enabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPMI/Port"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The IPMI over LAN port number.</div>
</div>
<div id="ManagerNetworkService:IPMI/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
"KVMIP/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether KVM-IP is enabled for the manager.</div>
</div>
<div id="ManagerNetworkService:KVMIP/Enabled" class="ExternalDoc">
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
"KVMIP/Port"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The KVM-IP port number.</div>
</div>
<div id="ManagerNetworkService:KVMIP/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"KVMIP": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "KVMIP/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailEmail"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The destination email address for email alerts.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailEmail" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"AlertMailEmail": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/AlertMailEmail" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether AlertMail is enabled. This can be enabled only when the properties AlertMailEmail, AlertMailSenderDomain and AlertMailSMTPServer are set or not empty.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"AlertMailEnabled": true}}}</div>
<p>
The property "Oem/Hp/AlertMailEnabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailSMTPPort"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The SMTP server port number.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailSMTPPort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"Oem": {"Hp": {"AlertMailSMTPPort": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/AlertMailSMTPPort" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailSMTPServer"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The IP address or DNS name of the SMTP server or the Mail Submission Agent (MSA).</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailSMTPServer" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"AlertMailSMTPServer": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/AlertMailSMTPServer" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/AlertMailSenderDomain"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The domain name for the sender email address.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/AlertMailSenderDomain" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"AlertMailSenderDomain": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/AlertMailSenderDomain" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/ConfigurationSettings"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">State of the currently displayed configuration settings.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/ConfigurationSettings" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Current"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SomePendingReset"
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
"Oem/Hp/EnforceAES3DESEncryption"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether AES/3DES encryption is enforced for the management processor. When enabled, the management processor accepts only those connections that use AES or 3DES ciphers. The management processor will automatically reset when this field is modified.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/EnforceAES3DESEncryption" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"EnforceAES3DESEncryption": true}}}</div>
<p>
The property "Oem/Hp/EnforceAES3DESEncryption" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/FederationEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether management processor federation management is enabled or disabled.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/FederationEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"FederationEnabled": true}}}</div>
<p>
The property "Oem/Hp/FederationEnabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/FederationSupported"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether management processor federation is supported.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/FederationSupported" class="ExternalDoc">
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
"Oem/Hp/HPSystemManagementHomepageAddress"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The IP address or FQDN of the HP System Management Homepage (HP SMH) server.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/HPSystemManagementHomepageAddress" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"HPSystemManagementHomepageAddress": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/HPSystemManagementHomepageAddress" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/RemoteSyslogEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether Remote Syslog is enabled. When enabled, management processor sends notification messages to the specified Syslog server. This can be enabled only when the property RemoteSyslogServer is set or not empty.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/RemoteSyslogEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"RemoteSyslogEnabled": true}}}</div>
<p>
The property "Oem/Hp/RemoteSyslogEnabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/RemoteSyslogPort"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The port number through which the Syslog server is listening.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/RemoteSyslogPort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"Oem": {"Hp": {"RemoteSyslogPort": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/RemoteSyslogPort" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/RemoteSyslogServer"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The IP address, FQDN, IPv6 name, or short name of the server running the Syslog service.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/RemoteSyslogServer" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"RemoteSyslogServer": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/RemoteSyslogServer" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SNMPTrapPort"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The SNMP trap port number.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/SNMPTrapPort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<div class="Code">{"Oem": {"Hp": {"SNMPTrapPort": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/SNMPTrapPort" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SerialOverLanLogging"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether Serial Over LAN (SOL) or Virtual Serial Port (VSP) logging is enabled.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/SerialOverLanLogging" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"SerialOverLanLogging": true}}}</div>
<p>
The property "Oem/Hp/SerialOverLanLogging" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/XMLResponseEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Determines whether management processor responds to anonymous XML discovery requests.</div>
</div>
<div id="ManagerNetworkService:Oem/Hp/XMLResponseEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"XMLResponseEnabled": true}}}</div>
<p>
The property "Oem/Hp/XMLResponseEnabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SNMP/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether SNMP is enabled for the manager.</div>
</div>
<div id="ManagerNetworkService:SNMP/Enabled" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"SNMP": {"Enabled": true}}</div>
<p>
The property "SNMP/Enabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SNMP/Port"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The SNMP port number.</div>
</div>
<div id="ManagerNetworkService:SNMP/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"SNMP": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "SNMP/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether SSDP is enabled for the manager.</div>
</div>
<div id="ManagerNetworkService:SSDP/Enabled" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"SSDP": {"Enabled": true}}</div>
<p>
The property "SSDP/Enabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/NotifyIPv6Scope"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The scope for IPv6 Notify messages for SSDP.</div>
</div>
<div id="ManagerNetworkService:SSDP/NotifyIPv6Scope" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Link"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Site"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Organization"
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
<div class="Code">{"SSDP": {"NotifyIPv6Scope": "Site"}}</div>
<p>
The property "SSDP/NotifyIPv6Scope" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/NotifyMulticastIntervalSeconds"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates how often multicast is performed for SSDP.</div>
</div>
<div id="ManagerNetworkService:SSDP/NotifyMulticastIntervalSeconds" class="ExternalDoc">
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
<div class="Code">{"SSDP": {"NotifyMulticastIntervalSeconds": &lt;integer-value&gt;}}</div>
<p>
The property "SSDP/NotifyMulticastIntervalSeconds" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/NotifyTTL"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The Time to Live (TTL) hop count for SSDP Notify messages.</div>
</div>
<div id="ManagerNetworkService:SSDP/NotifyTTL" class="ExternalDoc">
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
<div class="Code">{"SSDP": {"NotifyTTL": &lt;integer-value&gt;}}</div>
<p>
The property "SSDP/NotifyTTL" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSDP/Port"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The SSDP port number.</div>
</div>
<div id="ManagerNetworkService:SSDP/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
"SSH/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether SSH is enabled for the manager. NOTE: When this field is modified, the Manager will reset automatically.</div>
</div>
<div id="ManagerNetworkService:SSH/Enabled" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ManagerNetworkService:SSH/Enabled">
<p class="style1">
<em><i>iLO 4 automatically resets when this property is PATCHed.</i></em>&#160;&#160;
Client software should PATCH this property together with other properties that cause
an iLO reset as the last operation before iLO becomes unavailable for a few seconds
as it reboots. A new session must be created after iLO resets.
</p>
</div>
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"SSH": {"Enabled": true}}</div>
<p>
The property "SSH/Enabled" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SSH/Port"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The SSH port number. NOTE: When this field is modified, the Manager will reset automatically.</div>
</div>
<div id="ManagerNetworkService:SSH/Port" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ManagerNetworkService:SSH/Port">
<p class="style1">
<em><i>iLO 4 automatically resets when this property is PATCHed.</i></em>&#160;&#160;
Client software should PATCH this property together with other properties that cause
an iLO reset as the last operation before iLO becomes unavailable for a few seconds
as it reboots. A new session must be created after iLO resets.
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"SSH": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "SSH/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SessionTimeoutMinutes"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The session timeout (minutes). A zero value indicates infinite timeout.</div>
</div>
<div id="ManagerNetworkService:SessionTimeoutMinutes" class="ExternalDoc">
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
<div class="Code">{"SessionTimeoutMinutes": &lt;integer-value&gt;}</div>
<p>
The property "SessionTimeoutMinutes" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates the health state of this resource without considering its dependent resources.</div>
</div>
<div id="ManagerNetworkService:Status/Health" class="ExternalDoc">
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
"Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates the overall health state of this resource and its dependent resources.</div>
</div>
<div id="ManagerNetworkService:Status/HealthRollUp" class="ExternalDoc">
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
"Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.</div>
</div>
<div id="ManagerNetworkService:Status/State" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"VirtualMedia/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">Indicates whether Virtual Media is enabled for the manager.</div>
</div>
<div id="ManagerNetworkService:VirtualMedia/Enabled" class="ExternalDoc">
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
"VirtualMedia/Port"
</h3>
<div>
<p>
This property is a member of <a href="#ManagerNetworkService">ManagerNetworkService</a></p>
<div class="PropertyDescription">The Virtual Media port number.</div>
</div>
<div id="ManagerNetworkService:VirtualMedia/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 65535.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"VirtualMedia": {"Port": &lt;integer-value&gt;}}</div>
<p>
The property "VirtualMedia/Port" on resource type <a href="#ManagerNetworkService">ManagerNetworkService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h3 id="ManagerNetworkService:SendTestSyslog" class="PropertyName">
POST Action "SendTestSyslog"
</h3>
<div class="PropertyDescription"/>
<div id="ManagerNetworkService:SendTestSyslog" class="ExternalDoc">
<!-- tag3 -->
</div>
<h4 class="PropertyName">
Parameter "Target"
</h4>
<p>
"Target" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"/Oem/Hp"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "SendTestSyslog", 
"Target": "/Oem/Hp"}
</div>
<h3 id="ManagerNetworkService:SendTestAlertMail" class="PropertyName">
POST Action "SendTestAlertMail"
</h3>
<div class="PropertyDescription">Sends test alert mail to configured AlertMail email address.</div>
<div id="ManagerNetworkService:SendTestAlertMail" class="ExternalDoc">
<!-- tag3 -->
</div>
<h4 class="PropertyName">
Parameter "Target"
</h4>
<p>
"Target" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"/Oem/Hp"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "SendTestAlertMail", 
"Target": "/Oem/Hp"}
</div>
<h2 class="ResourceTypeName" id="PowerMetrics">
"PowerMetrics" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis/{item}/Power">/rest/v1/Chassis/{item}/Power</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="PowerMetrics" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"PowerMetrics" defines the following properties:
</p>
<h3 class="PropertyName">
"Oem/Hp/SNMPPowerThresholdAlert/DurationInMin"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Sets the length of time, in minutes, that power consumption must remain above the warning threshold before an SNMP alert is triggered. The maximum duration is 240 minutes, and the duration must be a multiple of 5.</div>
</div>
<div id="PowerMetrics:Oem/Hp/SNMPPowerThresholdAlert/DurationInMin" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 240.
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
<div class="Code">{"Oem": {"Hp": {"SNMPPowerThresholdAlert": {"DurationInMin": &lt;integer-value&gt;}}}}</div>
<p>
The property "Oem/Hp/SNMPPowerThresholdAlert/DurationInMin" on resource type <a href="#PowerMetrics">PowerMetrics</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SNMPPowerThresholdAlert/ThresholdWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Sets the power consumption threshold (watts). If power consumption exceeds this value for the specified time duration, an SNMP alert is triggered.</div>
</div>
<div id="PowerMetrics:Oem/Hp/SNMPPowerThresholdAlert/ThresholdWatts" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"SNMPPowerThresholdAlert": {"ThresholdWatts": &lt;integer-value&gt;}}}}</div>
<p>
The property "Oem/Hp/SNMPPowerThresholdAlert/ThresholdWatts" on resource type <a href="#PowerMetrics">PowerMetrics</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SNMPPowerThresholdAlert/Trigger"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Trigger determines whether alerts are based on peak power consumption, average power consumption, or if they are disabled. Trigger property can only be enabled if the ThresholdWatts and DurationInMin values are specified/configured.</div>
</div>
<div id="PowerMetrics:Oem/Hp/SNMPPowerThresholdAlert/Trigger" class="ExternalDoc">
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
"AveragePowerConsumption"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PeakPowerConsumption"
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
<div class="Code">{"Oem": {"Hp": {"SNMPPowerThresholdAlert": {"Trigger": "AveragePowerConsumption"}}}}</div>
<p>
The property "Oem/Hp/SNMPPowerThresholdAlert/Trigger" on resource type <a href="#PowerMetrics">PowerMetrics</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PowerAllocatedWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The total power (Watts) allocated to the chassis.</div>
</div>
<div id="PowerMetrics:PowerAllocatedWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerAvailableWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Amount of power (Watts) not already budgeted and therefore available for additional allocation. (PowerCapacity - PowerAllocated). This indicates how much reserve power capacity is left.</div>
</div>
<div id="PowerMetrics:PowerAvailableWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerCapacityWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The total power (Watts) available to the chassis from all power supplies (adjusting for redundancy settings).</div>
</div>
<div id="PowerMetrics:PowerCapacityWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerConsumedWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The latest observed power (Watts) being drawn by this chassis. The update interval may vary depending upon implementation but is usually measured in seconds.</div>
</div>
<div id="PowerMetrics:PowerConsumedWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerLimit/CorrectionInMs"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Time in milliseconds that it takes for the limiting process to react and correct the power consumption below the limit.</div>
</div>
<div id="PowerMetrics:PowerLimit/CorrectionInMs" class="ExternalDoc">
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
"PowerLimit/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The value of this property shall represent a reference to the resource that is being limited.</div>
</div>
<div id="PowerMetrics:PowerLimit/CorrelatableID" class="ExternalDoc">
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
"PowerLimit/LimitException"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Action that is taken if the power cannot be maintained below the LimitInWatts.</div>
</div>
<div id="PowerMetrics:PowerLimit/LimitException" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoAction"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HardPowerOff"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LogEventOnly"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Oem"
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
<div class="Code">{"PowerLimit": {"LimitException": "LogEventOnly"}}</div>
<p>
The property "PowerLimit/LimitException" on resource type <a href="#PowerMetrics">PowerMetrics</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PowerLimit/LimitInWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The Power (Watts) limit (also known as 'Power Cap'). Set to null to disable the power cap.</div>
</div>
<div id="PowerMetrics:PowerLimit/LimitInWatts" class="ExternalDoc">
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
<div class="Code">{"PowerLimit": {"LimitInWatts": &lt;integer-value&gt;}}</div>
<p>
The property "PowerLimit/LimitInWatts" on resource type <a href="#PowerMetrics">PowerMetrics</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PowerMetrics/AverageConsumedWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The average power consumed during the interval specified by 'IntervalInMin'.</div>
</div>
<div id="PowerMetrics:PowerMetrics/AverageConsumedWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerMetrics/IntervalInMin"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The interval between power metric evaluation in minutes.</div>
</div>
<div id="PowerMetrics:PowerMetrics/IntervalInMin" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerMetrics/MaxConsumedWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The maximum power consumed during the interval specified by 'IntervalInMin'.</div>
</div>
<div id="PowerMetrics:PowerMetrics/MaxConsumedWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerMetrics/MinConsumedWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The minimum power consumed during the interval specified by 'IntervalInMin'.</div>
</div>
<div id="PowerMetrics:PowerMetrics/MinConsumedWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerRequestedWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Potential power (Watts) that the chassis is requesting that might be higher than the current level being consumed. This is because the requested power includes budget that the chassis has reserved for future use.</div>
</div>
<div id="PowerMetrics:PowerRequestedWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerSupplies[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">CorrelatableID for this power supply.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/CorrelatableID" class="ExternalDoc">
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
"PowerSupplies[]/FirmwareVersion"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The power supply firmware version.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/FirmwareVersion" class="ExternalDoc">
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
"PowerSupplies[]/LastPowerOutputWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The average power (Watts) consumed.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/LastPowerOutputWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerSupplies[]/LineInputVoltage"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Line input voltage at which the power supply is operating at this moment (in Volts).</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/LineInputVoltage" class="ExternalDoc">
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
</div></p>
<h3 class="PropertyName">
"PowerSupplies[]/LineInputVoltageType"
</h3>

<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Line voltage type: ACLowLine, ACMidLine, ACHighLine, DCNeg48V, DC420V, or Unknown.</div>
</div>

<div id="PowerMetrics:PowerSupplies[]/LineInputVoltageType" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Unknown"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"ACLowLine"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"ACMidLine"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"ACHighLine"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"DCNeg48V"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"HighVoltageDC"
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerSupplies[]/Model"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The power supply model name.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Model" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/AveragePowerOutputWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The latest observed average power being drawn by the power supply (Watts). This is usually updated every 10 seconds but the period can vary in some circumstances.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/AveragePowerOutputWatts" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/BayNumber"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The power supply bay number.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/BayNumber" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/HotplugCapable"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">If true, this power supply (and power supply bay) is capable of being hot-plugged.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/HotplugCapable" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/MaxPowerOutputWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The latest observed maximum output power being drawn by the power supply (Watts). This is usually updated every 10 seconds but the period can vary in some circumstances.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/MaxPowerOutputWatts" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/Mismatched"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">If true, this power supply is mismatched with others in the system.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/Mismatched" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/PowerSupplyStatus/State"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Indicates the known state of the resource.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/PowerSupplyStatus/State" class="ExternalDoc">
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
"Ok"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Degraded"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Failed"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OverVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OverCurrent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OverTemperature"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ACPowerLost"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"FanFailure"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningHighInputVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningLowInputVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningHighOutputVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningLowOutputVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningInletTemperature"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningInternalTemperature"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningHighAuxiliaryVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningLowAuxiliaryVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PowerSupplyMismatch"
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
"PowerSupplies[]/Oem/Hp/iPDU/IPAddress"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The IP address of the iPDU connected to this power supply.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/iPDU/IPAddress" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/iPDU/MacAddress"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The Ethernet MAC address of the iPDU connected to this power supply.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/iPDU/MacAddress" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/iPDU/Model"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The model number of the iPDU connected to this power supply.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/iPDU/Model" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/iPDU/SerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The serial number of the iPDU connected to this power supply.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/iPDU/SerialNumber" class="ExternalDoc">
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
"PowerSupplies[]/Oem/Hp/iPDU/iPDUStatus/State"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Indicates the known state of the resource.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/iPDU/iPDUStatus/State" class="ExternalDoc">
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
"Ok"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Degraded"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Failed"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OverVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OverCurrent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OverTemperature"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ACPowerLost"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"FanFailure"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningHighInputVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningLowInputVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningHighOutputVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningLowOutputVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningInletTemperature"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningInternalTemperature"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningHighAuxiliaryVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WarningLowAuxiliaryVoltage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PowerSupplyMismatch"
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
"PowerSupplies[]/Oem/Hp/iPDUCapable"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">If true, this power supply is capable of being connected to an iPDUs.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Oem/Hp/iPDUCapable" class="ExternalDoc">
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
"PowerSupplies[]/PartNumber"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The power supply part number.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/PartNumber" class="ExternalDoc">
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
"PowerSupplies[]/PowerCapacityWatts"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The power capacity of the power supply, in Watts.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/PowerCapacityWatts" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"PowerSupplies[]/PowerSupplyType"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The power supply type: AC, DC, or Unknown.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/PowerSupplyType" class="ExternalDoc">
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
"AC"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DC"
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
"PowerSupplies[]/SerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The power supply serial number.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/SerialNumber" class="ExternalDoc">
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
"PowerSupplies[]/SparePartNumber"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">The power supply spare part number.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/SparePartNumber" class="ExternalDoc">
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
"PowerSupplies[]/Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Indicates the health state of this resource without considering its dependent resources.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Status/Health" class="ExternalDoc">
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
"PowerSupplies[]/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Indicates the overall health state of this resource and its dependent resources.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Status/HealthRollUp" class="ExternalDoc">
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
"PowerSupplies[]/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.</div>
</div>
<div id="PowerMetrics:PowerSupplies[]/Status/State" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Indicates the health state of this resource without considering its dependent resources.</div>
</div>
<div id="PowerMetrics:Status/Health" class="ExternalDoc">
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
"Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Indicates the overall health state of this resource and its dependent resources.</div>
</div>
<div id="PowerMetrics:Status/HealthRollUp" class="ExternalDoc">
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
"Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#PowerMetrics">PowerMetrics</a></p>
<div class="PropertyDescription">Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.</div>
</div>
<div id="PowerMetrics:Status/State" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<div></div>
<h2 class="ResourceTypeName" id="ServiceRoot">
"ServiceRoot" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1">/rest/v1</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This object represents the HP RESTful API root service.</p>
<div id="ServiceRoot" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"ServiceRoot" defines the following properties:
</p>
<h3 class="PropertyName">
"Oem/Hp/Manager[]/Blade/BayNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies the location of the blade in the enclosure.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/Blade/BayNumber" class="ExternalDoc">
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
"Oem/Hp/Manager[]/Blade/EnclosureName"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies the name of the enclosure in which the blade is present.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/Blade/EnclosureName" class="ExternalDoc">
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
"Oem/Hp/Manager[]/Blade/RackName"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies the name of the rack in which the enclosure is present.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/Blade/RackName" class="ExternalDoc">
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
"Oem/Hp/Manager[]/DefaultLanguage"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Default language used for the Web interface.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/DefaultLanguage" class="ExternalDoc">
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
"Oem/Hp/Manager[]/FQDN"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Fully qualified domain name of the management processor.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/FQDN" class="ExternalDoc">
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
"Oem/Hp/Manager[]/HostName"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The name of management processor.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/HostName" class="ExternalDoc">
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
"Oem/Hp/Manager[]/IPManager"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription"/>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/IPManager" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Object</div>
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
"Oem/Hp/Manager[]/Languages[]/Language"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies one of the languages supported by the management processor.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/Languages[]/Language" class="ExternalDoc">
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
"Oem/Hp/Manager[]/Languages[]/TranslationName"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies one of the languages supported by the management processor.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/Languages[]/TranslationName" class="ExternalDoc">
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
"Oem/Hp/Manager[]/Languages[]/Version"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies the version of the management processor in the respective language.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/Languages[]/Version" class="ExternalDoc">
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
"Oem/Hp/Manager[]/ManagerFirmwareVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The major and minor management processor version numbers.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/ManagerFirmwareVersion" class="ExternalDoc">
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
"Oem/Hp/Manager[]/ManagerFirmwareVersionPass"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The build or pass number of the management processor version.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/ManagerFirmwareVersionPass" class="ExternalDoc">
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
"Oem/Hp/Manager[]/ManagerType"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The type of the service manager.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Manager[]/ManagerType" class="ExternalDoc">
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
"Oem/Hp/Sessions/CertCommonName"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The name of the management processor as it appears in the digital certificate when a secure web GUI session is established to the management processor.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/CertCommonName" class="ExternalDoc">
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
"Oem/Hp/Sessions/KerberosEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies whether Kerberos login is enabled.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/KerberosEnabled" class="ExternalDoc">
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
"Oem/Hp/Sessions/LDAPAuthLicenced"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies whether a valid license is installed for LDAP use.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/LDAPAuthLicenced" class="ExternalDoc">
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
"Oem/Hp/Sessions/LDAPEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies whether LDAP login is enabled.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/LDAPEnabled" class="ExternalDoc">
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
"Oem/Hp/Sessions/LocalLoginEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies whether local users can log in.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/LocalLoginEnabled" class="ExternalDoc">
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
"Oem/Hp/Sessions/LoginFailureDelay"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The delay (seconds) when a management processor login attempt has failed.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/LoginFailureDelay" class="ExternalDoc">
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
"Oem/Hp/Sessions/LoginHint/Hint"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The information on how to log in to the management processor.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/LoginHint/Hint" class="ExternalDoc">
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
"Oem/Hp/Sessions/LoginHint/HintPOSTData/Password"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The password for logging in to the management processor.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/LoginHint/HintPOSTData/Password" class="ExternalDoc">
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
"Oem/Hp/Sessions/LoginHint/HintPOSTData/UserName"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The user name for logging in to the management processor.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/LoginHint/HintPOSTData/UserName" class="ExternalDoc">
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
"Oem/Hp/Sessions/SecurityMessage"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The login security banner message that is displayed on the management processor Login page.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/SecurityMessage" class="ExternalDoc">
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
"Oem/Hp/Sessions/SecurityOverride"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Specifies whether the security override switch is enabled.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/SecurityOverride" class="ExternalDoc">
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
"Oem/Hp/Sessions/ServerName"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The name of the server that this management processor is managing.</div>
</div>
<div id="ServiceRoot:Oem/Hp/Sessions/ServerName" class="ExternalDoc">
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
"RedfishVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The version of the Redfish service</div>
</div>
<div id="ServiceRoot:RedfishVersion" class="ExternalDoc">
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
"ServiceVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The web service version. This is different from the version of the data model.</div>
</div>
<div id="ServiceRoot:ServiceVersion" class="ExternalDoc">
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
"Time"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">The current web service time.</div>
</div>
<div id="ServiceRoot:Time" class="ExternalDoc">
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
"UUID"
</h3>
<div>
<p>
This property is a member of <a href="#ServiceRoot">ServiceRoot</a></p>
<div class="PropertyDescription">Unique identifier for a service instance. This value should be an exact match of the UUID value returned in a 200OK from an SSDP M-SEARCH request during discovery.</div>
</div>
<div id="ServiceRoot:UUID" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="Session">
"Session" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/SessionService/Sessions/{item}">/rest/v1/SessionService/Sessions/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="Session" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"Session" defines the following properties:
</p>
<h3 class="PropertyName">
"Oem/Hp/AccessTime"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">User session last-access time</div>
</div>
<div id="Session:Oem/Hp/AccessTime" class="ExternalDoc">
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
"Oem/Hp/LoginTime"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">User session login time</div>
</div>
<div id="Session:Oem/Hp/LoginTime" class="ExternalDoc">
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
"Oem/Hp/MySession"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">Indicates whether this is a session I own.</div>
</div>
<div id="Session:Oem/Hp/MySession" class="ExternalDoc">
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
"Oem/Hp/Privileges/LoginPriv"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">This privilege enables a user to log in to the management processor. All local accounts have the login privilege. This privilege is added automatically if it is not specified.</div>
</div>
<div id="Session:Oem/Hp/Privileges/LoginPriv" class="ExternalDoc">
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
"Oem/Hp/Privileges/RemoteConsolePriv"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">This privilege enables a user to remotely access the host system Remote Console, including video, keyboard, and mouse control.</div>
</div>
<div id="Session:Oem/Hp/Privileges/RemoteConsolePriv" class="ExternalDoc">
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
"Oem/Hp/Privileges/UserConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">This privilege enables a user to add, edit, and delete local management processor user accounts. A user with this privilege can change privileges for all users.</div>
</div>
<div id="Session:Oem/Hp/Privileges/UserConfigPriv" class="ExternalDoc">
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
"Oem/Hp/Privileges/VirtualMediaPriv"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">This privilege enables a user to use the Virtual Media feature on the host system.</div>
</div>
<div id="Session:Oem/Hp/Privileges/VirtualMediaPriv" class="ExternalDoc">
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
"Oem/Hp/Privileges/VirtualPowerAndResetPriv"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">This privilege enables a user to power-cycle or reset the host system. These activities interrupt system availability. A user with this privilege can diagnose the system by using the Generate NMI to System button.</div>
</div>
<div id="Session:Oem/Hp/Privileges/VirtualPowerAndResetPriv" class="ExternalDoc">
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
"Oem/Hp/Privileges/iLOConfigPriv"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">This privilege enables a user to configure most management processor settings, including security settings, and to remotely update the management processor firmware. This privilege does not enable local user account administration.</div>
</div>
<div id="Session:Oem/Hp/Privileges/iLOConfigPriv" class="ExternalDoc">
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
"Oem/Hp/UserAccount"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">Login details of the user</div>
</div>
<div id="Session:Oem/Hp/UserAccount" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String</div>
</div>
<div>
<!-- tag5 --></p>
<h4>HTTP Operations</h4>

<p><table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/UserDistinguishedName"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">LDAP user is identified by its distinguished name (DN).</div>
</div>
<div id="Session:Oem/Hp/UserDistinguishedName" class="ExternalDoc">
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
"Oem/Hp/UserExpires"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">User session expire time</div>
</div>
<div id="Session:Oem/Hp/UserExpires" class="ExternalDoc">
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
"Oem/Hp/UserIP"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">IP address of the user</div>
</div>
<div id="Session:Oem/Hp/UserIP" class="ExternalDoc">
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
"Oem/Hp/UserTag"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">Session source</div>
</div>
<div id="Session:Oem/Hp/UserTag" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Web UI"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RBSU"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Remote Console"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SSH"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IPMI/RMCP"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SM-CLP"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RIBCL"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unknown"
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
"Oem/Hp/UserType"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">User type</div>
</div>
<div id="Session:Oem/Hp/UserType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Local"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Directory"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Single Sign On"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Kerberos"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Trusted Key"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Security Override"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"System"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Federation"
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
"UserName"
</h3>
<div>
<p>
This property is a member of <a href="#Session">Session</a></p>
<div class="PropertyDescription">Name to use to log in to the management processor.</div>
</div>
<div id="Session:UserName" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="SessionService">
"SessionService" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/SessionService">/rest/v1/SessionService</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This is the schema definition for the Session Service. It represents the properties for the service itself and has links to the actual list of sessions.</p>
<div id="SessionService" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"SessionService" defines the following properties:
</p>
<h3 class="PropertyName">
"ServiceEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#SessionService">SessionService</a></p>
<div class="PropertyDescription">This indicates whether this service is enabled.</div>
</div>
<div id="SessionService:ServiceEnabled" class="ExternalDoc">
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
"SessionTimeout"
</h3>
<div>
<p>
This property is a member of <a href="#SessionService">SessionService</a></p>
<div class="PropertyDescription">This is the number of seconds of inactivity that a session may have before the session service closes the session due to inactivity.</div>
</div>
<div id="SessionService:SessionTimeout" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 30 to 86400.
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
<div class="Code">{"SessionTimeout": &lt;integer-value&gt;}</div>
<p>
The property "SessionTimeout" on resource type <a href="#SessionService">SessionService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#SessionService">SessionService</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="SessionService:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#SessionService">SessionService</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="SessionService:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#SessionService">SessionService</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="SessionService:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of <a href="#SessionService">SessionService</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="SessionService:Status/State" class="ExternalDoc">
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
<div></div>
<h2 class="ResourceTypeName" id="SnmpService">
"SnmpService" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/SnmpService">/rest/v1/Managers/{item}/SnmpService</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="SnmpService" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"SnmpService" defines the following properties:
</p>
<h3 class="PropertyName">
"AlertsEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">The alert conditions that the management processor detects independently of the host operating system can be sent to specified SNMP alert destinations, such as HP SIM.</div>
</div>
<div id="SnmpService:AlertsEnabled" class="ExternalDoc">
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
<div class="Code">{"AlertsEnabled": true}</div>
<p>
The property "AlertsEnabled" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Contact"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">The string of up to 49 characters that specifies the system administrator or server owner. The string can include a name, email address, or phone number.</div>
</div>
<div id="SnmpService:Contact" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Contact": "&lt;string-value&gt;"}</div>
<p>
The property "Contact" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Location"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">The string of up to 49 characters that specifies the physical location of the server.</div>
</div>
<div id="SnmpService:Location" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Location": "&lt;string-value&gt;"}</div>
<p>
The property "Location" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Mode"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">Agentless Management Mode (default): Use SNMP agents running on the management processor to manage the server. SNMP Pass-thru Mode: Use SNMP agents running on the host operating system to manage the server. This setting does not affect alerts.</div>
</div>
<div id="SnmpService:Mode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Agentless"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Passthru"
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
<div class="Code">{"Mode": "Passthru"}</div>
<p>
The property "Mode" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SNMPColdStartTrapBroadcast"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">If set to true, the Cold Start Trap will be enabled. The Cold Start Trap is broadcast to a subnet broadcast address if there are no trap destinations configured in the SNMP Alert Destination(s) boxes.</div>
</div>
<div id="SnmpService:Oem/Hp/SNMPColdStartTrapBroadcast" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"SNMPColdStartTrapBroadcast": true}}}</div>
<p>
The property "Oem/Hp/SNMPColdStartTrapBroadcast" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SNMPForwardInsightManagerAgentAlerts"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">If set to true, the alert conditions detected by the host management agents are forwarded to SNMP alert destinations through the management processor. These alerts are generated by the Insight Management Agents, which are available for each supported operating system. Insight Management Agents must be installed on the host server to receive these alerts.</div>
</div>
<div id="SnmpService:Oem/Hp/SNMPForwardInsightManagerAgentAlerts" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"SNMPForwardInsightManagerAgentAlerts": true}}}</div>
<p>
The property "Oem/Hp/SNMPForwardInsightManagerAgentAlerts" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Role"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">The string of up to 64 characters that describes the server role or function.</div>
</div>
<div id="SnmpService:Role" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Role": "&lt;string-value&gt;"}</div>
<p>
The property "Role" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"RoleDetail"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">The string of up to 512 characters that describes specific tasks that the server might perform.</div>
</div>
<div id="SnmpService:RoleDetail" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"RoleDetail": "&lt;string-value&gt;"}</div>
<p>
The property "RoleDetail" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SNMPv1Traps"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">When enabled, SNMPv1 traps are sent to the remote management systems configured in the SNMP Alert Destination(s) boxes.</div>
</div>
<div id="SnmpService:SNMPv1Traps" class="ExternalDoc">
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
<div class="Code">{"SNMPv1Traps": true}</div>
<p>
The property "SNMPv1Traps" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SNMPv3EngineID"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">The SNMPv3 Engine ID is the unique identifier of an SNMP engine that belongs to an SNMP agent entity. This value must be a hexadecimal string with an even number of 6 to 32 characters, excluding the first two characters, 0x (for example, 0x01020304abcdef).</div>
</div>
<div id="SnmpService:SNMPv3EngineID" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"SNMPv3EngineID": "&lt;string-value&gt;"}</div>
<p>
The property "SNMPv3EngineID" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="SnmpService:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="SnmpService:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="SnmpService:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="SnmpService:Status/State" class="ExternalDoc">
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
"TrapSourceHostname"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">Determines the host name that is used in the SNMP-defined sysName variable when the management processor generates SNMP traps.</div>
</div>
<div id="SnmpService:TrapSourceHostname" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Manager"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"System"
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
<div class="Code">{"TrapSourceHostname": "System"}</div>
<p>
The property "TrapSourceHostname" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Users[]/AuthPassphrase"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">Sets the passphrase to use for sign operations. Enter a value of 8 to 49 characters.</div>
</div>
<div id="SnmpService:Users[]/AuthPassphrase" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Users": [{"AuthPassphrase": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "Users[]/AuthPassphrase" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Users[]/AuthProtocol"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">Sets the message digest algorithm to use for encoding the authorization passphrase. The message digest is calculated over an appropriate portion of an SNMP message, and is included as part of the message sent to the recipient. Select MD5 (Message Digest) or SHA (Secure Hash Algorithm).</div>
</div>
<div id="SnmpService:Users[]/AuthProtocol" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MD5"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SHA"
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
<div class="Code">{"Users": [{"AuthProtocol": "SHA"}|null, ...]}</div>
<p>
The property "Users[]/AuthProtocol" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Users[]/PrivacyPassphrase"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">Sets the passphrase to use for encrypt operations. Enter a value of 8 to 49 characters.</div>
</div>
<div id="SnmpService:Users[]/PrivacyPassphrase" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Users": [{"PrivacyPassphrase": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "Users[]/PrivacyPassphrase" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Users[]/PrivacyProtocol"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">Sets the encryption algorithm to use for encoding the privacy passphrase. A portion of an SNMP message is encrypted before transmission. Select AES (Advanced Encryption Standard) or DES (Data Encryption Standard).</div>
</div>
<div id="SnmpService:Users[]/PrivacyProtocol" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DES"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AES"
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
<div class="Code">{"Users": [{"PrivacyProtocol": "AES"}|null, ...]}</div>
<p>
The property "Users[]/PrivacyProtocol" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Users[]/SecurityName"
</h3>
<div>
<p>
This property is a member of <a href="#SnmpService">SnmpService</a></p>
<div class="PropertyDescription">The user profile name. Enter an alphanumeric string of 1 to 32 characters.</div>
</div>
<div id="SnmpService:Users[]/SecurityName" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Users": [{"SecurityName": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "Users[]/SecurityName" on resource type <a href="#SnmpService">SnmpService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h3 id="SnmpService:SendSNMPTestAlert" class="PropertyName">
POST Action "SendSNMPTestAlert"
</h3>
<div class="PropertyDescription"/>
<div id="SnmpService:SendSNMPTestAlert" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="SnmpService:SendSNMPTestAlert">
<p class="style1">
Causes iLO 4 to send a test SNMP trap to registered trap destinations.
</p>
</div>
</div>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "SendSNMPTestAlert"}
</div>
<h2 class="ResourceTypeName" id="ThermalMetrics">
"ThermalMetrics" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis/{item}/Thermal">/rest/v1/Chassis/{item}/Thermal</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>The schema definition for the Thermal Metrics. It represents the properties for temperature and cooling.</p>
<div id="ThermalMetrics" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"ThermalMetrics" defines the following properties:
</p>
<h3 class="PropertyName">
"Fans[]/Context"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The area or device to which this temperature measurement applies.</div>
</div>
<div id="ThermalMetrics:Fans[]/Context" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"System"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"System Board"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"I/O Board"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPU"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Memory"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Storage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Removable Media"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Power Supply"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Ambient"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Chassis"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Bridge Board"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Exhaust"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Processor Bay"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IO Bay"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Blade Slot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Virtual"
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
"Fans[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The CorrelatableID for this fan.</div>
</div>
<div id="ThermalMetrics:Fans[]/CorrelatableID" class="ExternalDoc">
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
"Fans[]/CurrentReading"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The current speed of the fan.</div>
</div>
<div id="ThermalMetrics:Fans[]/CurrentReading" class="ExternalDoc">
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Fans[]/FanName"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The name of the fan sensor.</div>
</div>
<div id="ThermalMetrics:Fans[]/FanName" class="ExternalDoc">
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
"Fans[]/LowerThresholdCritical"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Below normal range but not yet fatal.</div>
</div>
<div id="ThermalMetrics:Fans[]/LowerThresholdCritical" class="ExternalDoc">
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
"Fans[]/LowerThresholdFatal"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Below normal range and is fatal.</div>
</div>
<div id="ThermalMetrics:Fans[]/LowerThresholdFatal" class="ExternalDoc">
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
"Fans[]/LowerThresholdNonCritical"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Below normal range.</div>
</div>
<div id="ThermalMetrics:Fans[]/LowerThresholdNonCritical" class="ExternalDoc">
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
"Fans[]/MaximumValue"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Maximum value for CurrentReading.</div>
</div>
<div id="ThermalMetrics:Fans[]/MaximumValue" class="ExternalDoc">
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
"Fans[]/MinimumValue"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Minimum value for CurrentReading.</div>
</div>
<div id="ThermalMetrics:Fans[]/MinimumValue" class="ExternalDoc">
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
"Fans[]/Oem/Hp/Location"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the component (i.e. CPU, Memory, and Storage) that the fan is being used to cool.</div>
</div>
<div id="ThermalMetrics:Fans[]/Oem/Hp/Location" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"System"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"System Board"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"I/O Board"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPU"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Memory"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Storage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Removable Media"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Power Supply"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Ambient"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Chassis"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Bridge Board"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Exhaust"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Processor Bay"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IO Bay"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Blade Slot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Virtual"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
</code></pre>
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
"Fans[]/Status/Health"
</h3>

<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the health state of this resource without considering its dependent resources.</div>
</div>

<div id="ThermalMetrics:Fans[]/Status/Health" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"OK"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Warning"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Critical"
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
"Fans[]/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the overall health state of this resource and its dependent resources.</div>
</div>
<div id="ThermalMetrics:Fans[]/Status/HealthRollUp" class="ExternalDoc">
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
"Fans[]/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.</div>
</div>
<div id="ThermalMetrics:Fans[]/Status/State" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Fans[]/Units"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Units for the CurrentReading.</div>
</div>
<div id="ThermalMetrics:Fans[]/Units" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RPM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Percent"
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
"Fans[]/UpperThresholdCritical"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Above normal range but not yet fatal.</div>
</div>
<div id="ThermalMetrics:Fans[]/UpperThresholdCritical" class="ExternalDoc">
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
"Fans[]/UpperThresholdFatal"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Above normal range and is fatal.</div>
</div>
<div id="ThermalMetrics:Fans[]/UpperThresholdFatal" class="ExternalDoc">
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
"Fans[]/UpperThresholdNonCritical"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Above normal range.</div>
</div>
<div id="ThermalMetrics:Fans[]/UpperThresholdNonCritical" class="ExternalDoc">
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
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the health state of this resource without considering its dependent resources.</div>
</div>
<div id="ThermalMetrics:Status/Health" class="ExternalDoc">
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
"Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the overall health state of this resource and its dependent resources.</div>
</div>
<div id="ThermalMetrics:Status/HealthRollUp" class="ExternalDoc">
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
"Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.</div>
</div>
<div id="ThermalMetrics:Status/State" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Temperatures[]/Context"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The area or device to which this temperature measurement applies.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/Context" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"System"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"System Board"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"I/O Board"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CPU"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Memory"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Storage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Removable Media"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Power Supply"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Ambient"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Chassis"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Bridge Board"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Exhaust"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Processor Bay"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IO Bay"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Blade Slot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Virtual"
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
"Temperatures[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The CorrelatableID for this temperature sensor.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/CorrelatableID" class="ExternalDoc">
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
"Temperatures[]/CurrentReading"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The current reading of the temperature sensor.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/CurrentReading" class="ExternalDoc">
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
"Temperatures[]/LowerThresholdCritical"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Below normal range but not yet fatal.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/LowerThresholdCritical" class="ExternalDoc">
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
"Temperatures[]/LowerThresholdFatal"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Below normal range and is fatal.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/LowerThresholdFatal" class="ExternalDoc">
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
"Temperatures[]/LowerThresholdNonCritical"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Below normal range.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/LowerThresholdNonCritical" class="ExternalDoc">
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
"Temperatures[]/MaximumValue"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Maximum value for CurrentReading.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/MaximumValue" class="ExternalDoc">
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
"Temperatures[]/MinimumValue"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Minimum value for CurrentReading.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/MinimumValue" class="ExternalDoc">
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
"Temperatures[]/Number"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">A numerical identifier to represent the temperature sensor.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/Number" class="ExternalDoc">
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
"Temperatures[]/Oem/Hp/LocationXmm"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The location of the sensor, in millimeters, along the X axis from the logical reference point.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/Oem/Hp/LocationXmm" class="ExternalDoc">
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
"Temperatures[]/Oem/Hp/LocationYmm"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The location of the sensor, in millimeters, along the Y axis from the logical reference point.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/Oem/Hp/LocationYmm" class="ExternalDoc">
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
"Temperatures[]/Oem/Hp/LocationZmm"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The location of the sensor, in millimeters, along the Z axis from the logical reference point.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/Oem/Hp/LocationZmm" class="ExternalDoc">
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
"Temperatures[]/Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the health state of this resource without considering its dependent resources.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/Status/Health" class="ExternalDoc">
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
"Temperatures[]/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the overall health state of this resource and its dependent resources.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/Status/HealthRollUp" class="ExternalDoc">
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
"Temperatures[]/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/Status/State" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Temperatures[]/Units"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The temperature sensor's units.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/Units" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Celsius"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Fahrenheit"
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
"Temperatures[]/UpperThresholdCritical"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Above normal range but not yet fatal.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/UpperThresholdCritical" class="ExternalDoc">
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
"Temperatures[]/UpperThresholdFatal"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">Above normal range and is fatal.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/UpperThresholdFatal" class="ExternalDoc">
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
"Temperatures[]/UpperThresholdNonCritical"
</h3>
<div>
<p>
This property is a member of <a href="#ThermalMetrics">ThermalMetrics</a></p>
<div class="PropertyDescription">The noncritical temperature threshold.</div>
</div>
<div id="ThermalMetrics:Temperatures[]/UpperThresholdNonCritical" class="ExternalDoc">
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
<div></div>
<h2 class="ResourceTypeName" id="VirtualMedia">
"VirtualMedia" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/VirtualMedia/{item}">/rest/v1/Managers/{item}/VirtualMedia/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This is the schema definition for the Virtual Media service.</p>
<div id="VirtualMedia" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"VirtualMedia" defines the following properties:
</p>
<h3 class="PropertyName">
"ConnectedVia"
</h3>
<div>
<p>
This property is a member of <a href="#VirtualMedia">VirtualMedia</a></p>
<div class="PropertyDescription">Specifies how the virtual media is connected to the server.</div>
</div>
<div id="VirtualMedia:ConnectedVia" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NotConnected"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"URI"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Applet"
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
"Image"
</h3>
<div>
<p>
This property is a member of <a href="#VirtualMedia">VirtualMedia</a></p>
<div class="PropertyDescription">The valid URI indicating the image that is mounted on this server. A null value indicates that no image exists.</div>
</div>
<div id="VirtualMedia:Image" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Image": "&lt;string-value&gt;"}</div>
<p>
The property "Image" on resource type <a href="#VirtualMedia">VirtualMedia</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"ImageName"
</h3>
<div>
<p>
This property is a member of <a href="#VirtualMedia">VirtualMedia</a></p>
<div class="PropertyDescription">The name of the image that is mounted on this server. This is usually provided when a URL image is mounted through scripted virtual media.</div>
</div>
<div id="VirtualMedia:ImageName" class="ExternalDoc">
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
"Inserted"
</h3>
<div>
<p>
This property is a member of <a href="#VirtualMedia">VirtualMedia</a></p>
<div class="PropertyDescription">Indicates whether the virtual media is mounted on the server.</div>
</div>
<div id="VirtualMedia:Inserted" class="ExternalDoc">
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
"Oem/Hp/BootOnNextServerReset"
</h3>
<div>
<p>
This property is a member of <a href="#VirtualMedia">VirtualMedia</a></p>
<div class="PropertyDescription">If set to true, the server will boot to this image on the next server reboot. The image will be ejected automatically on the second server reboot so that the server does not boot to this image twice.</div>
</div>
<div id="VirtualMedia:Oem/Hp/BootOnNextServerReset" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"BootOnNextServerReset": true}}}</div>
<p>
The property "Oem/Hp/BootOnNextServerReset" on resource type <a href="#VirtualMedia">VirtualMedia</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"WriteProtected"
</h3>
<div>
<p>
This property is a member of <a href="#VirtualMedia">VirtualMedia</a></p>
<div class="PropertyDescription">Indicates whether the virtual media is protected against write operations.</div>
</div>
<div id="VirtualMedia:WriteProtected" class="ExternalDoc">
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
<div></div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<h1 id="MessageReference">
Message Reference</h1>

<pre><code>&lt;p&gt;
This section documents the MessageID values that may be returned in 
&lt;a href="#ExtendedError"&gt;ExtendedError&lt;/a&gt; responses to HTTP operations.&lt;/p&gt;
&lt;p&gt;&lt;/p&gt;&lt;div&gt;
&amp;nbsp;&lt;h3&gt;Base.0.10.AccessDenied&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;While attempting to access, connect to, or transfer to/from another resource, the service was denied access.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Verify that the URI is correct and that the service has the appropriate credentials.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.AccountForSessionNoLongerExists&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The account for current session is removed and the current session is also removed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Attempt to connect using a valid account.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.AccountModified&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The account was modified successfully.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.AccountNotModified&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The request was unable to modify the account.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, check the authorization or the request body for issues and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.AccountRemoved&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The account was removed successfully.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ActionNotSupported&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The action supplied in the POST operation is not supported by the resource.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;The action was invalid or the wrong resource was the target. See the implementation documentation for assistance.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ActionParameterDuplicate&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The action was submitted with a duplicate parameter in the request body.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Resubmit the action with only one instance of the parameter in the request body.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ActionParameterMissing&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The requested action is missing a parameter that is required to process the action.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Resubmit the action with the required parameter in the request body.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ActionParameterNotSupported&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The action parameter is not supported on the target resource.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, remove the parameter and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ActionParameterUnknown&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;An action was submitted, but a supplied parameter did not match any of the known parameters.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, correct the invalid parameter and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ActionParameterValueFormatError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value type is correct, but the format is not supported or the size/length is exceeded&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, correct the parameter value in the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ActionParameterValueTypeError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The parameter contains an incorrect value type. For example, a number value for a string parameter type.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, correct the parameter value in the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.CouldNotEstablishConnection&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;An attempt to access the resource, image, or file at the URI was unsuccessful because a session could not be established.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Verify that the URI contains a valid and reachable node name, protocol information, and other URI components.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.CreateFailedMissingReqProperties&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A create operation was attempted on a resource, but a required property was missing from the request.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, include the required property with a valid value in the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.CreateLimitReachedForResource&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;No more resources can be created.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, delete resources and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.Created&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The resource has been created successfully.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.EventSubscriptionLimitExceeded&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The event subscription establishment has been requested, but the operation did not complete because the number of simultaneous subscriptions exceeded the maximum number allowed by the implementation.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Before attempting to establish the event subscription, reduce the number of subscriptions or increase the maximum number of simultaneous subscriptions allowed (if supported).&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.InsufficientPrivilege&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The account or credentials associated with the current session are not authorized to perform the requested operation.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation with an authorized account or credentials.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.InternalError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The request did not complete due to an unknown internal error, but the service is still operational.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Resubmit the request. If the problem persists, consider resetting the service.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.InvalidObject&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The object is not valid.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, the object is malformed or the URI is incorrect. Make the appropriate corrections and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.MalformedJSON&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The request body contains malformed JSON.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Verify that the request body is valid JSON and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.NoValidSession&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation did not complete because a valid session is required in order to access resources.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Establish a session before attempting any operations.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.PropertyDuplicate&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A duplicate property is in the request body.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, remove the duplicate property from the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.PropertyMissing&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The request does not include a required property.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, verify the property is in the request body and has a valid value.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.PropertyNotWritable&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The request included a value for a read-only property.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, remove the property from the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.PropertyUnknown&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;An unknown property is in the request body.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, remove the unknown property from the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.PropertyValueFormatError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value type is correct, but the format is not supported or the size/length is exceeded.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, correct the property value in the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.PropertyValueNotInList&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value type is correct, but the value is not supported.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, choose a value from the enumeration list and resubmit your request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.PropertyValueTypeError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The property value contains an incorrect property type. For example, a number value for a string property type.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, correct the property value in the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.QueryNotSupported&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The query is not supported by the implementation.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, remove the query parameter and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.QueryNotSupportedOnResource&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The query is not supported on the resource. For example, a start/count query is attempted on a resource that is not a collection.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, remove the query parameters and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.QueryParameterOutOfRange&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The query parameter value is out of range for the resource. For example, a page is requested that is outside the valid page range.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Specify a query parameter value that is within range. For example, a page that is within the valid range of pages.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.QueryParameterValueFormatError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value type is correct, but the format is not supported or the size/length was exceeded.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, correct the value for the query parameter in the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.QueryParameterValueTypeError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The query parameter contains an incorrect value type. For example, a number supplied for a query parameter that requires a string.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, correct the value for the query parameter in the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ResourceAlreadyExists&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The create resource operation did not complete because the resource already exists.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Do not attempt the create operation because the resource already exists.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ResourceAtUriInUnknownFormat&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The URI is valid, but the resource or image at that URI is in a format that is not supported by the service.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Place a resource, image, or file that is supported by the service at the URI.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ResourceAtUriUnauthorized&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;An attempt to access the resource, image, or file at the URI is unauthorized.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Verify that the appropriate access is provided for the service to access the URI.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ResourceCannotBeDeleted&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A delete operation was attempted on a resource that cannot be deleted.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Do not attempt to delete a resource that does not support the REST API DELETE operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ResourceInUse&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The request to change the resource was rejected because the resource was in use or in transition.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, wait until the resource is free and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ResourceMissingAtURI&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation expected an image or resource at the provided URI, but found none.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Place a valid resource at the URI or correct the URI and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ServiceInUnknownState&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation did not complete because the service is in an unknown state and cannot take incoming requests.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, restart the service and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ServiceShuttingDown&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation did not complete because the service is shutting down.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, resubmit the request when the service is available.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.ServiceTemporarilyUnavailable&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The service is temporarily unavailable.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Wait for the indicated retry duration and retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.SessionLimitExceeded&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Session establishment has been requested, but the operation did not complete because the number of simultaneous sessions exceeded the maximum number allowed by the implementation.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Before attempting to establish the session, reduce the number of sessions or increase the maximum number of simultaneous sessions allowed (if supported).&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.SourceDoesNotSupportProtocol&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;While attempting to access, connect to, or transfer from another location, the other end of the connection did not support the specified protocol.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Change protocols or URIs. &lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.Success&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation completed successfully.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;Base.0.10.UnrecognizedRequestBody&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The service detected a request body with malformed JSON.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;If the operation did not complete, correct the request body and resubmit the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.ArrayPropertyOutOfBound&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The items in the array exceed the maximum number supported.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation using the correct number of items for the array.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.ConditionalSuccess&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A property value was successfully changed but the change may be reverted upon system reset.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Check the "SettingsResult" messages after the system has reset for errors referring to the corresponding property.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.InternalErrorWithParam&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation was not successful due to an internal service error (shown), but the service is still operational.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation. If the problem persists, consider resetting the service.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.InvalidConfigurationSpecified&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The specified configuration is not valid.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the configuration, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.PropertyValueExceedsMaxLength&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property exceeds the maximum length.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the value for the property in the request body, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.PropertyValueIncompatible&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property is the correct type, but this value is incompatible with the current value of another property.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the value for the property in the request body, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.PropertyValueOutOfRange&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property is out of range.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the value for the property in the request body, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.ResetInProgress&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A device or service reset is in progress.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Wait for device or service reset to complete, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.ResetRequired&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;One or more properties were changed, but these changes will not take effect until the device or service is reset.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;To enable the changed properties, reset the device or service.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.ResourceNotReadyRetry&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The resource is present but is not ready to perform operations due to an internal condition such as initialization or reset.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation when the resource is ready.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.SuccessFeedback&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation completed successfully&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.TaskCreated&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A task was created in response to the operation.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Perform an HTTP GET request on the supplied URI for task status.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;HpCommon.0.10.UnsupportedHwConfiguration&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A previously requested property value change was reverted because the current hardware configuration does not support it.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Ensure that the system's hardware configuration supports the property value.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.AHSDisabled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Modifying AHS properties is not possible with AHS disabled.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Enable AHS, and then modify the AHS properties.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.Accepted&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Indicates that one or more properties were correctly changed, but may not be in effect yet.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ActionParameterValueNotInList&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Indicates that the correct value type was supplied for the action parameter, but the value is not supported. (The value is not in the enumeration list.)&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Choose a value from the enumeration list and resubmit the request if the operation failed.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.AlertMailFeatureDisabled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;AlertMail feature is disabled.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Enable AlertMail feature to send test alert message.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ArrayPropertyOutOfBound&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The number of items in the array exceeds the maximum number supported.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation using the correct number of items for the array.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.CannotRemoveLicense&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Cannot remove iLO Standard/iLO Standard for BladeSystem license.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.DemoLicenseKeyPreviouslyInstalled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A demo license was previously installed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.DeviceResetRequired&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Indicates that one or more properties were correctly changed, but will not take effect until device is reset.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Reset the device for the settings to take effect.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.DiagsTestAlreadyRunning&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A diagnostics self test is already running.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Stop the running test and try again.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ESKMServersNotConfigured&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Enterprise Secure Key Manager Servers are not configured.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ETagTooLong&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The supplied ETag is too long. The maximum supported ETag length is 63 bytes.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation using an ETag with a length of 63 bytes or less.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.EmptyDNSName&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;DNS name is empty.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the request with a valid DNS name.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ErrorIntializingESKM&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Failed to initialize ESKM.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Check if Account Group, Local CA Certificate Name, Login Name and Password are correct and try again.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.EventLogCleared&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Event log cleared successfully.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.EventSubscriptionModified&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The event subscription was modified successfully.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.EventSubscriptionRemoved&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The event subscription was removed successfully.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ExtendedInfo&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Indicates that extended information is available.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;See @Message.ExtendedInfo for more information.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.FWFlashSuccessTPMOverrideEnabled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A Trusted Platform Module is installed in the system and TPMOverrideFlag is enabled. Firmware flash initiated.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.FWFlashSuccessTrustedModuleOverrideEnabled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A Trusted Module (type unspecified) is installed in the system and TPMOverrideFlag is enabled. Firmware flash initiated.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.FWFlashTPMOverrideFlagRequired&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A Trusted Platform Module is installed in the system, TPMOverrideFlag is required for firmware flash to proceed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Please set the TPMOverrideFlag to true and try again.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.FWFlashTrustedModuleOverrideFlagRequired&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A Trusted Module (type unspecified) is installed in the system, TPMOverrideFlag is required for firmware flash to proceed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Please set the TPMOverrideFlag to true and try again.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.FirmwareFlashAlreadyInProgress&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A firmware upgrade operation is already in progress.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Wait for the current firmware flash to complete, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.GeneratingCertificate&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Generating the X509 Certificate.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ICRUNotSupported&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;ICRU feature or function is not supported on the system.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.IPv6ConfigurationError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The specified IPv6 configuration caused an error.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Resolve the indicated error in the configuration data.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ImportCertSuccessfuliLOResetinProgress&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Import Certificate was successful hence iLO needs to be reset. So automatic iLO reset is performed to enable the new certificate.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ImportCertificateFailed&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Failed importing Certificate.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation with proper Certificate information.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ImportSSOParamError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Not a valid parameter.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the request with valid parameters.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ImportSSOUriError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Not a valid Uri to import SSO certificate.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the request with valid URI.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.IndicatorLedInvalidStateChange&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The request to change the state of the Indicator LED cannot be granted because the current state is either Blinking or is Unknown.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Please wait until the server has completed its reserved state.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InternalErrorWithParam&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation was not successful due to an internal service error (shown), but the service is still operational.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation. If the problem persists, consider resetting the service.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InvalidConfigurationSpecified&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The specified configuration is not valid.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the configuration, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InvalidConfigurationSpecifiedForFederation&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;iLO Federation Management cannot be supported in the current configuration.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Review the iLO network settings or Onboard Administrator settings and refer to the iLO User Guide.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InvalidEngineID&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;EngineID should be a hexadecimal number starting with 0x (for example, 0x0102030405abcdef). The string length should be an even number, greater than or equal to 6 characters (excluding the "0x"), and less than or equal to 32 characters.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation using an EngineID within the specified parameters.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InvalidIndex&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The Index is not valid.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Adhere to the indexes supported in the self links.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InvalidLicenseKey&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The license key is not valid.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation using a valid license key.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InvalidOperationForAutoPowerOnState&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation was not successful because the current auto power on mode specifies power is to remain off.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Verify that the system auto power on mode is set to turn power on or follow the previous power setting.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InvalidOperationForSystemState&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation was not successful due to the current power state (for example, attempting to turn the power off when it is already off).&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Verify that the system is in the correct power state, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InvalidPassphraseLength&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The passphrase must contain 8 to 49 characters.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the passphrase, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.InvalidPasswordLength&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The password length is not valid.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation using a corrected password.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.LicenseKeyNotSupported&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The use of a license key is not supported on this system.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.LicenseKeyRequired&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;An iLO license key is required to use this operation or feature.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Install a license key (Advanced or Scale Out) to use this feature.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.LoginAttemptDelayed&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The login was not successful, so the service enforces a delay before another login is allowed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Wait for the delay time to expire, and then retry the login.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.LoginAttemptDelayedSeconds&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The login was not successful, so the service enforces a delay before another login is allowed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.MaxProviders&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The maximum number of providers are already registered.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.MaxVirtualMediaConnectionEstablished&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;No more Virtual Media connections are available, because the maximum number of connections are already established.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Close an established Virtual Media connection, and then retry creating or opening another connection.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.MembistVariablesNotSupported&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Membist variables are not supported on the system.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NoEventSubscriptions&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;There are no event subscriptions registerd.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"/&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NoPowerMetering&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;No support for power metering available on platform.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Enable Power Metering on platform if supported.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NoSNMPAlertDestinationsConfigured&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;No SNMP alert destinations are configured.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Disable SNMP pass-thru, modify the property, and then re-enable SNMP pass-thru.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NoSamples&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;No power history samples are available.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;To accumulate power history samples, power on the server, and then wait at least 5 minutes.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NoSpaceforDNSName&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;No space to store DNS name.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Make sure SSO database has enough space to store DNS name.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NoVirtualMediaConnectionAvailable&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;No Virtual Media connections exist to perform the operation.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Create or open a Virtual Media connection, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NotSupportedOnNIC&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;This property is not supported by the indicated network port.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Do not specify this property on the indicated network port.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NotValidIPAddrOrDNS&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property is not a valid IPv4/v6 address or DNS name.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the IPv4/v6 address or DNS name, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NotValidIPAddress&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property is not a valid IP address.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Use a valid IP address.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.NotValidSubnetMask&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property is not a valid subnet mask.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Use a valid subnet mask.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PowerCapOACntrld&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The enclosure Onboard Administrator is currently managing the power cap.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Use Onboard Administrator to Manage the PowerCap&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PowerCapROMCntrld&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The System ROM is currently managing the power cap.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Enable HP RESTful API management of the power cap in System ROM&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PowerValueBadParam&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The power cap value is not valid.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation using a corrected value.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PowerValueInvalidCalibrationData&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The request to set the power cap failed. Invalid power cap calibration data. The Power Cap feature is currently unavailable.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Restart the server to retrieve calibration data from initial POST.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PowerValueNotOptimal&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Power caps set for less than 50% of the difference between maximum and minimum power may become unreachable due to changes in the server. Power caps set for less than 20% are not recommended.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Please provide an optimal value in integer considering the power cap range.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PowerValueUnAvailable&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Advanced power capping is not currently available due to the system configuration or state.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Change the system configuration or wait for the system to become fully initialized, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PowerValueUnSupported&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Advanced power capping is not supported on this system.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PrimaryESKMServerAccessible&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Only the primary ESKM server is accessible.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PrimarySecondaryAddressesResolveToSameServer&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Primary and secondary ESKM server addresses resolve to the same server.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PrimarySecondaryESKMServersAccessible&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Both primary and secondary ESKM servers are accessible.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PropertyValueBadParam&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The property value is not valid.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation using a corrected value.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PropertyValueExceedsMaxLength&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property exceeds the maximum length.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the value for the property in the request body, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PropertyValueIncompatible&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property is the correct type, but this value is incompatible with the current value of another property.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the value for the property in the request body, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PropertyValueOutOfRange&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property is out of range.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Correct the value for the property in the request body, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.PropertyValueRequired&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Indicates that a property was required but not specified.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Include the required property in the request body and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.RepairNotSupported&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;IML event with this severity is not supported to be repaired. IML events with Critical or Warning severities can marked as repaired.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Please do not try to repair IML events with severity other than Critical or Warning.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.RequiredPropertyMissing&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Indicates that a required property is not specified.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Include the required property in the request body and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ResetInProgress&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;An iLO reset is in progress.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Wait for iLO reset to complete, and then retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ResetRequired&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;One or more properties were changed, but these changes will not take effect until the iLO is reset.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;To enable the changed properties, reset the iLO.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ResourceBeingFlashed&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The change to the requested resource failed because the resource is being flashed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation when the firmware upgrade has completed.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ResourceInUseWithDetail&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The change could not be made because the resource was in use or in a transitioning state.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the request.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.ResourceTemporarilyUnavailable&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The resource is temporarily unavailable because the firmware is being flashed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the operation when the firmware upgrade has completed.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SMBIOSRecordNotFound&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The SMBIOS record type is not found or is not supported on the system.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Reset the system to update the SMBIOS records. If the problem persists then the SMBIOS record type is not supported.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SNMPAgentlessEnabled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Modifying SNMP properties is not possible while SNMP is configured in Agentless mode.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Disable Agentless mode, modify the properties, and then re-enable Agentless mode.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SNMPAlertDisabled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation could not be completed because SNMP alerts are disabled.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Enable SNMP alerts and retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SNMPDisabled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Modifying SNMP properties is not possible with SNMP disabled.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Enable SNMP, and then modify the SNMP properties.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SNMPPassthruEnabled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Modifying SNMP properties is not possible while SNMP is configured in pass-thru mode.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Configure SNMP 'Agentless' mode, modify the property, and then re-configure SNMP for 'Passthru' mode.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SNMPTestAlertFailed&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The SNMP Test Alert did not send successfully.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Verify the test alert content and retry.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SNTPConfigurationManagedByDHCPAndIsReadOnly&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;SNTP configuration is currently managed by DHCP and is therefore read-only.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Disable SNTP configuration options in both DHCPv4 and DHCPv6 (see /Managers/n/NICs), and then reconfigure SNTP as desired with static settings.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SSOCertficateEmpty&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;SSO Certificate is Empty.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SSOCertificateReadError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;SSO Certificate Read Error.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Retry the request with valid SSO certificate.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SSONoSpaceError&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;No space to store SSO certificate.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Make sure SSO database has enough space to store SSO certificate.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SSORecordNotFound&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;SSO Record Not Found.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SecondaryESKMServerAccessible&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Only the secondary ESKM server is accessible.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SuccessFeedback&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The operation completed successfully.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SyslogFeatureDisabled&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Remote Syslog feature is disabled.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Enable remote syslog feature to send test syslog message.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.SystemResetRequired&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The system properties were correctly changed, but will not take effect until the system is reset.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Reset system for the settings to take effect.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.TokenRequired&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Proper 'X-HPRESTFULAPI-AuthToken' authorization token not provided.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Create proper 'X-HPRESTFULAPI-AuthToken' authorization token. Send token in using the proper HTTP header.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.UnableModifyRights&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Unable to modify user rights.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.UnableToModifyDueToMissingComponent&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property cannot be changed because a related hardware component is not installed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Install the hardware component and retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.UnableToModifyDuringSystemPOST&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The value for the property cannot be changed while the computer system BIOS is in POST.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;After the computer system is either fully booted or powered off, retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.UnauthorizedLoginAttempt&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The login was not successful, because the supplied credentials could not be authorized.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Log in with authorized user name and password credentials.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.UnsupportedOperation&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;This operation is not supported by RIS for the current system.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.UnsupportedOperationInLegacyBootMode&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;This operation is not supported when the system Boot Mode is set to Legacy BIOS.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Change the Boot Mode to UEFI and retry the operation.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.UnsupportedOperationInSystemBIOS&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;This operation is not supported by the current version of the system BIOS.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.UserAlreadyExist&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The user or login user name already exists.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Try a different user or login user name.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLO.0.10.UserNameAlreadyExists&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Duplicate SNMPv3 User.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Enter a different name and try again.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.AdapterConfigurationChange&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Ok&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.CorrectableOrUncorrectableMemoryErrors&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Correctable or uncorrectable Memory Errors Detected. Correctable errors have been corrected, but the memory module should be replaced. Value 0 for CPU means memory is not Processor based.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Replace the failing memory module.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.DeviceDiscoveryStatus&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The server device discovery status has changed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.FanDegraded&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The fault tolerant fan condition has been set to degraded for the specified chassis and fan.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Replace the failing fan.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.FanFailed&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The fault tolerant fan condition has been set to failed for the specified chassis and fan.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Replace the failed fan.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.FanInserted&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A fault tolerant fan has been inserted into the specified chassis and fan location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.FanRedundancyLost&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The fault tolerant fans have lost redundancy for the specified chassis.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Check the system fans for a failure.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.FanRedundancyRestored&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The fault tolerant fans have returned to a redundant state for the specified chassis.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.FanRemoved&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A fault tolerant fan has been removed from the specified chassis and fan location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.FirmwareFlashStatusChanged&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The firmware flash status has changed&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ILOToInsightRemoteSupportCommunicationFailure&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;iLO to Insight Remote Support or Insight Online communication failed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Please check the connectivity to Insight Remote Support or Insight Online Host.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.IndicatorLEDStateChanged&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The state of the indicator LED has changed&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.MirroredMemoryEngaged&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Advanced Memory Protection Mirrored Memory Engaged. The Advanced Memory Protection subsystem has detected a memory fault. Mirrored Memory has been activated. &lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Replace the faulty memory.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.POSTErrorsOccurred&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;One or more POST errors occurred. Power On Self-Test (POST) errors occur during the server restart process. Details of the POST error messages can be found in Integrated Management Log &lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Refer to the Integrated Management Log for details on the Power on self-test error.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.PowerRedundancyLost&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The fault tolerant power supplies have lost redundancy for the specified chassis.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Check the system power supplies for a failure.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.PowerRedundancyRestored&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The fault tolerant power supplies have returned to a redundant state for the specified chassis.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.PowerSupplyACPowerLoss&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Power supply AC power loss for the specified chassis and bay location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Check the power source for the specified power supply.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.PowerSupplyDegraded&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The fault tolerant power supply condition has been set to degraded for the specified chassis and bay location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Replace the failing power supply.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.PowerSupplyFailed&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The fault tolerant power supply condition has been set to failed for the specified chassis and bay location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Replace the failed power supply.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.PowerSupplyInserted&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A fault tolerant power supply has been inserted into the specified chassis and bay location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.PowerSupplyOK&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The fault tolerant power supply condition has been set back to the OK state for the specified chassis and bay location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.PowerSupplyRemoved&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A fault tolerant power supply has been removed from the specified chassis and bay location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ResourceAdded&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Resource added.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ResourceRemoved&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Resource removed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ResourceStatusChanged&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Resource status changed.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ResourceUpdated&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Resource updated.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.SNMPAuthenticationFailure&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;An unauthorized user attempted to access the iLO via SNMP&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.SecurityOverrideDisengaged&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Security override disengaged. iLO firmware has detected the security override jumper has been toggled to the disengaged position.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.SecurityOverrideEngaged&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Security override engaged. iLO firmware has detected the security override jumper has been toggled to the engaged position.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ServerHardwareSignatureChanged&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The server hardware signature has changed. This can be caused by addition or removal of Mezziane cards or relocation of the server.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ServerOperational&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The server is operational again. The server has previously been shutdown due to a thermal anomaly on the server and has just become operational again.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ServerPostComplete&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The server has reached Power On Self Test complete.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ServerPowerOnFailure&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;A request was made to power on the server, however the server could not be powered on due to a failure condition.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ServerPoweredOff&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The server has been powered off.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ServerPoweredOn&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The server has been powered on.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ServerResetDetected&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;Server Reset Detected. iLO firmware has detected a server reset.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.SystemBatteryFailed&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The system battery condition has been set to failed for the specified chassis and index location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Replace the failed battery.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.SystemBatteryRemoved&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The system battery condition has removed for the specified chassis and index location.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Warning&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ThermalStatusDegradedSysContinue&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The temperature status has been set to degraded in the specified chassis and location. The server's temperature is outside of the normal operating range.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Check the system for hardware failures and verify the environment is properly cooled.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ThermalStatusDegradedSysShutdown&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The temperature status has been set to degraded in the specified chassis and location. The server's temperature is outside of the normal operating range.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;Critical&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Check the system for hardware failures and verify the environment is properly cooled.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.ThermalStatusOK&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;The temperature status has been set to ok in the specified chassis and location. The server's temperature has returned to the normal operating range.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.UnauthorizedLoginAttempts&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;iLO firmware has detected multiple unauthorized login attempts.&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;Check the iLO log for more information on the login failure.&lt;/span&gt;&lt;/p&gt;&lt;h3&gt;iLOEvents.0.9.iLOReset&lt;/h3&gt;&lt;div class="HT"&gt;&lt;p&gt;iLO reset pending&lt;/p&gt;&lt;/div&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Severity: &lt;/span&gt;&lt;span class="RO"&gt;OK&lt;/span&gt;&lt;/p&gt;&lt;p&gt;&lt;span class="ROTitle"&gt;Resolution: &lt;/span&gt;&lt;span class="RO"&gt;None.&lt;/span&gt;&lt;/p&gt;
&lt;/div&gt;
</code></pre>