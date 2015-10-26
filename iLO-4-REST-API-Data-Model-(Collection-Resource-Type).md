# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="Collection">
"Collection" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/AccountService/Accounts">/rest/v1/AccountService/Accounts</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis">/rest/v1/Chassis</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/EventService/EventSubscriptions">/rest/v1/EventService/EventSubscriptions</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers">/rest/v1/Managers</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/EthernetInterfaces">/rest/v1/Managers/{item}/EthernetInterfaces</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/FederationGroups">/rest/v1/Managers/{item}/FederationGroups</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/FederationPeers">/rest/v1/Managers/{item}/FederationPeers</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/LicenseService">/rest/v1/Managers/{item}/LicenseService</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/LogServices">/rest/v1/Managers/{item}/LogServices</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/LogServices/IEL/Entries">/rest/v1/Managers/{item}/LogServices/IEL/Entries</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/VirtualMedia">/rest/v1/Managers/{item}/VirtualMedia</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Registries">/rest/v1/Registries</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Schemas">/rest/v1/Schemas</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/SessionService/Sessions">/rest/v1/SessionService/Sessions</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems">/rest/v1/Systems</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/LogServices">/rest/v1/Systems/{item}/LogServices</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/LogServices/IML/Entries">/rest/v1/Systems/{item}/LogServices/IML/Entries</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Memory">/rest/v1/Systems/{item}/Memory</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/NetworkAdapters">/rest/v1/Systems/{item}/NetworkAdapters</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/PCIDevices">/rest/v1/Systems/{item}/PCIDevices</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/PCISlots">/rest/v1/Systems/{item}/PCISlots</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters">/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="Collection" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"Collection" defines the following properties:
</p>
<h3 class="PropertyName">
"MemberType"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">This property has the type of members in this collection. All of the members of a collection have the same value for their Type property, thus they are all the same kind of resource.</div>
</div>
<div id="Collection:MemberType" class="ExternalDoc">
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
"Members@odata.count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The total number of collection members.</div>
</div>
<div id="Collection:Members@odata.count" class="ExternalDoc">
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
"Total"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The total number of collection members.</div>
</div>
<div id="Collection:Total" class="ExternalDoc">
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
"links/FirstPage/0/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/FirstPage/0/count" class="ExternalDoc">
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
"links/FirstPage/0/page"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of the first page.</div>
</div>
<div id="Collection:links/FirstPage/0/page" class="ExternalDoc">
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
"links/FirstPage/1/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/FirstPage/1/count" class="ExternalDoc">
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
"links/FirstPage/1/start"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The start item index of the first page.</div>
</div>
<div id="Collection:links/FirstPage/1/start" class="ExternalDoc">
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
"links/LastPage/0/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/LastPage/0/count" class="ExternalDoc">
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
"links/LastPage/0/page"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of the last page.</div>
</div>
<div id="Collection:links/LastPage/0/page" class="ExternalDoc">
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
"links/LastPage/1/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/LastPage/1/count" class="ExternalDoc">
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
"links/LastPage/1/start"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The start item index of the last page.</div>
</div>
<div id="Collection:links/LastPage/1/start" class="ExternalDoc">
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
"links/Member[]/frag"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">A JSON path fragment to a member of the items array.</div>
</div>
<div id="Collection:links/Member[]/frag" class="ExternalDoc">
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
"links/Member[]/id"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The identifier value of the linked resource.</div>
</div>
<div id="Collection:links/Member[]/id" class="ExternalDoc">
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
"links/NextPage/0/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/NextPage/0/count" class="ExternalDoc">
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
"links/NextPage/0/page"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of the next page.</div>
</div>
<div id="Collection:links/NextPage/0/page" class="ExternalDoc">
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
"links/NextPage/1/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of items on the next page.</div>
</div>
<div id="Collection:links/NextPage/1/count" class="ExternalDoc">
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
"links/NextPage/1/start"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The start value can be used in a query on the URI to get the next page.</div>
</div>
<div id="Collection:links/NextPage/1/start" class="ExternalDoc">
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
"links/PrevPage/0/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/PrevPage/0/count" class="ExternalDoc">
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
"links/PrevPage/0/page"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of the previous page.</div>
</div>
<div id="Collection:links/PrevPage/0/page" class="ExternalDoc">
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
"links/PrevPage/1/count"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The number of resources represented on the referenced page.</div>
</div>
<div id="Collection:links/PrevPage/1/count" class="ExternalDoc">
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
"links/PrevPage/1/start"
</h3>
<div>
<p>
This property is a member of <a href="#Collection">Collection</a></p>
<div class="PropertyDescription">The start item index of the previous page.</div>
</div>
<div id="Collection:links/PrevPage/1/start" class="ExternalDoc">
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
