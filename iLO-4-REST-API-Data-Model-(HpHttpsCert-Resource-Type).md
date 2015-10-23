# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpHttpsCert">
"HpHttpsCert" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/SecurityService/HttpsCert">/rest/v1/Managers/{item}/SecurityService/HttpsCert</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p>This is the schema definition for the X509 Certificate.</p>

<div id="HpHttpsCert" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"HpHttpsCert" defines the following properties:
</p>

<h3 class="PropertyName">
"CertificateSigningRequest"
</h3>

<div>
<p>
This property is a member of <a href="#HpHttpsCert">HpHttpsCert</a></p>
<div class="PropertyDescription">GenerateCSR action, wait few minutes (upto 10), perform GET operation, fills CSR. Contains a public and private key pair.</div>
</div>

<div id="HpHttpsCert:CertificateSigningRequest" class="ExternalDoc">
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
"X509CertificateInformation/Issuer"
</h3>

<div>
<p>
This property is a member of <a href="#HpHttpsCert">HpHttpsCert</a></p>
<div class="PropertyDescription">The Certificate Authority that issued the certificate.</div>
</div>

<div id="HpHttpsCert:X509CertificateInformation/Issuer" class="ExternalDoc">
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
"X509CertificateInformation/SerialNumber"
</h3>

<div>
<p>
This property is a member of <a href="#HpHttpsCert">HpHttpsCert</a></p>
<div class="PropertyDescription">The serial number that the Certificate Authority assigned to the certificate.</div>
</div>

<div id="HpHttpsCert:X509CertificateInformation/SerialNumber" class="ExternalDoc">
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
"X509CertificateInformation/Subject"
</h3>

<div>
<p>
This property is a member of <a href="#HpHttpsCert">HpHttpsCert</a></p>
<div class="PropertyDescription">The entity to which the certificate was issued.</div>
</div>

<div id="HpHttpsCert:X509CertificateInformation/Subject" class="ExternalDoc">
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
"X509CertificateInformation/ValidNotAfter"
</h3>

<div>
<p>
This property is a member of <a href="#HpHttpsCert">HpHttpsCert</a></p>
<div class="PropertyDescription">The date on which the certificate validity period ends.</div>
</div>

<div id="HpHttpsCert:X509CertificateInformation/ValidNotAfter" class="ExternalDoc">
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
"X509CertificateInformation/ValidNotBefore"
</h3>

<div>
<p>
This property is a member of <a href="#HpHttpsCert">HpHttpsCert</a></p>
<div class="PropertyDescription">The date on which the certificate validity period begins.</div>
</div>

<div id="HpHttpsCert:X509CertificateInformation/ValidNotBefore" class="ExternalDoc">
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

<h3 id="HpHttpsCert:GenerateCSR" class="PropertyName">
POST Action "GenerateCSR"
</h3>

<div class="PropertyDescription"/>
<div id="HpHttpsCert:GenerateCSR" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="HpHttpsCert:GenerateCSR">
<p class="style1">
Causes iLO 4 to begin creation of a new certificate signing request. The action will return a GeneratingCertificate message while this process is underway. The process may take up to ten minutes. Upon completion, the new request is available upon GET to this same resource in the "CertificateSigningRequest" property.
</p>
</div>

</div>

<h4 class="PropertyName">
Parameter "Country"
</h4>

<p>
"Country" must be one of the following value(s):
</p>

<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>

<h4 class="PropertyName">
Parameter "State"
</h4>

<p>
"State" must be one of the following value(s):
</p>

<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>

<h4 class="PropertyName">
Parameter "City"
</h4>

<p>
"City" must be one of the following value(s):
</p>

<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>

<h4 class="PropertyName">
Parameter "OrgName"
</h4>

<p>
"OrgName" must be one of the following value(s):
</p>

<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>

<h4 class="PropertyName">
Parameter "OrgUnit"
</h4>

<p>
"OrgUnit" must be one of the following value(s):
</p>

<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>

<h4 class="PropertyName">
Parameter "CommonName"
</h4>

<p>
"CommonName" must be one of the following value(s):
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
"Action": "GenerateCSR", 
"Country": "&lt;string&gt;", 
"State": "&lt;string&gt;", 
"City": "&lt;string&gt;", 
"OrgName": "&lt;string&gt;", 
"OrgUnit": "&lt;string&gt;", 
"CommonName": "&lt;string&gt;"}
</div>

<h3 id="HpHttpsCert:ImportCertificate" class="PropertyName">
POST Action "ImportCertificate"
</h3>

<div class="PropertyDescription">Imports a Trusted Certificate and iLO is reset.</div>

<div id="HpHttpsCert:ImportCertificate" class="ExternalDoc">
<!-- tag3 -->
</div>

<h4 class="PropertyName">
Parameter "Certificate"
</h4>

<p>
"Certificate" must be one of the following value(s):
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
"Certificate": "&lt;text&gt;"}
</div>

<h2 class="ResourceTypeName" id="HpMemory">
"HpMemory" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Memory/{item}">/rest/v1/Systems/{item}/Memory/{item}</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p>The schema definition for the properties of Memory DIMMs.</p>

<div id="HpMemory" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"HpMemory" defines the following properties:
</p>

<h3 class="PropertyName">
"AssetTag"
</h3>

<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The asset tag for this memory device.</div>
</div>

<div id="HpMemory:AssetTag" class="ExternalDoc">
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
"BankLocator"
</h3>

<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">Identifies the physically labeled bank, where the memory device is located.</div>
</div>

<div id="HpMemory:BankLocator" class="ExternalDoc">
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
"DIMMStatus"
</h3>

<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">Specifies memory module status and whether the module in use.</div>
</div>

<div id="HpMemory:DIMMStatus" class="ExternalDoc">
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
"Other"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"NotPresent"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"PresentUnused"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"GoodInUse"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"AddedButUnused"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"UpgradedButUnused"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"ExpectedButMissing"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"DoesNotMatch"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"NotSupported"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"ConfigurationError"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Degraded"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"PresentSpare"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"GoodPartiallyInUse"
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
"DIMMTechnology"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The memory module technology type.</div>
</div>
<div id="HpMemory:DIMMTechnology" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BurstEDO"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"FastPage"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Synchronous"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"EDO"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LRDIMM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RDRAM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RDIMM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UDIMM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NVDIMM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RNVDIMM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LRNVDIMM"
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"DIMMType"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The type of memory DIMM used in this system.</div>
</div>
<div id="HpMemory:DIMMType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DDR"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DDR2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DDR3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DDR4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"FBD2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LPDD3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LPDDR"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LPDDR2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LPDDR4"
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
"DataWidth"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The data width, in bits, of this memory device. A Data Width value of 0 and a Total Width value of 8 indicates that the device is being used solely to provide 8 error-correction bits. If the width is unknown, the field is set to null.</div>
</div>
<div id="HpMemory:DataWidth" class="ExternalDoc">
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
"ErrorCorrection"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The error correction used for this DIMM. If the value is null, the error correction is unknown.</div>
</div>
<div id="HpMemory:ErrorCorrection" class="ExternalDoc">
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
"Parity"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SingleBitECC"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MultiBitECC"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"CRC"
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
"HPMemoryType"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">Indicates whether or not HP SmartMemory is present.</div>
</div>
<div id="HpMemory:HPMemoryType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HPSmartMemory"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HPStandard"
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
The value of this property may also be null if it is unavailable at the time of the request.</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Manufacturer"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">Identifies the manufacturer of this memory device.</div>
</div>
<div id="HpMemory:Manufacturer" class="ExternalDoc">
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
"MaximumFrequencyMHz"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">Identifies the maximum, capable speed of the device in megahertz (MHz). If the value is null, the speed is unknown.</div>
</div>
<div id="HpMemory:MaximumFrequencyMHz" class="ExternalDoc">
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
"MinimumVoltageVoltsX10"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The minimum DIMM voltage multiplied by 10, for example, 1.2v = 12.</div>
</div>
<div id="HpMemory:MinimumVoltageVoltsX10" class="ExternalDoc">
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
"PartNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The part number for this memory device.</div>
</div>
<div id="HpMemory:PartNumber" class="ExternalDoc">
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
"Rank"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">Specifies the DIMM rank. A value of null indicates the rank is unknown.</div>
</div>
<div id="HpMemory:Rank" class="ExternalDoc">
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
"SerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The serial number for this memory device.</div>
</div>
<div id="HpMemory:SerialNumber" class="ExternalDoc">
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
"SizeMB"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The size of the memory device in megabytes.</div>
</div>
<div id="HpMemory:SizeMB" class="ExternalDoc">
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
"SocketLocator"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">Identifies the physically labeled socket or board position, where the memory device is located.</div>
</div>
<div id="HpMemory:SocketLocator" class="ExternalDoc">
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
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="HpMemory:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpMemory:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpMemory:Status/HealthRollup" class="ExternalDoc">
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
</div></p>
