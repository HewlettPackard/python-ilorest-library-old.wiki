# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance

### Abstract

This document is a reference to the types, properties, and attributes in the HP RESTFul API for iLO 4 2.20 and later.

| 

HP Part Number: 795535-004

 |
| 

Published: October 2015

 |
| 

Edition: 1

 |

### Copyright and Acknowledgements

© Copyright 2015 Hewlett-Packard Development Company, L.P.

Confidential computer software. Valid license from HP required for possession, use or copying. Consistent with FAR 12.211 and 12.212, Commercial Computer Software, Computer Software Documentation, and Technical Data for Commercial Items are licensed to the U.S. Government under vendor's standard commercial license.

The information contained herein is subject to change without notice. The only warranties for HP products and services are set forth in the express warranty statements accompanying such products and services. Nothing herein should be construed as constituting an additional warranty. HP shall not be liable for technical or editorial errors or omissions contained herein.

#### Acknowledgments

Microsoft®, Windows®, Windows® XP, Windows NT®, and Google Chrome® are U.S. registered trademarks of Microsoft Corporation.

Java and Oracle are registered trademarks of Oracle and/or its affiliates.

UNIX® is a registered trademark of The Open Group.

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

The **[Resource Map](#ResourceMap)** documents the resources in the data model including the URIs and types of the resources as well as the relationships between resources. Not all implementations of the API will contain all the resources in this table and the model may expand in future versions of firmware.

The **[Data Model Type Reference](#DataModelTypeReference)** contains a chapter for each resource type and a section for each property in each resource type. 

The **[Message Reference](#MessageReference)** documents the MessageID values that may be returned in [ExtendedError](#ExtendedError) responses to HTTP operations.

# Resource Map

This section documents the resource map. Not all resources will be present in all implementations and the resource model may expand in future versions of the firmware.  The root resource is /rest/v1.


<p><table class="ResourceMap">
<tr class="RrcMapEntry">
<td class="RrcMapFromUri" id="/rest/v1">/rest/v1</td>
<td class="RrcMapFromType">
<a href="#ServiceRoot">ServiceRoot</a>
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

<p></div>
<h1 id="DataModelTypeReference">
Data Model Type Reference</h1>
<p>
This section documents each type of resource.&nbsp; Note that more than one resource
may be of the same type.&nbsp; Not all resource instances implement every 
property specified in the definition.</p>
<p></p><div></p>
<p>&nbsp;<h2 class="ResourceTypeName" id="AccountService">
"AccountService" Resource Type
</h2></p>

<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/AccountService">/rest/v1/AccountService</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This is the schema definition for the Account service. It represents the properties for this service and has links to the list of accounts.</p>
<div id="AccountService" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="AccountService">
<p>
You may create an iLO account by building a request JSON object of type <a href="#ManagerAccount">
ManagerAccount
</a> and POSTing it to the Collection pointed to by the "Accounts"
link. For Example:
</p>
<div class="Code">
POST {"UserName": "newuser", "Password": "newpassword", "Oem": {"Hp": {"Privileges":
{"RemoteConsolePriv": true, "VirtualMediaPriv": true, "UserConfigPriv": true, "iLOConfigPriv":
true, "VirtualPowerAndResetPriv": true}, "LoginName": "newuser"}}}
</div>
</div>
</div>
<p>
"AccountService" defines the following properties:
</p>
<h3 class="PropertyName">
"Oem/Hp/AuthFailureDelayTimeSeconds"
</h3>
<div>
<p>
This property is a member of <a href="#AccountService">AccountService</a></p>
<div class="PropertyDescription">The time in seconds to delay after AuthFailuresBeforeDelay+1 authentication attempts have failed. Values of 2, 5, 10, and 30 seconds are valid.</div>
</div>
<div id="AccountService:Oem/Hp/AuthFailureDelayTimeSeconds" class="ExternalDoc">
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
</table></p>

<h4>PATCH Example</h4>

<p><p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"AuthFailureDelayTimeSeconds": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/AuthFailureDelayTimeSeconds" on resource type <a href="#AccountService">AccountService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div></p>


<h3 class="PropertyName">
"Oem/Hp/AuthFailureLoggingThreshold"
</h3>

<div>
<p>
This property is a member of <a href="#AccountService">AccountService</a></p>
<div class="PropertyDescription">This property enables you to view and configure logging criteria for failed authentications. A failed login log entry is recorded after the configured number of attempts. 0 = feature disabled; 1-3 and 5 are allowable values.</div>
</div>

<div id="AccountService:Oem/Hp/AuthFailureLoggingThreshold" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="AccountService:Oem/Hp/AuthFailureLoggingThreshold">
<p>
"AuthFailureLoggingThreshold" may be PATCHed to the values 0, 1, 2, 3, or 5. The
value of 4 is not supported by iLO 4.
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"AuthFailureLoggingThreshold": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/AuthFailureLoggingThreshold" on resource type <a href="#AccountService">AccountService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"Oem/Hp/AuthFailuresBeforeDelay"
</h3>

<div>
<p>
This property is a member of <a href="#AccountService">AccountService</a></p>
<div class="PropertyDescription">The number of failed authentication attempts allowed before authentication is delayed by AuthFailureDelayTimeSeconds. Values of 0, 1, 3, and 5 are valid, with 0 indicating delay after each authentication failure.</div>
</div>

<div id="AccountService:Oem/Hp/AuthFailuresBeforeDelay" class="ExternalDoc">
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

<p><p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"AuthFailuresBeforeDelay": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/AuthFailuresBeforeDelay" on resource type <a href="#AccountService">AccountService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div></p>


<h3 class="PropertyName">
"Oem/Hp/MinPasswordLength"
</h3>

<div>
<p>
This property is a member of <a href="#AccountService">AccountService</a></p>
<div class="PropertyDescription">This property specifies the minimum number of characters allowed when a user password is set or changed. It must be a value from 0 to 39.</div>
</div>

<div id="AccountService:Oem/Hp/MinPasswordLength" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 39.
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
<div class="Code">{"Oem": {"Hp": {"MinPasswordLength": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/MinPasswordLength" on resource type <a href="#AccountService">AccountService</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<div></div>

<h2 class="ResourceTypeName" id="BaseNetworkAdapter">
"BaseNetworkAdapter" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/NetworkAdapters/{item}">/rest/v1/Systems/{item}/NetworkAdapters/{item}</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p></p>

<div id="BaseNetworkAdapter" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"BaseNetworkAdapter" defines the following properties:
</p>

<h3 class="PropertyName">
"Firmware/Current/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This string represents the version of the firmware image.</div>
</div>

<div id="BaseNetworkAdapter:Firmware/Current/VersionString" class="ExternalDoc">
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

<p>
"BaseNetworkAdapter" defines the following p<h3 class="PropertyName">
"PartNumber"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">The device part number.</div>
</div>
<div id="BaseNetworkAdapter:PartNumber" class="ExternalDoc">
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
"PhysicalPorts[]/FullDuplex"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">Full-duplex data transmission means that data can be transmitted in both directions on a signal carrier at the same time.</div>
</div>
<div id="BaseNetworkAdapter:PhysicalPorts[]/FullDuplex" class="ExternalDoc">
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
"PhysicalPorts[]/IPv4Addresses[]/Address"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This is the IPv4 Address.</div>
</div>
<div id="BaseNetworkAdapter:PhysicalPorts[]/IPv4Addresses[]/Address" class="ExternalDoc">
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

<h3 class="PropertyName">
"PhysicalPorts[]/IPv6Addresses[]/Address"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This is the IPv6 Address.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/IPv6Addresses[]/Address" class="ExternalDoc">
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
"PhysicalPorts[]/MacAddress"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">The port MAC address.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/MacAddress" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/BadReceives"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">A count of frames that were received by the adapter but which had an error. This counter is the sum of mib items cpqNicIfPhysAdapterAlignmentErrors, cpqNicIfPhysAdapterFCSErrors, cpqNicIfPhysAdapterFrameTooLongs, and cpqNicIfPhysAdapterInternalMacReceiveErrors. If this counter increments frequently, check the more detailed error statistics and take appropriate action.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/BadReceives" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/BadTransmits"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">A count of frames that were not transmitted by the adapter because of an error. This counter is the sum of MIB items cpqNicIfPhysAdapterDeferredTransmissions, cpqNicIfPhysAdapterLateCollisions, cpqNicIfPhysAdapterExcessiveCollisions, cpqNicIfPhysAdapterCarrierSenseErrors, and cpqNicIfPhysAdapterInternalMacTransmitErrors. If this counter increments frequently, check the more detailed error statistics and take appropriate action.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/BadTransmits" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/GoodReceives"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">A count of frames successfully received by the physical adapter.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/GoodReceives" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/GoodTransmits"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">A count of frames successfully transmitted by the physical adapter.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/GoodTransmits" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/StructuredName"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">PCI device structured name in UTF-8 format (e.g. 'NIC.LOM.1.1' - see PCIDevices in /rest/v1/Systems/x/PCIDevices - this comes from SMBIOS</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/StructuredName" class="ExternalDoc">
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
"PhysicalPorts[]/Oem/Hp/Team"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">If a port is configured for NIC teaming, the name of the configured link between the physical ports that form a logical network adapter. This value is displayed for system NICs only (embedded and stand-up).</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Oem/Hp/Team" class="ExternalDoc">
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
"PhysicalPorts[]/SpeedMbps"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">An estimate of the interface's current bandwidth in Megabits per second. For interfaces which do not vary in bandwidth or for those where no accurate estimation can be made, this object should contain the nominal bandwidth.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/SpeedMbps" class="ExternalDoc">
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
"PhysicalPorts[]/Status/Health"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Status/Health" class="ExternalDoc">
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
</div></p>

<h3 class="PropertyName">
"PhysicalPorts[]/Status/HealthRollUp"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Status/HealthRollUp" class="ExternalDoc">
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
</div></p>

<h3 class="PropertyName">
"PhysicalPorts[]/Status/HealthRollup"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/Status/HealthRollup" class="ExternalDoc">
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
"PhysicalPorts[]/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="BaseNetworkAdapter:PhysicalPorts[]/Status/State" class="ExternalDoc">
<!-- tag3 -->
</div></p>
<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Enabled"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Disabled"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Offline"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"InTest"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Starting"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Absent"
</td><td class="EnumDescription"><!-- tag4 --></td></tr></table></div>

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
"PhysicalPorts[]/UEFIDevicePath"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">UEFIDevice Path for correlation purposes</div>
</div>

<div id="BaseNetworkAdapter:PhysicalPorts[]/UEFIDevicePath" class="ExternalDoc">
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
"SerialNumber"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">The device serial number.</div>
</div>

<div id="BaseNetworkAdapter:SerialNumber" class="ExternalDoc">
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
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>

<div id="BaseNetworkAdapter:Status/Health" class="ExternalDoc">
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
"Status/HealthRollUp"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>

<div id="BaseNetworkAdapter:Status/HealthRollUp" class="ExternalDoc">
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
"Status/HealthRollup"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>

<div id="BaseNetworkAdapter:Status/HealthRollup" class="ExternalDoc">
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
"Status/State"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>

<div id="BaseNetworkAdapter:Status/State" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Enabled"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Disabled"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Offline"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"InTest"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Starting"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Absent"
</td><td class="EnumDescription"><!-- tag4 --></td></tr></table></div>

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
"StructuredName"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">PCI device structured name in UTF-8 format (e.g. 'NIC.LOM.1.1' - see PCIDevices in /rest/v1/Systems/x/PCIDevices - this comes from SMBIOS</div>
</div>

<div id="BaseNetworkAdapter:StructuredName" class="ExternalDoc">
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
"UEFIDevicePath"
</h3>

<div>
<p>
This property is a member of <a href="#BaseNetworkAdapter">BaseNetworkAdapter</a></p>
<div class="PropertyDescription">UEFIDevice Path for correlation purposes</div>
</div>

<div id="BaseNetworkAdapter:UEFIDevicePath" class="ExternalDoc">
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

<h2 class="ResourceTypeName" id="Chassis">
"Chassis" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis/{item}">/rest/v1/Chassis/{item}</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p>The schema definition for the Chassis resource represents the properties for physical components for any system. This object represents racks, rack mount servers, blades, standalone, modular systems, enclosures, and all other containers. The non-CPU/device-centric parts of the schema are accessed either directly or indirectly through this resource.</p>

<div id="Chassis" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="Chassis">
Chassis resources are members of the Chassis collection at /rest/v1/Chassis. Each
Chassis contains an OEM section with HP-specific properties.
</div>

</div>

<p>
"Chassis" defines the following properties:
</p>

<h3 class="PropertyName">
"AssetTag"
</h3>

<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis user-assigned asset tag.</div>
</div>

<div id="Chassis:AssetTag" class="ExternalDoc">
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
<div class="Code">{"AssetTag": "&lt;string-value&gt;"}</div>
<p>
The property "AssetTag" on resource type <a href="#Chassis">Chassis</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>

<h3 class="PropertyName">
"ChassisType"
</h3>

<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">This property indicates the physical form factor type of this resource.</div>
</div>

<div id="Chassis:ChassisType" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Rack"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Blade"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Enclosure"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"StandAlone"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"RackMount"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Card"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Cartridge"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Row"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Pod"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Expansion"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Sidecar"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Zone"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Sled"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Shelf"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Other"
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
"IndicatorLED"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis indicator LED that is used to identify the chassis. The user can manipulate this LED.</div>
</div>
<div id="Chassis:IndicatorLED" class="ExternalDoc">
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
"Lit"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Blinking"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Off"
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
<div class="Code">{"IndicatorLED": "Lit"}</div>
<p>
The property "IndicatorLED" on resource type <a href="#Chassis">Chassis</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Manufacturer"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis manufacturer.</div>
</div>
<div id="Chassis:Manufacturer" class="ExternalDoc">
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
"Model"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis model number.</div>
</div>
<div id="Chassis:Model" class="ExternalDoc">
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
"Oem/Hp/BayNumber"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The position of the chassis inside an enclosure.</div>
</div>
<div id="Chassis:Oem/Hp/BayNumber" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/BayNumber">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div>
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
"Oem/Hp/BaysConsumedHeight"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The number of enclosure bays this chassis consumes in height.</div>
</div>
<div id="Chassis:Oem/Hp/BaysConsumedHeight" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/BaysConsumedHeight">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div>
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/BaysConsumedWidth"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The number of enclosure bays this chassis consumes in width.</div>
</div>
<div id="Chassis:Oem/Hp/BaysConsumedWidth" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/BaysConsumedWidth">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div>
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/Firmware/PlatformDefinitionTable/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The version of the Intelligent Platform Abstraction Data.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/PlatformDefinitionTable/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/PowerManagementController/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The firmware version of the Power Monitor.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/PowerManagementController/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/Family"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The family type of the Power Monitor hardware.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/Family" class="ExternalDoc">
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
"Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The firmware version of the Power Monitor boot loader.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/SASProgrammableLogicDevice/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The firmware version of the SAS controller.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/SASProgrammableLogicDevice/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/SPSFirmwareVersionData/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The SPS FW Version number, aka ME FW Version, AAAA.BBBB.CCCC.DDDD.E</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/SPSFirmwareVersionData/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Firmware/SystemProgrammableLogicDevice/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The firmware version of the CPLD.</div>
</div>
<div id="Chassis:Oem/Hp/Firmware/SystemProgrammableLogicDevice/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Images/Front/extref"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The URI of an external resource.</div>
</div>
<div id="Chassis:Oem/Hp/Images/Front/extref" class="ExternalDoc">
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
"Oem/Hp/Images/Model/extref"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The URI of an external resource.</div>
</div>
<div id="Chassis:Oem/Hp/Images/Model/extref" class="ExternalDoc">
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
"Oem/Hp/Location/GeographicLocation/RackName"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The name of the chassis enclosure.</div>
</div>
<div id="Chassis:Oem/Hp/Location/GeographicLocation/RackName" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/GeographicLocation/RackName">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/RackLdsPartNumber"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack part number.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsPartNumber" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsPartNumber">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/RackLdsProductDescription"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription"> The chassis rack product description.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsProductDescription" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackLdsProductDescription">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/RackUHeight"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack U height.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackUHeight" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackUHeight">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/RackUUID"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack UUID.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/RackUUID" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/RackUUID">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/TagVersion"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack tag version.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/TagVersion" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/TagVersion">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/ULocation"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis rack U location.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/ULocation" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/ULocation">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationInRack/UPosition"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis U position in the rack.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationInRack/UPosition" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/Location/LocationInRack/UPosition">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p></p>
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
"Oem/Hp/Location/LocationOfChassis/UUID"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis UUID provided by SMBIOS.</div>
</div>
<div id="Chassis:Oem/Hp/Location/LocationOfChassis/UUID" class="ExternalDoc">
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
"Oem/Hp/PowerAlertMode/Activated"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The power alert mode activation state.</div>
</div>
<div id="Chassis:Oem/Hp/PowerAlertMode/Activated" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/PowerAlertMode/Activated">
<p>
<em>This property is only available on blade servers.</em>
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/PowerAlertMode/AlertPowerWatts"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The power consumption of the system when operating in alert mode.</div>
</div>
<div id="Chassis:Oem/Hp/PowerAlertMode/AlertPowerWatts" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="Chassis:Oem/Hp/PowerAlertMode/AlertPowerWatts">
<p>
<em>This property is only available on blade servers.</em>
</p>
</div>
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
"PartNumber"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis part number.</div>
</div>
<div id="Chassis:PartNumber" class="ExternalDoc">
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
"SKU"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis SKU.</div>
</div>
<div id="Chassis:SKU" class="ExternalDoc">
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
"SerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis serial number.</div>
</div>
<div id="Chassis:SerialNumber" class="ExternalDoc">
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
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="Chassis:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="Chassis:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="Chassis:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="Chassis:Status/State" class="ExternalDoc">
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
"Version"
</h3>
<div>
<p>
This property is a member of <a href="#Chassis">Chassis</a></p>
<div class="PropertyDescription">The chassis version.</div>
</div>
<div id="Chassis:Version" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="ComputerSystem">
"ComputerSystem" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}">/rest/v1/Systems/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>The schema definition of a computer system and its properties. A computer system represents a physical or virtual machine and the local resources, such as memory, CPU, and other devices that can be accessed from that machine.</p>
<div id="ComputerSystem" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="ComputerSystem">
ComputerSystem resources are members of the Systems collection at /rest/v1/Systems.
Each ComputerSystem contains an OEM section with HP-specific properties. Because
resource types are used in multiple implementations, not all instances of the ComputerSystem
type will contain all the properties listed below.
</div>
</div>
<p>
"ComputerSystem" defines the following properties:
</p>
<h3 class="PropertyName">
"AssetTag"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">A user-definable tag that is used to track this system for inventory or other client purposes.</div>
</div>
<div id="ComputerSystem:AssetTag" class="ExternalDoc">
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
<div class="Code">{"AssetTag": "&lt;string-value&gt;"}</div>
<p>
The property "AssetTag" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"BIOSPOSTCode"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The BIOS Power on Self Test code from the last system boot.</div>
</div>
<div id="ComputerSystem:BIOSPOSTCode" class="ExternalDoc">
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
"Bios/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This string represents the version of the firmware image.</div>
</div>
<div id="ComputerSystem:Bios/Current/VersionString" class="ExternalDoc">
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
"BiosVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The version of the system BIOS or primary system firmware.</div>
</div>
<div id="ComputerSystem:BiosVersion" class="ExternalDoc">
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
"Boot/BootSourceOverrideEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">BootSourceOverrideTarget must be specified before BootSourceOverrideEnabled can be used.</div>
</div>
<div id="ComputerSystem:Boot/BootSourceOverrideEnabled" class="ExternalDoc">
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
"Once"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Continuous"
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
<div class="Code">{"Boot": {"BootSourceOverrideEnabled": "Once"}}</div>
<p>
The property "Boot/BootSourceOverrideEnabled" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Boot/BootSourceOverrideTarget"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The current boot source to be used at next boot instead of the normal boot device, if BootSourceOverrideEnabled is not Disabled.</div>
</div>
<div id="ComputerSystem:Boot/BootSourceOverrideTarget" class="ExternalDoc">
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
"Pxe"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Floppy"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Cd"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Usb"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Hdd"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BiosSetup"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Utilities"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Diags"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UefiShell"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UefiTarget"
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
<div class="Code">{"Boot": {"BootSourceOverrideTarget": "Hdd"}}</div>
<p>
The property "Boot/BootSourceOverrideTarget" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Boot/UefiTargetBootSourceOverride"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The UEFI device path of the device to boot from when BootSourceOverrideTarget is UefiTarget.</div>
</div>
<div id="ComputerSystem:Boot/UefiTargetBootSourceOverride" class="ExternalDoc">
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
<div class="Code">{"Boot": {"UefiTargetBootSourceOverride": "&lt;string-value&gt;"}}</div>
<p>
The property "Boot/UefiTargetBootSourceOverride" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"HostCorrelation/HostFQDN"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription"/>
</div>
<div id="ComputerSystem:HostCorrelation/HostFQDN" class="ExternalDoc">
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
"HostCorrelation/HostName"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription"/>
</div>
<div id="ComputerSystem:HostCorrelation/HostName" class="ExternalDoc">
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
"HostName"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The DNS Host Name, without any domain information</div>
</div>
<div id="ComputerSystem:HostName" class="ExternalDoc">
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
"IndicatorLED"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The state of the indicator LED.</div>
</div>
<div id="ComputerSystem:IndicatorLED" class="ExternalDoc">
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
"Lit"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Blinking"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Off"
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
<div class="Code">{"IndicatorLED": "Lit"}</div>
<p>
The property "IndicatorLED" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Manufacturer"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The manufacturer or OEM of this system.</div>
</div>
<div id="ComputerSystem:Manufacturer" class="ExternalDoc">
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
"Memory/Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:Memory/Status/Health" class="ExternalDoc">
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
"Memory/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Memory/Status/HealthRollUp" class="ExternalDoc">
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
"Memory/Status/HealthRollup"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Memory/Status/HealthRollup" class="ExternalDoc">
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
"Memory/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:Memory/Status/State" class="ExternalDoc">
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
"Memory/TotalSystemMemoryGB"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The total amount of memory (GB) in the system.</div>
</div>
<div id="ComputerSystem:Memory/TotalSystemMemoryGB" class="ExternalDoc">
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
"MemorySummary/Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:MemorySummary/Status/Health" class="ExternalDoc">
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
"MemorySummary/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:MemorySummary/Status/HealthRollUp" class="ExternalDoc">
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
"MemorySummary/Status/HealthRollup"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:MemorySummary/Status/HealthRollup" class="ExternalDoc">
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
"MemorySummary/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:MemorySummary/Status/State" class="ExternalDoc">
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
"MemorySummary/TotalSystemMemoryGiB"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This is the total amount of memory in the system measured in GiB.</div>
</div>
<div id="ComputerSystem:MemorySummary/TotalSystemMemoryGiB" class="ExternalDoc">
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
"Model"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The model information that the manufacturer uses to refer to this system.</div>
</div>
<div id="ComputerSystem:Model" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Condition"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Condition of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Condition" class="ExternalDoc">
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
"Oem/Hp/Battery[]/ErrorCode"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Error Code of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/ErrorCode" class="ExternalDoc">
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
"Oem/Hp/Battery[]/FirmwareVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Firmware Version of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/FirmwareVersion" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Index"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Index of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Index" class="ExternalDoc">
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
"Oem/Hp/Battery[]/MaxCapWatts"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Maximum Capacity of battery in watts.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/MaxCapWatts" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Model"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Model of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Model" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Present"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Presence of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Present" class="ExternalDoc">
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
"Oem/Hp/Battery[]/ProductName"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Product Name of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/ProductName" class="ExternalDoc">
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
"Oem/Hp/Battery[]/SerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Serial Number of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/SerialNumber" class="ExternalDoc">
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
"Oem/Hp/Battery[]/Spare"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Spare of battery.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Battery[]/Spare" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/BuildNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/BuildNumberString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/Date"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/Date" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/DebugBuild"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/Family"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/Family" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/MajorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/MinorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/Time"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/Time" class="ExternalDoc">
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
"Oem/Hp/Bios/Backup/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Backup/VersionString" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/BuildNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/BuildNumberString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/Date"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/Date" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/DebugBuild"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/Family"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/Family" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/MajorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/MinorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/Time"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/Time" class="ExternalDoc">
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
"Oem/Hp/Bios/Bootblock/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Bootblock/VersionString" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/BuildNumber"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/BuildNumberString"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/Date"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/Date" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/DebugBuild"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/Family"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/Family" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/MajorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/MinorVersion"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/Time"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/Time" class="ExternalDoc">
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
"Oem/Hp/Bios/Current/VersionString"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/Bios/UefiClass"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The UEFI BIOS Class value defined in the UEFI specification.</div>
</div>

<div id="ComputerSystem:Oem/Hp/Bios/UefiClass" class="ExternalDoc">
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
"Oem/Hp/DeviceDiscoveryComplete/AMSDeviceDiscovery"
</h3>

<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This property indicates the current AMS Device Discovery Status.</div>
</div>

<div id="ComputerSystem:Oem/Hp/DeviceDiscoveryComplete/AMSDeviceDiscovery" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Busy"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Complete"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"NoAMS"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"Initial"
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
"Oem/Hp/DeviceDiscoveryComplete/DeviceDiscovery"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This property indicates the current device discovery status of devices that are not Smart Array or AMS related.</div>
</div>
<div id="ComputerSystem:Oem/Hp/DeviceDiscoveryComplete/DeviceDiscovery" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Busy"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"vAuxDeviceDiscoveryComplete"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"vMainDeviceDiscoveryComplete"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DataIncomplete"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Initial"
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
"Oem/Hp/DeviceDiscoveryComplete/SmartArrayDiscovery"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This property indicates the current Smart Array Storage Device Discovery Status</div>
</div>
<div id="ComputerSystem:Oem/Hp/DeviceDiscoveryComplete/SmartArrayDiscovery" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Busy"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PendingSoftwareRAID"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Complete"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Initial"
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
"Oem/Hp/EndOfPostDelaySeconds"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Supported on UEFI based systems only. The number of seconds to delay before finalizing POST with the Mode action (e.g. delay before shutdown).</div>
</div>
<div id="ComputerSystem:Oem/Hp/EndOfPostDelaySeconds" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"Oem": {"Hp": {"EndOfPostDelaySeconds": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/EndOfPostDelaySeconds" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IntelligentProvisioningIndex"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription"> Index in the Firmware Version Table for Intelligent Provisioning.</div>
</div>
<div id="ComputerSystem:Oem/Hp/IntelligentProvisioningIndex" class="ExternalDoc">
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
"Oem/Hp/IntelligentProvisioningLocation"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription"> Location string of Intelligent Provisioning in Firmware Version Table.</div>
</div>
<div id="ComputerSystem:Oem/Hp/IntelligentProvisioningLocation" class="ExternalDoc">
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
"Oem/Hp/IntelligentProvisioningVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription"> Intelligent Provisioning Version.</div>
</div>
<div id="ComputerSystem:Oem/Hp/IntelligentProvisioningVersion" class="ExternalDoc">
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
"Oem/Hp/PostMode"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Supported on UEFI based systems only. The manner in which the system will operate durring and at completion of POST.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PostMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Normal"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PostToShutdown"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PostToReboot"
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
<div class="Code">{"Oem": {"Hp": {"PostMode": "PostToShutdown"}}}</div>
<p>
The property "Oem/Hp/PostMode" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/PostState"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The current state of system POST.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PostState" class="ExternalDoc">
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
"Reset"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PowerOff"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"InPost"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"InPostDiscoveryComplete"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"FinishedPost"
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
"Oem/Hp/PowerAllocationLimit"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The total amount of power allocated to the system.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PowerAllocationLimit" class="ExternalDoc">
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
"Oem/Hp/PowerAutoOn"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Auto Power-On mode defines what occurs when the AC power is applied to the system.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PowerAutoOn" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RemainOff"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PowerOn"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Restore"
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
<div class="Code">{"Oem": {"Hp": {"PowerAutoOn": "PowerOn"}}}</div>
<p>
The property "Oem/Hp/PowerAutoOn" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/PowerOnDelay"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The PowerAutoOn policy delay that can also be found in the HpBios::PowerOnDelay object. Will be null if PowerAutoOn is set to RemainOff.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PowerOnDelay" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Minimum"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"15Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"30Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"45Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"60Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RandomUpTo120Sec"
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
<div class="Code">{"Oem": {"Hp": {"PowerOnDelay": "45Sec"}}}</div>
<p>
The property "Oem/Hp/PowerOnDelay" on resource type <a href="#ComputerSystem">ComputerSystem</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/PowerRegulatorMode"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">HP Power Regulator mode.</div>
</div>
<div id="ComputerSystem:Oem/Hp/PowerRegulatorMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OSControl"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Dynamic"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Max"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Min"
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
"Oem/Hp/ServerSignature"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription"> The CRC32 of: All Device Signatures combined together, Blade Slot Location in Enclosure, Enclosure UUID, and OneView Domain IP Address</div>
</div>
<div id="ComputerSystem:Oem/Hp/ServerSignature" class="ExternalDoc">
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
"Oem/Hp/ServerSignatureStatus"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The current state of Server Signature.</div>
</div>
<div id="ComputerSystem:Oem/Hp/ServerSignatureStatus" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Initial"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Busy"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Invalid"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Complete"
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumberString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/Date"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/DebugBuild"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/Family"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/MajorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/MinorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/Time"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Backup/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Backup/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumberString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Date"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/DebugBuild"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Family"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MajorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MinorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Time"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Bootblock/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Bootblock/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumberString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/Date"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/DebugBuild"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/Family"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/MajorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/MinorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/Time"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Current/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Current/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumberString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/Date"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/DebugBuild"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/Family"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/MajorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/MinorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/Time"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/Pending/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/Pending/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumber" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumberString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The string version of the build number of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumberString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Date"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build date of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Date" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/DebugBuild"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/DebugBuild" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Family"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The family of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Family" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MajorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The major version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MajorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MinorVersion"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The minor version of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MinorVersion" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Time"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The build time of the firmware.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Time" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/VersionString" class="ExternalDoc">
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
"Oem/Hp/TrustedModules[]/ModuleType"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This property indicates the type of TPM or TM.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/ModuleType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unspecified"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"TPM1.2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"TPM2.0"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"TM1.0"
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
"Oem/Hp/TrustedModules[]/Status"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This property indicates the TPM or TM status.</div>
</div>
<div id="ComputerSystem:Oem/Hp/TrustedModules[]/Status" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NotPresent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentEnabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentDisabled"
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
"Oem/Hp/VirtualProfile"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The current state of the systems virtual profile. This profile is the one that, when the server is rebooted, will set the Virtual properties. Intent is to use this state to determine whether the server needs to be rebooted so these values are set. Additional informaiton about the profile will be considered later.</div>
</div>
<div id="ComputerSystem:Oem/Hp/VirtualProfile" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Active"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Busy"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Inactive"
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
"Oem/Hp/VirtualUUID"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">Used in conjunction with the UUID (Logical) value.</div>
</div>
<div id="ComputerSystem:Oem/Hp/VirtualUUID" class="ExternalDoc">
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
"PartNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The manufacturer's system part number.</div>
</div>
<div id="ComputerSystem:PartNumber" class="ExternalDoc">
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
"Power"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The current power state of the system.</div>
</div>
<div id="ComputerSystem:Power" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"On"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Off"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unknown"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Reset"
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
"PowerState"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This is the current power state of the system</div>
</div>
<div id="ComputerSystem:PowerState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"On"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Off"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unknown"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Reset"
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
"ProcessorSummary/Count"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The number of processors in the system.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Count" class="ExternalDoc">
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
"ProcessorSummary/Model"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The processor model for the primary or majority of processors in this system.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Model" class="ExternalDoc">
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
"ProcessorSummary/Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Status/Health" class="ExternalDoc">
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
"ProcessorSummary/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Status/HealthRollUp" class="ExternalDoc">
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
"ProcessorSummary/Status/HealthRollup"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Status/HealthRollup" class="ExternalDoc">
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
"ProcessorSummary/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:ProcessorSummary/Status/State" class="ExternalDoc">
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
"Processors/Count"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The number of processors in the system.</div>
</div>
<div id="ComputerSystem:Processors/Count" class="ExternalDoc">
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
"Processors/ProcessorFamily"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The processor family for the processors in the system.</div>
</div>
<div id="ComputerSystem:Processors/ProcessorFamily" class="ExternalDoc">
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
"Processors/Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:Processors/Status/Health" class="ExternalDoc">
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
"Processors/Status/HealthRollUp"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Processors/Status/HealthRollUp" class="ExternalDoc">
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
"Processors/Status/HealthRollup"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Processors/Status/HealthRollup" class="ExternalDoc">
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
"Processors/Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:Processors/Status/State" class="ExternalDoc">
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
"SKU"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">SKU for this system.</div>
</div>
<div id="ComputerSystem:SKU" class="ExternalDoc">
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
"SerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The system serial number.</div>
</div>
<div id="ComputerSystem:SerialNumber" class="ExternalDoc">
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
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="ComputerSystem:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="ComputerSystem:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="ComputerSystem:Status/State" class="ExternalDoc">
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
"SystemType"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The type of computer system that this resource represents.</div>
</div>
<div id="ComputerSystem:SystemType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Physical"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Virtual"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OS"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PhysicallyPartitioned"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"VirtuallyPartitioned"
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
"UUID"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The universal unique identifier for this system.</div>
</div>
<div id="ComputerSystem:UUID" class="ExternalDoc">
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
"Version"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The manufacturer's system version.</div>
</div>
<div id="ComputerSystem:Version" class="ExternalDoc">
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
"VirtualSerialNumber"
</h3>
<div>
<p>
This property is a member of <a href="#ComputerSystem">ComputerSystem</a></p>
<div class="PropertyDescription">The system virtual serial number.</div>
</div>
<div id="ComputerSystem:VirtualSerialNumber" class="ExternalDoc">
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
<h3 id="ComputerSystem:Reset" class="PropertyName">
POST Action "Reset"
</h3>
<div class="PropertyDescription"/>
<div id="ComputerSystem:Reset" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ComputerSystem:Reset">
<p class="style1">
Resets the computer system using one of the listed methods below:
</p>
</div>
</div>
<h4 class="PropertyName">
Parameter "ResetType"
</h4>
<p>
"ResetType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"On"
</td>
</tr>
<tr>
<td class="EnumValue">
"ForceOff"
</td>
</tr>
<tr>
<td class="EnumValue">
"ForceRestart"
</td>
</tr>
<tr>
<td class="EnumValue">
"Nmi"
</td>
</tr>
<tr>
<td class="EnumValue">
"PushPowerButton"
</td>
</tr>
</table>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "Reset", 
"ResetType": "On"}
</div>
<h3 id="ComputerSystem:PowerButton" class="PropertyName">
POST Action "PowerButton"
</h3>
<div class="PropertyDescription">The Action to be performed.</div>
<div id="ComputerSystem:PowerButton" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ComputerSystem:PowerButton">
<p class="style1">
Simulates pressing the power button. The PushType parameter simulates a quick button press or a press and hold operation.
</p>
</div>
</div>
<h4 class="PropertyName">
Parameter "PushType"
</h4>
<p>
"PushType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"Press"
</td>
</tr>
<tr>
<td class="EnumValue">
"PressAndHold"
</td>
</tr>
</table>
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
"Action": "PowerButton", 
"PushType": "Press", 
"Target": "/Oem/Hp"}
</div>
<h3 id="ComputerSystem:SystemReset" class="PropertyName">
POST Action "SystemReset"
</h3>
<div class="PropertyDescription">The Action to be performed.</div>
<div id="ComputerSystem:SystemReset" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ComputerSystem:SystemReset">
<p class="style1">
Resets the computer system using a cold boot operation.
</p>
</div>
</div>
<h4 class="PropertyName">
Parameter "ResetType"
</h4>
<p>
"ResetType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"ColdBoot"
</td>
</tr>
</table>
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
"Action": "SystemReset", 
"ResetType": "ColdBoot", 
"Target": "/Oem/Hp"}
</div>
<h3 id="ComputerSystem:ServerSigRecompute" class="PropertyName">
POST Action "ServerSigRecompute"
</h3>
<div class="PropertyDescription">The Action to be performed.</div>
<div id="ComputerSystem:ServerSigRecompute" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="ComputerSystem:ServerSigRecompute">
<p class="style1">
Causes iLO 4 to recalculate the signature of the computer's configuration. This affects the "ServerSignature" and "ServerSignatureStatus" properties.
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
"Action": "ServerSigRecompute", 
"Target": "/Oem/Hp"}
</div>
<h2 class="ResourceTypeName" id="EthernetNetworkInterface">
"EthernetNetworkInterface" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/EthernetInterfaces/{item}">/rest/v1/Managers/{item}/EthernetInterfaces/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>The schema definition of a simple Ethernet NIC resource.</p>
<div id="EthernetNetworkInterface" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"EthernetNetworkInterface" defines the following properties:
</p>
<h3 class="PropertyName">
"Autosense"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The autosense speed/duplex enabled or disabled. Autosense can only be disabled if the SpeedMbps and FullDuplex values are specified. Autosense is only applicable and modifiable for a dedicated network port and cannot be modified for blade servers.</div>
</div>
<div id="EthernetNetworkInterface:Autosense" class="ExternalDoc">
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
<div class="Code">{"Autosense": true}</div>
<p>
The property "Autosense" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"FQDN"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The complete, fully qualified domain name obtained by DNS for this NIC.</div>
</div>
<div id="EthernetNetworkInterface:FQDN" class="ExternalDoc">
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
"FactoryMacAddress"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The MAC address assigned to the NIC at the factory.</div>
</div>
<div id="EthernetNetworkInterface:FactoryMacAddress" class="ExternalDoc">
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
"FrameSize"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The MAC frame size (bytes).</div>
</div>
<div id="EthernetNetworkInterface:FrameSize" class="ExternalDoc">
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
<div class="Code">{"FrameSize": &lt;integer-value&gt;}</div>
<p>
The property "FrameSize" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"FullDuplex"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The connection duplex status. If Autosense is enabled, this property cannot be modified. Autosense is only applicable and modifiable for a dedicated network port and cannot be modified for blade servers.</div>
</div>
<div id="EthernetNetworkInterface:FullDuplex" class="ExternalDoc">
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
<div class="Code">{"FullDuplex": true}</div>
<p>
The property "FullDuplex" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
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
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The DNS Host Name, without any domain information.</div>
</div>
<div id="EthernetNetworkInterface:HostName" class="ExternalDoc">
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
"IPv4Addresses[]/Address"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv4 Address.</div>
</div>
<div id="EthernetNetworkInterface:IPv4Addresses[]/Address" class="ExternalDoc">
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
<div class="Code">{"IPv4Addresses": [{"Address": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv4Addresses[]/Address" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv4Addresses[]/AddressOrigin"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">How the address was determined.</div>
</div>
<div id="EthernetNetworkInterface:IPv4Addresses[]/AddressOrigin" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DHCP"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Static"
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
"IPv4Addresses[]/Gateway"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv4 gateway for this address.</div>
</div>
<div id="EthernetNetworkInterface:IPv4Addresses[]/Gateway" class="ExternalDoc">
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
<div class="Code">{"IPv4Addresses": [{"Gateway": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv4Addresses[]/Gateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv4Addresses[]/SubnetMask"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv4 Subnet mask.</div>
</div>
<div id="EthernetNetworkInterface:IPv4Addresses[]/SubnetMask" class="ExternalDoc">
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
<div class="Code">{"IPv4Addresses": [{"SubnetMask": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv4Addresses[]/SubnetMask" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6AddressPolicyTable[]/Label"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The label value for this table entry, as defined in RFC3484 section 2.1.</div>
</div>
<div id="EthernetNetworkInterface:IPv6AddressPolicyTable[]/Label" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 100.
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
<div class="Code">{"IPv6AddressPolicyTable": [{"Label": &lt;integer-value&gt;}|null, ...]}</div>
<p>
The property "IPv6AddressPolicyTable[]/Label" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6AddressPolicyTable[]/Precedence"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The precedence value for this table entry as defined in RFC3484 section 2.1.</div>
</div>
<div id="EthernetNetworkInterface:IPv6AddressPolicyTable[]/Precedence" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 100.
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
<div class="Code">{"IPv6AddressPolicyTable": [{"Precedence": &lt;integer-value&gt;}|null, ...]}</div>
<p>
The property "IPv6AddressPolicyTable[]/Precedence" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6AddressPolicyTable[]/Prefix"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv6 Address Prefix for this table entry as defined in RFC3484 section 2.1.</div>
</div>
<div id="EthernetNetworkInterface:IPv6AddressPolicyTable[]/Prefix" class="ExternalDoc">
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
<div class="Code">{"IPv6AddressPolicyTable": [{"Prefix": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv6AddressPolicyTable[]/Prefix" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6Addresses[]/Address"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv6 Address.</div>
</div>
<div id="EthernetNetworkInterface:IPv6Addresses[]/Address" class="ExternalDoc">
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
"IPv6Addresses[]/AddressOrigin"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">How the address was determined.</div>
</div>
<div id="EthernetNetworkInterface:IPv6Addresses[]/AddressOrigin" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DHCP"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Static"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SLAAC"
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
"IPv6Addresses[]/AddressState"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The current state of this address as defined in RFC 4862.</div>
</div>
<div id="EthernetNetworkInterface:IPv6Addresses[]/AddressState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Preferred"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Deprecated"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Tentative"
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
"IPv6Addresses[]/PrefixLength"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv6 Address Prefix Length.</div>
</div>
<div id="EthernetNetworkInterface:IPv6Addresses[]/PrefixLength" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 128.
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
"IPv6DefaultGateway"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv6 default gateway address that is currently in use on this interface.</div>
</div>
<div id="EthernetNetworkInterface:IPv6DefaultGateway" class="ExternalDoc">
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
"IPv6StaticAddresses[]/Address"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">A valid IPv6 address.</div>
</div>
<div id="EthernetNetworkInterface:IPv6StaticAddresses[]/Address" class="ExternalDoc">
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
<div class="Code">{"IPv6StaticAddresses": [{"Address": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "IPv6StaticAddresses[]/Address" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"IPv6StaticAddresses[]/PrefixLength"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The Prefix Length of this IPv6 address.</div>
</div>
<div id="EthernetNetworkInterface:IPv6StaticAddresses[]/PrefixLength" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 128.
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
<div class="Code">{"IPv6StaticAddresses": [{"PrefixLength": &lt;integer-value&gt;}|null, ...]}</div>
<p>
The property "IPv6StaticAddresses[]/PrefixLength" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"LinkTechnology"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The link technology, such as Ethernet, for this NIC.</div>
</div>
<div id="EthernetNetworkInterface:LinkTechnology" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Ethernet"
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
"MacAddress"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The effective current MAC address. If the assignable MAC address is not supported, this is a read-only alias of FactoryMacAddress.</div>
</div>
<div id="EthernetNetworkInterface:MacAddress" class="ExternalDoc">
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
<div class="Code">{"MacAddress": "&lt;string-value&gt;"}</div>
<p>
The property "MacAddress" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"MaxIPv6StaticAddresses"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The maximum number of IPv6 static addresses that can be configured on this interface.</div>
</div>
<div id="EthernetNetworkInterface:MaxIPv6StaticAddresses" class="ExternalDoc">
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
"Oem/Hp/ConfigurationSettings"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The state of the currently displayed configuration settings.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/ConfigurationSettings" class="ExternalDoc">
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
"Oem/Hp/DHCPv4/Enabled"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether DHCPv4 is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/Enabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"Enabled": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/Enabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseDNSServers"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use DHCPv4-supplied DNS servers. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseDNSServers" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseDNSServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseDNSServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseDomainName"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use a DHCPv4-supplied domain name. Can only be enabled when DHCPv4 is also enabled; otherwis,e this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseDomainName" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseDomainName": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseDomainName" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseGateway"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use a DHCPv4-supplied gateway. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseGateway" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseGateway": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseGateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseNTPServers"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use DHCPv4-supplied NTP servers. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseNTPServers" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseNTPServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseNTPServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseStaticRoutes"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use DHCPv4-supplied static routes. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseStaticRoutes" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseStaticRoutes": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseStaticRoutes" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv4/UseWINSServers"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use DHCPv4-supplied WINS servers. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv4/UseWINSServers" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv4": {"UseWINSServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv4/UseWINSServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/StatefulModeEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether DHCPv6 Stateful mode is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/StatefulModeEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"StatefulModeEnabled": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/StatefulModeEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/StatelessModeEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether DHCPv6 Stateless mode is enabled. Always enabled by default whenever DHCPv6 Stateful mode is also enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/StatelessModeEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"StatelessModeEnabled": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/StatelessModeEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/UseDNSServers"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use DHCPv6-supplied DNS servers. Can only be enabled when DHCPv6 Stateless mode is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/UseDNSServers" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"UseDNSServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/UseDNSServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/UseDomainName"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use a DHCPv6-supplied domain name. Can only be enabled when DHCPv6 Stateless mode is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/UseDomainName" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"UseDomainName": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/UseDomainName" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/UseNTPServers"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use DHCPv6-supplied NTP servers. Can only be enabled when DHCPv6 Stateless mode is also enabled; otherwise, this property will be set to false and will be read-only.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/UseNTPServers" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"UseNTPServers": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/UseNTPServers" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DHCPv6/UseRapidCommit"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to use DHCPv6 rapid commit mode. Can only be enabled when DHCPv6 Stateful mode is also enabled; otherwise, this property will be set to false and will be read-only. Do not enable in networks where more than one DHCPv6 server is configured to provide address assignments.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DHCPv6/UseRapidCommit" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DHCPv6": {"UseRapidCommit": true}}}}</div>
<p>
The property "Oem/Hp/DHCPv6/UseRapidCommit" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/DomainName"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Domain name of the network to which this management processor belongs. This property can only be modified when the management processor is not configured to use a DHCP supplied domain name; otherwise this property is read-only indicating the value is provided by DHCP.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/DomainName" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"DomainName": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/DomainName" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/HostName"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The management processor host name.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/HostName" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"HostName": "&lt;string-value&gt;"}}}</div>
<p>
The property "Oem/Hp/HostName" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/DDNSRegistration"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether DDNS registration is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/DDNSRegistration" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv4": {"DDNSRegistration": true}}}}</div>
<p>
The property "Oem/Hp/IPv4/DDNSRegistration" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/StaticRoutes[]/Destination"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">An IPv4 static route destination. Only writeable when use of DHCPv4-supplied static routes is disabled; otherwise this property is read-only indicating the value is provided by DHCPv4.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/StaticRoutes[]/Destination" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv4": {"StaticRoutes": [{"Destination": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv4/StaticRoutes[]/Destination" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/StaticRoutes[]/Gateway"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">An IPv4 static route gateway. Only writeable when use of DHCPv4-supplied static routes is disabled; otherwise this property is read-only indicating the value is provided by DHCPv4.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/StaticRoutes[]/Gateway" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv4": {"StaticRoutes": [{"Gateway": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv4/StaticRoutes[]/Gateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/StaticRoutes[]/SubnetMask"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">An IPv4 static route subnet mask. Only writeable when use of DHCPv4-supplied static routes is disabled; otherwise this property is read-only indicating the value is provided by DHCPv4.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/StaticRoutes[]/SubnetMask" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv4": {"StaticRoutes": [{"SubnetMask": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv4/StaticRoutes[]/SubnetMask" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv4/WINSRegistration"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether WINS registration is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv4/WINSRegistration" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv4": {"WINSRegistration": true}}}}</div>
<p>
The property "Oem/Hp/IPv4/WINSRegistration" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/DDNSRegistration"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether IPv6 DDNS registration is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/DDNSRegistration" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv6": {"DDNSRegistration": true}}}}</div>
<p>
The property "Oem/Hp/IPv6/DDNSRegistration" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/SLAACEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether StateLess Address Auto-Configuration is enabled.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/SLAACEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv6": {"SLAACEnabled": true}}}}</div>
<p>
The property "Oem/Hp/IPv6/SLAACEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticDefaultGateway"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv6 static default gateway entry.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticDefaultGateway" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv6": {"StaticDefaultGateway": "&lt;string-value&gt;"}}}}</div>
<p>
The property "Oem/Hp/IPv6/StaticDefaultGateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticRoutes[]/Destination"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv6 static route destination address.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticRoutes[]/Destination" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv6": {"StaticRoutes": [{"Destination": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv6/StaticRoutes[]/Destination" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticRoutes[]/Gateway"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The IPv6 static route gateway.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticRoutes[]/Gateway" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"IPv6": {"StaticRoutes": [{"Gateway": "&lt;string-value&gt;"}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv6/StaticRoutes[]/Gateway" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticRoutes[]/PrefixLength"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The prefix length of the IPv6 static route destination address.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticRoutes[]/PrefixLength" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 128.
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
<div class="Code">{"Oem": {"Hp": {"IPv6": {"StaticRoutes": [{"PrefixLength": &lt;integer-value&gt;}|null, ...]}}}}</div>
<p>
The property "Oem/Hp/IPv6/StaticRoutes[]/PrefixLength" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/IPv6/StaticRoutes[]/Status"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Status of this static route entry.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/IPv6/StaticRoutes[]/Status" class="ExternalDoc">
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
"Pending"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Active"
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
</td>
</tr>
</table>
</div>
<h3 class="PropertyName">
"Oem/Hp/NICEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether this NIC is enabled or disabled. Enabling one NIC will disable the others. If no NIC is enabled, this management processor is not accessible over the network.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/NICEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"NICEnabled": true}}}</div>
<p>
The property "Oem/Hp/NICEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/NICSupportsIPv6"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Indicates whether or not this NIC can support the IPv6 protocol.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/NICSupportsIPv6" class="ExternalDoc">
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
"Oem/Hp/PingGatewayOnStartup"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether to ping the IPv4 gateway on startup.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/PingGatewayOnStartup" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"PingGatewayOnStartup": true}}}</div>
<p>
The property "Oem/Hp/PingGatewayOnStartup" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SharedNetworkPortOptions/NIC"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Selects the system NIC that is to be shared with this management processor.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/SharedNetworkPortOptions/NIC" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"LOM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"FlexibleLOM"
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
<div class="Code">{"Oem": {"Hp": {"SharedNetworkPortOptions": {"NIC": "FlexibleLOM"}}}}</div>
<p>
The property "Oem/Hp/SharedNetworkPortOptions/NIC" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SharedNetworkPortOptions/Port"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The network adapter port number that is used for sharing. This feature is only applicable on systems and network adapters that support it.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/SharedNetworkPortOptions/Port" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 2.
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
<div class="Code">{"Oem": {"Hp": {"SharedNetworkPortOptions": {"Port": &lt;integer-value&gt;}}}}</div>
<p>
The property "Oem/Hp/SharedNetworkPortOptions/Port" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/SupportsFlexibleLOM"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Indicates whether this system supports FlexibleLOM. Only applies to Shared Network Port.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/SupportsFlexibleLOM" class="ExternalDoc">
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
"Oem/Hp/SupportsLOM"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Indicates whether this system supports LOM. Only applies to Shared Network Port.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/SupportsLOM" class="ExternalDoc">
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
"Oem/Hp/VLANEnabled"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Determines whether VLAN is enabled. Only applies to Shared Network Port.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/VLANEnabled" class="ExternalDoc">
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
<div class="Code">{"Oem": {"Hp": {"VLANEnabled": true}}}</div>
<p>
The property "Oem/Hp/VLANEnabled" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"Oem/Hp/VLANId"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The VLAN ID/tag. Only applies to Shared Network Port.</div>
</div>
<div id="EthernetNetworkInterface:Oem/Hp/VLANId" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 1 to 4094.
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
<div class="Code">{"Oem": {"Hp": {"VLANId": &lt;integer-value&gt;}}}</div>
<p>
The property "Oem/Hp/VLANId" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SettingsResult/ETag"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">ETag of this resource after the settings have been applied.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/ETag" class="ExternalDoc">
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
"SettingsResult/Messages[]/Message"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Human-readable message.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Messages[]/Message" class="ExternalDoc">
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
"SettingsResult/Messages[]/MessageID"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Key for this message, which is used to look up the message in a message registry. The key is in the format &lt;registry&gt;.&lt;majorver&gt;.&lt;minorver&gt;:&lt;messagekey&gt;.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Messages[]/MessageID" class="ExternalDoc">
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
"SettingsResult/Messages[]/Resolution"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Instructions for resolving the issue that caused the error.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Messages[]/Resolution" class="ExternalDoc">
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
"SettingsResult/Messages[]/Severity"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">This is the severity of the errors.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Messages[]/Severity" class="ExternalDoc">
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
"SettingsResult/Operation"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Details about the results of applying the settings.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Operation" class="ExternalDoc">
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
"SettingsResult/Time"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Time at which the settings were applied.</div>
</div>
<div id="EthernetNetworkInterface:SettingsResult/Time" class="ExternalDoc">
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
"SpeedMbps"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The link speed of the Ethernet interface. If Autosense is enabled, this property cannot be modified. This property can only be modified on a dedicated network port. It cannot be modified for blade servers.</div>
</div>
<div id="EthernetNetworkInterface:SpeedMbps" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"SpeedMbps": &lt;integer-value&gt;}</div>
<p>
The property "SpeedMbps" on resource type <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a> may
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
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Indicates the health state of this resource without considering its dependent resources.</div>
</div>
<div id="EthernetNetworkInterface:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Indicates the overall health state of this resource and its dependent resources.</div>
</div>
<div id="EthernetNetworkInterface:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.</div>
</div>
<div id="EthernetNetworkInterface:Status/State" class="ExternalDoc">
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
"UEFIDevicePath"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The UEFI device path for this NIC.</div>
</div>
<div id="EthernetNetworkInterface:UEFIDevicePath" class="ExternalDoc">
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
"VLANEnable"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">Indicates if VLANs are enabled. If this NIC supports more than one VLAN, this property will not be present and the client should look for VLANs collection in the link section of this resource.</div>
</div>
<div id="EthernetNetworkInterface:VLANEnable" class="ExternalDoc">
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
"VLANId"
</h3>
<div>
<p>
This property is a member of <a href="#EthernetNetworkInterface">EthernetNetworkInterface</a></p>
<div class="PropertyDescription">The VLAN identifier for this NIC. The VLANId is only present when the VLANEnable is used and when the NIC supports only a single VLAN.</div>
</div>
<div id="EthernetNetworkInterface:VLANId" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 4095.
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

<h2 class="ResourceTypeName" id="EventService">
"EventService" Resource Type
</h2>

<h4>
Resource Instances
</h4>

<p class="TypeInstanceLink">
<a href="#/rest/v1/EventService">/rest/v1/EventService</a>
</p>

<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>

<p>This is the schema definition for the Event Service. It represents the properties for the service itself and has links to the actual list of subscriptions.</p>

<div id="EventService" class="ExternalDoc">
<!-- tag1 -->
</div>

<p>
"EventService" defines the following properties:
</p>

<h3 class="PropertyName">
"DeliveryRetryAttempts"
</h3>

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This is the number of attempts an event posting is retried before the subscription is terminated.</div>
</div>

<div id="EventService:DeliveryRetryAttempts" class="ExternalDoc">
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
"DeliveryRetryIntervalInSeconds"
</h3>

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This represents the number of seconds between retry attempts for sending any given Event</div>
</div>

<div id="EventService:DeliveryRetryIntervalInSeconds" class="ExternalDoc">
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
"DeliveryRetryIntervalSeconds"
</h3>

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This represents the number of seconds between retry attempts for sending any given Event</div>
</div>

<div id="EventService:DeliveryRetryIntervalSeconds" class="ExternalDoc">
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
"Oem/Hp/RequestedMaxEventsToQueueDefault"
</h3>

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This represents the default number of events the service should queue.</div>
</div>

<div id="EventService:Oem/Hp/RequestedMaxEventsToQueueDefault" class="ExternalDoc">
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
"Oem/Hp/RetireOldEventInMinutesDefault"
</h3>

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This represents the default number of minutes until an event is expired.</div>
</div>

<div id="EventService:Oem/Hp/RetireOldEventInMinutesDefault" class="ExternalDoc">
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
</td>
</tr>
</table>
</div>

<h3 class="PropertyName">
"Oem/Hp/TTLCountDefault"
</h3>

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">The default number of TTLUnits until this listener destination subscription expires. It may be renewed prior to expire to reset the Time to Live counter. The value 999999 is reserved to mean a perpetual subscription.</div>
</div>

<div id="EventService:Oem/Hp/TTLCountDefault" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 999999.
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
"Oem/Hp/TTLUnitsDefault"
</h3>

<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">The default time unit used to measure the subscription time of this listener destination. This is the units for TTLCount and is used to express the subscription lifetime of the listener destination.</div>
</div>

<div id="EventService:Oem/Hp/TTLUnitsDefault" class="ExternalDoc">
<!-- tag3 -->
</div>

<p></p>

<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"seconds"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"minutes"
</td><td class="EnumDescription"><!-- tag4 --></td></tr><tr><td class="EnumValue">
"days"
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
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="EventService:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="EventService:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="EventService:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="EventService:Status/State" class="ExternalDoc">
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
"SubscriptionRemovalAction"
</h3>
<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This property indicates what the service will do to an event subscription after the number of delivery retry attempts has been exhausted.</div>
</div>
<div id="EventService:SubscriptionRemovalAction" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Remove"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disable"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Ignore"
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
"SubscriptionRemovalTimeIntervalInMinutes"
</h3>
<div>
<p>
This property is a member of <a href="#EventService">EventService</a></p>
<div class="PropertyDescription">This is the minimum amount of time after the failed events that the service will wait before doing the SubscriptionRemovalAction.</div>
</div>
<div id="EventService:SubscriptionRemovalTimeIntervalInMinutes" class="ExternalDoc">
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
<h3 id="EventService:SubmitTestEvent" class="PropertyName">
POST Action "SubmitTestEvent"
</h3>
<div class="PropertyDescription"/>
<div id="EventService:SubmitTestEvent" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="EventService:SubmitTestEvent">
<p class="style1">
Causes iLO 4 to submit a test event to any subscribed event recievers.
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><h4 class="PropertyName">
Parameter "EventType"
</h4>
<p>
"EventType" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"StatusChange"
</td>
</tr>
<tr>
<td class="EnumValue">
"ResourceUpdated"
</td>
</tr>
<tr>
<td class="EnumValue">
"ResourceAdded"
</td>
</tr>
<tr>
<td class="EnumValue">
"ResourceRemoved"
</td>
</tr>
<tr>
<td class="EnumValue">
"Alert"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "EventID"
</h4>
<p>
"EventID" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "EventTimestamp"
</h4>
<p>
"EventTimestamp" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;date-time&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "Severity"
</h4>
<p>
"Severity" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"OK"
</td>
</tr>
<tr>
<td class="EnumValue">
"Warning"
</td>
</tr>
<tr>
<td class="EnumValue">
"Critical"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "Message"
</h4>
<p>
"Message" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "MessageID"
</h4>
<p>
"MessageID" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
"&lt;string&gt;"
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "MessageArgs"
</h4>
<p>
"MessageArgs" must be one of the following value(s):
</p>
<table>
<tr>
<td class="EnumValue">
An array of string values
</td>
</tr>
</table>
<h4 class="PropertyName">
Parameter "OriginOfCondition"
</h4>
<p>
"OriginOfCondition" must be one of the following value(s):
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
"Action": "SubmitTestEvent", 
"EventType": "StatusChange", 
"EventID": "&lt;string&gt;", 
"EventTimestamp": "&lt;date-time&gt;", 
"Severity": "OK", 
"Message": "&lt;string&gt;", 
"MessageID": "&lt;string&gt;", 
"MessageArgs": [&lt;"string"&gt;], 
"OriginOfCondition": "&lt;string&gt;"}
</div>
<h2 class="ResourceTypeName" id="ExtendedInfo">
"ExtendedInfo" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>This is the schema definition for the Extended Error. Extended errors can be returned in the body of operation responses. They augment the HTTP error codes with more meaningful information about why the error occurred.</p>
<div id="ExtendedInfo" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"ExtendedInfo" defines the following properties:
</p>
<h3 class="PropertyName">
"Messages[]/Message"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The human readable message, if provided.</div>
</div>
<div id="ExtendedInfo:Messages[]/Message" class="ExternalDoc">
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
"Messages[]/MessageID"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The key for this message that can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:Messages[]/MessageID" class="ExternalDoc">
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
"Messages[]/MessageId"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The key for this message that can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:Messages[]/MessageId" class="ExternalDoc">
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
"Messages[]/Resolution"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">Provides suggestions for how to resolve the situation that caused the error.</div>
</div>
<div id="ExtendedInfo:Messages[]/Resolution" class="ExternalDoc">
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
"Messages[]/Severity"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The severity of the errors.</div>
</div>
<div id="ExtendedInfo:Messages[]/Severity" class="ExternalDoc">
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
"error/@Message.ExtendedInfo[]/Message"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The human readable message, if provided.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/Message" class="ExternalDoc">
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
"error/@Message.ExtendedInfo[]/MessageID"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The key for this message that can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/MessageID" class="ExternalDoc">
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
"error/@Message.ExtendedInfo[]/MessageId"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The key for this message that can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/MessageId" class="ExternalDoc">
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
"error/@Message.ExtendedInfo[]/Resolution"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">Provides suggestions for how to resolve the situation that caused the error.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/Resolution" class="ExternalDoc">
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
"error/@Message.ExtendedInfo[]/Severity"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">The severity of the errors.</div>
</div>
<div id="ExtendedInfo:error/@Message.ExtendedInfo[]/Severity" class="ExternalDoc">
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
"error/code"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">This is the key for this message which can be used to look up the message in a message registry.</div>
</div>
<div id="ExtendedInfo:error/code" class="ExternalDoc">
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
"error/message"
</h3>
<div>
<p>
This property is a member of <a href="#ExtendedInfo">ExtendedInfo</a></p>
<div class="PropertyDescription">This is the human readable message, if provided.</div>
</div>
<div id="ExtendedInfo:error/message" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="FwSwVersionInventory">
"FwSwVersionInventory" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/FirmwareInventory">/rest/v1/Systems/{item}/FirmwareInventory</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="FwSwVersionInventory" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="FwSwVersionInventory">
The FwSwVersionInventory resource publishes an inventory of current firmware versions on a specific ComputerSystem.&#160; The list of firmware items will vary by server model and configuration, but some common items include:<br/>
<ul>
<li>SystemRomActive:&#160; The currently active BIOS image</li>
<li>SystemRomBackup:&#160; The backup BIOS image</li>
<li>SystemBMC:&#160; The iLO 4 firmware version</li>
<li>&lt;PCI-ID&gt;:&#160; PCI Devices are represented by PCI vendor/device/sub-vendor/sub-device ID (e.g. "14e416a2103c22fa" for HP FlexFabric 10Gb 2-port 536FLB Adapter)</li>
</ul>
The "Name" property contains the user-readable firmware item name.
&#160;
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p>
"FwSwVersionInventory" defines the following properties:
</p>
<h3 class="PropertyName">
"Current/{FirmwareItem}[]/0/AuthenticationRequired"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">Determines if the item requires authentication to update.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/AuthenticationRequired" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/ImageSizeBytes"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The size of the item's firmware image in bytes.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/ImageSizeBytes" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/InUse"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">Determines if the item is in use.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/InUse" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/Key"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The family-specific key of the firmware item used for correlation to a component database.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/Key" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/Location"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The location of the item.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/Location" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/ResetRequired"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">An update of this item requires a device reset to become active.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/ResetRequired" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/UEFIDevicePaths"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The UEFI Device Path of the item.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/UEFIDevicePaths" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Array</div>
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
"Current/{FirmwareItem}[]/0/UEFIImage"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">Determines if the item uses a UEFI firmware image.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/UEFIImage" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/Updateable"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">Determines if the item is updatable.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/Updateable" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/Version"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">A version number used for greater-than, less-than, equality comparison.</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/Version" class="ExternalDoc">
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
"Current/{FirmwareItem}[]/0/VersionString"
</h3>
<div>
<p>
This property is a member of <a href="#FwSwVersionInventory">FwSwVersionInventory</a></p>
<div class="PropertyDescription">The user-displayable version of the firmware item in string format</div>
</div>
<div id="FwSwVersionInventory:Current/{FirmwareItem}[]/0/VersionString" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HPPowerMeter">
"HPPowerMeter" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis/{item}/Power/FastPowerMeter">/rest/v1/Chassis/{item}/Power/FastPowerMeter</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Chassis/{item}/Power/PowerMeter">/rest/v1/Chassis/{item}/Power/PowerMeter</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HPPowerMeter" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HPPowerMeter" defines the following properties:
</p>
<h3 class="PropertyName">
"Average"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Average power across all samples, over the last 24 hours.</div>
</div>
<div id="HPPowerMeter:Average" class="ExternalDoc">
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
"Maximum"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Maximum power across all samples, taken from the 24 hour history.</div>
</div>
<div id="HPPowerMeter:Maximum" class="ExternalDoc">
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
"Minimum"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Minimum power across all samples, taken from the 24 hour history.</div>
</div>
<div id="HPPowerMeter:Minimum" class="ExternalDoc">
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
"PowerDetail[]/AmbTemp"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Ambient temperature, in degrees Celsius.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/AmbTemp" class="ExternalDoc">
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
"PowerDetail[]/Average"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Average power over the sample time.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Average" class="ExternalDoc">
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
"PowerDetail[]/Cap"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Overall power cap for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Cap" class="ExternalDoc">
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
"PowerDetail[]/CpuAvgFreq"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU average frequency of the power supply.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuAvgFreq" class="ExternalDoc">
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
"PowerDetail[]/CpuCapLim"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU cap limit for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuCapLim" class="ExternalDoc">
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
"PowerDetail[]/CpuMax"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU maximum power consumed by the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuMax" class="ExternalDoc">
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
"PowerDetail[]/CpuPwrSavLim"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU power-saving limit for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuPwrSavLim" class="ExternalDoc">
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
"PowerDetail[]/CpuUtil"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">CPU power utilization.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/CpuUtil" class="ExternalDoc">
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
"PowerDetail[]/Minimum"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Minimum power over the sample time.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Minimum" class="ExternalDoc">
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
"PowerDetail[]/Peak"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Peak power over the sample time.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Peak" class="ExternalDoc">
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
"PowerDetail[]/PrMode"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Power regulator mode, which can be OS Control, Static High, Static Low or Dynamic.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/PrMode" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"dyn"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"min"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"max"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"osc"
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
"PowerDetail[]/PunCap"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Punitive cap for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/PunCap" class="ExternalDoc">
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
"PowerDetail[]/Time"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Time at which the power detail was captured.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/Time" class="ExternalDoc">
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
"PowerDetail[]/UnachCap"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Unachievable cap for the power meter.</div>
</div>
<div id="HPPowerMeter:PowerDetail[]/UnachCap" class="ExternalDoc">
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
"Samples"
</h3>
<div>
<p>
This property is a member of <a href="#HPPowerMeter">HPPowerMeter</a></p>
<div class="PropertyDescription">Number of samples in the array.</div>
</div>
<div id="HPPowerMeter:Samples" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HpBaseConfigs">
"HpBaseConfigs" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/BaseConfigs">/rest/v1/Systems/{item}/Bios/BaseConfigs</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs">/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs">/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpBaseConfigs" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpBaseConfigs" defines the following properties:
</p>
<h3 class="PropertyName">
"Capabilities/BaseConfig"
</h3>
<div>
<p>
This property is a member of <a href="#HpBaseConfigs">HpBaseConfigs</a></p>
<div class="PropertyDescription">True if the provider supports PUT/PATCH of the named BaseConfig.</div>
</div>
<div id="HpBaseConfigs:Capabilities/BaseConfig" class="ExternalDoc">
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
"Capabilities/BaseConfigs"
</h3>
<div>
<p>
This property is a member of <a href="#HpBaseConfigs">HpBaseConfigs</a></p>
<div class="PropertyDescription">True if the provider supports PUT/PATCH of the named BaseConfigs.</div>
</div>
<div id="HpBaseConfigs:Capabilities/BaseConfigs" class="ExternalDoc">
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
<div></div>
<h2 class="ResourceTypeName" id="HpBios">
"HpBios" Resource Type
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
<p></p>
<div id="HpBios" class="ExternalDoc"><!-- tag1 --><div class="Annotation" id="HpBios">
<p>
BIOS configuration settings vary with the server model and firmware version. The
per-server settings are described with <a href="#HpBios Attributes">HpBios Attributes</a>.
A GET of the BIOS settings will include a combination of properties from "HpBios"
and "HpBios Attributes".
</p>
<p>
For the modifiyable settings resource, you may PATCH or PUT the property "BaseConfig"
with the value "default" to cause the BIOS to revert to default settings on the
next reboot. The BIOS will revert to default settings and override them with any
other properties specified in the request payload. For example:
</p>
<div class="Code">
PUT {"BaseConfig": "default", "Slot3NicBoot7": "PxeBoot"}
</div>
<p>
To cause the BIOS to revert to defaults and also set Slot 3 NIC to boot to PXE.
</p>
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><p>
"HpBios" defines the following properties:
</p>
<h3 class="PropertyName">
"AutoPowerOn"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This defines whether the system will automatically power on when power is applied.</div>
</div>
<div id="HpBios:AutoPowerOn" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AlwaysPowerOn"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AlwaysPowerOff"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"RestoreLastState"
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
<div class="Code">{"AutoPowerOn": "AlwaysPowerOff"}</div>
<p>
The property "AutoPowerOn" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PowerOnDelay"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This defines how long the system waits to power on after AC power is applied. Will be null if AutoPowerOn is set to AlwaysPowerOff.</div>
</div>
<div id="HpBios:PowerOnDelay" class="ExternalDoc">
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
"Random"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"15Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"30Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"45Sec"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"60Sec"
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
<div class="Code">{"PowerOnDelay": "30Sec"}</div>
<p>
The property "PowerOnDelay" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PowerRegulator"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">HP Power Regulator mode.</div>
</div>
<div id="HpBios:PowerRegulator" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DynamicPowerSavings"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"StaticLowPower"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"StaticHighPerf"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OsControl"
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
<div class="Code">{"PowerRegulator": "StaticHighPerf"}</div>
<p>
The property "PowerRegulator" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SwapROM"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">If true, ROM Selection will change from Current to Backup on next boot.</div>
</div>
<div id="HpBios:SwapROM" class="ExternalDoc">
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
<div class="Code">{"SwapROM": true}</div>
<p>
The property "SwapROM" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"TpmOpromMeasuring"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This allows enabling/disabling of TPM Option ROM Measurement.</div>
</div>
<div id="HpBios:TpmOpromMeasuring" class="ExternalDoc">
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
<div class="Code">{"TpmOpromMeasuring": "Enabled"}</div>
<p>
The property "TpmOpromMeasuring" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"TpmState"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This indicates the current TPM state.</div>
</div>
<div id="HpBios:TpmState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NotPresent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentDisabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentEnabled"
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
<div class="Code">{"TpmState": "PresentDisabled"}</div>
<p>
The property "TpmState" on resource type <a href="#HpBios">HpBios</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h2 class="ResourceTypeName" id="HpBios">
"HpBios" Resource Type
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
<p></p>
<div id="HpBios" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpBios" defines the following properties:
</p>
<h3 class="PropertyName">
"AttributeRegistry"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>
<div id="HpBios:AttributeRegistry" class="ExternalDoc">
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
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">ETag of this resource after the settings have been applied.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/ETag" class="ExternalDoc">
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
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Human-readable message.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/Message" class="ExternalDoc">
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
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Key for this message, which is used to look up the message in a message registry. The key is in the format &lt;registry&gt;.&lt;majorver&gt;.&lt;minorver&gt;:&lt;messagekey&gt;.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/MessageID" class="ExternalDoc">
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
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Instructions for resolving the issue that caused the error.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/Resolution" class="ExternalDoc">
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
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">This is the severity of the errors.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Messages[]/Severity" class="ExternalDoc">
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
"SettingsResult/definitions/SettingsResult/Operation"
</h3>
<div>
<p>
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Details about the results of applying the settings.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Operation" class="ExternalDoc">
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
This property is a member of <a href="#HpBios">HpBios</a></p>
<div class="PropertyDescription">Time at which the settings were applied.</div>
</div>
<div id="HpBios:SettingsResult/definitions/SettingsResult/Time" class="ExternalDoc">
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
"DcuStreamPrefetcher"</p>
<pre><code> : DCU Stream Prefetcher&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>

<p><p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable the System BIOS to control processor performance and power states depending on the processor workload. You can set the response time for switching between power states. 
- The Fast setting is optimal for most workloads where low latency response to an increase in processor demand is a requirement. 
- The Slow setting is optimal for workloads where a longer latency response to an increase in processing demand is an acceptable trade-off for reduced power consumption. Selecting this option can have a negative effect on performance, depending on the workload.</div>
</div>
<div id="HpBios Attributes:DynamicPowerResponse" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Fast"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Fast&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Slow"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Slow&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"EmbNicEnable"</p>
<pre><code> : Embedded NIC&lt;/h3&gt;
</code></pre>
<p><div>
<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When configured for Auto mode, the external video connection to the embedded video controller is automatically disabled to save power when a monitor is not attached. It is automatically enabled when a monitor is attached, including when the server is operating. When configured for Always Disabled, the external video connection to the embedded video controller is disabled and a monitor connected to this port does not display except during system boot. This can be used for security reasons. When configured for Always Enabled, the external video connection to the embedded video controller is always enabled. This option is only required if a monitor is attached with a monitor detection that does not function properly (making AUTO mode not work properly). Note: This option does not affect Integrated Remote Console video. Also, if you press F9 or F11 during system boot, the configured video connector behavior is overridden and the video console remains enabled. This lets you reconfigure the Embedded Video Connection option even if the video is disabled.</div>
</div>

<div id="HpBios Attributes:EmbVideoConnection" class="ExternalDoc">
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
"AlwaysDisabled"
</td><td class="EnumDescription"><!-- tag4 -->Always Disabled</td></tr><tr><td class="EnumValue">
"AlwaysEnabled"
</td><td class="EnumDescription"><!-- tag4 -->Always Enabled</td></tr></table></div>

</div>

<div>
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
"EmbeddedDiagnostics"

: Embedded Diagnostics</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable or disable Embedded Diagnostics functionality. If disabled, you cannot launch Embedded Diagnostics. Enable this option to use the Embedded Diagnostics functionality.</div>
</div>

<div id="HpBios Attributes:EmbeddedDiagnostics" class="ExternalDoc">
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
</div></p>

<h3 class="PropertyName">
"EmbeddedSerialPort"

: Embedded Serial Port</h3>

<div>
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
String containing one of the following supported values:

<table><tr><td class="EnumValue">
"Com1Irq4"
</td><td class="EnumDescription"><!-- tag4 -->COM 1; IRQ4; I/O: 3F8h-3FFh</td></tr><tr><td class="EnumValue">
"Com2Irq3"
</td><td class="EnumDescription"><!-- tag4 -->COM 2; IRQ3; I/O: 2F8h-2FFh</td></tr><tr><td class="EnumValue">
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
"EraseUserDefaults"</p>
<pre><code> : Erase User Defaults&lt;/h3&gt;
</code></pre>
<p><div>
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
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"No"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No, Cancel&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Yes"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Yes, erase the current settings.&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"FlexLom1Enable"</p>
<pre><code> : Embedded FlexibleLOM 1&lt;/h3&gt;
</code></pre>
<p><div>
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
"HwPrefetcher"

: HW Prefetcher</h3>

<div>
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
</div>
<div>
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
"Ipv4SecondaryDNS"</p>
<pre><code> : IPv4 Secondary DNS&lt;/h3&gt;
</code></pre>
<p><div>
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
"Ipv4SubnetMask"</p>
<pre><code> : IPv4 Subnet Mask&lt;/h3&gt;
</code></pre>
<p><div>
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
"Ipv6Duid"</p>
<pre><code> : IPv6 DHCP Unique Identifier&lt;/h3&gt;
</code></pre>
<p><div>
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
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Auto"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Auto&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DuidLlt"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;DUID-LLT&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"NicBoot4"</p>
<pre><code> : Embedded NIC 4 Boot&lt;/h3&gt;
</code></pre>
<p><div>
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
</div>
<h3 class="PropertyName">
"NvdmAcpi"</p>
<pre><code> : HPE NVDIMM-N ACPI Objects&lt;/h3&gt;
</code></pre>
<p><div>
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
</div>
<h3 class="PropertyName">
"QpiBandwidthOpt"</p>
<pre><code> : QPI Bandwidth Optimization (RTID)&lt;/h3&gt;
</code></pre>
<p><div>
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
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Balanced"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Balanced&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OptimizedForIo"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Optimized for I/O (Alternate RTID)&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
</div>
<h3 class="PropertyName">
"SanitizeProc1Dimm8"</p>
<pre><code> : Sanitize/Erase Processor 1 DIMM 8&lt;/h3&gt;
</code></pre>
<p><div>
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
</div>
<h3 class="PropertyName">
"Slot1NicBoot5"</p>
<pre><code> : Slot 1 NIC Port 5 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot1NicBoot5" class="ExternalDoc">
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
"Slot1NicBoot6"</p>
<pre><code> : Slot 1 NIC Port 6 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot1NicBoot6" class="ExternalDoc">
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
"Slot1NicBoot7"</p>
<pre><code> : Slot 1 NIC Port 7 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot1NicBoot7" class="ExternalDoc">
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
"Slot1NicBoot8"</p>
<pre><code> : Slot 1 NIC Port 8 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot1NicBoot8" class="ExternalDoc">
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
"Slot1StorageBoot"</p>
<pre><code> : PCIe Slot 1&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.</div>
</div>
<div id="HpBios Attributes:Slot1StorageBoot" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AllTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot All Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ThreeTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot Limit to 3 Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot No Targets&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"Slot2NicBoot1"</p>
<pre><code> : Slot 2 NIC Port 1 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot2NicBoot1" class="ExternalDoc">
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
"Slot2NicBoot2"</p>
<pre><code> : Slot 2 NIC Port 2 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot2NicBoot2" class="ExternalDoc">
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
"Slot2NicBoot3"</p>
<pre><code> : Slot 2 NIC Port 3 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot2NicBoot3" class="ExternalDoc">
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
"Slot2NicBoot4"</p>
<pre><code> : Slot 2 NIC Port 4 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot2NicBoot4" class="ExternalDoc">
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
"Slot2NicBoot5"</p>
<pre><code> : Slot 2 NIC Port 5 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot2NicBoot5" class="ExternalDoc">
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
"Slot2NicBoot6"</p>
<pre><code> : Slot 2 NIC Port 6 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot2NicBoot6" class="ExternalDoc">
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
"Slot2NicBoot7"</p>
<pre><code> : Slot 2 NIC Port 7 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot2NicBoot7" class="ExternalDoc">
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
"Slot2NicBoot8"</p>
<pre><code> : Slot 2 NIC Port 8 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot2NicBoot8" class="ExternalDoc">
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
"Slot2StorageBoot"</p>
<pre><code> : PCIe Slot 2&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.</div>
</div>
<div id="HpBios Attributes:Slot2StorageBoot" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AllTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot All Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ThreeTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot Limit to 3 Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot No Targets&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"Slot3NicBoot1"</p>
<pre><code> : Slot 3 NIC Port 1 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot3NicBoot1" class="ExternalDoc">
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
"Slot3NicBoot2"</p>
<pre><code> : Slot 3 NIC Port 2 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot3NicBoot2" class="ExternalDoc">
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

<h3 class="PropertyName">
"Slot3NicBoot3"

: Slot 3 NIC Port 3 Boot</h3>

<div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>

<div id="HpBios Attributes:Slot3NicBoot3" class="ExternalDoc">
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
"Slot3NicBoot4"</p>
<pre><code> : Slot 3 NIC Port 4 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot3NicBoot4" class="ExternalDoc">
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
"Slot3NicBoot5"</p>
<pre><code> : Slot 3 NIC Port 5 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot3NicBoot5" class="ExternalDoc">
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
"Slot3NicBoot6"</p>
<pre><code> : Slot 3 NIC Port 6 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot3NicBoot6" class="ExternalDoc">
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
"Slot3NicBoot7"</p>
<pre><code> : Slot 3 NIC Port 7 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot3NicBoot7" class="ExternalDoc">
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
"Slot3NicBoot8"</p>
<pre><code> : Slot 3 NIC Port 8 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot3NicBoot8" class="ExternalDoc">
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
"Slot3StorageBoot"</p>
<pre><code> : PCIe Slot 3&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.</div>
</div>
<div id="HpBios Attributes:Slot3StorageBoot" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AllTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot All Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ThreeTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot Limit to 3 Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot No Targets&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"Slot4NicBoot1"</p>
<pre><code> : Slot 4 NIC Port 1 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot4NicBoot1" class="ExternalDoc">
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
"Slot4NicBoot2"</p>
<pre><code> : Slot 4 NIC Port 2 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot4NicBoot2" class="ExternalDoc">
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
"Slot4NicBoot3"</p>
<pre><code> : Slot 4 NIC Port 3 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot4NicBoot3" class="ExternalDoc">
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
"Slot4NicBoot4"</p>
<pre><code> : Slot 4 NIC Port 4 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot4NicBoot4" class="ExternalDoc">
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
"Slot4NicBoot5"</p>
<pre><code> : Slot 4 NIC Port 5 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot4NicBoot5" class="ExternalDoc">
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
"Slot4NicBoot6"</p>
<pre><code> : Slot 4 NIC Port 6 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot4NicBoot6" class="ExternalDoc">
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
"Slot4NicBoot7"</p>
<pre><code> : Slot 4 NIC Port 7 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot4NicBoot7" class="ExternalDoc">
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
"Slot4NicBoot8"</p>
<pre><code> : Slot 4 NIC Port 8 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot4NicBoot8" class="ExternalDoc">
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
"Slot4StorageBoot"</p>
<pre><code> : PCIe Slot 4&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.</div>
</div>
<div id="HpBios Attributes:Slot4StorageBoot" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AllTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot All Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ThreeTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot Limit to 3 Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot No Targets&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"Slot5NicBoot1"</p>
<pre><code> : Slot 5 NIC Port 1 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot5NicBoot1" class="ExternalDoc">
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
"Slot5NicBoot2"</p>
<pre><code> : Slot 5 NIC Port 2 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot5NicBoot2" class="ExternalDoc">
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
"Slot5NicBoot3"</p>
<pre><code> : Slot 5 NIC Port 3 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot5NicBoot3" class="ExternalDoc">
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
"Slot5NicBoot4"</p>
<pre><code> : Slot 5 NIC Port 4 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot5NicBoot4" class="ExternalDoc">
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
"Slot5NicBoot5"</p>
<pre><code> : Slot 5 NIC Port 5 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot5NicBoot5" class="ExternalDoc">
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
"Slot5NicBoot6"</p>
<pre><code> : Slot 5 NIC Port 6 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot5NicBoot6" class="ExternalDoc">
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
"Slot5NicBoot7"</p>
<pre><code> : Slot 5 NIC Port 7 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot5NicBoot7" class="ExternalDoc">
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
"Slot5NicBoot8"</p>
<pre><code> : Slot 5 NIC Port 8 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot5NicBoot8" class="ExternalDoc">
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
"Slot5StorageBoot"</p>
<pre><code> : PCIe Slot 5&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.</div>
</div>
<div id="HpBios Attributes:Slot5StorageBoot" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AllTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot All Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ThreeTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot Limit to 3 Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot No Targets&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"Slot6NicBoot1"</p>
<pre><code> : Slot 6 NIC Port 1 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot6NicBoot1" class="ExternalDoc">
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
"Slot6NicBoot2"</p>
<pre><code> : Slot 6 NIC Port 2 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot6NicBoot2" class="ExternalDoc">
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
"Slot6NicBoot3"</p>
<pre><code> : Slot 6 NIC Port 3 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot6NicBoot3" class="ExternalDoc">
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
"Slot6NicBoot4"</p>
<pre><code> : Slot 6 NIC Port 4 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot6NicBoot4" class="ExternalDoc">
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
"Slot6NicBoot5"</p>
<pre><code> : Slot 6 NIC Port 5 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot6NicBoot5" class="ExternalDoc">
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
"Slot6NicBoot6"</p>
<pre><code> : Slot 6 NIC Port 6 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot6NicBoot6" class="ExternalDoc">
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
"Slot6NicBoot7"</p>
<pre><code> : Slot 6 NIC Port 7 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot6NicBoot7" class="ExternalDoc">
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
"Slot6NicBoot8"</p>
<pre><code> : Slot 6 NIC Port 8 Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Slot6NicBoot8" class="ExternalDoc">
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
"Slot6StorageBoot"</p>
<pre><code> : PCIe Slot 6&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.</div>
</div>
<div id="HpBios Attributes:Slot6StorageBoot" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AllTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot All Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ThreeTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot Limit to 3 Targets&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoTargets"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Boot No Targets&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"Sriov"</p>
<pre><code> : SR-IOV&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">If enabled, SR-IOV support enables a hypervisor to create virtual instances of a PCI-express device, potentially increasing performance. If enabled, the BIOS allocates additional resources to PCI-express devices. You can leave this option set to enabled even if you are not using a hypervisor.</div>
</div>
<div id="HpBios Attributes:Sriov" class="ExternalDoc">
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
"ThermalConfig"</p>
<pre><code> : Thermal Configuration&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to select the fan cooling solution for the system. Optimal Cooling provides the most efficient solution by configuring fan speeds to the minimum required speedto provide adequate cooling. Increased Cooling runs fans at higher speeds to provide additional cooling. Select Increased Cooling when third-party storage controllers are cabled to the embedded hard drive cage, or if the system is experiencing thermal issues that cannot be resolved. Maximum cooling provides the maximum cooling available on this platform.</div>
</div>
<div id="HpBios Attributes:ThermalConfig" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OptimalCooling"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Optimal Cooling&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IncreasedCooling"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Increased Cooling&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"MaxCooling"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Maximum Cooling&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"ThermalShutdown"</p>
<pre><code> : Thermal Shutdown&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to control the reaction of the system to caution level thermal events. When disabled, the System Management Firmware ignores thermal events and the system immediately powers off in data-destructive situations.</div>
</div>
<div id="HpBios Attributes:ThermalShutdown" class="ExternalDoc">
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
"TimeFormat"</p>
<pre><code> : Time Format&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">This option controls how the system time is stored in the hardware Real Time Clock (RTC). When configured to 'Coordinated Universal Time (UTC)' (default) the local time is calculated from the associated time zone value. When configured to 'Local Time' the time is stored directly as local time and the time zone option does not have meaning. Setting this option to 'Local Time' works around an issue when using Microsoft Windows operating systems in Legacy Boot Mode where the time is set incorrectly.</div>
</div>
<div id="HpBios Attributes:TimeFormat" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Utc"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Coordinated Universal Time (UTC)&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Local"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Local Time&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"TimeZone"</p>
<pre><code> : Time Zone&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">This option displays the current time zone setting for the system.</div>
</div>
<div id="HpBios Attributes:TimeZone" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM12"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-12:00, International Date Line West&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM11"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-11:00, Midway Island, Samoa&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM10"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-10:00, Hawaii&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM9"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-09:00, Alaska&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM8"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-08:00, Pacific Time(US &amp;amp; Canada)&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM7"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-07:00, Mountain Time (US &amp;amp; Canada)&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM6"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-06:00, Central America, Central Time(US &amp;amp; Canada)&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM5"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-05:00, Eastern Time(US &amp;amp; Canada)&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM430"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-04:30, Caracas&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-04:00, Atlantic Time(Canada), Caracas, Santiago&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM330"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-03:30, Newfoundland&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-03:00, Brasilia, Buenos Aires, Georgetown, Greenland&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-02:00, Mid-Atlantic&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcM1"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-01:00, Azores, Cape Verde Is.&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Utc0"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC-00:00, Greenwich Mean Time, Dublin, London&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP1"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+01:00, Amsterdam, Berlin, Rome, Paris, West Central Africa&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+02:00, Athens, Istanbul, Cairo, Jerusalem&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+03:00, Baghdad, Kuwait, Riyadh, Moscow, Nairobi&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP330"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+03:30, Tehran&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+04:00, Abu Dhabi, Muscat, Baku, Tbilisi, Yerevan&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP430"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+04:30, Kabul&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP5"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+05:00, Ekaterinburg, Islamabad, Karachi, Tashkent&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP530"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+05:30, Chennai, Kolkata, Mumbai, New Delhi&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP545"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+05:45, Kathmandu&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP6"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+06:00, Almaty, Novosibirsk, Astana, Dhaka&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP630"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+06:30, Rangoon&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP7"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+07:00, Bangkok, Hanio, Jakarta, Krasnoyarsk&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP8"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+08:00, Taipei, Beijing, Chongqing, Hong Kong, Urumqi&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP9"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+09:00, Osaka, Sapporo, Tokyo, Seoul, Yakutsk&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP930"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+09:30, Adelaide, Darwin&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP10"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+10:00, Canberra, Melbourne, Sydney, Guam, Hobart, Vladivostok&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP11"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+11:00, Magadan, Solomon Is., New Caledonia&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP12"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+12:00, Auckland, Wellington, Fiji, Kamchatka, Marshall Is.&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP13"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+13:00, Nuku'alofa&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UtcP14"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;UTC+14:00, Line Islands&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unspecified"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Unspecified Time Zone&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"TmOperation"</p>
<pre><code> : TM 1.0 Operation&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable the Trusted Module (TM) and BIOS secure startup. When enabled, the TM is fully functional. When disabled, the TM is visible; however, functionality is limited. This option also enables you to reset the TM to factory settings, which clears any assigned passwords, keys, or ownership data. Clearing the TM can prevent the server from booting to a TM-aware operating system if the operating system uses TM's measurements.</div>
</div>
<div id="HpBios Attributes:TmOperation" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoAction"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No Action&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enable"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enable&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disable"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disable&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Clear"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Clear&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"TmVisibility"</p>
<pre><code> : TM 1.0 Visibility&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to hide the Trusted Module (TM) from the operating system. When the TM is hidden, BIOS secure startup is disabled, and the TM does not respond to any commands. Intended use is for removing the TM option from the system without removing the actual hardware.</div>
</div>
<div id="HpBios Attributes:TmVisibility" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Hidden"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Hidden&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Visible"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Visible&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"Tpm2Operation"</p>
<pre><code> : TPM 2.0 Operation&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to perform a clear operation on the TPM. Clearing the TPM can prevent the server from booting to a TPM-aware operating system if the operating system uses TPM's measurements. TPM 2.0 is supported only in UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:Tpm2Operation" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoAction"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No Action&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Clear"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Clear&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"Tpm2Ppi"</p>
<pre><code> : TPM 2.0 Physical Presence Confirmation&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to control Physical Presence Interface for TPM 2.0 operation. This option is used to control whether the user is prompted during the next boot after a TPM 2.0 operation request was initiated by the Operating System. When TPM 2.0 Physical Presence Confirmation is Enabled, the system will prompt for confirmation during POST. When TPM 2.0 Physical Presence Confirmation is Disabled, the system will not prompt for confirmation during POST.</div>
</div>
<div id="HpBios Attributes:Tpm2Ppi" class="ExternalDoc">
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
"Tpm2Visibility"</p>
<pre><code> : TPM 2.0 Visibility&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to hide TPM from the operating system. When the TPM is hidden, BIOS secure startup is disabled, and the TPM does not respond to any commands. Intended use is for removing the TPM option from the system without removing the actual hardware. TPM 2.0 is only supported in UEFI boot mode.</div>
</div>
<div id="HpBios Attributes:Tpm2Visibility" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Hidden"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Hidden&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Visible"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Visible&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"TpmBinding"</p>
<pre><code> : TPM Binding&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to bind the TPM module to the system board by using a value that is unique to each server board. This option ensures that the TPM measurement in PCR[0] is unique for every server regardless of hardware and firmware configuration.</div>
</div>
<div id="HpBios Attributes:TpmBinding" class="ExternalDoc">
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
"TpmOperation"</p>
<pre><code> : TPM 1.2 Operation&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable the Trusted Platform Module and BIOS secure startup. When enabled, the TPM is fully functional. When disabled, the TPM is visible; however, functionality is limited. This option also enables you to reset the TPM to factory settings, which clears any assigned passwords, keys, or ownership data. Clearing the TPM can prevent the server from booting to a TPM-aware operating system if the operating system uses TPM's measurements.</div>
</div>
<div id="HpBios Attributes:TpmOperation" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoAction"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No Action&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Enable"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Enable&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Disable"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Disable&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Clear"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Clear&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"TpmState"</p>
<pre><code> : Current TPM State&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Current TPM device state: Not Present; Present and Disabled; Present and Enabled.</div>
</div>
<div id="HpBios Attributes:TpmState" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NotPresent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Not Present&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentDisabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Present and Disabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentEnabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Present and Enabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"TpmType"</p>
<pre><code> : Current TPM Type&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Current TPM device type.</div>
</div>
<div id="HpBios Attributes:TpmType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NoTpm"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;No TPM&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Tpm12"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;TPM 1.2&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Tpm20"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;TPM 2.0&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Tm10"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;TM 1.0&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"TpmUefiOpromMeasuring"</p>
<pre><code> : TPM UEFI Option ROM Measurement&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable measuring the UEFI PCI option ROMs. Disabling this option skips measuring the UEFI PCI option ROMs.</div>
</div>
<div id="HpBios Attributes:TpmUefiOpromMeasuring" class="ExternalDoc">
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
"TpmVisibility"</p>
<pre><code> : TPM 1.2 Visibility&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to hide TPM from the operating system. When the TPM is hidden, BIOS secure startup is disabled, and the TPM does not respond to any commands. Intended use is for removing the TPM option from the system without removing the actual hardware.</div>
</div>
<div id="HpBios Attributes:TpmVisibility" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Hidden"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Hidden&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Visible"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Visible&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"UefiOptimizedBoot"</p>
<pre><code> : UEFI Optimized Boot&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When enabled, the System BIOS boots using native UEFI graphics drivers. When disabled, the System BIOS boots using INT10 legacy video support. You cannot disable this option if Secure Boot is enabled. You can only configure this option if Boot Mode is configured to UEFI. 
Set this option to disabled for compatibility with Microsoft Windows 2008 and Windows 2008 R2 operating systems on a system configured for UEFI Boot Mode. 
Set this option to enabled for compatibility with VMWare ESXi operating systems on a system configured for UEFI Boot Mode.</div>
</div>
<div id="HpBios Attributes:UefiOptimizedBoot" class="ExternalDoc">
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
"UefiPxeBoot"</p>
<pre><code> : UEFI PXE Boot Policy&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to control the ordering of network boot targets in the UEFI Boot Order list.
If configured for Auto, the order of the existing network boot targets is not modified in the UEFI Boot Order list. New network boot targets are added to the end of the list using the default policy of the System ROM.
If configured for IPv4 then IPv6, the UEFI Boot Order is modified to list all existing IPv4 targets before any existing IPv6 targets. New network boot targets will have IPv4 targets added before IPv6 targets. 
If configured for IPv6 then IPv4, the UEFI Boot Order is modified to list all existing IPv6 targets before any existing IPv4 targets. 
If configured for IPv4, all existing IPv6 network boot targets are removed in the UEFI Boot Order. No new IPv6 network boot targets are added to the list. 
If configured for IPv6, all existing IPv4 network boot targets in the UEFI Boot Order are removed. No new IPv4 network boot targets are added to the list. 
When modifying these settings, changes to the UEFI Boot Order are not reflected until you reboot the system. You can configure this option only when Boot Mode is set to UEFI.</div>
</div>
<div id="HpBios Attributes:UefiPxeBoot" class="ExternalDoc">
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
"IPv4ThenIPv6"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;IPv4 then IPv6&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IPv4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;IPv4&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IPv6"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;IPv6&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"IPv6ThenIPv4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;IPv6 then IPv4&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"UefiShellBootOrder"</p>
<pre><code> : Add Embedded UEFI Shell to Boot Order&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">When enabled, this option adds the Embedded UEFI Shell as an entry in the UEFI Boot Order list. This option is only available when the Boot Mode is configured as UEFI, and the Embedded UEFI Shell is enabled.</div>
</div>
<div id="HpBios Attributes:UefiShellBootOrder" class="ExternalDoc">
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
"UefiShellStartup"</p>
<pre><code> : UEFI Shell Script Auto-Start&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable or disable automatic execution of the Embedded UEFI Shell startup script. You can store the script file on local media or access it from a network location. The script file must be named "startup.nsh" and must be placed on local media or a network location accessible to the server.</div>
</div>
<div id="HpBios Attributes:UefiShellStartup" class="ExternalDoc">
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
"UefiShellStartupLocation"</p>
<pre><code> : Shell Auto-Start Script Location&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to select the location of the Embedded UEFI Shell startup script. For the 'File Systems on Attached Media' option, you must name the script file "startup.nsh" and place it on a UEFI accessible local file system, such as a FAT32 partition on a USB disk or HDD. For the 'Network Location' option, the file must end with a .nsh extension, and must be placed at an HTTP or FTP location accessible to the server. When you select the 'Auto' option, the system attempts to retrieve the startup script from the network location first, followed by locally attached media.</div>
</div>
<div id="HpBios Attributes:UefiShellStartupLocation" class="ExternalDoc">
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
"AttachedMedia"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;File Systems on Attached Media&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NetworkLocation"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Network Location&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"UefiShellStartupUrl"</p>
<pre><code> : Network Location for Shell Auto-Start Script&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure a network URL to a UEFI Shell startup script. URLs in HTTP or FTP formats are accepted using either an IPv4 server address or host name. For example, this can be http://192.168.0.0/file/file.nsh or http://example.com/file/file.nsh. IPv6 server addresses are not supported. The file must end with an .nsh extension. When configured, the Embedded UEFI Shell attempts to load and execute the startup script from the network location pointed to by this URL.</div>
</div>
<div id="HpBios Attributes:UefiShellStartupUrl" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 255 characters in length.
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
"UrlBootFile"</p>
<pre><code> : Boot from URL&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure a network URL to a bootable ISO or EFI file. URLs in HTTP or FTP formats are accepted using either an IPv4 server address or host name. For example, this can be http://192.168.0.0/file/image.iso or http://example.com/file/image.efi. IPv6 server addresses are not supported. When configured, this URL is listed as a boot option in the UEFI boot menu. Selecting the boot option downloads the file to the system memory and attempts booting from it. This setting requires configuring the pre-boot network settings to access the URL location. It is supported only in UEFI boot mode. 
Note: Booting from an ISO file is limited to files that enable the system to boot a preliminary OS environment (such as WinPE or a mini Linux) where further installation can proceed over an OS network connection. ISO files that contain the full OS installation media are not supported.</div>
</div>
<div id="HpBios Attributes:UrlBootFile" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 254 characters in length.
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
"Usb3Mode"</p>
<pre><code> : USB 3.0 Mode&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure the operating mode of the USB 3.0 ports. If set to Auto Mode, USB 3.0 capable devices operate at USB 2.0 speeds in the pre-boot environment and during boot. When a USB 3.0 capable OS USB driver loads, USB 3.0 devices transition to USB 3.0 speeds. This mode provides compatibility with operating systems that do not support USB 3.0, while enabling USB 3.0 devices to operate at USB 3.0 speeds with current operating systems. If enabled, USB 3.0 capable devices operate at USB 3.0 speeds at all times (including the pre-boot environment) when in UEFI Boot Mode. Do not use this mode with operating systems that do not support USB 3.0. If operating in Legacy Boot Mode, the USB 3.0 ports do not function in the pre-boot environment, and are not bootable. If set to disabled, USB 3.0 capable devices function at USB 2.0 speeds at all times.</div>
</div>
<div id="HpBios Attributes:Usb3Mode" class="ExternalDoc">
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
"UsbBoot"</p>
<pre><code> : USB Boot Support&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Set this option to disabled to prevent the system from booting to any USB devices connected to the server. This includes preventing boot to virtual media devices and the embedded SD or uSD card slot (if supported).</div>
</div>
<div id="HpBios Attributes:UsbBoot" class="ExternalDoc">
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
"UsbControl"</p>
<pre><code> : USB Control&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">USB Enabled: Enables all USB ports and embedded devices. External USB Ports Disabled: Disables only external USB ports.</div>
</div>
<div id="HpBios Attributes:UsbControl" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UsbEnabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;USB Enabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ExternalUsbDisabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;External USB Ports Disabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"UtilityLang"</p>
<pre><code> : Utility Language&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Select this option to adjust the current language for the system.</div>
</div>
<div id="HpBios Attributes:UtilityLang" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"English"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;English&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Japanese"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&amp;#26085;&amp;#26412;&amp;#35486;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Chinese"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&amp;#20013;&amp;#25991;&amp;#65288;&amp;#31616;&amp;#20307;&amp;#65289;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"VideoOptions"</p>
<pre><code> : Video Options&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to configure video settings in the system. When set to Add-in Video Enabled, Embedded Video Disabled, the system only displays video to the first discovered add-in video controller. When set to Both Add-in and Embedded Video Enabled, the system displays video to both the embedded and the first discovered add-in video controllers. In both modes, early system startup video is displayed to the embedded video controller.</div>
</div>
<div id="HpBios Attributes:VideoOptions" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"OptionalVideoOnly"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Add-in Video Enabled, Embedded Video Disabled&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"BothVideoEnabled"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;Both Add-in and Embedded Video Enabled&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;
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
"VirtualInstallDisk"</p>
<pre><code> : Virtual Install Disk&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to control the Virtual Install Disk. The Virtual Install Disk contains drivers specific to this server that an OS can use during installation. If enabled, the Virtual Install Disk appears as a drive in the operating system.</div>
</div>
<div id="HpBios Attributes:VirtualInstallDisk" class="ExternalDoc">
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
"VirtualSerialPort"</p>
<pre><code> : Virtual Serial Port&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to assign the logical COM port address and associated default resources used by the Virtual Serial Port (VSP). VSP enables the Management Processor topresent an emulated serial port to support the BIOS Serial Console and operating system serial console.</div>
</div>
<div id="HpBios Attributes:VirtualSerialPort" class="ExternalDoc">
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
"VlanControl"</p>
<pre><code> : VLAN Control&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to enable or disable VLAN tagging on all enabled network interfaces.</div>
</div>
<div id="HpBios Attributes:VlanControl" class="ExternalDoc">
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
"VlanId"</p>
<pre><code> : VLAN ID&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to set the global VLAN ID for all enabled network interfaces. Possible values are 0 to 4094.A value of 0 indicates that the device will send untagged frames.</div>
</div>
<div id="HpBios Attributes:VlanId" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 4094.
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
"VlanPriority"</p>
<pre><code> : VLAN Priority&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">Use this option to set the priority for the VLAN tagged frames. Possible values are 0 to 7.</div>
</div>
<div id="HpBios Attributes:VlanPriority" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">Integer
from 0 to 7.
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
"WakeOnLan"</p>
<pre><code> : Wake-On LAN&lt;/h3&gt;
</code></pre>
<p><div>
<h4>Description</h4>
<p>
This property is a member of <a href="#HpBios Attributes">HpBios Attributes</a></p>
<div class="PropertyDescription">You can configure the server to be powered on remotely when it receives a special packet. This option requires a NIC, NIC driver, and operating system that are WOL-capable.</div>
</div>
<div id="HpBios Attributes:WakeOnLan" class="ExternalDoc">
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
<div></div>
<h2 class="ResourceTypeName" id="HpBiosMapping">
"HpBiosMapping" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Mappings">/rest/v1/Systems/{item}/Bios/Mappings</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpBiosMapping" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpBiosMapping" defines the following properties:
</p>
<h3 class="PropertyName">
"AttributeRegistry"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>
<div id="HpBiosMapping:AttributeRegistry" class="ExternalDoc">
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
"BiosPciSettingsMappings[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">Contains any CorrelatableIDs that represent this PCI device. The CorrelatableID values can be JSON Pointers or UEFI identifiers.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/CorrelatableID" class="ExternalDoc">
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
"BiosPciSettingsMappings[]/Instance"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">The instance number of the parent PCI device for this association set.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/Instance" class="ExternalDoc">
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
"BiosPciSettingsMappings[]/Subinstances[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">Contains any CorrelatableIDs that represent this PCI device. The CorrelatableID values can be JSON Pointers or UEFI identifiers.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/Subinstances[]/CorrelatableID" class="ExternalDoc">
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
"BiosPciSettingsMappings[]/Subinstances[]/Subinstance"
</h3>
<div>
<p>
This property is a member of <a href="#HpBiosMapping">HpBiosMapping</a></p>
<div class="PropertyDescription">The sub-instance number of the child PCI device for this association set.</div>
</div>
<div id="HpBiosMapping:BiosPciSettingsMappings[]/Subinstances[]/Subinstance" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HpESKM">
"HpESKM" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/SecurityService/ESKM">/rest/v1/Managers/{item}/SecurityService/ESKM</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>ESKM (Enterprise Security Key Manager) object enables user to connect to an operational key manager, change redundancy settings, view the key manager connection settings, test the connection, and view key management events.</p>
<div id="HpESKM" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpESKM" defines the following properties:
</p>
<h3 class="PropertyName">
"ESKMEvents[]/Event"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">ESKM event description.</div>
</div>
<div id="HpESKM:ESKMEvents[]/Event" class="ExternalDoc">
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
"ESKMEvents[]/Timestamp"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Time of ESKM event.</div>
</div>
<div id="HpESKM:ESKMEvents[]/Timestamp" class="ExternalDoc">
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
"KeyManagerConfig/AccountGroup"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Account group on ESKM.</div>
</div>
<div id="HpESKM:KeyManagerConfig/AccountGroup" class="ExternalDoc">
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
<div class="Code">{"KeyManagerConfig": {"AccountGroup": "&lt;string-value&gt;"}}</div>
<p>
The property "KeyManagerConfig/AccountGroup" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"KeyManagerConfig/AccountName"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Account name on ESKM.</div>
</div>
<div id="HpESKM:KeyManagerConfig/AccountName" class="ExternalDoc">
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
"KeyManagerConfig/ESKMLocalCACertificateName"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">This is the name of Local CA (Certificate Authority) in ESKM that is used to sign the ESKM server certificate. iLO will retrieve this certificate from the ESKM server.</div>
</div>
<div id="HpESKM:KeyManagerConfig/ESKMLocalCACertificateName" class="ExternalDoc">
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
<div class="Code">{"KeyManagerConfig": {"ESKMLocalCACertificateName": "&lt;string-value&gt;"}}</div>
<p>
The property "KeyManagerConfig/ESKMLocalCACertificateName" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"KeyManagerConfig/ImportedCertificateIssuer"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Imported certificate issuer.</div>
</div>
<div id="HpESKM:KeyManagerConfig/ImportedCertificateIssuer" class="ExternalDoc">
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
"KeyManagerConfig/ImportedCertificateSubject"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Imported certificate subject.</div>
</div>
<div id="HpESKM:KeyManagerConfig/ImportedCertificateSubject" class="ExternalDoc">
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
"KeyManagerConfig/LoginName"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">ESKM administrator account login name. This property always returns null on GET.</div>
</div>
<div id="HpESKM:KeyManagerConfig/LoginName" class="ExternalDoc">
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
<div class="Code">{"KeyManagerConfig": {"LoginName": "&lt;string-value&gt;"}}</div>
<p>
The property "KeyManagerConfig/LoginName" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"KeyManagerConfig/Password"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">ESKM administrator account password. This property always returns null on GET.</div>
</div>
<div id="HpESKM:KeyManagerConfig/Password" class="ExternalDoc">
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
<div class="Code">{"KeyManagerConfig": {"Password": "&lt;string-value&gt;"}}</div>
<p>
The property "KeyManagerConfig/Password" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"KeyServerRedundancyReq"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">If true encryption keys will be maintained on both the configured key servers. When this option is disabled, iLO will not verify that encryption keys are copied to both of the configured key servers.</div>
</div>
<div id="HpESKM:KeyServerRedundancyReq" class="ExternalDoc">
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
<div class="Code">{"KeyServerRedundancyReq": true}</div>
<p>
The property "KeyServerRedundancyReq" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PrimaryKeyServerAddress"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Primary key server IP address or FQDN. Set to null to clear the value.</div>
</div>
<div id="HpESKM:PrimaryKeyServerAddress" class="ExternalDoc">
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
<div class="Code">{"PrimaryKeyServerAddress": "&lt;string-value&gt;"}</div>
<p>
The property "PrimaryKeyServerAddress" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"PrimaryKeyServerPort"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Primary key server port number. Set to null to clear the value.</div>
</div>
<div id="HpESKM:PrimaryKeyServerPort" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"PrimaryKeyServerPort": &lt;integer-value&gt;}</div>
<p>
The property "PrimaryKeyServerPort" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SecondaryKeyServerAddress"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Secondary key server IP address or FQDN. Set to null to clear the value.</div>
</div>
<div id="HpESKM:SecondaryKeyServerAddress" class="ExternalDoc">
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
<div class="Code">{"SecondaryKeyServerAddress": "&lt;string-value&gt;"}</div>
<p>
The property "SecondaryKeyServerAddress" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SecondaryKeyServerPort"
</h3>
<div>
<p>
This property is a member of <a href="#HpESKM">HpESKM</a></p>
<div class="PropertyDescription">Secondary key server port number. Set to null to clear the value.</div>
</div>
<div id="HpESKM:SecondaryKeyServerPort" class="ExternalDoc">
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
<tr>
<td class="HTTPOperation">PATCH</td>
<td class="HTTPSupport">
This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
</td>
</tr>
</table>
<h4>PATCH Example</h4>
<p>HTTP PATCH to resource with request JSON:</p>
<div class="Code">{"SecondaryKeyServerPort": &lt;integer-value&gt;}</div>
<p>
The property "SecondaryKeyServerPort" on resource type <a href="#HpESKM">HpESKM</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h3 id="HpESKM:TestESKMConnections" class="PropertyName">
POST Action "TestESKMConnections"
</h3>
<div class="PropertyDescription">Test ESKM connections.</div>
<div id="HpESKM:TestESKMConnections" class="ExternalDoc">
<!-- tag3 -->
</div>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "TestESKMConnections"}
</div>
<h3 id="HpESKM:ClearESKMLog" class="PropertyName">
POST Action "ClearESKMLog"
</h3>
<div class="PropertyDescription">Clears ESKM log.</div>
<div id="HpESKM:ClearESKMLog" class="ExternalDoc">
<!-- tag3 -->
</div>
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
{
"Action": "ClearESKMLog"}
</div>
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
</div></p>
<pre><code>&lt;/div&gt;
</code></pre>
<p><h4 class="PropertyName">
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
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unknown"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Other"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NotPresent"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentUnused"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"GoodInUse"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"AddedButUnused"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"UpgradedButUnused"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ExpectedButMissing"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"DoesNotMatch"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NotSupported"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"ConfigurationError"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Degraded"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PresentSpare"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"GoodPartiallyInUse"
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
</div>
<h3 class="PropertyName">
"Status/State"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="HpMemory:Status/State" class="ExternalDoc">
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
"TotalWidth"
</h3>
<div>
<p>
This property is a member of <a href="#HpMemory">HpMemory</a></p>
<div class="PropertyDescription">The total width, in bits, of this memory device, including any check or error-correction bits. If there are no error-correction bits, this value should be equal to Data Width. If the width is unknown, the field is set to null.</div>
</div>
<div id="HpMemory:TotalWidth" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HpSecureBoot">
"HpSecureBoot" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SecureBoot">/rest/v1/Systems/{item}/SecureBoot</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpSecureBoot" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpSecureBoot" defines the following properties:
</p>
<h3 class="PropertyName">
"ResetAllKeys"
</h3>
<div>
<p>
This property is a member of <a href="#HpSecureBoot">HpSecureBoot</a></p>
<div class="PropertyDescription">If true, clear all Secure Boot keys on next boot.</div>
</div>
<div id="HpSecureBoot:ResetAllKeys" class="ExternalDoc">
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
<div class="Code">{"ResetAllKeys": true}</div>
<p>
The property "ResetAllKeys" on resource type <a href="#HpSecureBoot">HpSecureBoot</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"ResetToDefaultKeys"
</h3>
<div>
<p>
This property is a member of <a href="#HpSecureBoot">HpSecureBoot</a></p>
<div class="PropertyDescription">If true, reset to default Secure Boot keys on next boot.</div>
</div>
<div id="HpSecureBoot:ResetToDefaultKeys" class="ExternalDoc">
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
<div class="Code">{"ResetToDefaultKeys": true}</div>
<p>
The property "ResetToDefaultKeys" on resource type <a href="#HpSecureBoot">HpSecureBoot</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SecureBootCurrentState"
</h3>
<div>
<p>
This property is a member of <a href="#HpSecureBoot">HpSecureBoot</a></p>
<div class="PropertyDescription">Current enabled state of Secure Boot</div>
</div>
<div id="HpSecureBoot:SecureBootCurrentState" class="ExternalDoc">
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
"SecureBootEnable"
</h3>
<div>
<p>
This property is a member of <a href="#HpSecureBoot">HpSecureBoot</a></p>
<div class="PropertyDescription">Enable or disable UEFI Secure Boot (takes effect on next boot).</div>
</div>
<div id="HpSecureBoot:SecureBootEnable" class="ExternalDoc">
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
<div class="Code">{"SecureBootEnable": true}</div>
<p>
The property "SecureBootEnable" on resource type <a href="#HpSecureBoot">HpSecureBoot</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<div></div>
<h2 class="ResourceTypeName" id="HpSecurityService">
"HpSecurityService" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Managers/{item}/SecurityService">/rest/v1/Managers/{item}/SecurityService</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpSecurityService" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpSecurityService" defines the following properties:
</p>
<div></div>
<h2 class="ResourceTypeName" id="HpServerBootSettings">
"HpServerBootSettings" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Boot">/rest/v1/Systems/{item}/Bios/Boot</a>
</p>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/Bios/Boot/Settings">/rest/v1/Systems/{item}/Bios/Boot/Settings</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>The schema definition of the server UEFI Boot Order.</p>
<div id="HpServerBootSettings" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpServerBootSettings" defines the following properties:
</p>
<h3 class="PropertyName">
"AttributeRegistry"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format &lt;schema&gt;.&lt;majorversion&gt;.&lt;minorversion&gt;.&lt;errataversion&gt;.</div>
</div>
<div id="HpServerBootSettings:AttributeRegistry" class="ExternalDoc">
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
"BootSources[]/BootString"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">User-readable string that describes the UEFI boot option.</div>
</div>
<div id="HpServerBootSettings:BootSources[]/BootString" class="ExternalDoc">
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
"BootSources[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Contains any CorrelatableIDs that represent this boot option. The correlatableID values can be JSON Pointers or UEFI identifiers.</div>
</div>
<div id="HpServerBootSettings:BootSources[]/CorrelatableID" class="ExternalDoc">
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
"BootSources[]/StructuredBootString"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Uniquely identifies this boot option within the server.</div>
</div>
<div id="HpServerBootSettings:BootSources[]/StructuredBootString" class="ExternalDoc">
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
"BootSources[]/UEFIDevicePath"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Standardized text representation of the UEFI device path for this boot option, in UTF-8 format.</div>
</div>
<div id="HpServerBootSettings:BootSources[]/UEFIDevicePath" class="ExternalDoc">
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
"DesiredBootDevices[]/CorrelatableID"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Standardized text representation of the UEFI device path of the desired boot device, in UTF-8 format. For example 'PciRoot(0x0)/Pci(0x2,0x2)/Pci(0x0,0x0)'</div>
</div>
<div id="HpServerBootSettings:DesiredBootDevices[]/CorrelatableID" class="ExternalDoc">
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
<div class="Code">{"DesiredBootDevices": [{"CorrelatableID": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "DesiredBootDevices[]/CorrelatableID" on resource type <a href="#HpServerBootSettings">HpServerBootSettings</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"DesiredBootDevices[]/Lun"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">The Logical Unit Number (LUN) of the desired boot device. This value must be a hexadecimal string with an even number of 2 to 16 characters, excluding the first two characters, 0x (for example, '0x01').</div>
</div>
<div id="HpServerBootSettings:DesiredBootDevices[]/Lun" class="ExternalDoc">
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
<div class="Code">{"DesiredBootDevices": [{"Lun": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "DesiredBootDevices[]/Lun" on resource type <a href="#HpServerBootSettings">HpServerBootSettings</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"DesiredBootDevices[]/Wwn"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">The Fibre Channel World Wide Name (WWN) of the desired boot device. This value must be a hexadecimal string with an even number of 2 to 16 characters, excluding the first two characters, 0x (for example, '0x0001020304050607').</div>
</div>
<div id="HpServerBootSettings:DesiredBootDevices[]/Wwn" class="ExternalDoc">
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
<div class="Code">{"DesiredBootDevices": [{"Wwn": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "DesiredBootDevices[]/Wwn" on resource type <a href="#HpServerBootSettings">HpServerBootSettings</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"DesiredBootDevices[]/iScsiTargetName"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">The iSCSI node target name of the desired boot device. The value must be a string based on IETF RFC 3270, and can be up to 223 characters in length (for example, 'iqn.1991-05.com.microsoft:iscsitarget-iscsidisk-target').</div>
</div>
<div id="HpServerBootSettings:DesiredBootDevices[]/iScsiTargetName" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">String
from 0 to 223 characters in length.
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
<div class="Code">{"DesiredBootDevices": [{"iScsiTargetName": "&lt;string-value&gt;"}|null, ...]}</div>
<p>
The property "DesiredBootDevices[]/iScsiTargetName" on resource type <a href="#HpServerBootSettings">HpServerBootSettings</a> may
not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders
on skipped array entries.
</p>
</div>
<h3 class="PropertyName">
"SettingsResult/definitions/SettingsResult/ETag"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">ETag of this resource after the settings have been applied.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/ETag" class="ExternalDoc">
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
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Human-readable message.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Messages[]/Message" class="ExternalDoc">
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
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Key for this message, which is used to look up the message in a message registry. The key is in the format &lt;registry&gt;.&lt;majorver&gt;.&lt;minorver&gt;:&lt;messagekey&gt;.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Messages[]/MessageID" class="ExternalDoc">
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
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Instructions for resolving the issue that caused the error.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Messages[]/Resolution" class="ExternalDoc">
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
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">This is the severity of the errors.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Messages[]/Severity" class="ExternalDoc">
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
"SettingsResult/definitions/SettingsResult/Operation"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Details about the results of applying the settings.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Operation" class="ExternalDoc">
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
This property is a member of <a href="#HpServerBootSettings">HpServerBootSettings</a></p>
<div class="PropertyDescription">Time at which the settings were applied.</div>
</div>
<div id="HpServerBootSettings:SettingsResult/definitions/SettingsResult/Time" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HpServerPCISlot">
"HpServerPCISlot" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/PCISlots/{item}">/rest/v1/Systems/{item}/PCISlots/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpServerPCISlot" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpServerPCISlot" defines the following properties:
</p>
<h3 class="PropertyName">
"Length"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPCISlot">HpServerPCISlot</a></p>
<div class="PropertyDescription">PCI slot length</div>
</div>
<div id="HpServerPCISlot:Length" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Short"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Long"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Other"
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
"LinkLanes"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPCISlot">HpServerPCISlot</a></p>
<div class="PropertyDescription">Bandwidth capacity of the slot, measured by the number of PCI Express Lanes present. Also known as the slot width.</div>
</div>
<div id="HpServerPCISlot:LinkLanes" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"8 bit"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"16 bit"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"32 bit"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"64 bit"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"128 bit"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"x1"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"x2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"x4"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"x8"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"x16"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"x32"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Other"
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
"Status/EnabledState"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPCISlot">HpServerPCISlot</a></p>
<div class="PropertyDescription">Specifies whether the slot is enabled or disabled.</div>
</div>
<div id="HpServerPCISlot:Status/EnabledState" class="ExternalDoc">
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
"Status/OperationalStatus[]/Status"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPCISlot">HpServerPCISlot</a></p>
<div class="PropertyDescription">Current usage status of the slot: InUse or Empty</div>
</div>
<div id="HpServerPCISlot:Status/OperationalStatus[]/Status" class="ExternalDoc">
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
"SupportsHotPlug"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPCISlot">HpServerPCISlot</a></p>
<div class="PropertyDescription">Specifies whether the slot supports hot-plug devices.</div>
</div>
<div id="HpServerPCISlot:SupportsHotPlug" class="ExternalDoc">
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
"Technology"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPCISlot">HpServerPCISlot</a></p>
<div class="PropertyDescription">PCI technology</div>
</div>
<div id="HpServerPCISlot:Technology" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PCIExpressGen3"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PCIExpressGen2"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PCIExpress"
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
"UEFIDevicePath"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPCISlot">HpServerPCISlot</a></p>
<div class="PropertyDescription">Standardized text representation of the UEFI device path, in UTF-8 format</div>
</div>
<div id="HpServerPCISlot:UEFIDevicePath" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HpServerPciDevice">
"HpServerPciDevice" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/PCIDevices/{item}">/rest/v1/Systems/{item}/PCIDevices/{item}</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p></p>
<div id="HpServerPciDevice" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpServerPciDevice" defines the following properties:
</p>
<h3 class="PropertyName">
"BayNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">Bay number value.</div>
</div>
<div id="HpServerPciDevice:BayNumber" class="ExternalDoc">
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
"BusNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI device bus number value.</div>
</div>
<div id="HpServerPciDevice:BusNumber" class="ExternalDoc">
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
"ClassCode"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI class code of the endpoint.</div>
</div>
<div id="HpServerPciDevice:ClassCode" class="ExternalDoc">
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
"DeviceID"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI device ID of the device.</div>
</div>
<div id="HpServerPciDevice:DeviceID" class="ExternalDoc">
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
"DeviceInstance"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI device instance value.</div>
</div>
<div id="HpServerPciDevice:DeviceInstance" class="ExternalDoc">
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
"DeviceLocation"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI device location.</div>
</div>
<div id="HpServerPciDevice:DeviceLocation" class="ExternalDoc">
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
"DeviceNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI device number value.</div>
</div>
<div id="HpServerPciDevice:DeviceNumber" class="ExternalDoc">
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
"DeviceSubInstance"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI device sub-instance value.</div>
</div>
<div id="HpServerPciDevice:DeviceSubInstance" class="ExternalDoc">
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
"DeviceType"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">Device type value.</div>
</div>
<div id="HpServerPciDevice:DeviceType" class="ExternalDoc">
<!-- tag3 -->
</div>
<p></p>
<div>
<div class="TypeLabel">JSON type:</div>
<div class="TypeValue">
String containing one of the following supported values:</p>
<pre><code> &lt;table&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Flexible LOM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Embedded LOM"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"NIC"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HDD Not attached to a SA Controller"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"HDD Attached to a SA Controller"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Other PCI Device"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Unknown"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Other"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Video"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SCSI Controller"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Ethernet"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Token Ring"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"Sound"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"PATA Controller"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SATA Controller"
&lt;/td&gt;&lt;td class="EnumDescription"&gt;&lt;!-- tag4 --&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td class="EnumValue"&gt;
"SAS Controller"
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
"EnclosureNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">Enclosure number value.</div>
</div>
<div id="HpServerPciDevice:EnclosureNumber" class="ExternalDoc">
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
"FunctionNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI device function number value.</div>
</div>
<div id="HpServerPciDevice:FunctionNumber" class="ExternalDoc">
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
"SegmentNumber"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI segment group number value.</div>
</div>
<div id="HpServerPciDevice:SegmentNumber" class="ExternalDoc">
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
"StructuredName"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI device structured name in UTF-8 format.</div>
</div>
<div id="HpServerPciDevice:StructuredName" class="ExternalDoc">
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
"SubclassCode"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI sub class code of the endpoint.</div>
</div>
<div id="HpServerPciDevice:SubclassCode" class="ExternalDoc">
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
"SubsystemDeviceID"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI subsystem device ID of the device.</div>
</div>
<div id="HpServerPciDevice:SubsystemDeviceID" class="ExternalDoc">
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
"SubsystemVendorID"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI subsystem vendor ID of the device.</div>
</div>
<div id="HpServerPciDevice:SubsystemVendorID" class="ExternalDoc">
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
"UEFIDevicePath"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">Standardized text representation of the UEFI device path, in UTF-8 format.</div>
</div>
<div id="HpServerPciDevice:UEFIDevicePath" class="ExternalDoc">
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
"VendorID"
</h3>
<div>
<p>
This property is a member of <a href="#HpServerPciDevice">HpServerPciDevice</a></p>
<div class="PropertyDescription">PCI vendor ID of the device.</div>
</div>
<div id="HpServerPciDevice:VendorID" class="ExternalDoc">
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
<h2 class="ResourceTypeName" id="HpSmartStorage">
"HpSmartStorage" Resource Type
</h2>
<h4>
Resource Instances
</h4>
<p class="TypeInstanceLink">
<a href="#/rest/v1/Systems/{item}/SmartStorage">/rest/v1/Systems/{item}/SmartStorage</a>
</p>
<p>
See <a href="#ResourceMap">Resource Map</a> for more details.
</p>
<p>HpSmartStorage</p>
<div id="HpSmartStorage" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HpSmartStorage" defines the following properties:
</p>
<h3 class="PropertyName">
"Status/Health"
</h3>
<div>
<p>
This property is a member of <a href="#HpSmartStorage">HpSmartStorage</a></p>
<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>
</div>
<div id="HpSmartStorage:Status/Health" class="ExternalDoc">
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
This property is a member of <a href="#HpSmartStorage">HpSmartStorage</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpSmartStorage:Status/HealthRollUp" class="ExternalDoc">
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
This property is a member of <a href="#HpSmartStorage">HpSmartStorage</a></p>
<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>
</div>
<div id="HpSmartStorage:Status/HealthRollup" class="ExternalDoc">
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
This property is a member of <a href="#HpSmartStorage">HpSmartStorage</a></p>
<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>
</div>
<div id="HpSmartStorage:Status/State" class="ExternalDoc">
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
</div></p>


