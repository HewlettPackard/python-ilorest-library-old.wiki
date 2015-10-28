# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpHttpsCert">
"HpHttpsCert" Resource Type
</h2>

<h4>
Resource Instances
</h4>

[/rest/v1/Managers/{item}/SecurityService/HttpsCert](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Managers/{item}/SecurityService/HttpsCert)

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.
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

This property is a member of [HpHttpsCert](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpHttpsCert-Resource-Type)#hphttpscert-resource-type)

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

This property is a member of [HpHttpsCert](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpHttpsCert-Resource-Type)#hphttpscert-resource-type)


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

This property is a member of [HpHttpsCert](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpHttpsCert-Resource-Type)#hphttpscert-resource-type)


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

This property is a member of [HpHttpsCert](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpHttpsCert-Resource-Type)#hphttpscert-resource-type)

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

This property is a member of [HpHttpsCert](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpHttpsCert-Resource-Type)#hphttpscert-resource-type)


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

This property is a member of [HpHttpsCert](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpHttpsCert-Resource-Type)#hphttpscert-resource-type)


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

