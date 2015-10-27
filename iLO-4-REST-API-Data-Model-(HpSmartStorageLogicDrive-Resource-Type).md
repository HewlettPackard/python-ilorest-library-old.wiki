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

"NoOp"
"BackupInProgress"
"BackupAndSetInProgress"
"RestoreInProgress"
"DeleteInProgress"

<h4>HTTP Operations</h4>
<table>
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
"Data"
"Cache"
"SplitMirrorSetPrimary"
"SplitMirrorSetBackup"
"SplitMirrorSetBackupOrphan"

<h4>HTTP Operations</h4>
<table>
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
"Default"
"Rapid"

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
<p>h3 class="PropertyName"&gt;
"PartitionInformation"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">OS partition information for the drive</div>
</div>
<div id="HpSmartStorageLogicalDrive:PartitionInformation" class="ExternalDoc">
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
"Raid"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The current RAID level configured on the logical drive</div>
</div>
<div id="HpSmartStorageLogicalDrive:Raid" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"0"
"1"
"1ADM"
"10"
"10ADM"
"5"
"50"
"6"
"60"

<h4>HTTP Operations</h4>
<table>
<tr>
<td class="HTTPOperation">GET</td>
<td class="HTTPSupport">
Rendered if supported by the implementation or omitted if not.
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"RebuildCompletionPercentage"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The percent complete for a rebuild operation currently occurring on the logical drive</div>
</div>
<div id="HpSmartStorageLogicalDrive:RebuildCompletionPercentage" class="ExternalDoc">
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
"SmartCacheState"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The state of the SmartCache cache. This is valid if this drive either is a cache drive, or has a cache drive attached to it</div>
</div>
<div id="HpSmartStorageLogicalDrive:SmartCacheState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
"Good"
"Limited"
"DDRUnsafe"
"CacheLUNOffline"
"PrimaryLUNOffline"
"Destroyed"
"Flushing"
"Configuring"
"PairFailAtPowerup"
"Unknown"

<h4>HTTP Operations</h4>
<table>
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
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="HpSmartStorageLogicalDrive:Status/Health" class="ExternalDoc">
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpSmartStorageLogicalDrive:Status/HealthRollUp" class="ExternalDoc">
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpSmartStorageLogicalDrive:Status/HealthRollup" class="ExternalDoc">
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
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="HpSmartStorageLogicalDrive:Status/State" class="ExternalDoc">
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
"StripSizeBytes"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The strip size of the logical drive in bytes</div>
</div>
<div id="HpSmartStorageLogicalDrive:StripSizeBytes" class="ExternalDoc">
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
"StripeSizeBytes"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The stripe size of the logical drive in bytes</div>
</div>
<div id="HpSmartStorageLogicalDrive:StripeSizeBytes" class="ExternalDoc">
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
"TransformationCompletionPercentage"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">The percent complete for any transformations the logical drive may be undergoing such as RAID migration, stripesize migration, capacity expansion etc.</div>
</div>
<div id="HpSmartStorageLogicalDrive:TransformationCompletionPercentage" class="ExternalDoc">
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
"VolumeUniqueIdentifier"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a></p>
<div class="PropertyDescription">An identifier (typically SCSI Inquiry based such as Inquiry VPD Page 0x83 NAA 64 identifier) used to uniquely identify this volume.</div>
</div>
<div id="HpSmartStorageLogicalDrive:VolumeUniqueIdentifier" class="ExternalDoc">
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