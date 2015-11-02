# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance

# Prerequisites and Audience

This paper assumes the reader is familiar with HTTP operations and RESTful web service APIs. The reader should be familiar with JSON and UTF-8 encoding as well as HTTP operations and headers.

This paper is a reference and is intended to be used in conjunction with the paper entitled "**Managing HP Servers Using iLO 4 and the HP RESTful API**."  This other document is an introduction to using the HP RESTful API, while this document provides detail on individual properties and messages.

# First Things

HP Gen9 Servers running iLO 4 2.00 or later feature a new management interface called the “HP RESTful API.” The HP RESTful API is a RESTful Web Service API served by iLO’s web server. If you are familiar with RESTful APIs, this should tell you much about how the API works. In short, a RESTful API is an application programming interface using the basic HTTP operations GET, PUT, POST, DELETE, and PATCH. Each HTTP operation either submits or returns a “resource” in the form of UTF-8 encoded JSON. Just as a Web application returns HTML to your browser, a REST interface returns data (in the form of JSON) to your client over the same transport (HTTPS).

All modern scripting languages make it very easy to write simple REST clients for web services. Most, like Python can transform JSON into internal data structures like dictionaries, allowing for easily access to data. This enables you to write custom code directly to the API instead of using intermediate tools.

If you are not familiar with RESTful APIs, you should pause and do internet research on the subject. This tutorial is intended to point out the things you must consider when creating a proper client to interact with The HP RESTful API.

# Key Benefits of the HP RESTful API

This HP RESTful API will become the main management API for iLO 4 based HP Servers. Its feature set will (in time) become larger than the existing ILO XML API (RIBCL) and IPMI interfaces. Using this API you can take full inventory of the server, control power and reset, configure BIOS and iLO 4 settings, fetch event logs as well as many other things.

This API follows the trend of the Internet in moving to a common pattern for new software interfaces. Many web services in a variety of industries use REST APIs because they are easily to implement, easy to consume, and offer scalability advantages over previous technologies. HP OneView, OpenStack, and many other server management APIs are now REST APIs. Most HP Management software offerings as well as the entire Software Defined Data Center architecture is built upon REST APIs.

# Requirements for using the HP RESTful API

The HP RESTful API is available on HP ProLiant and BladeSystem servers with iLO 4 starting with version 2.00\. Because 2.00 firmware is an update to any iLO 4-equiped server, the benefits of the API can be enjoyed on existing Gen8 servers products as well as future servers. In some cases, the data available on Gen8 servers may be less than newer model servers. In particular, the UEFI BIOS configuration features described later is not available on Gen8 servers.

The API is available with the iLO 4 Standard license, although some features in the data may not be available without an Advanced or Select license.

# Redfish 1.0

To learn more about Redfish 1.0 and the HP RESTful API, see _Managing HP Servers Using the HP RESTful API_ at: [www.hp.com/support/restfulinterface/docs](http://www.hp.com/support/restfulinterface/docs).

# How to Use This Document

This document has three main sections. 

The [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) documents the resources in the data model including the URIs and types of the resources as well as the relationships between resources. Not all implementations of the API will contain all the resources in this table and the model may expand in future versions of firmware.

The [Data Model Reference](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(AccountServiceType)#hp-restful-api-data-model-reference-for-ilo-4redfish-10-conformance-cont)
contains a chapter for each resource type and a section for each property in each resource type. 

The [Message Reference](https://github.com/HewlettPackard/python-proliant-sdk/wiki/Message-Reference#message-reference) documents the MessageID values that may be returned in [ExtendedError](#ExtendedError) responses to HTTP operations.

[Resource Map]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map
[ServiceRoot]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ServiceRoot-Resource-Type)#serviceroot-resource-type

# Resource Map

This section documents the resource map. Not all resources will be present in all implementations and the resource model may expand in future versions of the firmware.  The root resource is /rest/v1.


<p><table class="ResourceMap">
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1">/rest/v1</td>
<td class="RrcMapFromType">
<a href= "#ServiceRoot">ServiceRoot</a> </td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/ResourceDirectory</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/ResourceDirectory">/rest/v1/ResourceDirectory</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLOResourceDirectory">HpiLOResourceDirectory</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/AccountService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/AccountService">/rest/v1/AccountService</a>
</td>
<td class="RrcMapToType">
<a href="#AccountService">AccountService</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Chassis</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Chassis">/rest/v1/Chassis</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/EventService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/EventService">/rest/v1/EventService</a>
</td>
<td class="RrcMapToType">
<a href="#EventService">EventService</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Managers</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers">/rest/v1/Managers</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Registries</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Registries">/rest/v1/Registries</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Schemas</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Schemas">/rest/v1/Schemas</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/SessionService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/SessionService">/rest/v1/SessionService</a>
</td>
<td class="RrcMapToType">
<a href="#SessionService">SessionService</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Sessions</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/SessionService/Sessions">/rest/v1/SessionService/Sessions</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Systems</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems">/rest/v1/Systems</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/AccountService">/rest/v1/AccountService</td>
<td class="RrcMapFromType">
<a href="#AccountService">AccountService</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Accounts</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/AccountService/Accounts">/rest/v1/AccountService/Accounts</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/AccountService/Accounts">/rest/v1/AccountService/Accounts</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/AccountService/Accounts/{item}">/rest/v1/AccountService/Accounts/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#ManagerAccount">ManagerAccount</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/AccountService/Accounts/{item}">/rest/v1/AccountService/Accounts/{item}</td>
<td class="RrcMapFromType">
<a href="#ManagerAccount">ManagerAccount</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, DELETE</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Chassis">/rest/v1/Chassis</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Chassis/{item}">/rest/v1/Chassis/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#Chassis">Chassis</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Chassis/{item}">/rest/v1/Chassis/{item}</td>
<td class="RrcMapFromType">
<a href="#Chassis">Chassis</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/ComputerSystems[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}">/rest/v1/Systems/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#ComputerSystem">ComputerSystem</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/ManagedBy[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}">/rest/v1/Managers/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#Manager">Manager</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/PowerMetrics</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Chassis/{item}/Power">/rest/v1/Chassis/{item}/Power</a>
</td>
<td class="RrcMapToType">
<a href="#PowerMetrics">PowerMetrics</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/ThermalMetrics</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Chassis/{item}/Thermal">/rest/v1/Chassis/{item}/Thermal</a>
</td>
<td class="RrcMapToType">
<a href="#ThermalMetrics">ThermalMetrics</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Chassis/{item}/Power">/rest/v1/Chassis/{item}/Power</td>
<td class="RrcMapFromType">
<a href="#PowerMetrics">PowerMetrics</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/FastPowerMeter</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Chassis/{item}/Power/FastPowerMeter">/rest/v1/Chassis/{item}/Power/FastPowerMeter</a>
</td>
<td class="RrcMapToType">
<a href="#HPPowerMeter">HPPowerMeter</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/FederatedGroupCapping</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Chassis/{item}/Power/FederatedGroupCapping">/rest/v1/Chassis/{item}/Power/FederatedGroupCapping</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLOFederatedGroupCapping">HpiLOFederatedGroupCapping</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/PowerMeter</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Chassis/{item}/Power/PowerMeter">/rest/v1/Chassis/{item}/Power/PowerMeter</a>
</td>
<td class="RrcMapToType">
<a href="#HPPowerMeter">HPPowerMeter</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Chassis/{item}/Power/FastPowerMeter">/rest/v1/Chassis/{item}/Power/FastPowerMeter</td>
<td class="RrcMapFromType">
<a href="#HPPowerMeter">HPPowerMeter</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Chassis/{item}/Power/FederatedGroupCapping">/rest/v1/Chassis/{item}/Power/FederatedGroupCapping</td>
<td class="RrcMapFromType">
<a href="#HpiLOFederatedGroupCapping">HpiLOFederatedGroupCapping</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Chassis/{item}/Power/PowerMeter">/rest/v1/Chassis/{item}/Power/PowerMeter</td>
<td class="RrcMapFromType">
<a href="#HPPowerMeter">HPPowerMeter</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Chassis/{item}/Thermal">/rest/v1/Chassis/{item}/Thermal</td>
<td class="RrcMapFromType">
<a href="#ThermalMetrics">ThermalMetrics</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/EventService">/rest/v1/EventService</td>
<td class="RrcMapFromType">
<a href="#EventService">EventService</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Subscriptions</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/EventService/EventSubscriptions">/rest/v1/EventService/EventSubscriptions</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/EventService/EventSubscriptions">/rest/v1/EventService/EventSubscriptions</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers">/rest/v1/Managers</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}">/rest/v1/Managers/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#Manager">Manager</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}">/rest/v1/Managers/{item}</td>
<td class="RrcMapFromType">
<a href="#Manager">Manager</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/ActiveHealthSystem</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/ActiveHealthSystem">/rest/v1/Managers/{item}/ActiveHealthSystem</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLOActiveHealthSystem">HpiLOActiveHealthSystem</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/DateTimeService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/DateTime">/rest/v1/Managers/{item}/DateTime</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLODateTime">HpiLODateTime</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/EmbeddedMediaService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/EmbeddedMedia">/rest/v1/Managers/{item}/EmbeddedMedia</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/FederationGroups</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/FederationGroups">/rest/v1/Managers/{item}/FederationGroups</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/FederationPeers</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/FederationPeers">/rest/v1/Managers/{item}/FederationPeers</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/LicenseService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/LicenseService">/rest/v1/Managers/{item}/LicenseService</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/SecurityService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/SecurityService">/rest/v1/Managers/{item}/SecurityService</a>
</td>
<td class="RrcMapToType">
<a href="#HpSecurityService">HpSecurityService</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/UpdateService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/UpdateService">/rest/v1/Managers/{item}/UpdateService</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/EthernetNICs</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/EthernetInterfaces">/rest/v1/Managers/{item}/EthernetInterfaces</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Logs</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/LogServices">/rest/v1/Managers/{item}/LogServices</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/ManagerForChassis[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Chassis/{item}">/rest/v1/Chassis/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#Chassis">Chassis</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/ManagerForServers[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}">/rest/v1/Systems/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#ComputerSystem">ComputerSystem</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/NetworkService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/NetworkService">/rest/v1/Managers/{item}/NetworkService</a>
</td>
<td class="RrcMapToType">
<a href="#ManagerNetworkService">ManagerNetworkService</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/VirtualMedia</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/VirtualMedia">/rest/v1/Managers/{item}/VirtualMedia</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/ActiveHealthSystem">/rest/v1/Managers/{item}/ActiveHealthSystem</td>
<td class="RrcMapFromType">
<a href="#HpiLOActiveHealthSystem">HpiLOActiveHealthSystem</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/DateTime">/rest/v1/Managers/{item}/DateTime</td>
<td class="RrcMapFromType">
<a href="#HpiLODateTime">HpiLODateTime</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">links/EthernetNIC</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/NICs">/rest/v1/Managers/{item}/NICs</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/EmbeddedMedia">/rest/v1/Managers/{item}/EmbeddedMedia</td>
<td class="RrcMapFromType">
<a href="#HpiLOEmbeddedMedia">HpiLOEmbeddedMedia</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/EthernetInterfaces">/rest/v1/Managers/{item}/EthernetInterfaces</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Items[]/Oem/Hp/links/DateTimeService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/DateTime">/rest/v1/Managers/{item}/DateTime</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLODateTime">HpiLODateTime</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Items[]/links/NetworkServices[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/NetworkService">/rest/v1/Managers/{item}/NetworkService</a>
</td>
<td class="RrcMapToType">
<a href="#ManagerNetworkService">ManagerNetworkService</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/EthernetInterfaces/{item}">/rest/v1/Managers/{item}/EthernetInterfaces/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#EthernetNetworkInterface">EthernetNetworkInterface</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/EthernetInterfaces/{item}">/rest/v1/Managers/{item}/EthernetInterfaces/{item}</td>
<td class="RrcMapFromType">
<a href="#EthernetNetworkInterface">EthernetNetworkInterface</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/DateTimeService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/DateTime">/rest/v1/Managers/{item}/DateTime</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLODateTime">HpiLODateTime</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/NetworkServices[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/NetworkService">/rest/v1/Managers/{item}/NetworkService</a>
</td>
<td class="RrcMapToType">
<a href="#ManagerNetworkService">ManagerNetworkService</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/FederationGroups">/rest/v1/Managers/{item}/FederationGroups</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/FederationGroups/{item}">/rest/v1/Managers/{item}/FederationGroups/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLOFederationGroup">HpiLOFederationGroup</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/FederationGroups/{item}">/rest/v1/Managers/{item}/FederationGroups/{item}</td>
<td class="RrcMapFromType">
<a href="#HpiLOFederationGroup">HpiLOFederationGroup</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, DELETE</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/FederationPeers">/rest/v1/Managers/{item}/FederationPeers</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/FederationPeers/{item}">/rest/v1/Managers/{item}/FederationPeers/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLOFederationPeers">HpiLOFederationPeers</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/FederationPeers/{item}">/rest/v1/Managers/{item}/FederationPeers/{item}</td>
<td class="RrcMapFromType">
<a href="#HpiLOFederationPeers">HpiLOFederationPeers</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/LicenseService">/rest/v1/Managers/{item}/LicenseService</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/LicenseService/{item}">/rest/v1/Managers/{item}/LicenseService/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLOLicense">HpiLOLicense</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/LicenseService/{item}">/rest/v1/Managers/{item}/LicenseService/{item}</td>
<td class="RrcMapFromType">
<a href="#HpiLOLicense">HpiLOLicense</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, DELETE</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/LogServices">/rest/v1/Managers/{item}/LogServices</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/LogServices/IEL">/rest/v1/Managers/{item}/LogServices/IEL</a>
</td>
<td class="RrcMapToType">
<a href="#LogService">LogService</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/LogServices/IEL">/rest/v1/Managers/{item}/LogServices/IEL</td>
<td class="RrcMapFromType">
<a href="#LogService">LogService</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Entries[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/LogServices/IEL/Entries">/rest/v1/Managers/{item}/LogServices/IEL/Entries</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/LogServices/IEL/Entries">/rest/v1/Managers/{item}/LogServices/IEL/Entries</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item}">/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#LogEntry">LogEntry</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item}">/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item}</td>
<td class="RrcMapFromType">
<a href="#LogEntry">LogEntry</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/NetworkService">/rest/v1/Managers/{item}/NetworkService</td>
<td class="RrcMapFromType">
<a href="#ManagerNetworkService">ManagerNetworkService</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/EthernetNICs</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/EthernetInterfaces">/rest/v1/Managers/{item}/EthernetInterfaces</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/SNMPService</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/SnmpService">/rest/v1/Managers/{item}/SnmpService</a>
</td>
<td class="RrcMapToType">
<a href="#SnmpService">SnmpService</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/SecurityService">/rest/v1/Managers/{item}/SecurityService</td>
<td class="RrcMapFromType">
<a href="#HpSecurityService">HpSecurityService</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/ESKM</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/SecurityService/ESKM">/rest/v1/Managers/{item}/SecurityService/ESKM</a>
</td>
<td class="RrcMapToType">
<a href="#HpESKM">HpESKM</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/HttpsCert</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/SecurityService/HttpsCert">/rest/v1/Managers/{item}/SecurityService/HttpsCert</a>
</td>
<td class="RrcMapToType">
<a href="#HpHttpsCert">HpHttpsCert</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/SSO</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/SecurityService/SSO">/rest/v1/Managers/{item}/SecurityService/SSO</a>
</td>
<td class="RrcMapToType">
<a href="#HpiLOSSO">HpiLOSSO</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/SecurityService/ESKM">/rest/v1/Managers/{item}/SecurityService/ESKM</td>
<td class="RrcMapFromType">
<a href="#HpESKM">HpESKM</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/SecurityService/HttpsCert">/rest/v1/Managers/{item}/SecurityService/HttpsCert</td>
<td class="RrcMapFromType">
<a href="#HpHttpsCert">HpHttpsCert</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/SecurityService/SSO">/rest/v1/Managers/{item}/SecurityService/SSO</td>
<td class="RrcMapFromType">
<a href="#HpiLOSSO">HpiLOSSO</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/SnmpService">/rest/v1/Managers/{item}/SnmpService</td>
<td class="RrcMapFromType">
<a href="#SnmpService">SnmpService</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/UpdateService">/rest/v1/Managers/{item}/UpdateService</td>
<td class="RrcMapFromType">
<a href="#HpiLOFirmwareUpdate">HpiLOFirmwareUpdate</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/VirtualMedia">/rest/v1/Managers/{item}/VirtualMedia</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}/VirtualMedia/{item}">/rest/v1/Managers/{item}/VirtualMedia/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#VirtualMedia">VirtualMedia</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Managers/{item}/VirtualMedia/{item}">/rest/v1/Managers/{item}/VirtualMedia/{item}</td>
<td class="RrcMapFromType">
<a href="#VirtualMedia">VirtualMedia</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Registries">/rest/v1/Registries</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Registries/{item}">/rest/v1/Registries/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#SchemaFile">SchemaFile</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Registries/{item}">/rest/v1/Registries/{item}</td>
<td class="RrcMapFromType">
<a href="#SchemaFile">SchemaFile</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/ResourceDirectory">/rest/v1/ResourceDirectory</td>
<td class="RrcMapFromType">
<a href="#HpiLOResourceDirectory">HpiLOResourceDirectory</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Instances[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1">/rest/v1</a>
</td>
<td class="RrcMapToType">
<a href="#ServiceRoot">ServiceRoot</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Schemas">/rest/v1/Schemas</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Schemas/{item}">/rest/v1/Schemas/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#SchemaFile">SchemaFile</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Schemas/{item}">/rest/v1/Schemas/{item}</td>
<td class="RrcMapFromType">
<a href="#SchemaFile">SchemaFile</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/SessionService">/rest/v1/SessionService</td>
<td class="RrcMapFromType">
<a href="#SessionService">SessionService</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Sessions</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/SessionService/Sessions">/rest/v1/SessionService/Sessions</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/SessionService/Sessions">/rest/v1/SessionService/Sessions</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/MySession</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/SessionService/Sessions/{item}">/rest/v1/SessionService/Sessions/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#Session">Session</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/SessionService/Sessions/{item}">/rest/v1/SessionService/Sessions/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#Session">Session</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/SessionService/Sessions/{item}">/rest/v1/SessionService/Sessions/{item}</td>
<td class="RrcMapFromType">
<a href="#Session">Session</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, DELETE</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems">/rest/v1/Systems</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}">/rest/v1/Systems/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#ComputerSystem">ComputerSystem</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}">/rest/v1/Systems/{item}</td>
<td class="RrcMapFromType">
<a href="#ComputerSystem">ComputerSystem</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/BIOS</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios">/rest/v1/Systems/{item}/Bios</a>
</td>
<td class="RrcMapToType">
<a href="#HpBios">HpBios</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/FirmwareInventory</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/FirmwareInventory">/rest/v1/Systems/{item}/FirmwareInventory</a>
</td>
<td class="RrcMapToType">
<a href="#FwSwVersionInventory">FwSwVersionInventory</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/Memory</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Memory">/rest/v1/Systems/{item}/Memory</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/NetworkAdapters</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/NetworkAdapters">/rest/v1/Systems/{item}/NetworkAdapters</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/PCIDevices</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/PCIDevices">/rest/v1/Systems/{item}/PCIDevices</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/PCISlots</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/PCISlots">/rest/v1/Systems/{item}/PCISlots</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/SecureBoot</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SecureBoot">/rest/v1/Systems/{item}/SecureBoot</a>
</td>
<td class="RrcMapToType">
<a href="#HpSecureBoot">HpSecureBoot</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/Oem/Hp/links/SmartStorage</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage">/rest/v1/Systems/{item}/SmartStorage</a>
</td>
<td class="RrcMapToType">
<a href="#HpSmartStorage">HpSmartStorage</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Chassis[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Chassis/{item}">/rest/v1/Chassis/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#Chassis">Chassis</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Logs</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/LogServices">/rest/v1/Systems/{item}/LogServices</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/ManagedBy[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Managers/{item}">/rest/v1/Managers/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#Manager">Manager</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios">/rest/v1/Systems/{item}/Bios</td>
<td class="RrcMapFromType">
<a href="#HpBios">HpBios</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/BaseConfigs</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/BaseConfigs">/rest/v1/Systems/{item}/Bios/BaseConfigs</a>
</td>
<td class="RrcMapToType">
<a href="#HpBaseConfigs">HpBaseConfigs</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Boot</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/Boot">/rest/v1/Systems/{item}/Bios/Boot</a>
</td>
<td class="RrcMapToType">
<a href="#HpServerBootSettings">HpServerBootSettings</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Mappings</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/Mappings">/rest/v1/Systems/{item}/Bios/Mappings</a>
</td>
<td class="RrcMapToType">
<a href="#HpBiosMapping">HpBiosMapping</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Settings</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/Settings">/rest/v1/Systems/{item}/Bios/Settings</a>
</td>
<td class="RrcMapToType">
<a href="#HpBios">HpBios</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/iScsi</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/iScsi">/rest/v1/Systems/{item}/Bios/iScsi</a>
</td>
<td class="RrcMapToType">
<a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios/BaseConfigs">/rest/v1/Systems/{item}/Bios/BaseConfigs</td>
<td class="RrcMapFromType">
<a href="#HpBaseConfigs">HpBaseConfigs</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios/Boot">/rest/v1/Systems/{item}/Bios/Boot</td>
<td class="RrcMapFromType">
<a href="#HpServerBootSettings">HpServerBootSettings</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/BaseConfigs</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs">/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs</a>
</td>
<td class="RrcMapToType">
<a href="#HpBaseConfigs">HpBaseConfigs</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Settings</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/Boot/Settings">/rest/v1/Systems/{item}/Bios/Boot/Settings</a>
</td>
<td class="RrcMapToType">
<a href="#HpServerBootSettings">HpServerBootSettings</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs">/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs</td>
<td class="RrcMapFromType">
<a href="#HpBaseConfigs">HpBaseConfigs</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios/Boot/Settings">/rest/v1/Systems/{item}/Bios/Boot/Settings</td>
<td class="RrcMapFromType">
<a href="#HpServerBootSettings">HpServerBootSettings</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, PUT</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios/Mappings">/rest/v1/Systems/{item}/Bios/Mappings</td>
<td class="RrcMapFromType">
<a href="#HpBiosMapping">HpBiosMapping</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios/Settings">/rest/v1/Systems/{item}/Bios/Settings</td>
<td class="RrcMapFromType">
<a href="#HpBios">HpBios</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, PUT</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios/iScsi">/rest/v1/Systems/{item}/Bios/iScsi</td>
<td class="RrcMapFromType">
<a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/BaseConfigs</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs">/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs</a>
</td>
<td class="RrcMapToType">
<a href="#HpBaseConfigs">HpBaseConfigs</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Mappings</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/Mappings">/rest/v1/Systems/{item}/Bios/Mappings</a>
</td>
<td class="RrcMapToType">
<a href="#HpBiosMapping">HpBiosMapping</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Settings</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Bios/iScsi/Settings">/rest/v1/Systems/{item}/Bios/iScsi/Settings</a>
</td>
<td class="RrcMapToType">
<a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs">/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs</td>
<td class="RrcMapFromType">
<a href="#HpBaseConfigs">HpBaseConfigs</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Bios/iScsi/Settings">/rest/v1/Systems/{item}/Bios/iScsi/Settings</td>
<td class="RrcMapFromType">
<a href="#HpiSCSISoftwareInitiator">HpiSCSISoftwareInitiator</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH, PUT</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/FirmwareInventory">/rest/v1/Systems/{item}/FirmwareInventory</td>
<td class="RrcMapFromType">
<a href="#FwSwVersionInventory">FwSwVersionInventory</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/LogServices">/rest/v1/Systems/{item}/LogServices</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/LogServices/IML">/rest/v1/Systems/{item}/LogServices/IML</a>
</td>
<td class="RrcMapToType">
<a href="#LogService">LogService</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/LogServices/IML">/rest/v1/Systems/{item}/LogServices/IML</td>
<td class="RrcMapFromType">
<a href="#LogService">LogService</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Entries[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/LogServices/IML/Entries">/rest/v1/Systems/{item}/LogServices/IML/Entries</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/LogServices/IML/Entries">/rest/v1/Systems/{item}/LogServices/IML/Entries</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, POST</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/LogServices/IML/Entries/{item}">/rest/v1/Systems/{item}/LogServices/IML/Entries/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#LogEntry">LogEntry</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/LogServices/IML/Entries/{item}">/rest/v1/Systems/{item}/LogServices/IML/Entries/{item}</td>
<td class="RrcMapFromType">
<a href="#LogEntry">LogEntry</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Memory">/rest/v1/Systems/{item}/Memory</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/Memory/{item}">/rest/v1/Systems/{item}/Memory/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpMemory">HpMemory</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/Memory/{item}">/rest/v1/Systems/{item}/Memory/{item}</td>
<td class="RrcMapFromType">
<a href="#HpMemory">HpMemory</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/NetworkAdapters">/rest/v1/Systems/{item}/NetworkAdapters</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/NetworkAdapters/{item}">/rest/v1/Systems/{item}/NetworkAdapters/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#BaseNetworkAdapter">BaseNetworkAdapter</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/NetworkAdapters/{item}">/rest/v1/Systems/{item}/NetworkAdapters/{item}</td>
<td class="RrcMapFromType">
<a href="#BaseNetworkAdapter">BaseNetworkAdapter</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/PCIDevices">/rest/v1/Systems/{item}/PCIDevices</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/PCIDevices/{item}">/rest/v1/Systems/{item}/PCIDevices/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpServerPciDevice">HpServerPciDevice</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/PCIDevices/{item}">/rest/v1/Systems/{item}/PCIDevices/{item}</td>
<td class="RrcMapFromType">
<a href="#HpServerPciDevice">HpServerPciDevice</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/PCISlots">/rest/v1/Systems/{item}/PCISlots</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/PCISlots/{item}">/rest/v1/Systems/{item}/PCISlots/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpServerPCISlot">HpServerPCISlot</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/PCISlots/{item}">/rest/v1/Systems/{item}/PCISlots/{item}</td>
<td class="RrcMapFromType">
<a href="#HpServerPCISlot">HpServerPCISlot</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SecureBoot">/rest/v1/Systems/{item}/SecureBoot</td>
<td class="RrcMapFromType">
<a href="#HpSecureBoot">HpSecureBoot</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET, PATCH</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage">/rest/v1/Systems/{item}/SmartStorage</td>
<td class="RrcMapFromType">
<a href="#HpSmartStorage">HpSmartStorage</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/ArrayControllers</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/HostBusAdapters</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters">/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage/ArrayControllers">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}</td>
<td class="RrcMapFromType">
<a href="#HpSmartStorageArrayController">HpSmartStorageArrayController</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/LogicalDrives</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/PhysicalDrives</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/StorageEnclosures</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures</a>
</td>
<td class="RrcMapToType">
<a href="#Collection">Collection</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpSmartStorageDiskDrive">HpSmartStorageDiskDrive</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives/{item}</td>
<td class="RrcMapFromType">
<a href="#HpSmartStorageDiskDrive">HpSmartStorageDiskDrive</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives/{item}</td>
<td class="RrcMapFromType">
<a href="#HpSmartStorageLogicalDrive">HpSmartStorageLogicalDrive</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr class="RrcMapLinks">
<td></td>
<td class="RrcMapFromLink">/links/Member[]</td>
<td class="RrcMapToUri">
<a href="#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures/{item}</a>
</td>
<td class="RrcMapToType">
<a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a>
</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures/{item}">/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures/{item}</td>
<td class="RrcMapFromType">
<a href="#HpSmartStorageStorageEnclosure">HpSmartStorageStorageEnclosure</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters">/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters</td>
<td class="RrcMapFromType">
<a href="#Collection">Collection</a>
</td>
<td class="RrcMapVerb">
HTTP Allow: 
GET</td>
</tr>
<tr style="border:0px">
<td></td>
<td style="background: rgb(240,240,240) ">Links to other resources</td>
<td style="background: rgb(240,240,240) ">to resource URI</td>
<td style="background: rgb(240,240,240) ">to resource Type</td>
</tr>
<tr>
<td>
<p></p>
</td>
</tr>
</table>

