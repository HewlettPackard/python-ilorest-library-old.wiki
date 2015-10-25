# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpSmartStorageLogicalDrive">
"HpSmartStorageLogicalDrive" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives/{item}</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p>HpSmartStorageLogicalDrive</p>

<div id="HpSmartStorageLogicalDrive" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"HpSmartStorageLogicalDrive" defines the following properties:
</p>

<h3 class="PropertyName">
"BlockSizeBytes"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The block size of the disk drive in bytes</div>
</div>

<div id="HpSmartStorageLogicalDrive:BlockSizeBytes" class="ExternalDoc">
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
"CapacityMiB"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">Total usable capacity available on this logical drive in MiB units</div>
</div>

<div id="HpSmartStorageLogicalDrive:CapacityMiB" class="ExternalDoc">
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
"DriveAccessName"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The access ID of the logical drive given by the OS</div>
</div>

<div id="HpSmartStorageLogicalDrive:DriveAccessName" class="ExternalDoc">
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
"DriveGeometryCylinders"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The number of cylinders on the drive</div>
</div>

<div id="HpSmartStorageLogicalDrive:DriveGeometryCylinders" class="ExternalDoc">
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
"DriveGeometryHeads"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The number of heads on the drive</div>
</div>

<div id="HpSmartStorageLogicalDrive:DriveGeometryHeads" class="ExternalDoc">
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
"DriveGeometrySectors"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The number of sectors on the drive</div>
</div>

<div id="HpSmartStorageLogicalDrive:DriveGeometrySectors" class="ExternalDoc">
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
"LogicalDriveEncryption"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">True if encryption is currently enabled on this logical drive, false otherwise</div>
</div>

<div id="HpSmartStorageLogicalDrive:LogicalDriveEncryption" class="ExternalDoc">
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
"LogicalDriveEncryptionDataKeysVolatile"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">True if volatile keys are enabled for encryption, false otherwise</div>
</div>

<div id="HpSmartStorageLogicalDrive:LogicalDriveEncryptionDataKeysVolatile" class="ExternalDoc">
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
"LogicalDriveEncryptionDataKeysVolatileBackup"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">True if volatile keys are backed up to a remote key manager, false if volatile keys are not backed up</div>
</div>

<div id="HpSmartStorageLogicalDrive:LogicalDriveEncryptionDataKeysVolatileBackup" class="ExternalDoc">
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
"LogicalDriveEncryptionDataKeysVolatileStatus"
</h3>

<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The status of the encryption volatile keys</div>
</div>

<div id="HpSmartStorageLogicalDrive:LogicalDriveEncryptionDataKeysVolatileStatus" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"NoOp"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"BackupInProgress"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"BackupAndSetInProgress"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"RestoreInProgress"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"DeleteInProgress"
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
"LogicalDriveName"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">Label given to the logical drive</div>
</div>
<div id="HpSmartStorageLogicalDrive:LogicalDriveName" class="ExternalDoc">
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
"LogicalDriveNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">logical drive number</div>
</div>
<div id="HpSmartStorageLogicalDrive:LogicalDriveNumber" class="ExternalDoc">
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
"LogicalDriveType"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">How the logical drive is being used</div>
</div>
<div id="HpSmartStorageLogicalDrive:LogicalDriveType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Data"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Cache"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SplitMirrorSetPrimary"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SplitMirrorSetBackup"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SplitMirrorSetBackupOrphan"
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
"ParityInitializationCompletionPercentage"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">Parity initialization complete percentage for a parity based logical drive (e.g. RAID 5)</div>
</div>
<div id="HpSmartStorageLogicalDrive:ParityInitializationCompletionPercentage" class="ExternalDoc">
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
"ParityInitializationType"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">When creating a logical drive with a RAID level that requires parity, parity blocks can be initialized with two different methods</div>
</div>
<div id="HpSmartStorageLogicalDrive:ParityInitializationType" class="ExternalDoc">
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
"Rapid"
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
</div></p>