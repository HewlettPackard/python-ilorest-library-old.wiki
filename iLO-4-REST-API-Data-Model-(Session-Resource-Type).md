# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="Session">
"Session" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/SessionService/Sessions/{item} ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/SessionService/Sessions/{item})

See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.



<div id="Session" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"Session" defines the following properties:
</p>
<h3 class="PropertyName">
"Oem/Hp/AccessTime"
</h3>
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
"Web UI"
"RBSU"
"Remote Console"
"SSH"
"IPMI/RMCP"
"SM-CLP"
"RIBCL"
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
"Oem/Hp/UserType"
</h3>
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
"Local"
"Directory"
"Single Sign On"
"Kerberos"
"Trusted Key"
"Security Override"
"System"
"Federation"

<h4>HTTP Operations</h4>
<table>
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
This property is a member of [Session](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type)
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
