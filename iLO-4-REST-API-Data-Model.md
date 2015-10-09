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

| /rest/v1 | [ServiceRoot](#ServiceRoot) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /Oem/Hp/links/ResourceDirectory | [/rest/v1/ResourceDirectory](#/rest/v1/ResourceDirectory) | [HpiLOResourceDirectory](#HpiLOResourceDirectory) |
 /links/AccountService | [/rest/v1/AccountService](#/rest/v1/AccountService) | [AccountService](#AccountService) |
 /links/Chassis | [/rest/v1/Chassis](#/rest/v1/Chassis) | [Collection](#Collection) |
 /links/EventService | [/rest/v1/EventService](#/rest/v1/EventService) | [EventService](#EventService) |
 /links/Managers | [/rest/v1/Managers](#/rest/v1/Managers) | [Collection](#Collection) |
 /links/Registries | [/rest/v1/Registries](#/rest/v1/Registries) | [Collection](#Collection) |
 /links/Schemas | [/rest/v1/Schemas](#/rest/v1/Schemas) | [Collection](#Collection) |
 /links/SessionService | [/rest/v1/SessionService](#/rest/v1/SessionService) | [SessionService](#SessionService) |
 /links/Sessions | [/rest/v1/SessionService/Sessions](#/rest/v1/SessionService/Sessions) | [Collection](#Collection) |
 /links/Systems | [/rest/v1/Systems](#/rest/v1/Systems) | [Collection](#Collection) |
| /rest/v1/AccountService | [AccountService](#AccountService) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
 /links/Accounts | [/rest/v1/AccountService/Accounts](#/rest/v1/AccountService/Accounts) | [Collection](#Collection) |
| /rest/v1/AccountService/Accounts | [Collection](#Collection) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/AccountService/Accounts/{item}](#/rest/v1/AccountService/Accounts/{item}) | [ManagerAccount](#ManagerAccount) |
| /rest/v1/AccountService/Accounts/{item} | [ManagerAccount](#ManagerAccount) | HTTP Allow: GET, PATCH, DELETE |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Chassis | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Chassis/{item}](#/rest/v1/Chassis/{item}) | [Chassis](#Chassis) |
| /rest/v1/Chassis/{item} | [Chassis](#Chassis) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/ComputerSystems[] | [/rest/v1/Systems/{item}](#/rest/v1/Systems/{item}) | [ComputerSystem](#ComputerSystem) |
 /links/ManagedBy[] | [/rest/v1/Managers/{item}](#/rest/v1/Managers/{item}) | [Manager](#Manager) |
 /links/PowerMetrics | [/rest/v1/Chassis/{item}/Power](#/rest/v1/Chassis/{item}/Power) | [PowerMetrics](#PowerMetrics) |
 /links/ThermalMetrics | [/rest/v1/Chassis/{item}/Thermal](#/rest/v1/Chassis/{item}/Thermal) | [ThermalMetrics](#ThermalMetrics) |
| /rest/v1/Chassis/{item}/Power | [PowerMetrics](#PowerMetrics) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
 /Oem/Hp/links/FastPowerMeter | [/rest/v1/Chassis/{item}/Power/FastPowerMeter](#/rest/v1/Chassis/{item}/Power/FastPowerMeter) | [HPPowerMeter](#HPPowerMeter) |
 /Oem/Hp/links/FederatedGroupCapping | [/rest/v1/Chassis/{item}/Power/FederatedGroupCapping](#/rest/v1/Chassis/{item}/Power/FederatedGroupCapping) | [HpiLOFederatedGroupCapping](#HpiLOFederatedGroupCapping) |
 /Oem/Hp/links/PowerMeter | [/rest/v1/Chassis/{item}/Power/PowerMeter](#/rest/v1/Chassis/{item}/Power/PowerMeter) | [HPPowerMeter](#HPPowerMeter) |
| /rest/v1/Chassis/{item}/Power/FastPowerMeter | [HPPowerMeter](#HPPowerMeter) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Chassis/{item}/Power/FederatedGroupCapping | [HpiLOFederatedGroupCapping](#HpiLOFederatedGroupCapping) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Chassis/{item}/Power/PowerMeter | [HPPowerMeter](#HPPowerMeter) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Chassis/{item}/Thermal | [ThermalMetrics](#ThermalMetrics) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/EventService | [EventService](#EventService) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
 /links/Subscriptions | [/rest/v1/EventService/EventSubscriptions](#/rest/v1/EventService/EventSubscriptions) | [Collection](#Collection) |
| /rest/v1/EventService/EventSubscriptions | [Collection](#Collection) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Managers/{item}](#/rest/v1/Managers/{item}) | [Manager](#Manager) |
| /rest/v1/Managers/{item} | [Manager](#Manager) | HTTP Allow: GET, PATCH, POST |
 Links to other resources | to resource URI | to resource Type |
 /Oem/Hp/links/ActiveHealthSystem | [/rest/v1/Managers/{item}/ActiveHealthSystem](#/rest/v1/Managers/{item}/ActiveHealthSystem) | [HpiLOActiveHealthSystem](#HpiLOActiveHealthSystem) |
 /Oem/Hp/links/DateTimeService | [/rest/v1/Managers/{item}/DateTime](#/rest/v1/Managers/{item}/DateTime) | [HpiLODateTime](#HpiLODateTime) |
 /Oem/Hp/links/EmbeddedMediaService | [/rest/v1/Managers/{item}/EmbeddedMedia](#/rest/v1/Managers/{item}/EmbeddedMedia) | [HpiLOEmbeddedMedia](#HpiLOEmbeddedMedia) |
 /Oem/Hp/links/FederationGroups | [/rest/v1/Managers/{item}/FederationGroups](#/rest/v1/Managers/{item}/FederationGroups) | [Collection](#Collection) |
 /Oem/Hp/links/FederationPeers | [/rest/v1/Managers/{item}/FederationPeers](#/rest/v1/Managers/{item}/FederationPeers) | [Collection](#Collection) |
 /Oem/Hp/links/LicenseService | [/rest/v1/Managers/{item}/LicenseService](#/rest/v1/Managers/{item}/LicenseService) | [Collection](#Collection) |
 /Oem/Hp/links/SecurityService | [/rest/v1/Managers/{item}/SecurityService](#/rest/v1/Managers/{item}/SecurityService) | [HpSecurityService](#HpSecurityService) |
 /Oem/Hp/links/UpdateService | [/rest/v1/Managers/{item}/UpdateService](#/rest/v1/Managers/{item}/UpdateService) | [HpiLOFirmwareUpdate](#HpiLOFirmwareUpdate) |
 /links/EthernetNICs | [/rest/v1/Managers/{item}/EthernetInterfaces](#/rest/v1/Managers/{item}/EthernetInterfaces) | [Collection](#Collection) |
 /links/Logs | [/rest/v1/Managers/{item}/LogServices](#/rest/v1/Managers/{item}/LogServices) | [Collection](#Collection) |
 /links/ManagerForChassis[] | [/rest/v1/Chassis/{item}](#/rest/v1/Chassis/{item}) | [Chassis](#Chassis) |
 /links/ManagerForServers[] | [/rest/v1/Systems/{item}](#/rest/v1/Systems/{item}) | [ComputerSystem](#ComputerSystem) |
 /links/NetworkService | [/rest/v1/Managers/{item}/NetworkService](#/rest/v1/Managers/{item}/NetworkService) | [ManagerNetworkService](#ManagerNetworkService) |
 /links/VirtualMedia | [/rest/v1/Managers/{item}/VirtualMedia](#/rest/v1/Managers/{item}/VirtualMedia) | [Collection](#Collection) |
| /rest/v1/Managers/{item}/ActiveHealthSystem | [HpiLOActiveHealthSystem](#HpiLOActiveHealthSystem) | HTTP Allow: GET, PATCH, POST |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/DateTime | [HpiLODateTime](#HpiLODateTime) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
 links/EthernetNIC | [/rest/v1/Managers/{item}/NICs](#/rest/v1/Managers/{item}/NICs) | [Collection](#Collection) |
| /rest/v1/Managers/{item}/EmbeddedMedia | [HpiLOEmbeddedMedia](#HpiLOEmbeddedMedia) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/EthernetInterfaces | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /Items[]/Oem/Hp/links/DateTimeService | [/rest/v1/Managers/{item}/DateTime](#/rest/v1/Managers/{item}/DateTime) | [HpiLODateTime](#HpiLODateTime) |
 /Items[]/links/NetworkServices[] | [/rest/v1/Managers/{item}/NetworkService](#/rest/v1/Managers/{item}/NetworkService) | [ManagerNetworkService](#ManagerNetworkService) |
 /links/Member[] | [/rest/v1/Managers/{item}/EthernetInterfaces/{item}](#/rest/v1/Managers/{item}/EthernetInterfaces/{item}) | [EthernetNetworkInterface](#EthernetNetworkInterface) |
| /rest/v1/Managers/{item}/EthernetInterfaces/{item} | [EthernetNetworkInterface](#EthernetNetworkInterface) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
 /Oem/Hp/links/DateTimeService | [/rest/v1/Managers/{item}/DateTime](#/rest/v1/Managers/{item}/DateTime) | [HpiLODateTime](#HpiLODateTime) |
 /links/NetworkServices[] | [/rest/v1/Managers/{item}/NetworkService](#/rest/v1/Managers/{item}/NetworkService) | [ManagerNetworkService](#ManagerNetworkService) |
| /rest/v1/Managers/{item}/FederationGroups | [Collection](#Collection) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Managers/{item}/FederationGroups/{item}](#/rest/v1/Managers/{item}/FederationGroups/{item}) | [HpiLOFederationGroup](#HpiLOFederationGroup) |
| /rest/v1/Managers/{item}/FederationGroups/{item} | [HpiLOFederationGroup](#HpiLOFederationGroup) | HTTP Allow: GET, PATCH, DELETE |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/FederationPeers | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Managers/{item}/FederationPeers/{item}](#/rest/v1/Managers/{item}/FederationPeers/{item}) | [HpiLOFederationPeers](#HpiLOFederationPeers) |
| /rest/v1/Managers/{item}/FederationPeers/{item} | [HpiLOFederationPeers](#HpiLOFederationPeers) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/LicenseService | [Collection](#Collection) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Managers/{item}/LicenseService/{item}](#/rest/v1/Managers/{item}/LicenseService/{item}) | [HpiLOLicense](#HpiLOLicense) |
| /rest/v1/Managers/{item}/LicenseService/{item} | [HpiLOLicense](#HpiLOLicense) | HTTP Allow: GET, DELETE |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/LogServices | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Managers/{item}/LogServices/IEL](#/rest/v1/Managers/{item}/LogServices/IEL) | [LogService](#LogService) |
| /rest/v1/Managers/{item}/LogServices/IEL | [LogService](#LogService) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
 /links/Entries[] | [/rest/v1/Managers/{item}/LogServices/IEL/Entries](#/rest/v1/Managers/{item}/LogServices/IEL/Entries) | [Collection](#Collection) |
| /rest/v1/Managers/{item}/LogServices/IEL/Entries | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item}](#/rest/v1/Managers/{item}/LogServices/IEL/Entries/{item}) | [LogEntry](#LogEntry) |
| /rest/v1/Managers/{item}/LogServices/IEL/Entries/{item} | [LogEntry](#LogEntry) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/NetworkService | [ManagerNetworkService](#ManagerNetworkService) | HTTP Allow: GET, PATCH, POST |
 Links to other resources | to resource URI | to resource Type |
 /Oem/Hp/links/EthernetNICs | [/rest/v1/Managers/{item}/EthernetInterfaces](#/rest/v1/Managers/{item}/EthernetInterfaces) | [Collection](#Collection) |
 /links/SNMPService | [/rest/v1/Managers/{item}/SnmpService](#/rest/v1/Managers/{item}/SnmpService) | [SnmpService](#SnmpService) |
| /rest/v1/Managers/{item}/SecurityService | [HpSecurityService](#HpSecurityService) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/ESKM | [/rest/v1/Managers/{item}/SecurityService/ESKM](#/rest/v1/Managers/{item}/SecurityService/ESKM) | [HpESKM](#HpESKM) |
 /links/HttpsCert | [/rest/v1/Managers/{item}/SecurityService/HttpsCert](#/rest/v1/Managers/{item}/SecurityService/HttpsCert) | [HpHttpsCert](#HpHttpsCert) |
 /links/SSO | [/rest/v1/Managers/{item}/SecurityService/SSO](#/rest/v1/Managers/{item}/SecurityService/SSO) | [HpiLOSSO](#HpiLOSSO) |
| /rest/v1/Managers/{item}/SecurityService/ESKM | [HpESKM](#HpESKM) | HTTP Allow: GET, PATCH, POST |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/SecurityService/HttpsCert | [HpHttpsCert](#HpHttpsCert) | HTTP Allow: GET, PATCH, POST |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/SecurityService/SSO | [HpiLOSSO](#HpiLOSSO) | HTTP Allow: GET, PATCH, POST |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/SnmpService | [SnmpService](#SnmpService) | HTTP Allow: GET, PATCH, POST |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/UpdateService | [HpiLOFirmwareUpdate](#HpiLOFirmwareUpdate) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Managers/{item}/VirtualMedia | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Managers/{item}/VirtualMedia/{item}](#/rest/v1/Managers/{item}/VirtualMedia/{item}) | [VirtualMedia](#VirtualMedia) |
| /rest/v1/Managers/{item}/VirtualMedia/{item} | [VirtualMedia](#VirtualMedia) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Registries | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Registries/{item}](#/rest/v1/Registries/{item}) | [SchemaFile](#SchemaFile) |
| /rest/v1/Registries/{item} | [SchemaFile](#SchemaFile) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/ResourceDirectory | [HpiLOResourceDirectory](#HpiLOResourceDirectory) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /Instances[] | [/rest/v1](#/rest/v1) | [ServiceRoot](#ServiceRoot) |
| /rest/v1/Schemas | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Schemas/{item}](#/rest/v1/Schemas/{item}) | [SchemaFile](#SchemaFile) |
| /rest/v1/Schemas/{item} | [SchemaFile](#SchemaFile) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/SessionService | [SessionService](#SessionService) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
 /links/Sessions | [/rest/v1/SessionService/Sessions](#/rest/v1/SessionService/Sessions) | [Collection](#Collection) |
| /rest/v1/SessionService/Sessions | [Collection](#Collection) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
 /Oem/Hp/links/MySession | [/rest/v1/SessionService/Sessions/{item}](#/rest/v1/SessionService/Sessions/{item}) | [Session](#Session) |
 /links/Member[] | [/rest/v1/SessionService/Sessions/{item}](#/rest/v1/SessionService/Sessions/{item}) | [Session](#Session) |
| /rest/v1/SessionService/Sessions/{item} | [Session](#Session) | HTTP Allow: GET, DELETE |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}](#/rest/v1/Systems/{item}) | [ComputerSystem](#ComputerSystem) |
| /rest/v1/Systems/{item} | [ComputerSystem](#ComputerSystem) | HTTP Allow: GET, PATCH, POST |
 Links to other resources | to resource URI | to resource Type |
 /Oem/Hp/links/BIOS | [/rest/v1/Systems/{item}/Bios](#/rest/v1/Systems/{item}/Bios) | [HpBios](#HpBios) |
 /Oem/Hp/links/FirmwareInventory | [/rest/v1/Systems/{item}/FirmwareInventory](#/rest/v1/Systems/{item}/FirmwareInventory) | [FwSwVersionInventory](#FwSwVersionInventory) |
 /Oem/Hp/links/Memory | [/rest/v1/Systems/{item}/Memory](#/rest/v1/Systems/{item}/Memory) | [Collection](#Collection) |
 /Oem/Hp/links/NetworkAdapters | [/rest/v1/Systems/{item}/NetworkAdapters](#/rest/v1/Systems/{item}/NetworkAdapters) | [Collection](#Collection) |
 /Oem/Hp/links/PCIDevices | [/rest/v1/Systems/{item}/PCIDevices](#/rest/v1/Systems/{item}/PCIDevices) | [Collection](#Collection) |
 /Oem/Hp/links/PCISlots | [/rest/v1/Systems/{item}/PCISlots](#/rest/v1/Systems/{item}/PCISlots) | [Collection](#Collection) |
 /Oem/Hp/links/SecureBoot | [/rest/v1/Systems/{item}/SecureBoot](#/rest/v1/Systems/{item}/SecureBoot) | [HpSecureBoot](#HpSecureBoot) |
 /Oem/Hp/links/SmartStorage | [/rest/v1/Systems/{item}/SmartStorage](#/rest/v1/Systems/{item}/SmartStorage) | [HpSmartStorage](#HpSmartStorage) |
 /links/Chassis[] | [/rest/v1/Chassis/{item}](#/rest/v1/Chassis/{item}) | [Chassis](#Chassis) |
 /links/Logs | [/rest/v1/Systems/{item}/LogServices](#/rest/v1/Systems/{item}/LogServices) | [Collection](#Collection) |
 /links/ManagedBy[] | [/rest/v1/Managers/{item}](#/rest/v1/Managers/{item}) | [Manager](#Manager) |
| /rest/v1/Systems/{item}/Bios | [HpBios](#HpBios) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/BaseConfigs | [/rest/v1/Systems/{item}/Bios/BaseConfigs](#/rest/v1/Systems/{item}/Bios/BaseConfigs) | [HpBaseConfigs](#HpBaseConfigs) |
 /links/Boot | [/rest/v1/Systems/{item}/Bios/Boot](#/rest/v1/Systems/{item}/Bios/Boot) | [HpServerBootSettings](#HpServerBootSettings) |
 /links/Mappings | [/rest/v1/Systems/{item}/Bios/Mappings](#/rest/v1/Systems/{item}/Bios/Mappings) | [HpBiosMapping](#HpBiosMapping) |
 /links/Settings | [/rest/v1/Systems/{item}/Bios/Settings](#/rest/v1/Systems/{item}/Bios/Settings) | [HpBios](#HpBios) |
 /links/iScsi | [/rest/v1/Systems/{item}/Bios/iScsi](#/rest/v1/Systems/{item}/Bios/iScsi) | [HpiSCSISoftwareInitiator](#HpiSCSISoftwareInitiator) |
| /rest/v1/Systems/{item}/Bios/BaseConfigs | [HpBaseConfigs](#HpBaseConfigs) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/Bios/Boot | [HpServerBootSettings](#HpServerBootSettings) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/BaseConfigs | [/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs](#/rest/v1/Systems/{item}/Bios/Boot/BaseConfigs) | [HpBaseConfigs](#HpBaseConfigs) |
 /links/Settings | [/rest/v1/Systems/{item}/Bios/Boot/Settings](#/rest/v1/Systems/{item}/Bios/Boot/Settings) | [HpServerBootSettings](#HpServerBootSettings) |
| /rest/v1/Systems/{item}/Bios/Boot/BaseConfigs | [HpBaseConfigs](#HpBaseConfigs) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/Bios/Boot/Settings | [HpServerBootSettings](#HpServerBootSettings) | HTTP Allow: GET, PATCH, PUT |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/Bios/Mappings | [HpBiosMapping](#HpBiosMapping) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/Bios/Settings | [HpBios](#HpBios) | HTTP Allow: GET, PATCH, PUT |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/Bios/iScsi | [HpiSCSISoftwareInitiator](#HpiSCSISoftwareInitiator) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/BaseConfigs | [/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs](#/rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs) | [HpBaseConfigs](#HpBaseConfigs) |
 /links/Mappings | [/rest/v1/Systems/{item}/Bios/Mappings](#/rest/v1/Systems/{item}/Bios/Mappings) | [HpBiosMapping](#HpBiosMapping) |
 /links/Settings | [/rest/v1/Systems/{item}/Bios/iScsi/Settings](#/rest/v1/Systems/{item}/Bios/iScsi/Settings) | [HpiSCSISoftwareInitiator](#HpiSCSISoftwareInitiator) |
| /rest/v1/Systems/{item}/Bios/iScsi/BaseConfigs | [HpBaseConfigs](#HpBaseConfigs) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/Bios/iScsi/Settings | [HpiSCSISoftwareInitiator](#HpiSCSISoftwareInitiator) | HTTP Allow: GET, PATCH, PUT |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/FirmwareInventory | [FwSwVersionInventory](#FwSwVersionInventory) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/LogServices | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/LogServices/IML](#/rest/v1/Systems/{item}/LogServices/IML) | [LogService](#LogService) |
| /rest/v1/Systems/{item}/LogServices/IML | [LogService](#LogService) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
 /links/Entries[] | [/rest/v1/Systems/{item}/LogServices/IML/Entries](#/rest/v1/Systems/{item}/LogServices/IML/Entries) | [Collection](#Collection) |
| /rest/v1/Systems/{item}/LogServices/IML/Entries | [Collection](#Collection) | HTTP Allow: GET, POST |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/LogServices/IML/Entries/{item}](#/rest/v1/Systems/{item}/LogServices/IML/Entries/{item}) | [LogEntry](#LogEntry) |
| /rest/v1/Systems/{item}/LogServices/IML/Entries/{item} | [LogEntry](#LogEntry) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/Memory | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/Memory/{item}](#/rest/v1/Systems/{item}/Memory/{item}) | [HpMemory](#HpMemory) |
| /rest/v1/Systems/{item}/Memory/{item} | [HpMemory](#HpMemory) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/NetworkAdapters | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/NetworkAdapters/{item}](#/rest/v1/Systems/{item}/NetworkAdapters/{item}) | [BaseNetworkAdapter](#BaseNetworkAdapter) |
| /rest/v1/Systems/{item}/NetworkAdapters/{item} | [BaseNetworkAdapter](#BaseNetworkAdapter) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/PCIDevices | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/PCIDevices/{item}](#/rest/v1/Systems/{item}/PCIDevices/{item}) | [HpServerPciDevice](#HpServerPciDevice) |
| /rest/v1/Systems/{item}/PCIDevices/{item} | [HpServerPciDevice](#HpServerPciDevice) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/PCISlots | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/PCISlots/{item}](#/rest/v1/Systems/{item}/PCISlots/{item}) | [HpServerPCISlot](#HpServerPCISlot) |
| /rest/v1/Systems/{item}/PCISlots/{item} | [HpServerPCISlot](#HpServerPCISlot) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/SecureBoot | [HpSecureBoot](#HpSecureBoot) | HTTP Allow: GET, PATCH |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/SmartStorage | [HpSmartStorage](#HpSmartStorage) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/ArrayControllers | [/rest/v1/Systems/{item}/SmartStorage/ArrayControllers](#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers) | [Collection](#Collection) |
 /links/HostBusAdapters | [/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters](#/rest/v1/Systems/{item}/SmartStorage/HostBusAdapters) | [Collection](#Collection) |
| /rest/v1/Systems/{item}/SmartStorage/ArrayControllers | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}](#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}) | [HpSmartStorageArrayController](#HpSmartStorageArrayController) |
| /rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item} | [HpSmartStorageArrayController](#HpSmartStorageArrayController) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/LogicalDrives | [/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives](#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives) | [Collection](#Collection) |
 /links/PhysicalDrives | [/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives](#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives) | [Collection](#Collection) |
 /links/StorageEnclosures | [/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures](#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures) | [Collection](#Collection) |
| /rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives/{item}](#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives/{item}) | [HpSmartStorageDiskDrive](#HpSmartStorageDiskDrive) |
| /rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/DiskDrives/{item} | [HpSmartStorageDiskDrive](#HpSmartStorageDiskDrive) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives/{item}](#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives/{item}) | [HpSmartStorageLogicalDrive](#HpSmartStorageLogicalDrive) |
| /rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/LogicalDrives/{item} | [HpSmartStorageLogicalDrive](#HpSmartStorageLogicalDrive) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
 /links/Member[] | [/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures/{item}](#/rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures/{item}) | [HpSmartStorageStorageEnclosure](#HpSmartStorageStorageEnclosure) |
| /rest/v1/Systems/{item}/SmartStorage/ArrayControllers/{item}/StorageEnclosures/{item} | [HpSmartStorageStorageEnclosure](#HpSmartStorageStorageEnclosure) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |
| /rest/v1/Systems/{item}/SmartStorage/HostBusAdapters | [Collection](#Collection) | HTTP Allow: GET |
 Links to other resources | to resource URI | to resource Type |

# Data Model Type Reference

This section documents each type of resource.  Note that more than one resource may be of the same type.  Not all resource instances implement every property specified in the definition.

## "AccountService" Resource Type
### Resource Instances

[/rest/v1/AccountService](#/rest/v1/AccountService)

See [Resource Map](#ResourceMap) for more details.

This is the schema definition for the Account service. It represents the properties for this service and has links to the list of accounts.

<div class="ExternalDoc" id="AccountService">

<div class="Annotation" id="AccountService">

You may create an iLO account by building a request JSON object of type [ManagerAccount](#ManagerAccount) and POSTing it to the Collection pointed to by the "Accounts" link. For Example:

<div class="Code">POST {"UserName": "newuser", "Password": "newpassword", "Oem": {"Hp": {"Privileges": {"RemoteConsolePriv": true, "VirtualMediaPriv": true, "UserConfigPriv": true, "iLOConfigPriv": true, "VirtualPowerAndResetPriv": true}, "LoginName": "newuser"}}}</div>

</div>

</div>

"AccountService" defines the following properties:

### "Oem/Hp/AuthFailureDelayTimeSeconds"

<div>

This property is a member of [AccountService](#AccountService)

<div class="PropertyDescription">The time in seconds to delay after AuthFailuresBeforeDelay+1 authentication attempts have failed. Values of 2, 5, 10, and 30 seconds are valid.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer</div>

</div>







### "Oem/Hp/AuthFailureDelayTimeSeconds"

<div>

This property is a member of [AccountService](#AccountService)

<div class="PropertyDescription">The time in seconds to delay after AuthFailuresBeforeDelay+1 authentication attempts have failed. Values of 2, 5, 10, and 30 seconds are valid.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer</div>

</div>

<div>

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |
| PATCH | This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers. |

### PATCH Example

HTTP PATCH to resource with request JSON:

<div class="Code">{"Oem": {"Hp": {"AuthFailureDelayTimeSeconds": <integer-value>}}}</div>

The property "Oem/Hp/AuthFailureDelayTimeSeconds" on resource type [AccountService](#AccountService) may not support PATCH of all values and may result in an HTTP 400 error with response of Type [ExtendedError](#ExtendedError). Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries.

</div>

### "Oem/Hp/AuthFailureLoggingThreshold"

<div>

This property is a member of [AccountService](#AccountService)

<div class="PropertyDescription">This property enables you to view and configure logging criteria for failed authentications. A failed login log entry is recorded after the configured number of attempts. 0 = feature disabled; 1-3 and 5 are allowable values.</div>

</div>

<div class="ExternalDoc" id="AccountService:Oem/Hp/AuthFailureLoggingThreshold">

<div class="Annotation" id="AccountService:Oem/Hp/AuthFailureLoggingThreshold">

"AuthFailureLoggingThreshold" may be PATCHed to the values 0, 1, 2, 3, or 5\. The value of 4 is not supported by iLO 4.

</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |
| PATCH | This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers. |

### PATCH Example

HTTP PATCH to resource with request JSON:

<div class="Code">{"Oem": {"Hp": {"AuthFailureLoggingThreshold": <integer-value>}}}</div>

The property "Oem/Hp/AuthFailureLoggingThreshold" on resource type [AccountService](#AccountService) may not support PATCH of all values and may result in an HTTP 400 error with response of Type [ExtendedError](#ExtendedError). Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries.

</div>

### "Oem/Hp/AuthFailuresBeforeDelay"

<div>

This property is a member of [AccountService](#AccountService)

<div class="PropertyDescription">The number of failed authentication attempts allowed before authentication is delayed by AuthFailureDelayTimeSeconds. Values of 0, 1, 3, and 5 are valid, with 0 indicating delay after each authentication failure.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer</div>

</div>

<div>

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |
| PATCH | This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers. |

### PATCH Example

HTTP PATCH to resource with request JSON:

<div class="Code">{"Oem": {"Hp": {"AuthFailuresBeforeDelay": <integer-value>}}}</div>

The property "Oem/Hp/AuthFailuresBeforeDelay" on resource type [AccountService](#AccountService) may not support PATCH of all values and may result in an HTTP 400 error with response of Type [ExtendedError](#ExtendedError). Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries.

</div>

### "Oem/Hp/MinPasswordLength"

<div>

This property is a member of [AccountService](#AccountService)

<div class="PropertyDescription">This property specifies the minimum number of characters allowed when a user password is set or changed. It must be a value from 0 to 39.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer from 0 to 39.</div>

</div>

<div>

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |
| PATCH | This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers. |

### PATCH Example

HTTP PATCH to resource with request JSON:

<div class="Code">{"Oem": {"Hp": {"MinPasswordLength": <integer-value>}}}</div>

The property "Oem/Hp/MinPasswordLength" on resource type [AccountService](#AccountService) may not support PATCH of all values and may result in an HTTP 400 error with response of Type [ExtendedError](#ExtendedError). Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries.

</div>

## "BaseNetworkAdapter" Resource Type

### Resource Instances

[/rest/v1/Systems/{item}/NetworkAdapters/{item}](#/rest/v1/Systems/{item}/NetworkAdapters/{item})

See [Resource Map](#ResourceMap) for more details.

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Backup/Date"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build date of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Backup/DebugBuild"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Boolean ('true' or 'false')</div>

</div>

<div>

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Backup/Family"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The family of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Backup/MajorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The major version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Backup/MinorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The minor version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Backup/Time"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build time of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Backup/VersionString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/Bios/Bootblock/BuildNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Bootblock/BuildNumberString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The string version of the build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Bootblock/Date"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build date of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Bootblock/DebugBuild"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Boolean ('true' or 'false')</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Bootblock/Family"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The family of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Bootblock/MajorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The major version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Bootblock/MinorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The minor version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Bootblock/Time"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build time of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Bootblock/VersionString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/Bios/Current/BuildNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Current/BuildNumberString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The string version of the build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Current/Date"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build date of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Current/DebugBuild"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Boolean ('true' or 'false')</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Current/Family"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The family of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Current/MajorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The major version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Current/MinorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The minor version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Current/Time"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build time of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/Bios/Current/VersionString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/Bios/UefiClass"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The UEFI BIOS Class value defined in the UEFI specification.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/DeviceDiscoveryComplete/AMSDeviceDiscovery"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This property indicates the current AMS Device Discovery Status.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Busy" |
| "Complete" |
| "NoAMS" |
| "Initial" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/DeviceDiscoveryComplete/DeviceDiscovery"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This property indicates the current device discovery status of devices that are not Smart Array or AMS related.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Busy" |
| "vAuxDeviceDiscoveryComplete" |
| "vMainDeviceDiscoveryComplete" |
| "DataIncomplete" |
| "Initial" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/DeviceDiscoveryComplete/SmartArrayDiscovery"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This property indicates the current Smart Array Storage Device Discovery Status</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Busy" |
| "PendingSoftwareRAID" |
| "Complete" |
| "Initial" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/EndOfPostDelaySeconds"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">Supported on UEFI based systems only. The number of seconds to delay before finalizing POST with the Mode action (e.g. delay before shutdown).</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |
| PATCH | This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers. |

#### PATCH Example

HTTP PATCH to resource with request JSON:

<div class="Code">{"Oem": {"Hp": {"EndOfPostDelaySeconds": <integer-value>}}}</div>

The property "Oem/Hp/EndOfPostDelaySeconds" on resource type [ComputerSystem](#ComputerSystem) may not support PATCH of all values and may result in an HTTP 400 error with response of Type [ExtendedError](#ExtendedError). Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries.

</div>

### "Oem/Hp/IntelligentProvisioningIndex"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">Index in the Firmware Version Table for Intelligent Provisioning.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/IntelligentProvisioningLocation"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">Location string of Intelligent Provisioning in Firmware Version Table.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/IntelligentProvisioningVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">Intelligent Provisioning Version.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/PostMode"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">Supported on UEFI based systems only. The manner in which the system will operate durring and at completion of POST.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Normal" |
| "PostToShutdown" |
| "PostToReboot" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |
| PATCH | This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers. |

#### PATCH Example

HTTP PATCH to resource with request JSON:

<div class="Code">{"Oem": {"Hp": {"PostMode": "PostToShutdown"}}}</div>

The property "Oem/Hp/PostMode" on resource type [ComputerSystem](#ComputerSystem) may not support PATCH of all values and may result in an HTTP 400 error with response of Type [ExtendedError](#ExtendedError). Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries.

</div>

### "Oem/Hp/PostState"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The current state of system POST.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Unknown" |
| "Reset" |
| "PowerOff" |
| "InPost" |
| "InPostDiscoveryComplete" |
| "FinishedPost" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/PowerAllocationLimit"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The total amount of power allocated to the system.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/PowerAutoOn"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">Auto Power-On mode defines what occurs when the AC power is applied to the system.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "RemainOff" |
| "PowerOn" |
| "Restore" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |
| PATCH | This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers. |

#### PATCH Example

HTTP PATCH to resource with request JSON:

<div class="Code">{"Oem": {"Hp": {"PowerAutoOn": "PowerOn"}}}</div>

The property "Oem/Hp/PowerAutoOn" on resource type [ComputerSystem](#ComputerSystem) may not support PATCH of all values and may result in an HTTP 400 error with response of Type [ExtendedError](#ExtendedError). Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries.

</div>

### "Oem/Hp/PowerOnDelay"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The PowerAutoOn policy delay that can also be found in the HpBios::PowerOnDelay object. Will be null if PowerAutoOn is set to RemainOff.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Minimum" |
| "15Sec" |
| "30Sec" |
| "45Sec" |
| "60Sec" |
| "RandomUpTo120Sec" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |
| PATCH | This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers. |

#### PATCH Example

HTTP PATCH to resource with request JSON:

<div class="Code">{"Oem": {"Hp": {"PowerOnDelay": "45Sec"}}}</div>

The property "Oem/Hp/PowerOnDelay" on resource type [ComputerSystem](#ComputerSystem) may not support PATCH of all values and may result in an HTTP 400 error with response of Type [ExtendedError](#ExtendedError). Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries.

</div>

### "Oem/Hp/PowerRegulatorMode"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">HP Power Regulator mode.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OSControl" |
| "Dynamic" |
| "Max" |
| "Min" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/ServerSignature"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The CRC32 of: All Device Signatures combined together, Blade Slot Location in Enclosure, Enclosure UUID, and OneView Domain IP Address</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/ServerSignatureStatus"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The current state of Server Signature.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Initial" |
| "Busy" |
| "Invalid" |
| "Complete" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Backup/BuildNumberString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The string version of the build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Backup/Date"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build date of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Backup/DebugBuild"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Boolean ('true' or 'false')</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Backup/Family"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The family of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Backup/MajorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The major version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Backup/MinorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The minor version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Backup/Time"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build time of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Backup/VersionString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Bootblock/BuildNumberString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The string version of the build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Date"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build date of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Bootblock/DebugBuild"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Boolean ('true' or 'false')</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Family"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The family of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MajorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The major version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Bootblock/MinorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The minor version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Bootblock/Time"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build time of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Bootblock/VersionString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Current/BuildNumberString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The string version of the build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Current/Date"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build date of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Current/DebugBuild"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Boolean ('true' or 'false')</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Current/Family"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The family of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Current/MajorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The major version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Current/MinorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The minor version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Current/Time"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build time of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Current/VersionString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Pending/BuildNumberString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The string version of the build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Pending/Date"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build date of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Pending/DebugBuild"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Boolean ('true' or 'false')</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Pending/Family"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The family of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Pending/MajorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The major version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Pending/MinorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The minor version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Pending/Time"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build time of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/Pending/VersionString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/BuildNumberString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The string version of the build number of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Date"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build date of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/DebugBuild"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">True if the firmware is a debug build; False if it is not.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Boolean ('true' or 'false')</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Family"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The family of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MajorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The major version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/MinorVersion"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The minor version of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/Time"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The build time of the firmware.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/FWVersion/definitions/HpFWVersion/VersionString"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The version string of the firmware. This value might be null if VersionString is unavailable.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Oem/Hp/TrustedModules[]/ModuleType"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This property indicates the type of TPM or TM.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Unspecified" |
| "TPM1.2" |
| "TPM2.0" |
| "TM1.0" |
| "Unknown" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/TrustedModules[]/Status"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This property indicates the TPM or TM status.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "NotPresent" |
| "PresentEnabled" |
| "PresentDisabled" |
| "Unknown" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/VirtualProfile"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The current state of the systems virtual profile. This profile is the one that, when the server is rebooted, will set the Virtual properties. Intent is to use this state to determine whether the server needs to be rebooted so these values are set. Additional informaiton about the profile will be considered later.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Active" |
| "Busy" |
| "Inactive" |
| "Unknown" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "Oem/Hp/VirtualUUID"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">Used in conjunction with the UUID (Logical) value.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "PartNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The manufacturer's system part number.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Power"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The current power state of the system.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "On" |
| "Off" |
| "Unknown" |
| "Reset" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "PowerState"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This is the current power state of the system</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "On" |
| "Off" |
| "Unknown" |
| "Reset" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "ProcessorSummary/Count"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The number of processors in the system.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "ProcessorSummary/Model"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The processor model for the primary or majority of processors in this system.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "ProcessorSummary/Status/Health"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OK" |
| "Warning" |
| "Critical" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "ProcessorSummary/Status/HealthRollUp"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OK" |
| "Warning" |
| "Critical" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "ProcessorSummary/Status/HealthRollup"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OK" |
| "Warning" |
| "Critical" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "ProcessorSummary/Status/State"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Enabled" |
| "Disabled" |
| "Offline" |
| "InTest" |
| "Starting" |
| "Absent" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Processors/Count"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The number of processors in the system.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">Integer greater than or equal to 0.</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Processors/ProcessorFamily"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The processor family for the processors in the system.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Processors/Status/Health"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OK" |
| "Warning" |
| "Critical" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Processors/Status/HealthRollUp"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OK" |
| "Warning" |
| "Critical" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Processors/Status/HealthRollup"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OK" |
| "Warning" |
| "Critical" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Processors/Status/State"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Enabled" |
| "Disabled" |
| "Offline" |
| "InTest" |
| "Starting" |
| "Absent" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "SKU"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">SKU for this system.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "SerialNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The system serial number.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Status/Health"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This represents the health state of this resource in the absence of its dependent resources.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OK" |
| "Warning" |
| "Critical" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Status/HealthRollUp"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OK" |
| "Warning" |
| "Critical" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Status/HealthRollup"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This represents the overall health state from the view of this resource.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "OK" |
| "Warning" |
| "Critical" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Status/State"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">This indicates the known state of the resource, such as if it is enabled.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Enabled" |
| "Disabled" |
| "Offline" |
| "InTest" |
| "Starting" |
| "Absent" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "SystemType"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The type of computer system that this resource represents.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String containing one of the following supported values:

| "Physical" |
| "Virtual" |
| "OS" |
| "PhysicallyPartitioned" |
| "VirtuallyPartitioned" |

</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. |

</div>

### "UUID"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The universal unique identifier for this system.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "Version"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The manufacturer's system version.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### "VirtualSerialNumber"

<div>

This property is a member of [ComputerSystem](#ComputerSystem)

<div class="PropertyDescription">The system virtual serial number.</div>

</div>

<div>

<div class="TypeLabel">JSON type:</div>

<div class="TypeValue">String</div>

</div>

<div>

#### HTTP Operations

| GET | Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. |

</div>

### POST Action "Reset"

<div class="PropertyDescription">