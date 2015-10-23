# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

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

### "Dhcpv4" : DHCPv4

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">When enabled, this option enables obtaining the pre-boot network IPv4 configuration from a DHCP server. Individual settings are not available. When disabled, you must configure static IP address settings individually.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>

<div>

#### HTTP Operations

<table>

<tbody>

</table>

</div>

### "DynamicPowerCapping" : Dynamic Power Capping Functionality

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">Use this option to configure when the System ROM executes power calibration during the boot process. In Auto mode, calibration is run the first time the server is booted and is then only run again when the server's hardware configuration or configuration settings change. When disabled, the calibration does not run and Dynamic Power Capping is not supported. When enabled, the calibration is run on every boot.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>

<div>

#### HTTP Operations

<table>

<tbody>

</table>

</div>

### "DynamicPowerResponse" : Dynamic Power Savings Mode Response

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">Use this option to enable the System BIOS to control processor performance and power states depending on the processor workload. You can set the response time for switching between power states. - The Fast setting is optimal for most workloads where low latency response to an increase in processor demand is a requirement. - The Slow setting is optimal for workloads where a longer latency response to an increase in processing demand is an acceptable trade-off for reduced power consumption. Selecting this option can have a negative effect on performance, depending on the workload.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>

<div>

#### HTTP Operations

<table>

<tbody>

</table>

</div>

### "EmbNicEnable" : Embedded NIC

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>

<div>

#### HTTP Operations

<table>

<tbody>

</table>

</div>

### "EmbSas1Boot" : Embedded SAS Controller 1

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>

<div>

#### HTTP Operations

<table>

<tbody>

</table>

</div>

### "EmbSasEnable" : Embedded Storage

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>

<div>

#### HTTP Operations

<table>

<tbody>

</table>

</div>

### "EmbSata1Enable" : Embedded SATA Controller #1

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>

<div>

#### HTTP Operations

<table>

<tbody>

</table>

</div>

### "EmbSata2Enable" : Embedded SATA Controller #2

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>

<div>

#### HTTP Operations

<table>

<tbody>

</table>

</div>

### "EmbVideoConnection" : Embedded Video Connection

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">When configured for Auto mode, the external video connection to the embedded video controller is automatically disabled to save power when a monitor is not attached. It is automatically enabled when a monitor is attached, including when the server is operating. When configured for Always Disabled, the external video connection to the embedded video controller is disabled and a monitor connected to this port does not display except during system boot. This can be used for security reasons. When configured for Always Enabled, the external video connection to the embedded video controller is always enabled. This option is only required if a monitor is attached with a monitor detection that does not function properly (making AUTO mode not work properly). Note: This option does not affect Integrated Remote Console video. Also, if you press F9 or F11 during system boot, the configured video connector behavior is overridden and the video console remains enabled. This lets you reconfigure the Embedded Video Connection option even if the video is disabled.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>

<div>

#### HTTP Operations

<table>

<tbody>

</table>

</div>

### "EmbeddedDiagnostics" : Embedded Diagnostics

<div>

#### Description

This property is a member of [HpBios Attributes](#HpBios Attributes)

<div class="PropertyDescription">Use this option to enable or disable Embedded Diagnostics functionality. If disabled, you cannot launch Embedded Diagnostics. Enable this option to use the Embedded Diagnostics functionality.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

<table>

<tbody>

</table>

</div>

</div>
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
</div>
<h3 class="PropertyName">
"EmbeddedDiagsMode"</p>
<pre><code> : Embedded Diagnostics Mode&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure Embedded Diagnostics in Auto or Text Console mode.</div>
</div>
<div id="HpBios Attributes:EmbeddedDiagsMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Auto"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Auto&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"TextConsole"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Text Console&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"EmbeddedSata"</p>
<pre><code> : Embedded SATA Configuration&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Important: Dynamic Smart Array RAID is not supported when the Boot Mode is configured in Legacy BIOS Mode. </p>
<p>Use this option to configure the embedded chipset SATA controller. When selecting the Advanced Host Controller Interface (AHCI) or RAID (if supported), make sure the proper operating system drivers are used for proper operation.</div>
</div>
<div id="HpBios Attributes:EmbeddedSata" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Ahci"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enable SATA AHCI Support&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Raid"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enable Dynamic Smart Array RAID Support&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"EmbeddedSerialPort"</p>
<pre><code> : Embedded Serial Port&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to assign the logical COM Port address and associated default resources to the selected physical serial port. The operating system can overwrite this setting.</div>
</div>
<div id="HpBios Attributes:EmbeddedSerialPort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Com1Irq4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;COM 1; IRQ4; I/O: 3F8h-3FFh&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Com2Irq3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;COM 2; IRQ3; I/O: 2F8h-2FFh&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"EmbeddedUefiShell"</p>
<pre><code> : Embedded UEFI Shell&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable or disable the Embedded UEFI Shell. If enabled, you can launch the Embedded UEFI Shell from the pre-boot environment. When enabled, you can add the Embedded UEFI Shell to the UEFI Boot Order if the boot mode is configured for UEFI by selecting the option entitled 'Add Embedded UEFI Shell to Boot Order'. When disabled, the Embedded UEFI Shell is not available in the pre-boot environment, and you cannot add it to the UEFI boot order. The Embedded UEFI Shell is a pre-boot command line environment that you can use for scripting and running UEFI applications. It provides CLI-based commands to configure the server, update the System ROM and other firmware, and obtain system information and error logs.</div>
</div>
<div id="HpBios Attributes:EmbeddedUefiShell" class="ExternalDoc">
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
"EmbeddedUserPartition"</p>
<pre><code> : Embedded User Partition&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to control the Embedded User Partition. The Embedded User Partition is a general purpose disk partition on non-volatile flash memory that is embedded on the system board.</div>
</div>
<div id="HpBios Attributes:EmbeddedUserPartition" class="ExternalDoc">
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
"EmsConsole"</p>
<pre><code> : EMS Console&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure the ACPI serial port settings, which include redirecting the Windows Server Emergency Management console (EMS) through the serial port. If you select this option for redirecting EMS through a network connection, two options are available: 
1) When redirecting EMS through a virtual serial port, select the value (COM1 or COM2) that corresponds to the resources assigned to the Virtual Serial Port in the System Options menu. 
2) When redirecting EMS through a physical serial port, select the value (COM1 or COM2) that corresponds to the resources assigned to the embedded serial port in the System Options menu.
EMS Console is not supported at 38400 BAUD.</div>
</div>
<div id="HpBios Attributes:EmsConsole" class="ExternalDoc">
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
"Com1Irq4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;COM 1; IRQ4; I/O: 3F8h-3FFh&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Com2Irq3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;COM 2; IRQ3; I/O: 2F8h-2FFh&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"EnergyPerfBias"</p>
<pre><code> : Energy/Performance Bias&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">You can only configure this option if the Power Profile is set to Custom. Use this option to configure several processor subsystems to optimize the performance and power usage of the processor. Balanced Performance provides optimum power efficiency and is recommended for most environments. Maximum Performance Mode is recommended for environments that require the highest performance and lowest latency but are not sensitive to power consumption. Only use Power Savings Mode in environments that are power sensitive and can accept reduced performance.</div>
</div>
<div id="HpBios Attributes:EnergyPerfBias" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MaxPerf"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Maximum Performance&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BalancedPerf"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Balanced Performance&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BalancedPower"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Balanced Power&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PowerSavingsMode"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Power Savings Mode&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>

<h3 class="PropertyName">
"EraseUserDefaults"

: Erase User Defaults</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to erase the user defaults backup.</div>
</div>

<div id="HpBios Attributes:EraseUserDefaults" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"No"
</td><td class="EnumDescription"><!-- tag4 -->No, Cancel</td></tr><tr><td class="EnumValue">
"Yes"
</td><td class="EnumDescription"><!-- tag4 -->Yes, erase the current settings.</td></tr></table></div>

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
"ExtendedAmbientTemp"</p>
<pre><code> : Extended Ambient Temperature Support&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable the server to operate at higher ambient temperatures than normally supported. These options are only supported with specific hardware configurations. See your server documentation before configuring the server to enable extended ambient temperature support. Improper system operation or damage to hardware components can result from enabling these options in unsupported configurations. Selecting Enabled for 40c Ambient (ASHRAE 3) enables the server to operate in environments with ambient temperatures up to 40 degrees Celsius. Selecting Enabled for 45c Ambient (ASHRAE 4) enables the server to operate in environments with ambient temperatures up to 45 degrees Celsius. Not all servers support both 40c Ambient (ASHRAE 3) and 45c Ambient (ASHRAE 4).</div>
</div>
<div id="HpBios Attributes:ExtendedAmbientTemp" class="ExternalDoc">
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
"ASHRAE3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled for 40c Ambient (ASHRAE 3)&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ASHRAE4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enabled for 45c Ambient (ASHRAE 4)&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"ExtendedMemTest"</p>
<pre><code> : Extended Memory Test&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When enabled, the system validates memory during the memory initialization process. If uncorrectable memory errors are detected, the memory is mapped out and the failed DIMMs are logged to the Integrated Management Log (IML). Enabling this option can result in a significant increase in system boot time.</div>
</div>
<div id="HpBios Attributes:ExtendedMemTest" class="ExternalDoc">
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
"F11BootMenu"</p>
<pre><code> : One-Time Boot Menu (F11 Prompt)&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable the POST One-Time Boot F11 Prompt.</div>
</div>
<div id="HpBios Attributes:F11BootMenu" class="ExternalDoc">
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
"FCScanPolicy"</p>
<pre><code> : Fibre Channel/FCoE Scan Policy&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to change the default Fibre Channel or FCoE policy for scanning for boot targets. When configured for Scan All Targets, each installed FC/FCoE adapter scans all available targets. When configured for Scan Configured Targets Only, the FC/FCoE adapters scan only targets that are preconfigured in the devices settings. This option overrides any individual device settings configured in the device specific setup.</div>
</div>
<div id="HpBios Attributes:FCScanPolicy" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AllTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Scan All Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CardConfig"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Scan Configured Targets Only&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"FanFailPolicy"</p>
<pre><code> : Fan Failure Policy&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure how the server reacts when fans fail resulting in the server not having required fans in operation. When configured for "Shutdown/Halt on Critical Fan Failures," the server cannot boot or operate when it does not have required fans operating due to one or more fan failures. When configured for "Allow Operation with Critical Fan Failures," the server can boot and operate if it does not have required fans operating due to one or more fan failures. It is recommended that you configure the Fan Failure Policy to the default state of "Shutdown/Halt on Critical Fan Failures." Operating without the required fans operating can result in damage to hardware components.</div>
</div>
<div id="HpBios Attributes:FanFailPolicy" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Shutdown"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Shutdown/Halt on Critical Fan Failures&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Allow"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Allow Operation with Critical Fan Failures&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"FanInstallReq"</p>
<pre><code> : Fan Installation Requirements&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure how the server reacts when all required fans are not installed. When configured for Enable Messaging, the server displays messages and log events to the Integrated Management Log (IML) when required fans are not installed. The server can still boot and operate. When configured for Disable Messaging, the server does not display messages and log events when required fans are not installed. All indications that the server is operating without required fans are removed. It is recommended that you leave Fan Installation Requirements in the default state of Enable Messaging. Operating without the required fans can result in damage to hardware components.</div>
</div>
<div id="HpBios Attributes:FanInstallReq" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"EnableMessaging"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enable Messaging&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DisableMessaging"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disable Messaging&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>

<h3 class="PropertyName">
"FlexLom1Enable"

: Embedded FlexibleLOM 1</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>
</div>

<div id="HpBios Attributes:FlexLom1Enable" class="ExternalDoc">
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
"HwPrefetcher"</p>
<pre><code> : HW Prefetcher&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable the processor HW prefetch feature. In some cases, setting this option to disabled can improve performance. Typically, setting this option to enabled provides better performance. Only disable this option after performing application benchmarking to verify improved performance in the environment.</div>
</div>
<div id="HpBios Attributes:HwPrefetcher" class="ExternalDoc">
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
"IntelDmiLinkFreq"</p>
<pre><code> : Intel DMI Link Frequency&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to force the link speed between the processor and the southbridge to run at slower speeds to save power.</div>
</div>
<div id="HpBios Attributes:IntelDmiLinkFreq" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Auto"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Auto&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DmiGen1"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Gen 1 Speed&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"IntelNicDmaChannels"</p>
<pre><code> : Intel NIC DMA Channels (IOAT)&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to select the Intel NIC DMA Channels support. This is a NIC acceleration option that runs only on Intel-based NICs.</div>
</div>
<div id="HpBios Attributes:IntelNicDmaChannels" class="ExternalDoc">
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
"IntelPerfMonitoring"</p>
<pre><code> : Intel Performance Monitoring Support&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">This option does not impact performance. When enabled, this option exposes certain chipset devices that can be used with the Intel Performance Monitoring Toolkit.</div>
</div>
<div id="HpBios Attributes:IntelPerfMonitoring" class="ExternalDoc">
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
"IntelProcVtd"</p>
<pre><code> : Intel(R) VT-d&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">If enabled, a hypervisor or operating system supporting this option can use hardware capabilities provided by Intel's Virtualization Technology for Directed I/O. You can leave this set to enabled even if you are not using a hypervisor or an operating system that uses this option.</div>
</div>
<div id="HpBios Attributes:IntelProcVtd" class="ExternalDoc">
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
"IntelQpiFreq"</p>
<pre><code> : Intel QPI Link Frequency&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to set the QPI Link frequency to a lower speed. Running at a lower frequency can reduce power consumption, but can also affect system performance. You can only configure this option if two or more CPUs are present and the Power Profile is set to custom.</div>
</div>
<div id="HpBios Attributes:IntelQpiFreq" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Auto"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Auto&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MinQpiSpeed"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Min QPI Speed&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"IntelQpiLinkEn"</p>
<pre><code> : Intel QPI Link Enablement&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure the QPI topology to use fewer links between processors, when available. Changing from the default can reduce QPI bandwidth performance in exchange for less power consumption.</div>
</div>
<div id="HpBios Attributes:IntelQpiLinkEn" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Auto"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Auto&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SingleLink"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Single Link Operation&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"IntelQpiPowerManagement"</p>
<pre><code> : Intel QPI Link Power Management&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to place the Quick Path Interconnect (QPI) links into a low power state when the links are not being used. This lowers power usage with minimal effect on performance. You can only configure this option if two or more CPUs are present and the Power Profile is set to custom.</div>
</div>
<div id="HpBios Attributes:IntelQpiPowerManagement" class="ExternalDoc">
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
"IntelTxt"</p>
<pre><code> : Intel(R) TXT Support&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to modify Intel TXT support.</div>
</div>
<div id="HpBios Attributes:IntelTxt" class="ExternalDoc">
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
"IntelligentProvisioning"</p>
<pre><code> : Intelligent Provisioning (F10 Prompt)&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable or disable the Intelligent Provisioning functionality. When disabled, you are prevented from entering the Intelligent Provisioning environment by pressing F10 during server boot. You must set this option to enabled to use Intelligent Provisioning functionality.</div>
</div>
<div id="HpBios Attributes:IntelligentProvisioning" class="ExternalDoc">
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
"InternalSDCardSlot"</p>
<pre><code> : Internal SD Card Slot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable or disable the Internal SD Card Slot. When set to disabled, the SD card slot is disabled, regardless of whether an SD Card is installed or not. It will not be visible in the pre-boot environment or under the operating system.</div>
</div>
<div id="HpBios Attributes:InternalSDCardSlot" class="ExternalDoc">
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
"IoNonPostedPrefetching"</p>
<pre><code> : I/O Non-posted Prefetching&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Disabling non-posted prefetching for I/O can significantly improve performance for a small set of configurations that require a balanced mix of read/write I/O traffic (for example, configurations that include Infiniband) or multiple x16 devices that utilize max bandwidth of the PCI-e bus. Disabling this feature does, however, have a slight impact on 100% I/O read bandwidth.</div>
</div>
<div id="HpBios Attributes:IoNonPostedPrefetching" class="ExternalDoc">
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
"Ipv4Address"</p>
<pre><code> : IPv4 Address&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to specify the pre-boot network IPv4 address. Enter a static IP addresses using dotted-decimal notation (for example, 127.0.0.1). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.</div>
</div>
<div id="HpBios Attributes:Ipv4Address" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 15 characters in length.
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
"Ipv4Gateway"</p>
<pre><code> : IPv4 Gateway&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to specify the pre-boot network gateway IPv4 address. Enter a static IP addresses using dotted-decimal notation (for example, 127.0.0.1). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.</div>
</div>
<div id="HpBios Attributes:Ipv4Gateway" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 15 characters in length.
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
"Ipv4PrimaryDNS"</p>
<pre><code> : IPv4 Primary DNS&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to specify the pre-boot network Primary DNS Server IPv4 address. Enter a static IP addresses using dotted-decimal notation (for example, 127.0.0.1). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.</div>
</div>
<div id="HpBios Attributes:Ipv4PrimaryDNS" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 15 characters in length.
</div>
</div></p>
<div>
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
"Ipv4SecondaryDNS"

: IPv4 Secondary DNS</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to specify the pre-boot network Secondary DNS Server IPv4 address. Enter a static IP addresses using dotted-decimal notation (for example, 127.0.0.1). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.</div>
</div>

<div id="HpBios Attributes:Ipv4SecondaryDNS" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 15 characters in length.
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
"Ipv4SubnetMask"

: IPv4 Subnet Mask</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to specify the pre-boot network subnet mask. Enter a static IP addresses using dotted-decimal notation (for example, 255.255.255.0). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.</div>
</div>

<div id="HpBios Attributes:Ipv4SubnetMask" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 15 characters in length.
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
"Ipv6Duid"

: IPv6 DHCP Unique Identifier</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to control the IPv6 DHCP Unique Identifier (DUID). If configured for Auto, the DUID is set using the server's Universal Unique Identifier (UUID), or using the DUID-LLT method if the server UUID is not available. If configured for DUID-LLT, the DUID is set based on Link-layer Address Plus Time [DUID-LLT] method. You can configure this option only when Boot Mode is set to UEFI.</div>
</div>

<div id="HpBios Attributes:Ipv6Duid" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Auto"
</td><td class="EnumDescription"><!-- tag4 -->Auto</td></tr><tr><td class="EnumValue">
"DuidLlt"
</td><td class="EnumDescription"><!-- tag4 -->DUID-LLT</td></tr></table></div>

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
"MaxMemBusFreqMHz"</p>
<pre><code> : Maximum Memory Bus Frequency&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">You can only configure this option if the Power Profile is set to Custom. Use this option to configure the memory system to run memory at a lower maximum speed than that supported by the installed processor and DIMM configuration. Setting this option to Auto configures the system to run memory at the maximum speed supported.</div>
</div>
<div id="HpBios Attributes:MaxMemBusFreqMHz" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Auto"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Auto&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"2133"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;2133 MHz&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"1867"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;1867 MHz&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"1600"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;1600 MHz&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"1333"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;1333 MHz&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"MaxPcieSpeed"</p>
<pre><code> : Maximum PCI Express Speed&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">You can only configure this option if the Power Profile is set to Custom. If a PCI Express device does not run properly at its optimal speed, lowering the speed at which the device is running can address this issue. This option enables you to lower the maximum PCI Express speed at which the server allows PCI Express devices to operate. You can also use it to address issues with problematic PCI Express devices. Setting this value to Maximum Supported configures the platform to run at the maximum speed supported by the platform or the PCIe device, whichever is lower.</div>
</div>
<div id="HpBios Attributes:MaxPcieSpeed" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MaxSupported"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Maximum Supported&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PcieGen1"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;PCIe Generation 1.0&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"MemFastTraining"</p>
<pre><code> : Memory Fast Training&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure memory training on server reboots. When enabled, the platform uses the previously saved memory training parameters determined from the last cold boot of the server, which improves the server boot time. When disabled, the platform performs a full-memory training on every server reboot.</div>
</div>
<div id="HpBios Attributes:MemFastTraining" class="ExternalDoc">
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
"MinProcIdlePkgState"</p>
<pre><code> : Minimum Processor Idle Power Package C-State&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">You can configure this option only if the Power Profile is set to Custom. Use this option to select the lowest idle package power state (C-state) of the processor. The processor automatically transitions into package C-states based on the Core C-states in which cores on the processor have transitioned. The higher the package C-state, the lower the power usage of that idle package state. (Package C6 (retention) is the lowest power idle package state supported by the processor).</div>
</div>
<div id="HpBios Attributes:MinProcIdlePkgState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"C6Retention"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Package C6 (retention) State&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"C6NonRetention"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Package C6 (non-retention) State&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoState"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No Package State&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"MinProcIdlePower"</p>
<pre><code> : Minimum Processor Idle Power Core C-State&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">You can only configure this option if Power Profile is set to Custom. Use this option to select the lowest idle power state (C-state) of the processor that the operating system uses. The higher the C-state, the lower the power usage of that idle state. (C6 is the lowest power idle state supported by the processor).</div>
</div>
<div id="HpBios Attributes:MinProcIdlePower" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"C6"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;C6 State&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"C3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;C3 State&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"C1E"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;C1E State&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoCStates"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No C-states&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"MixedPowerSupplyReporting"</p>
<pre><code> : Mixed Power Supply Reporting&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When enabled, the server logs a message that a mixed power supply configuration is present. When disabled, the server no longer logs messages that a mixed power supply configuration is present.</div>
</div>
<div id="HpBios Attributes:MixedPowerSupplyReporting" class="ExternalDoc">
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
"NetworkBootRetry"</p>
<pre><code> : Network Boot Retry Support&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable the Network Boot Retry setting. By default, the System BIOS attempts to boot the Network device (such as a PXE device) up to 20 times before moving to the next IPL device.</div>
</div>
<div id="HpBios Attributes:NetworkBootRetry" class="ExternalDoc">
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
"NicBoot1"</p>
<pre><code> : Embedded NIC 1 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot1" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NicBoot10"</p>
<pre><code> : Embedded NIC 10 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot10" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NicBoot11"</p>
<pre><code> : Embedded NIC 11 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot11" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NicBoot12"</p>
<pre><code> : Embedded NIC 12 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot12" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NicBoot2"</p>
<pre><code> : Embedded NIC 2 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot2" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NicBoot3"</p>
<pre><code> : Embedded NIC 3 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot3" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
</div>

<h3 class="PropertyName">
"NicBoot4"

: Embedded NIC 4 Boot</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>

<div id="HpBios Attributes:NicBoot4" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"NetworkBoot"
</td><td class="EnumDescription"><!-- tag4 -->Network Boot</td></tr><tr><td class="EnumValue">
"Disabled"
</td><td class="EnumDescription"><!-- tag4 -->Disabled</td></tr></table></div>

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
"NicBoot5"</p>
<pre><code> : Embedded NIC 5 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot5" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NicBoot6"</p>
<pre><code> : Embedded NIC 6 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot6" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NicBoot7"</p>
<pre><code> : Embedded NIC 7 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot7" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NicBoot8"</p>
<pre><code> : Embedded NIC 8 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot8" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NicBoot9"</p>
<pre><code> : Embedded NIC 9 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.</div>
</div>
<div id="HpBios Attributes:NicBoot9" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"NmiDebugButton"</p>
<pre><code> : NMI Debug Button&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to generate an NMI via the NMI button/jumper.</div>
</div>
<div id="HpBios Attributes:NmiDebugButton" class="ExternalDoc">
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
"NodeInterleaving"</p>
<pre><code> : Node Interleaving&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable the NUMA architecture properties for the system. All operating system platforms support NUMA architectures. In most cases, optimum performance is obtained by disabling the Node Interleaving option. When this option is enabled, memory addresses are interleaved across the memory installed for each processor. Some workloads might experience improved performance when this option is enabled.</div>
</div>
<div id="HpBios Attributes:NodeInterleaving" class="ExternalDoc">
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
"NumaGroupSizeOpt"</p>
<pre><code> : NUMA Group Size Optimization&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure how the System ROM reports the size of a NUMA node (number of logical processors), which assists the Operating System in grouping processors for application use (referred to as Kgroups). The default setting of Clustered provides better performance due to the resulting groups being optimized along NUMA boundaries. However, some applications might not be optimized to take advantage of processors spanning multiple groups. In such cases, selecting the Flat option might be necessary in order for those applications to utilize more logical processors.</div>
</div>
<div id="HpBios Attributes:NumaGroupSizeOpt" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Clustered"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Clustered&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Flat"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Flat&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"NvDimmErrorInject"</p>
<pre><code> : HPE NVDIMM Error Injection&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When enabled, the ACPI interface will support NVDIMM error injection requests.</div>
</div>
<div id="HpBios Attributes:NvDimmErrorInject" class="ExternalDoc">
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
"NvDimmNBackupPowerPolicy"</p>
<pre><code> : NVDIMM-N Backup Power Policy&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">This option controls whether the system will wait during system boot for batteries to charge if sufficient battery backup power for the installed NVDIMMs of type NVDIMM-N is not available. If this option is configured for &#8220;Continue Boot without Backup Power&#8221;, the server will boot even if sufficient battery backup power is not installed. In this case, if sufficient battery backup power is not enabled, the installed NVDIMMs of type NVDIMM-N will NOT be used by the operating system as persistent storage or as system memory.</div>
</div>
<div id="HpBios Attributes:NvDimmNBackupPowerPolicy" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"WaitForBackupPower"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Wait for Backup Power on Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BootWithoutBackupPower"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Continue Boot without Backup Power&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"NvDimmNMemFunctionality"</p>
<pre><code> : NVDIMM-N Memory Functionality&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">This option controls whether NVDIMM-N functionality (including backing up the contents of the memory to flash on power down/reset) is enabled. If this option is configured for Disabled, then the NVDIMMs of type NVDIMM-N in the system will NOT be used by the operating system as persistent storage and will NOT be used by the operating system as system memory.</div>
</div>
<div id="HpBios Attributes:NvDimmNMemFunctionality" class="ExternalDoc">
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
"NvDimmNMemInterleaving"</p>
<pre><code> : NVDIMM-N Memory Interleaving&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">This option is ONLY available if ALL NVDIMMs of type NVDIMM-N in the system were Sanitized/Erased in the previous boot. This option controls whether the NVDIMMs of type NVDIMM-N installed on a particular processor will be interleaved with each other in the memory map. This option does NOT impact the interleaving of standard DIMMs, and interleaving is never enabled across NVDIMMs of type NVDIMM-N and standard DIMMs. NVDIMMs of type NVDIMM-N installed on different processors are never interleaved together. To change this option, you must first Sanitize/Erase ALL NVDIMMs of type NVDIMM-N in the system and then modify the interleave setting after the next reboot.</div>
</div>
<div id="HpBios Attributes:NvDimmNMemInterleaving" class="ExternalDoc">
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
"NvDimmNSanitize"</p>
<pre><code> : NVDIMM-N Sanitize/Erase on Next Reboot Policy&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">This option is used to Sanitize/Erase all user data and error status data saved in the selected NVDIMMs of type NVDIMM-N. Selected NVDIMMs of type NVDIMM-N will be sanitized/erased on the next reboot of the system. This process is required BEFORE the NVDIMM-N Memory Interleaving option can be modified. An NVDIMM-N must be sanitized/erased before it can be installed in a different system or installed in a different DIMM slot on this system. In addition, an NVDIMM-N can be restored to operation if it has received an Uncorrectable Memory Error, a Backup Error, a Restore Error, or an Arming Error (if the NVDIMM hardware is functional). Note that the largest group of NVDIMMs of type NVDIMM-N selected will be sanitized/erased. For instance, if &#8220;Sanitize/Erase all NVDIMM-N on Processor 1&#8221; is Enabled and &#8220;Sanitize/Erase Processor 1 DIMM 8&#8221; is Disabled, all NVDIMMs of type NVDIMM-N on Processor 1 will be sanitized/erased including Processor 1 DIMM 8.</div>
</div>
<div id="HpBios Attributes:NvDimmNSanitize" class="ExternalDoc">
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
"SanitizeAndRebootSystem"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Sanitize/Erase and Allow System to Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SanitizeAndShutdownSystem"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Sanitize/Erase and Power System Off&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
</div></p>
<h3 class="PropertyName">
"NvdmAcpi"

: HPE NVDIMM-N ACPI Objects</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When enabled, the Microsoft specific NVDIMM-N ACPI device objects will be generated.</div>
</div>

<div id="HpBios Attributes:NvdmAcpi" class="ExternalDoc">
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
"OldAdminPassword"</p>
<pre><code> : Enter previous Admin Password&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">In order to set a new Admin Password, the previous Admin Password must be specified.</div>
</div>
<div id="HpBios Attributes:OldAdminPassword" class="ExternalDoc">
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
"OldPowerOnPassword"</p>
<pre><code> : Enter previous Power On Password&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">In order to set a new Power On Password, the previous Power On Password must be specified.</div>
</div>
<div id="HpBios Attributes:OldPowerOnPassword" class="ExternalDoc">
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
"PciBusPadding"</p>
<pre><code> : PCI Bus Padding&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable the default PCI Bus setting where each expansion slot is provided with an extra PCI Bus number. By default, the System BIOS pads one PCI bus per expansion slot so that expansion cards with PCI-PCI bridges do not effect current bus numbering schemes. Disabling this option works around issues with certain expansion cards. It is recommended that you do not disable this option unless a specific issue is encountered.</div>
</div>
<div id="HpBios Attributes:PciBusPadding" class="ExternalDoc">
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
"PciSlot1Enable"</p>
<pre><code> : PCIe Slot 1&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>
</div>
<div id="HpBios Attributes:PciSlot1Enable" class="ExternalDoc">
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
"PciSlot2Enable"</p>
<pre><code> : PCIe Slot 2&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>
</div>
<div id="HpBios Attributes:PciSlot2Enable" class="ExternalDoc">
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
"PciSlot3Enable"</p>
<pre><code> : PCIe Slot 3&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>
</div>
<div id="HpBios Attributes:PciSlot3Enable" class="ExternalDoc">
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
"PciSlot4Enable"</p>
<pre><code> : PCIe Slot 4&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>
</div>
<div id="HpBios Attributes:PciSlot4Enable" class="ExternalDoc">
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
"PciSlot5Enable"</p>
<pre><code> : PCIe Slot 5&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>
</div>
<div id="HpBios Attributes:PciSlot5Enable" class="ExternalDoc">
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
"PciSlot6Enable"</p>
<pre><code> : PCIe Slot 6&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to enable or disable PCI devices.</div>
</div>
<div id="HpBios Attributes:PciSlot6Enable" class="ExternalDoc">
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
"PcieExpressEcrcSupport"</p>
<pre><code> : PCI Express ECRC Support&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to control the PCI Express End-to-End CRC (ECRC) policy for all installed PCIe Devices. When set to enabled, a PCI Express device that supports this option can take advantage of end-to-end CRC checking to increase the reliability of data transfers. </div>
</div>
<div id="HpBios Attributes:PcieExpressEcrcSupport" class="ExternalDoc">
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
"PostF1Prompt"</p>
<pre><code> : POST F1 Prompt&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure the system to display the F1 key in the server POST screen. If an error is encountered, you can press the F1 key to continue with the server power-up sequence. Select one of the following options: 
Delayed 20 Seconds - If an error occurs, the system pauses for 20 seconds at the F1 prompt and continues to boot the OS. 
Delayed 2 Seconds - If an error occurs, the system pauses for 2 seconds at the F1 prompt and continues to boot the OS. 
Disabled - If an error occurs, the system bypasses the F1 prompt and continues to boot the OS. 
Note: For critical errors, the system pauses for 20 seconds at the F1 prompt, regardless of how this option is configured.</div>
</div>
<div id="HpBios Attributes:PostF1Prompt" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Delayed20Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Delayed 20 seconds&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Delayed2Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Delayed 2 seconds&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"PowerButton"</p>
<pre><code> : Power Button Mode&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Disabling this option disables the momentary power button functionality. This option does not affect the four-second power button override or the remote power control functionality.</div>
</div>
<div id="HpBios Attributes:PowerButton" class="ExternalDoc">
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
"PowerOnDelay"</p>
<pre><code> : Power-On Delay&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to delay the server from turning on for a specified time. Pressing the power button (using the Virtual Power Button), or Wake-ON LAN events, and RTC Wake-up events override the delay and immediately turn on the server. This enables staggering when servers power-up after a power loss to prevent power usage spikes.</div>
</div>
<div id="HpBios Attributes:PowerOnDelay" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"None"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No Delay&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Random"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Random Delay&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"15Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;15 Second Delay&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"30Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;30 Second Delay&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"45Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;45 Second Delay&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"60Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;60 Second Delay&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"PowerOnLogo"</p>
<pre><code> : Power-On Logo&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable the display of the logo during system boot. This option does not affect system boot times.</div>
</div>
<div id="HpBios Attributes:PowerOnLogo" class="ExternalDoc">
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
"PowerOnPassword"</p>
<pre><code> : Set Power On Password&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When the server powers on, a prompt is displayed to enter a password before continuing the boot process. In the event of an ASR reboot, the Power-On Password is bypassed and the server boots normally.</div>
</div>
<div id="HpBios Attributes:PowerOnPassword" class="ExternalDoc">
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
"PowerProfile"</p>
<pre><code> : Power Profile&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">- Balanced Power and Performance: Provides the optimum settings to maximize power savings with minimal impact to performance for most operating systems and applications. 
- Minimum Power Usage: Enables power reduction mechanisms that can negatively affect performance. This mode guarantees a lower maximum power usage by the system. 
- Maximum Performance: Disables all power management options that can negatively affect performance.</div>
</div>
<div id="HpBios Attributes:PowerProfile" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BalancedPowerPerf"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Balanced Power and Performance&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MinPower"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Minimum Power Usage&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MaxPerf"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Maximum Performance&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Custom"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Custom&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"PowerRegulator"</p>
<pre><code> : Power Regulator&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">You can only configure this option if the Power Profile is set to Custom. Use this option to configure the following Power Regulator support: 
- Dynamic Power Savings Mode: Automatically varies processor speed and power usage based on processor utilization. Allows for the reduction of overall power consumption with little or no impact on performance. Does not require OS support. 
- Static Low Power Mode: Reduces processor speed and power usage. Guarantees a lower maximum power usage for the system. Performance impacts are greater for environments with higher processor utilization. 
- Static High Performance Mode: Processors run in their maximum power/performance state at all times regardless of the OS power management policy. 
- OS Control Mode: Processors run in their maximum power/performance state at all times unless the OS enables a power management policy.</div>
</div>
<div id="HpBios Attributes:PowerRegulator" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DynamicPowerSavings"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Dynamic Power Savings Mode&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"StaticLowPower"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Static Low Power Mode&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"StaticHighPerf"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Static High Performance Mode&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OsControl"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;OS Control Mode&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"PreBootNetwork"</p>
<pre><code> : Pre-Boot Network Interface&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to select the network interface used for pre-boot network connections. If the selected NIC has more than one port, only the first port with a network connection is used. When the selection is Auto, the system uses the first available port with a network connection.</div>
</div>
<div id="HpBios Attributes:PreBootNetwork" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Auto"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Auto&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"EmbNic"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Embedded NIC&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"FlexLom1"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Embedded FlexibleLOM 1&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PciSlot1"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;PCIe Slot 1&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PciSlot2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;PCIe Slot 2&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PciSlot3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;PCIe Slot 3&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PciSlot4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;PCIe Slot 4&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PciSlot5"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;PCIe Slot 5&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PciSlot6"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;PCIe Slot 6&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"ProcAes"</p>
<pre><code> : Processor AES-NI Support&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable or disable the Advanced Encryption Standard Instruction Set (AES-NI) in the processor.</div>
</div>
<div id="HpBios Attributes:ProcAes" class="ExternalDoc">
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
"ProcCoreDisable"</p>
<pre><code> : Processor Core Disable&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to disable processor cores using Intel's Core Multi-Processing (CMP) Technology. This option disables a specific number of the cores on each physical processor, which can reduce processor power usage and can improve performance for some applications, such as those that benefit from higher performance cores rather than more processing cores. This option also addresses issues with software that is licensed on a per-core basis. Enter a value equal to the number of enabled cores per socket.</div>
</div>
<div id="HpBios Attributes:ProcCoreDisable" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 24.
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
"ProcHyperthreading"</p>
<pre><code> : Intel(R) Hyperthreading&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable or disable Intel Hyperthreading. When enabled, each physical processor core operates as two logical processor cores. When disabled, each physical processor core operates as only one logical processor core. Enabling this option can improve overall performance for applications that benefit from a higher processor core count.</div>
</div>
<div id="HpBios Attributes:ProcHyperthreading" class="ExternalDoc">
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
"ProcNoExecute"</p>
<pre><code> : No-Execute Protection&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to protect your system against malicious code and viruses. Memory is marked as non-executable unless the location contains executable code. Some viruses attempt to insert and execute code from non-executable memory locations. Attacks are intercepted and an exception is generated. Your operating system must support this option. </p>
<p>Certain operating systems (including Windows 2012 and Windows 2012 R2) require this option to be enabled and override this setting. See your operating system documentation for more details.</div>
</div>
<div id="HpBios Attributes:ProcNoExecute" class="ExternalDoc">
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
"ProcTurbo"</p>
<pre><code> : Intel(R) Turbo Boost Technology&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Turbo Boost Technology enables the processor to transition to a higher frequency than the processor's rated speed if the processor has available power and is within temperature specifications. Disabling this option reduces power usage and also reduces the system's maximum achievable performance under some workloads.</div>
</div>
<div id="HpBios Attributes:ProcTurbo" class="ExternalDoc">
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
"ProcVirtualization"</p>
<pre><code> : Virtualization Technology&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When enabled, a hypervisor or operating system supporting this option can use hardware capabilities provided by Intel's Virtualization Technology. Some hypervisors require thatyou enable Virtualization Technology. You can leave this set to enabled even if you are not using a hypervisor or an operating system that uses this option.</div>
</div>
<div id="HpBios Attributes:ProcVirtualization" class="ExternalDoc">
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
"ProcX2Apic"</p>
<pre><code> : Processor x2APIC Support&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">x2APIC support enables operating systems to run more efficiently on high core count configurations. It also optimized interrupt distribution in virtualized environments. In most cases, set this option to enabled. This configures the operating system to optionally enable x2APIC support when it loads. Some older hypervisors and operating systems might have issues with optional x2APIC support, in which case disabling x2APIC might be necessary to address those issues. Additionally, some hypervisors and operating systems will not use X2APIC unless this option is set to Force Enabled prior to booting. The Force Enabled option also causes the Intel(R) VT-d setting to be set to enabled.</div>
</div>
<div id="HpBios Attributes:ProcX2Apic" class="ExternalDoc">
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
"ForceEnabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Force Enabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"ProductId"</p>
<pre><code> : Product ID&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to set the system product ID. This value must always match the product ID sticker located on the chassis.</div>
</div>
<div id="HpBios Attributes:ProductId" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 16 characters in length.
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
</div></p>
<h3 class="PropertyName">
"QpiBandwidthOpt"

: QPI Bandwidth Optimization (RTID)</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">The QPI link between two processors provides the best performance for most applications. The Balanced option provides the best performance for most applications and benchmarks. The optimized for I/O option can increase bandwidth from I/O devices, such as GPUs that rely on direct access to system memory. This option is only configurable if two or more CPUs are present.</div>
</div>

<div id="HpBios Attributes:QpiBandwidthOpt" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Balanced"
</td><td class="EnumDescription"><!-- tag4 -->Balanced</td></tr><tr><td class="EnumValue">
"OptimizedForIo"
</td><td class="EnumDescription"><!-- tag4 -->Optimized for I/O (Alternate RTID)</td></tr></table></div>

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
"QpiSnoopConfig"</p>
<pre><code> : QPI Snoop Configuration&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to select the snoop mode used by the processor and QPI bus. Changing this option can have an impact on memory performance. The Home Snoop option provides high-memory bandwidth in an average NUMA environment. The Cluster on Die option can provide increased memory bandwidth in highly optimized NUMA workloads. The Early Snoop option can decrease memory latency, but can also result in lower overall bandwidth as compared to the other modes. </div>
</div>
<div id="HpBios Attributes:QpiSnoopConfig" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Standard"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Home Snoop&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"EarlySnoop"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Early Snoop&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ClusterOnDie"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Cluster on Die&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"RedundantPowerSupply"</p>
<pre><code> : Redundant Power Supply Mode&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure how the system handles redundant power supply configurations. Balanced Mode shares the power delivery equally between all installed power supplies. All High Efficiency Mode options provide the most power efficient operation with redundant power supplies by keeping half of the power supplies in standby mode at lower power usage levels. The High Efficiency Mode options enable the system to select which power supply to place in standby. Auto enables the system to select between the odd or even power supply based on a semi-random distribution within a group of systems.</div>
</div>
<div id="HpBios Attributes:RedundantPowerSupply" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BalancedMode"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Balanced Mode&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HighEfficiencyAuto"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;High Efficiency Mode (Auto)&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HighEfficiencyOddStandby"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;High Efficiency Mode (Odd Supply Standby)&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HighEfficiencyEvenStandby"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;High Efficiency Mode (Even Supply Standby)&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"RemovableFlashBootSeq"</p>
<pre><code> : Removable Flash Media Boot Sequence&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to select which USB or SD Card devices you want to search for first when enumerating boot devices. You can select whether the systemboots to external USB drive keys, internal USB drive keys, or the internal SD card slot. This option does not override the device boot order in the Standard Boot Order (IPL) option. You can only configure this option when Boot Mode is set to Legacy BIOS.</div>
</div>
<div id="HpBios Attributes:RemovableFlashBootSeq" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"InternalSdCardFirst"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Internal SD Card First&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"InternalKeysFirst"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Internal DriveKeys First&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ExternalKeysFirst"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;External DriveKeys First&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"RestoreDefaults"</p>
<pre><code> : Restore Default System Settings&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to reset all configuration settings to their default values. Changes that have been made might be lost. You need to reboot the system for changes to take effect.</div>
</div>
<div id="HpBios Attributes:RestoreDefaults" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"No"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No, cancel the restore procedure.&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Yes"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Yes, restore the default settings.&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"RestoreManufacturingDefaults"</p>
<pre><code> : Restore Default Manufacturing Settings&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to reset all configuration settings to their default manufacturing values. Changes that have been made might be lost. If Secure Boot is enabled, related security settings might be lost. You need to reboot the system for changes to take effect.</div>
</div>
<div id="HpBios Attributes:RestoreManufacturingDefaults" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"No"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No, cancel restore procedure.&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Yes"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Yes, restore the default settings.&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"RomSelection"</p>
<pre><code> : ROM Selection&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to revert the server to a previous BIOS ROM image. The backup image is the BIOS ROM image that was used prior to the last flash event.</div>
</div>
<div id="HpBios Attributes:RomSelection" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CurrentRom"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Use Current ROM&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BackupRom"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Switch to Backup ROM&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"SanitizeAllNvDimmN"</p>
<pre><code> : Sanitize/Erase all NVDIMM-N in the System&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in ALL NVDIMMs of type NVDIMM-N in the system will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeAllNvDimmN" class="ExternalDoc">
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
"SanitizeProc1Dimm1"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 1&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm1" class="ExternalDoc">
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
"SanitizeProc1Dimm10"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 10&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm10" class="ExternalDoc">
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
"SanitizeProc1Dimm11"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 11&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm11" class="ExternalDoc">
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
"SanitizeProc1Dimm12"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 12&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm12" class="ExternalDoc">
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
"SanitizeProc1Dimm2"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 2&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm2" class="ExternalDoc">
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
"SanitizeProc1Dimm3"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 3&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm3" class="ExternalDoc">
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
"SanitizeProc1Dimm4"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 4&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm4" class="ExternalDoc">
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
"SanitizeProc1Dimm5"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 5&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm5" class="ExternalDoc">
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
"SanitizeProc1Dimm6"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 6&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm6" class="ExternalDoc">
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
"SanitizeProc1Dimm7"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 7&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm7" class="ExternalDoc">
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
</div></p>
<h3 class="PropertyName">
"SanitizeProc1Dimm8"

: Sanitize/Erase Processor 1 DIMM 8</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>

<div id="HpBios Attributes:SanitizeProc1Dimm8" class="ExternalDoc">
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
"SanitizeProc1Dimm9"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 9&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1Dimm9" class="ExternalDoc">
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
"SanitizeProc1NvDimmN"</p>
<pre><code> : Sanitize/Erase all NVDIMM-N on Processor 1&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in ALL NVDIMMs of type NVDIMM-N installed on the selected processor will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc1NvDimmN" class="ExternalDoc">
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
"SanitizeProc2Dimm1"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 1&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm1" class="ExternalDoc">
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
"SanitizeProc2Dimm10"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 10&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm10" class="ExternalDoc">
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
"SanitizeProc2Dimm11"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 11&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm11" class="ExternalDoc">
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
"SanitizeProc2Dimm12"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 12&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm12" class="ExternalDoc">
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
"SanitizeProc2Dimm2"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 2&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm2" class="ExternalDoc">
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
"SanitizeProc2Dimm3"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 3&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm3" class="ExternalDoc">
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
"SanitizeProc2Dimm4"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 4&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm4" class="ExternalDoc">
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
"SanitizeProc2Dimm5"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 5&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm5" class="ExternalDoc">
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
"SanitizeProc2Dimm6"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 6&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm6" class="ExternalDoc">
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
"SanitizeProc2Dimm7"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 7&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm7" class="ExternalDoc">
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
"SanitizeProc2Dimm8"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 8&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm8" class="ExternalDoc">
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
"SanitizeProc2Dimm9"</p>
<pre><code> : Sanitize/Erase Processor 2 DIMM 9&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in the selected NVDIMM-N will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2Dimm9" class="ExternalDoc">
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
"SanitizeProc2NvDimmN"</p>
<pre><code> : Sanitize/Erase all NVDIMM-N on Processor 2&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Enabled, all user data in ALL NVDIMMs of type NVDIMM-N installed on the selected processor will be erased on the next reboot.</div>
</div>
<div id="HpBios Attributes:SanitizeProc2NvDimmN" class="ExternalDoc">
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
"SataSecureErase"</p>
<pre><code> : SATA Secure Erase&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to control whether Secure Erase functionality is supported. When enabled, the Security Freeze Lock command is not sent to supported SATA hard drives, enabling Secure erase to function (the Secure Erase command is supported). This option is only supported when the SATA controller is in AHCI mode. Secure Erase only operates with hard drives that support the Secure Erase command.</div>
</div>
<div id="HpBios Attributes:SataSecureErase" class="ExternalDoc">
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
"SaveUserDefaults"</p>
<pre><code> : Save User Defaults&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to save the current settings as the system defaults.</div>
</div>
<div id="HpBios Attributes:SaveUserDefaults" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"No"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No, Cancel&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Yes"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Yes, Save&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"SecureBootStatus"</p>
<pre><code> : Secure Boot Status&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">The current state of Secure Boot configuration.</div>
</div>
<div id="HpBios Attributes:SecureBootStatus" class="ExternalDoc">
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
</table>
</div>
<h3 class="PropertyName">
"SerialConsoleBaudRate"</p>
<pre><code> : BIOS Serial Console Baud Rate&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">This is the transfer rate at which data is transmitted through the serial port.</div>
</div>
<div id="HpBios Attributes:SerialConsoleBaudRate" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"9600"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;9600&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"19200"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;19200&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"38400"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;38400&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"57600"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;57600&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"115200"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;115200&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"SerialConsoleEmulation"</p>
<pre><code> : BIOS Serial Console Emulation Mode&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to select the emulation mode type. The option you select depends on the emulation you want to use in your serial terminal program (such as Hyperterminal or Putty). The BIOS emulation mode must match the mode you select in your terminal program.</div>
</div>
<div id="HpBios Attributes:SerialConsoleEmulation" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Vt100"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;VT100&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Ansi"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;ANSI&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Vt100Plus"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;VT100+&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"SerialConsolePort"</p>
<pre><code> : BIOS Serial Console Port&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to re-direct video and keystrokes through the serial port to OS boot. This option can interfere with non-terminal devices attached to the serial port. In such cases, set this option to Disabled. This option is only supported in English language mode when running in the UEFI pre-boot System Utilities.</div>
</div>
<div id="HpBios Attributes:SerialConsolePort" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Auto"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Auto&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Physical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Physical Serial Port&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Virtual"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Virtual Serial Port&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"SerialNumber"</p>
<pre><code> : Serial Number&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to set the system serial number. This value must always match the serial number sticker located on the chassis.</div>
</div>
<div id="HpBios Attributes:SerialNumber" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 16 characters in length.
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
"ServerAssetTag"</p>
<pre><code> : Server Asset Tag&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to modify the Server Asset Tag text line.</div>
</div>
<div id="HpBios Attributes:ServerAssetTag" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 32 characters in length.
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
"ServerName"</p>
<pre><code> : Server Name&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to modify the server name text line.</div>
</div>
<div id="HpBios Attributes:ServerName" class="ExternalDoc">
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
"ServerOtherInfo"</p>
<pre><code> : Server Other Information&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to modify the Other Server text line.</div>
</div>
<div id="HpBios Attributes:ServerOtherInfo" class="ExternalDoc">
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
"ServerPrimaryOs"</p>
<pre><code> : Server Primary OS&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to modify the Server Primary OS text line.</div>
</div>
<div id="HpBios Attributes:ServerPrimaryOs" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 42 characters in length.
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
"ServiceEmail"</p>
<pre><code> : Service Contact E-mail Address&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Enter the server service contact e-mail address.</div>
</div>
<div id="HpBios Attributes:ServiceEmail" class="ExternalDoc">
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
"ServiceName"</p>
<pre><code> : Service Contact Name&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Enter the server service contact name text.</div>
</div>
<div id="HpBios Attributes:ServiceName" class="ExternalDoc">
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
"ServiceOtherInfo"</p>
<pre><code> : Service Contact Other Information&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Enter the other server service contact information text.</div>
</div>
<div id="HpBios Attributes:ServiceOtherInfo" class="ExternalDoc">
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
"ServicePhone"</p>
<pre><code> : Service Contact Phone Number&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Enter the server service contact phone number text.</div>
</div>
<div id="HpBios Attributes:ServicePhone" class="ExternalDoc">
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
"Slot1NicBoot1"</p>
<pre><code> : Slot 1 NIC Port 1 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot1NicBoot1" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"Slot1NicBoot2"</p>
<pre><code> : Slot 1 NIC Port 2 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot1NicBoot2" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"Slot1NicBoot3"</p>
<pre><code> : Slot 1 NIC Port 3 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot1NicBoot3" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
"Slot1NicBoot4"</p>
<pre><code> : Slot 1 NIC Port 4 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot1NicBoot4" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkBoot"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Boot&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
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
</div></p>
