Abstract

This document is a reference to the types, properties, and attributes in the HP RESTFul API for iLO 4 2.10 and later.


HP Part Number: 795535-003
 

Published: June 2015
 

Edition: 1
 

Copyright and Acknowledgements

© Copyright 2015 Hewlett-Packard Development Company, L.P.

Confidential computer software. Valid license from HP required for possession, use or copying. Consistent with FAR 12.211 and 12.212, Commercial Computer Software, Computer Software Documentation, and Technical Data for Commercial Items are licensed to the U.S. Government under vendor's standard commercial license.

The information contained herein is subject to change without notice. The only warranties for HP products and services are set forth in the express warranty statements accompanying such products and services. Nothing herein should be construed as constituting an additional warranty. HP shall not be liable for technical or editorial errors or omissions contained herein.

Acknowledgments

Microsoft®, Windows®, Windows® XP, Windows NT®, and Google Chrome® are U.S. registered trademarks of Microsoft Corporation.

Java and Oracle are registered trademarks of Oracle and/or its affiliates.

UNIX® is a registered trademark of The Open Group.

Prerequisites and Audience

This paper assumes the reader is familiar with HTTP operations and RESTful web service APIs. The reader should be familiar with JSON and UTF-8 encoding as well as HTTP operations and headers. 

This paper is a reference and is intended to be used in conjunction with the paper entitled "Managing HP Servers Using iLO 4 and the HP RESTful API."  This other document is an introduction to using the HP RESTful API, while this document provides detail on individual properties and messages.

First Things

HP Gen9 Servers running iLO 4 2.00 or later feature a new management interface called the “HP RESTful API.” The HP RESTful API is a RESTful Web Service API served by iLO’s web server. If you are familiar with RESTful APIs, this should tell you much about how the API works. In short, a RESTful API is an application programming interface using the basic HTTP operations GET, PUT, POST, DELETE, and PATCH. Each HTTP operation either submits or returns a “resource” in the form of UTF-8 encoded JSON. Just as a Web application returns HTML to your browser, a REST interface returns data (in the form of JSON) to your client over the same transport (HTTPS). 

All modern scripting languages make it very easy to write simple REST clients for web services. Most, like Python can transform JSON into internal data structures like dictionaries, allowing for easily access to data. This enables you to write custom code directly to the API instead of using intermediate tools.

If you are not familiar with RESTful APIs, you should pause and do internet research on the subject. This tutorial is intended to point out the things you must consider when creating a proper client to interact with The HP RESTful API. 

Key Benefits of the HP RESTful API

This HP RESTful API will become the main management API for iLO 4 based HP Servers. Its feature set will (in time) become larger than the existing ILO XML API (RIBCL) and IPMI interfaces. Using this API you can take full inventory of the server, control power and reset, configure BIOS and iLO 4 settings, fetch event logs as well as many other things.

This API follows the trend of the Internet in moving to a common pattern for new software interfaces. Many web services in a variety of industries use REST APIs because they are easily to implement, easy to consume, and offer scalability advantages over previous technologies. HP OneView, OpenStack, and many other server management APIs are now REST APIs. Most HP Management software offerings as well as the entire Software Defined Data Center architecture is built upon REST APIs. 

Requirements for using the HP RESTful API

The HP RESTful API is available on HP ProLiant and BladeSystem servers with iLO 4 starting with version 2.00. Because 2.00 firmware is an update to any iLO 4-equiped server, the benefits of the API can be enjoyed on existing Gen8 servers products as well as future servers. In some cases, the data available on Gen8 servers may be less than newer model servers. In particular, the UEFI BIOS configuration features described later is not available on Gen8 servers. 

The API is available with the iLO 4 Standard license, although some features in the data may not be available without an Advanced or Select license. 

How to Use This Document

This document has three main sections.  

The Resource Map documents the resources in the data model including the URIs and types of the resources as well as the relationships between resources. Not all implementations of the API will contain all the resources in this table and the model may expand in future versions of firmware.

The Data Model Type Reference contains a chapter for each resource type and a section for each property in each resource type.  

The Message Reference documents the MessageID values that may be returned in ExtendedError responses to HTTP operations.

Resource Map

This section documents the resource map. Not all resources will be present in all implementations and the resource model may expand in future versions of the firmware.  The root resource is /rest/v1.


  
/rest/v1 ServiceRoot  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/AccountService /rest/v1/AccountService  AccountService  
 /links/Chassis /rest/v1/Chassis  Collection  
 /links/Managers /rest/v1/Managers  Collection  
 /links/Registries /rest/v1/Registries  Collection  
 /links/Schemas /rest/v1/Schemas  Collection  
 /links/Sessions /rest/v1/Sessions  Collection  
 /links/Systems /rest/v1/Systems  Collection  

 
/rest/v1/AccountService AccountService  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 
 /links/Accounts /rest/v1/AccountService/Accounts  Collection  

 
/rest/v1/AccountService/Accounts Collection  HTTP Allow: GET, POST 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/AccountService/Accounts/{item}  ManagerAccount  

 
/rest/v1/AccountService/Accounts/{item} ManagerAccount  HTTP Allow: GET, PATCH, DELETE 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Chassis Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Chassis/{item}  Chassis  

 
/rest/v1/Chassis/{item} Chassis  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/ComputerSystems[] /rest/v1/Systems/{item}  ComputerSystem  
 /links/PowerMetrics /rest/v1/Chassis/{item}/PowerMetrics  PowerMetrics  
 /links/ThermalMetrics /rest/v1/Chassis/{item}/ThermalMetrics  ThermalMetrics  

 
/rest/v1/Chassis/{item}/PowerMetrics PowerMetrics  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 
 /Oem/Hp/links/FastPowerMeter /rest/v1/Chassis/{item}/PowerMetrics/FastPowerMeter  HPPowerMeter  
 /Oem/Hp/links/FederatedGroupCapping /rest/v1/Chassis/{item}/PowerMetrics/FederatedGroupCapping  HpiLOFederatedGroupCapping  
 /Oem/Hp/links/PowerMeter /rest/v1/Chassis/{item}/PowerMetrics/PowerMeter  HPPowerMeter  

 
/rest/v1/Chassis/{item}/PowerMetrics/FastPowerMeter HPPowerMeter  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Chassis/{item}/PowerMetrics/FederatedGroupCapping HpiLOFederatedGroupCapping  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Chassis/{item}/PowerMetrics/PowerMeter HPPowerMeter  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Chassis/{item}/ThermalMetrics ThermalMetrics  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Managers Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Managers/{item}  Manager  

 
/rest/v1/Managers/{item} Manager  HTTP Allow: GET, POST 
 Links to other resources to resource URI to resource Type 
 /Oem/Hp/links/ActiveHealthSystem /rest/v1/Managers/{item}/ActiveHealthSystem  HpiLOActiveHealthSystem  
 /Oem/Hp/links/DateTimeService /rest/v1/Managers/{item}/DateTime  HpiLODateTime  
 /Oem/Hp/links/EmbeddedMediaService /rest/v1/Managers/{item}/EmbeddedMedia  HpiLOEmbeddedMedia  
 /Oem/Hp/links/FederationGroups /rest/v1/Managers/{item}/FederationGroups  Collection  
 /Oem/Hp/links/FederationPeers /rest/v1/Managers/{item}/FederationPeers  Collection  
 /Oem/Hp/links/LicenseService /rest/v1/Managers/{item}/LicenseService  Collection  
 /Oem/Hp/links/UpdateService /rest/v1/Managers/{item}/UpdateService  HpiLOFirmwareUpdate  
 /links/EthernetNICs /rest/v1/Managers/{item}/NICs  Collection  
 /links/Logs /rest/v1/Managers/{item}/Logs  Collection  
 /links/ManagerForServers[] /rest/v1/Systems/{item}  ComputerSystem  
 /links/NetworkService /rest/v1/Managers/{item}/NetworkService  ManagerNetworkService  
 /links/VirtualMedia /rest/v1/Managers/{item}/VirtualMedia  Collection  

 
/rest/v1/Managers/{item}/ActiveHealthSystem HpiLOActiveHealthSystem  HTTP Allow: GET, PATCH, POST 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Managers/{item}/DateTime HpiLODateTime  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 
 /links/EthernetNICs /rest/v1/Managers/{item}/NICs  Collection  

 
/rest/v1/Managers/{item}/EmbeddedMedia HpiLOEmbeddedMedia  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Managers/{item}/FederationGroups Collection  HTTP Allow: GET, POST 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Managers/{item}/FederationGroups/{item}  HpiLOFederationGroup  

 
/rest/v1/Managers/{item}/FederationGroups/{item} HpiLOFederationGroup  HTTP Allow: GET, PATCH, DELETE 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Managers/{item}/FederationPeers Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Managers/{item}/FederationPeers/{item}  HpiLOFederationPeers  

 
/rest/v1/Managers/{item}/FederationPeers/{item} HpiLOFederationPeers  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Managers/{item}/LicenseService Collection  HTTP Allow: GET, POST 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Managers/{item}/LicenseService/{item}  HpiLOLicense  

 
/rest/v1/Managers/{item}/LicenseService/{item} HpiLOLicense  HTTP Allow: GET, DELETE 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Managers/{item}/Logs Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Managers/{item}/Logs/IEL  LogService  

 
/rest/v1/Managers/{item}/Logs/IEL LogService  HTTP Allow: GET, POST 
 Links to other resources to resource URI to resource Type 
 /links/Entries[] /rest/v1/Managers/{item}/Logs/IEL/Entries  Collection  

 
/rest/v1/Managers/{item}/Logs/IEL/Entries Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Managers/{item}/Logs/IEL/Entries/{item}  LogEntry  

 
/rest/v1/Managers/{item}/Logs/IEL/Entries/{item} LogEntry  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Managers/{item}/NICs Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /Items[]/Oem/Hp/links/DateTimeService /rest/v1/Managers/{item}/DateTime  HpiLODateTime  
 /Items[]/links/NetworkServices[] /rest/v1/Managers/{item}/NetworkService  ManagerNetworkService  
 /links/Member[] /rest/v1/Managers/{item}/NICs/{item}  EthernetNetworkInterface  

 
/rest/v1/Managers/{item}/NICs/{item} EthernetNetworkInterface  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 
 /Oem/Hp/links/DateTimeService /rest/v1/Managers/{item}/DateTime  HpiLODateTime  
 /links/NetworkServices[] /rest/v1/Managers/{item}/NetworkService  ManagerNetworkService  

 
/rest/v1/Managers/{item}/NetworkService ManagerNetworkService  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 
 /Oem/Hp/links/EthernetNICs /rest/v1/Managers/{item}/NICs  Collection  
 /links/SNMPService /rest/v1/Managers/{item}/SnmpService  SnmpService  

 
/rest/v1/Managers/{item}/SnmpService SnmpService  HTTP Allow: GET, PATCH, POST 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Managers/{item}/UpdateService HpiLOFirmwareUpdate  HTTP Allow: GET, POST 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Managers/{item}/VirtualMedia Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Managers/{item}/VirtualMedia/{item}  VirtualMedia  

 
/rest/v1/Managers/{item}/VirtualMedia/{item} VirtualMedia  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Registries Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Registries/{item}  SchemaFile  

 
/rest/v1/Registries/{item} SchemaFile  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Schemas Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Schemas/{item}  SchemaFile  

 
/rest/v1/Schemas/{item} SchemaFile  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Sessions Collection  HTTP Allow: GET, POST 
 Links to other resources to resource URI to resource Type 
 /Oem/Hp/links/MySession /rest/v1/Sessions/{item}  Session  
 /links/Member[] /rest/v1/Sessions/{item}  Session  

 
/rest/v1/Sessions/{item} Session  HTTP Allow: GET, DELETE 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Systems Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Systems/{item}  ComputerSystem  

 
/rest/v1/Systems/{item} ComputerSystem  HTTP Allow: GET, PATCH, POST 
 Links to other resources to resource URI to resource Type 
 /Oem/Hp/links/BIOS /rest/v1/Systems/{item}/Bios  HpBios  
 /Oem/Hp/links/PCIDevices /rest/v1/Systems/{item}/PCIDevices  Collection  
 /Oem/Hp/links/PCISlots /rest/v1/Systems/{item}/PCISlots  Collection  
 /Oem/Hp/links/SecureBoot /rest/v1/Systems/{item}/SecureBoot  HpSecureBoot  
 /links/Chassis[] /rest/v1/Chassis/{item}  Chassis  
 /links/Logs /rest/v1/Systems/{item}/Logs  Collection  
 /links/ManagedBy[] /rest/v1/Managers/{item}  Manager  

 
/rest/v1/Systems/{item}/Bios HpBios  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/BaseConfigs /rest/v1/Systems/{item}/Bios/BaseConfigs  HpBaseConfigs  
 /links/Boot /rest/v1/Systems/{item}/Bios/Boot  HpServerBootSettings  
 /links/Mappings /rest/v1/Systems/{item}/Bios/Mappings  HpBiosMapping  
 /links/Settings /rest/v1/Systems/{item}/Bios/Settings  HpBios  

 
/rest/v1/Systems/{item}/Bios/BaseConfigs HpBaseConfigs  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Systems/{item}/Bios/Boot HpServerBootSettings  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Settings /rest/v1/Systems/{item}/Bios/Boot/Settings  HpServerBootSettings  

 
/rest/v1/Systems/{item}/Bios/Boot/Settings HpServerBootSettings  HTTP Allow: GET, PATCH, PUT 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Systems/{item}/Bios/Mappings HpBiosMapping  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Systems/{item}/Bios/Settings HpBios  HTTP Allow: GET, PATCH, PUT 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Systems/{item}/Logs Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Systems/{item}/Logs/IML  LogService  

 
/rest/v1/Systems/{item}/Logs/IML LogService  HTTP Allow: GET, POST 
 Links to other resources to resource URI to resource Type 
 /links/Entries[] /rest/v1/Systems/{item}/Logs/IML/Entries  Collection  

 
/rest/v1/Systems/{item}/Logs/IML/Entries Collection  HTTP Allow: GET, POST 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Systems/{item}/Logs/IML/Entries/{item}  LogEntry  

 
/rest/v1/Systems/{item}/Logs/IML/Entries/{item} LogEntry  HTTP Allow: GET, PATCH, POST 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Systems/{item}/PCIDevices Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Systems/{item}/PCIDevices/{item}  HpServerPciDevice  

 
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Systems/{item}/PCISlots Collection  HTTP Allow: GET 
 Links to other resources to resource URI to resource Type 
 /links/Member[] /rest/v1/Systems/{item}/PCISlots/{item}  HpServerPCISlot  

 
/rest/v1/Systems/{item}/PCISlots/{item} HpServerPCISlot  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 

 
/rest/v1/Systems/{item}/SecureBoot HpSecureBoot  HTTP Allow: GET, PATCH 
 Links to other resources to resource URI to resource Type 

 

Data Model Type Reference

This section documents each type of resource.  Note that more than one resource may be of the same type.  Not all resource instances implement every property specified in the definition.


 
"AccountService" Resource Type 

Resource Instances 

/rest/v1/AccountService 

See Resource Map for more details. 

This is the schema definition for the Account service. It represents the properties for this service and has links to the list of accounts.


 
You may create an iLO account by building a request JSON object of type  ManagerAccount and POSTing it to the Collection pointed to by the "Accounts" link. For Example:

POST {"UserName": "newuser", "Password": "newpassword", "Oem": {"Hp": {"Privileges": {"RemoteConsolePriv": true, "VirtualMediaPriv": true, "UserConfigPriv": true, "iLOConfigPriv": true, "VirtualPowerAndResetPriv": true}, "LoginName": "newuser"}}} 

"AccountService" defines the following properties specified in JSON-pointer syntax 

"Oem/Hp/AuthFailureLoggingThreshold" 


This property is a member of AccountService only if the sibling property "Oem/Hp/Type" is "typename here" 

This property enables you to view and configure logging criteria for failed authentications. A failed login log entry is recorded after the configured number of attempts. 0 = feature disabled; 1-3 and 5 are allowable values.


 
"AuthFailureLoggingThreshold" may be PATCHed to the values 0, 1, 2, 3, or 5. The value of 4 is not supported by iLO 4.



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"AuthFailureLoggingThreshold": <integer-value>}}}

The property "Oem/Hp/AuthFailureLoggingThreshold" on resource type AccountService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/MinPasswordLength" 


This property is a member of AccountService only if the sibling property "Oem/Hp/Type" is "typename here" 

This property specifies the minimum number of characters allowed when a user password is set or changed. It must be a value from 0 to 39.

 



JSON type:
 
Integer from 0 to 39. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"MinPasswordLength": <integer-value>}}}

The property "Oem/Hp/MinPasswordLength" on resource type AccountService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 


"Chassis" Resource Type 

Resource Instances 

/rest/v1/Chassis/{item} 

See Resource Map for more details. 

The schema definition for the Chassis resource represents the properties for physical components for any system. This object represents racks, rack mount servers, blades, standalone, modular systems, enclosures, and all other containers. The non-CPU/device-centric parts of the schema are accessed either directly or indirectly through this resource.


Chassis resources are members of the Chassis collection at /rest/v1/Chassis. Each Chassis contains an OEM section with HP-specific properties. 

"Chassis" defines the following properties specified in JSON-pointer syntax 

"AssetTag" 


This property is a member of Chassis

The chassis user-assigned asset tag.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"AssetTag": "<string-value>"}

The property "AssetTag" on resource type Chassis may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"ChassisType" 


This property is a member of Chassis

This property indicates the physical form factor type of this resource.

 



JSON type:
 
String containing one of the following supported values: 
"Rack"   
"Blade"   
"Enclosure"   
"StandAlone"   
"RackMount"   
"Card"   
"Cartridge"   
"Row"   
"Pod"   
"Expansion"   
"Sidecar"   
"Zone"   
"Sled"   
"Shelf"   
"Other"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"IndicatorLED" 


This property is a member of Chassis

The chassis indicator LED that is used to identify the chassis. The user can manipulate this LED.

 



JSON type:
 
String containing one of the following supported values: 
"Unknown"   
"Lit"   
"Blinking"   
"Off"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IndicatorLED": "Lit"}

The property "IndicatorLED" on resource type Chassis may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Manufacturer" 


This property is a member of Chassis

The chassis manufacturer.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Model" 


This property is a member of Chassis

The chassis model number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Oem/Hp/BayNumber" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The position of the chassis inside an enclosure.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Firmware/PlatformDefinitionTable/Current/VersionString" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The version of the Intelligent Platform Abstraction Data.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Firmware/PowerManagementController/Current/VersionString" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The firmware version of the Power Monitor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/Family" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The family type of the Power Monitor hardware.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Firmware/PowerManagementControllerBootloader/Current/VersionString" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The firmware version of the Power Monitor boot loader.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Firmware/SASProgrammableLogicDevice/Current/VersionString" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The firmware version of the SAS controller.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Firmware/SPSFirmwareVersionData/Current/VersionString" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The SPS FW Version number, aka ME FW Version, AAAA.BBBB.CCCC.DDDD.E

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Firmware/SystemProgrammableLogicDevice/Current/VersionString" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The firmware version of the CPLD.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Location/GeographicLocation/RackName" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The name of the chassis enclosure.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Location/LocationInRack/RackLdsPartNumber" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The chassis rack part number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Location/LocationInRack/RackLdsProductDescription" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The chassis rack product description.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Location/LocationInRack/RackUHeight" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The chassis rack U height.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Location/LocationInRack/RackUUID" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The chassis rack UUID.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Location/LocationInRack/TagVersion" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The chassis rack tag version.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Location/LocationInRack/ULocation" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The chassis rack U location.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Location/LocationInRack/UPosition" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The chassis U position in the rack.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Location/LocationOfChassis/UUID" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The chassis UUID provided by SMBIOS.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/PowerAlertMode/Activated" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The power alert mode activation state.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/PowerAlertMode/AlertPowerWatts" 


This property is a member of Chassis only if the sibling property "Oem/Hp/Type" is "typename here" 

The power consumption of the system when operating in alert mode.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PartNumber" 


This property is a member of Chassis

The chassis part number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"SKU" 


This property is a member of Chassis

The chassis SKU.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"SerialNumber" 


This property is a member of Chassis

The chassis serial number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Status/Health" 


This property is a member of Chassis

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/HealthRollUp" 


This property is a member of Chassis

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/State" 


This property is a member of Chassis

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Version" 


This property is a member of Chassis

The chassis version.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 


"Collection" Resource Type 

Resource Instances 

/rest/v1/AccountService/Accounts 

/rest/v1/Chassis 

/rest/v1/Managers 

/rest/v1/Managers/{item}/FederationGroups 

/rest/v1/Managers/{item}/FederationPeers 

/rest/v1/Managers/{item}/LicenseService 

/rest/v1/Managers/{item}/Logs 

/rest/v1/Managers/{item}/Logs/IEL/Entries 

/rest/v1/Managers/{item}/NICs 

/rest/v1/Managers/{item}/VirtualMedia 

/rest/v1/Registries 

/rest/v1/Schemas 

/rest/v1/Sessions 

/rest/v1/Systems 

/rest/v1/Systems/{item}/Logs 

/rest/v1/Systems/{item}/Logs/IML/Entries 

/rest/v1/Systems/{item}/PCIDevices 

/rest/v1/Systems/{item}/PCISlots 

See Resource Map for more details. 


 

"Collection" defines the following properties specified in JSON-pointer syntax 

"MemberType" 


This property is a member of Collection

This property has the type of members in this collection. All of the members of a collection have the same value for their Type property, thus they are all the same kind of resource.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Total" 


This property is a member of Collection

The total number of collection members.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/FirstPage/0/count" 


This property is a member of Collection

The number of resources represented on the referenced page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/FirstPage/0/page" 


This property is a member of Collection

The number of the first page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/FirstPage/1/count" 


This property is a member of Collection

The number of resources represented on the referenced page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/FirstPage/1/start" 


This property is a member of Collection

The start item index of the first page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/LastPage/0/count" 


This property is a member of Collection

The number of resources represented on the referenced page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/LastPage/0/page" 


This property is a member of Collection

The number of the last page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/LastPage/1/count" 


This property is a member of Collection

The number of resources represented on the referenced page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/LastPage/1/start" 


This property is a member of Collection

The start item index of the last page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/Member[]/frag" 


This property is a member of Collection

A JSON path fragment to a member of the items array.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/Member[]/id" 


This property is a member of Collection

The identifier value of the linked resource.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/NextPage/0/count" 


This property is a member of Collection

The number of resources represented on the referenced page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/NextPage/0/page" 


This property is a member of Collection

The number of the next page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/NextPage/1/count" 


This property is a member of Collection

The number of items on the next page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/NextPage/1/start" 


This property is a member of Collection

The start value can be used in a query on the URI to get the next page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/PrevPage/0/count" 


This property is a member of Collection

The number of resources represented on the referenced page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/PrevPage/0/page" 


This property is a member of Collection

The number of the previous page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/PrevPage/1/count" 


This property is a member of Collection

The number of resources represented on the referenced page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/PrevPage/1/start" 


This property is a member of Collection

The start item index of the previous page.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"ComputerSystem" Resource Type 

Resource Instances 

/rest/v1/Systems/{item} 

See Resource Map for more details. 

The schema definition of a computer system and its properties. A computer system represents a physical or virtual machine and the local resources, such as memory, CPU, and other devices that can be accessed from that machine.


ComputerSystem resources are members of the Systems collection at /rest/v1/Systems. Each ComputerSystem contains an OEM section with HP-specific properties. Because resource types are used in multiple implementations, not all instances of the ComputerSystem type will contain all the properties listed below. 

"ComputerSystem" defines the following properties specified in JSON-pointer syntax 

"AssetTag" 


This property is a member of ComputerSystem

A user-definable tag that is used to track this system for inventory or other client purposes.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"AssetTag": "<string-value>"}

The property "AssetTag" on resource type ComputerSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"BIOSPOSTCode" 


This property is a member of ComputerSystem

The BIOS Power on Self Test code from the last system boot.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Bios/Current/VersionString" 


This property is a member of ComputerSystem

This string represents the version of the firmware image.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Boot/BootSourceOverrideEnabled" 


This property is a member of ComputerSystem

BootSourceOverrideTarget must be specified before BootSourceOverrideEnabled can be used.

 



JSON type:
 
String containing one of the following supported values: 
"Disabled"   
"Once"   
"Continuous"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Boot": {"BootSourceOverrideEnabled": "Once"}}

The property "Boot/BootSourceOverrideEnabled" on resource type ComputerSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Boot/BootSourceOverrideSupported[]" 


This property is a member of ComputerSystem

The boot information for the current resource.

 



JSON type:
 
String containing one of the following supported values: 
"None"   
"Pxe"   
"Floppy"   
"Cd"   
"Usb"   
"Hdd"   
"BiosSetup"   
"Utilities"   
"Diags"   
"UefiShell"   
"UefiTarget"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Boot/BootSourceOverrideTarget" 


This property is a member of ComputerSystem

The current boot source to be used at next boot instead of the normal boot device, if BootSourceOverrideEnabled is not Disabled.

 



JSON type:
 
String containing one of the following supported values: 
"None"   
"Pxe"   
"Floppy"   
"Cd"   
"Usb"   
"Hdd"   
"BiosSetup"   
"Utilities"   
"Diags"   
"UefiShell"   
"UefiTarget"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Boot": {"BootSourceOverrideTarget": "Hdd"}}

The property "Boot/BootSourceOverrideTarget" on resource type ComputerSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Boot/UefiTargetBootSourceOverride" 


This property is a member of ComputerSystem

The UEFI device path of the device to boot from when BootSourceOverrideTarget is UefiTarget.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Boot": {"UefiTargetBootSourceOverride": "<string-value>"}}

The property "Boot/UefiTargetBootSourceOverride" on resource type ComputerSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Boot/UefiTargetBootSourceOverrideSupported[]" 


This property is a member of ComputerSystem

An array of structured boot strings.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"HostCorrelation/HostFQDN" 


This property is a member of ComputerSystem

This object contains operating environment reference information to correlate the system information with the host operating environment information to assist clients with correlating the two access points.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"HostCorrelation/HostMACAddress[]" 


This property is a member of ComputerSystem

This object contains operating environment reference information to correlate the system information with the host operating environment information to assist clients with correlating the two access points.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"HostCorrelation/HostName" 


This property is a member of ComputerSystem

This object contains operating environment reference information to correlate the system information with the host operating environment information to assist clients with correlating the two access points.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"HostCorrelation/IPAddress[]" 


This property is a member of ComputerSystem

This object contains operating environment reference information to correlate the system information with the host operating environment information to assist clients with correlating the two access points.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"IndicatorLED" 


This property is a member of ComputerSystem

The state of the indicator LED.

 



JSON type:
 
String containing one of the following supported values: 
"Unknown"   
"Lit"   
"Blinking"   
"Off"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IndicatorLED": "Lit"}

The property "IndicatorLED" on resource type ComputerSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Manufacturer" 


This property is a member of ComputerSystem

The manufacturer or OEM of this system.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Memory/Status/Health" 


This property is a member of ComputerSystem

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Memory/Status/HealthRollUp" 


This property is a member of ComputerSystem

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Memory/Status/State" 


This property is a member of ComputerSystem

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Memory/TotalSystemMemoryGB" 


This property is a member of ComputerSystem

The total amount of memory (GB) in the system.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Model" 


This property is a member of ComputerSystem

The model information that the manufacturer uses to refer to this system.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Oem/Hp/Battery[]/Condition" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Condition of battery.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Battery[]/ErrorCode" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Error Code of battery.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Battery[]/FirmwareVersion" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Firmware Version of battery.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Battery[]/Index" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Index of battery.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Battery[]/MaxCapWatts" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Maximum Capacity of battery in watts.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Battery[]/Model" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Model of battery.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Battery[]/Present" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Presence of battery.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Battery[]/SerialNumber" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Serial Number of battery.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Battery[]/Spare" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Spare of battery.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Bios/UefiClass" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

The UEFI BIOS Class value defined in the UEFI specification.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/EndOfPostDelaySeconds" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Supported on UEFI based systems only. The number of seconds to delay before finalizing POST with the Mode action (e.g. delay before shutdown).

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"EndOfPostDelaySeconds": <integer-value>}}}

The property "Oem/Hp/EndOfPostDelaySeconds" on resource type ComputerSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IntelligentProvisioningIndex" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Index in the Firmware Version Table for Intelligent Provisioning.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Oem/Hp/IntelligentProvisioningLocation" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Location string of Intelligent Provisioning in Firmware Version Table.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/IntelligentProvisioningVersion" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Intelligent Provisioning Version.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/PostMode" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Supported on UEFI based systems only. The manner in which the system will operate durring and at completion of POST.

 



JSON type:
 
String containing one of the following supported values: 
"Normal"   
"PostToShutdown"   
"PostToReboot"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"PostMode": "PostToShutdown"}}}

The property "Oem/Hp/PostMode" on resource type ComputerSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/PostState" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

The current state of system POST.

 



JSON type:
 
String containing one of the following supported values: 
"Unknown"   
"Reset"   
"PowerOff"   
"InPost"   
"InPostDiscoveryComplete"   
"FinishedPost"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Oem/Hp/PowerAllocationLimit" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

The total amount of power allocated to the system.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Oem/Hp/PowerAutoOn" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Auto Power-On mode defines what occurs when the AC power is applied to the system.

 



JSON type:
 
String containing one of the following supported values: 
"RemainOff"   
"PowerOn"   
"Restore"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"PowerAutoOn": "PowerOn"}}}

The property "Oem/Hp/PowerAutoOn" on resource type ComputerSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/PowerOnDelay" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

The PowerAutoOn policy delay that can also be found in the HpBios::PowerOnDelay object.

 



JSON type:
 
String containing one of the following supported values: 
"Minimum"   
"15Sec"   
"30Sec"   
"45Sec"   
"60Sec"   
"RandomUpTo120Sec"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"PowerOnDelay": "45Sec"}}}

The property "Oem/Hp/PowerOnDelay" on resource type ComputerSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/PowerRegulatorMode" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

HP Power Regulator mode.

 



JSON type:
 
String containing one of the following supported values: 
"OSControl"   
"Dynamic"   
"Max"   
"Min"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/PowerRegulatorModesSupported[]" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

The power regulator modes supported by the system.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/ServerSignature" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

The CRC32 of: All Device Signatures combined together, Blade Slot Location in Enclosure, Enclosure UUID, and OneView Domain IP Address

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Oem/Hp/TrustedModules[]/Status" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

This property indicates the TPM or TM status.

 



JSON type:
 
String containing one of the following supported values: 
"NotPresent"   
"PresentEnabled"   
"PresentDisabled"   
"Unknown"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/VirtualProfile" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

The current state of the systems virtual profile. This profile is the one that, when the server is rebooted, will set the Virtual properties. Intent is to use this state to determine whether the server needs to be rebooted so these values are set. Additional informaiton about the profile will be considered later.

 



JSON type:
 
String containing one of the following supported values: 
"Active"   
"Busy"   
"Inactive"   
"Unknown"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/VirtualUUID" 


This property is a member of ComputerSystem only if the sibling property "Oem/Hp/Type" is "typename here" 

Used in conjunction with the UUID (Logical) value.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PartNumber" 


This property is a member of ComputerSystem

The manufacturer's system part number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Power" 


This property is a member of ComputerSystem

The current power state of the system.

 



JSON type:
 
String containing one of the following supported values: 
"On"   
"Off"   
"Unknown"   
"Reset"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Processors/Count" 


This property is a member of ComputerSystem

The number of processors in the system.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Processors/ProcessorFamily" 


This property is a member of ComputerSystem

The processor family for the processors in the system.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Processors/Status/Health" 


This property is a member of ComputerSystem

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Processors/Status/HealthRollUp" 


This property is a member of ComputerSystem

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Processors/Status/State" 


This property is a member of ComputerSystem

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SKU" 


This property is a member of ComputerSystem

SKU for this system.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"SerialNumber" 


This property is a member of ComputerSystem

The system serial number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Status/Health" 


This property is a member of ComputerSystem

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/HealthRollUp" 


This property is a member of ComputerSystem

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/State" 


This property is a member of ComputerSystem

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SystemType" 


This property is a member of ComputerSystem

The type of computer system that this resource represents.

 



JSON type:
 
String containing one of the following supported values: 
"Physical"   
"Virtual"   
"OS"   
"PhysicallyPartitioned"   
"VirtuallyPartitioned"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"UUID" 


This property is a member of ComputerSystem

The universal unique identifier for this system.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Version" 


This property is a member of ComputerSystem

The manufacturer's system version.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"VirtualSerialNumber" 


This property is a member of ComputerSystem

The system virtual serial number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 


POST Action "Reset" 

Parameter "ResetType" 

"ResetType" may be one of the following values: 

"On"  
"ForceOff"  
"ForceRestart"  
"Nmi"  
"PushPowerButton"  

Example

HTTP POST to resource with request JSON:

{ "Action": "Reset", "ResetType": "On"} 

POST Action "PowerButton" 

Parameter "PushType" 

"PushType" may be one of the following values: 

"Press"  
"PressAndHold"  

Parameter "Target" 

"Target" may be one of the following values: 

"/Oem/Hp"  

Example

HTTP POST to resource with request JSON:

{ "Action": "PowerButton", "PushType": "Press", "Target": "/Oem/Hp"} 

POST Action "SystemReset" 

Parameter "ResetType" 

"ResetType" may be one of the following values: 

"ColdBoot"  

Parameter "Target" 

"Target" may be one of the following values: 

"/Oem/Hp"  

Example

HTTP POST to resource with request JSON:

{ "Action": "SystemReset", "ResetType": "ColdBoot", "Target": "/Oem/Hp"} 

"EthernetNetworkInterface" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/NICs/{item} 

See Resource Map for more details. 

The schema definition of a simple Ethernet NIC resource.

 

"EthernetNetworkInterface" defines the following properties specified in JSON-pointer syntax 

"Autosense" 


This property is a member of EthernetNetworkInterface

The autosense speed/duplex enabled or disabled. Autosense can only be disabled if the SpeedMbps and FullDuplex values are specified. Autosense is only applicable and modifiable for a dedicated network port and cannot be modified for blade servers.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Autosense": true}

The property "Autosense" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"FQDN" 


This property is a member of EthernetNetworkInterface

The complete, fully qualified domain name obtained by DNS for this NIC.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"FactoryMacAddress" 


This property is a member of EthernetNetworkInterface

The MAC address assigned to the NIC at the factory.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"FrameSize" 


This property is a member of EthernetNetworkInterface

The MAC frame size (bytes).

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"FrameSize": <integer-value>}

The property "FrameSize" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"FullDuplex" 


This property is a member of EthernetNetworkInterface

The connection duplex status. If Autosense is enabled, this property cannot be modified. Autosense is only applicable and modifiable for a dedicated network port and cannot be modified for blade servers.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"FullDuplex": true}

The property "FullDuplex" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"HostName" 


This property is a member of EthernetNetworkInterface

The DNS Host Name, without any domain information.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"IPv4Addresses[]/Address" 


This property is a member of EthernetNetworkInterface

The IPv4 Address.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IPv4Addresses": [{"Address": "<string-value>"}|null, ...]}

The property "IPv4Addresses[]/Address" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"IPv4Addresses[]/AddressOrigin" 


This property is a member of EthernetNetworkInterface

How the address was determined.

 



JSON type:
 
String containing one of the following supported values: 
"DHCP"   
"Static"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"IPv4Addresses[]/Gateway" 


This property is a member of EthernetNetworkInterface

The IPv4 gateway for this address.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IPv4Addresses": [{"Gateway": "<string-value>"}|null, ...]}

The property "IPv4Addresses[]/Gateway" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"IPv4Addresses[]/SubnetMask" 


This property is a member of EthernetNetworkInterface

The IPv4 Subnet mask.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IPv4Addresses": [{"SubnetMask": "<string-value>"}|null, ...]}

The property "IPv4Addresses[]/SubnetMask" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"IPv6AddressPolicyTable[]/Label" 


This property is a member of EthernetNetworkInterface

The label value for this table entry, as defined in RFC3484 section 2.1.

 



JSON type:
 
Integer from 0 to 100. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IPv6AddressPolicyTable": [{"Label": <integer-value>}|null, ...]}

The property "IPv6AddressPolicyTable[]/Label" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"IPv6AddressPolicyTable[]/Precedence" 


This property is a member of EthernetNetworkInterface

The precedence value for this table entry as defined in RFC3484 section 2.1.

 



JSON type:
 
Integer from 1 to 100. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IPv6AddressPolicyTable": [{"Precedence": <integer-value>}|null, ...]}

The property "IPv6AddressPolicyTable[]/Precedence" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"IPv6AddressPolicyTable[]/Prefix" 


This property is a member of EthernetNetworkInterface

The IPv6 Address Prefix for this table entry as defined in RFC3484 section 2.1.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IPv6AddressPolicyTable": [{"Prefix": "<string-value>"}|null, ...]}

The property "IPv6AddressPolicyTable[]/Prefix" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"IPv6Addresses[]/Address" 


This property is a member of EthernetNetworkInterface

The IPv6 Address.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"IPv6Addresses[]/AddressOrigin" 


This property is a member of EthernetNetworkInterface

How the address was determined.

 



JSON type:
 
String containing one of the following supported values: 
"DHCP"   
"Static"   
"SLAAC"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"IPv6Addresses[]/AddressState" 


This property is a member of EthernetNetworkInterface

The current state of this address as defined in RFC 4862.

 



JSON type:
 
String containing one of the following supported values: 
"Preferred"   
"Deprecated"   
"Tentative"   
"Failed"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"IPv6Addresses[]/PrefixLength" 


This property is a member of EthernetNetworkInterface

The IPv6 Address Prefix Length.

 



JSON type:
 
Integer from 1 to 128. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"IPv6DefaultGateway" 


This property is a member of EthernetNetworkInterface

The IPv6 default gateway address that is currently in use on this interface.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"IPv6StaticAddresses[]/Address" 


This property is a member of EthernetNetworkInterface

A valid IPv6 address.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IPv6StaticAddresses": [{"Address": "<string-value>"}|null, ...]}

The property "IPv6StaticAddresses[]/Address" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"IPv6StaticAddresses[]/PrefixLength" 


This property is a member of EthernetNetworkInterface

The Prefix Length of this IPv6 address.

 



JSON type:
 
Integer from 1 to 128. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IPv6StaticAddresses": [{"PrefixLength": <integer-value>}|null, ...]}

The property "IPv6StaticAddresses[]/PrefixLength" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"LinkTechnology" 


This property is a member of EthernetNetworkInterface

The link technology, such as Ethernet, for this NIC.

 



JSON type:
 
String containing one of the following supported values: 
"Ethernet"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"MacAddress" 


This property is a member of EthernetNetworkInterface

The effective current MAC address. If the assignable MAC address is not supported, this is a read-only alias of FactoryMacAddress.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"MacAddress": "<string-value>"}

The property "MacAddress" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"MaxIPv6StaticAddresses" 


This property is a member of EthernetNetworkInterface

The maximum number of IPv6 static addresses that can be configured on this interface.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Oem/Hp/ConfigurationSettings" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

The state of the currently displayed configuration settings.

 



JSON type:
 
String containing one of the following supported values: 
"Current"   
"SomePendingReset"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/DHCPv4/Enabled" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether DHCPv4 is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv4": {"Enabled": true}}}}

The property "Oem/Hp/DHCPv4/Enabled" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv4/UseDNSServers" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use DHCPv4-supplied DNS servers. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv4": {"UseDNSServers": true}}}}

The property "Oem/Hp/DHCPv4/UseDNSServers" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv4/UseDomainName" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use a DHCPv4-supplied domain name. Can only be enabled when DHCPv4 is also enabled; otherwis,e this property will be set to false and will be read-only.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv4": {"UseDomainName": true}}}}

The property "Oem/Hp/DHCPv4/UseDomainName" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv4/UseGateway" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use a DHCPv4-supplied gateway. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv4": {"UseGateway": true}}}}

The property "Oem/Hp/DHCPv4/UseGateway" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv4/UseNTPServers" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use DHCPv4-supplied NTP servers. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv4": {"UseNTPServers": true}}}}

The property "Oem/Hp/DHCPv4/UseNTPServers" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv4/UseStaticRoutes" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use DHCPv4-supplied static routes. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv4": {"UseStaticRoutes": true}}}}

The property "Oem/Hp/DHCPv4/UseStaticRoutes" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv4/UseWINSServers" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use DHCPv4-supplied WINS servers. Can only be enabled when DHCPv4 is also enabled; otherwise, this property will be set to false and will be read-only.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv4": {"UseWINSServers": true}}}}

The property "Oem/Hp/DHCPv4/UseWINSServers" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv6/StatefulModeEnabled" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether DHCPv6 Stateful mode is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv6": {"StatefulModeEnabled": true}}}}

The property "Oem/Hp/DHCPv6/StatefulModeEnabled" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv6/StatelessModeEnabled" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether DHCPv6 Stateless mode is enabled. Always enabled by default whenever DHCPv6 Stateful mode is also enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv6": {"StatelessModeEnabled": true}}}}

The property "Oem/Hp/DHCPv6/StatelessModeEnabled" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv6/UseDNSServers" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use DHCPv6-supplied DNS servers. Can only be enabled when DHCPv6 Stateless mode is also enabled; otherwise, this property will be set to false and will be read-only.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv6": {"UseDNSServers": true}}}}

The property "Oem/Hp/DHCPv6/UseDNSServers" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv6/UseDomainName" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use a DHCPv6-supplied domain name. Can only be enabled when DHCPv6 Stateless mode is also enabled; otherwise, this property will be set to false and will be read-only.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv6": {"UseDomainName": true}}}}

The property "Oem/Hp/DHCPv6/UseDomainName" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv6/UseNTPServers" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use DHCPv6-supplied NTP servers. Can only be enabled when DHCPv6 Stateless mode is also enabled; otherwise, this property will be set to false and will be read-only.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv6": {"UseNTPServers": true}}}}

The property "Oem/Hp/DHCPv6/UseNTPServers" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DHCPv6/UseRapidCommit" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to use DHCPv6 rapid commit mode. Can only be enabled when DHCPv6 Stateful mode is also enabled; otherwise, this property will be set to false and will be read-only. Do not enable in networks where more than one DHCPv6 server is configured to provide address assignments.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DHCPv6": {"UseRapidCommit": true}}}}

The property "Oem/Hp/DHCPv6/UseRapidCommit" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/DomainName" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Domain name of the network to which this management processor belongs. This property can only be modified when the management processor is not configured to use a DHCP supplied domain name; otherwise this property is read-only indicating the value is provided by DHCP.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"DomainName": "<string-value>"}}}

The property "Oem/Hp/DomainName" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/HostName" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

The management processor host name.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"HostName": "<string-value>"}}}

The property "Oem/Hp/HostName" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv4/DDNSRegistration" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether DDNS registration is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv4": {"DDNSRegistration": true}}}}

The property "Oem/Hp/IPv4/DDNSRegistration" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv4/DNSServers[]" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Currently configured IPv4 DNS servers in order of descending preference. Static values when not configured to use DHCPv4-supplied DNS servers; otherwise this property is read-only indicating the values are provided by DHCPv4.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv4": {"DNSServers": ["<string-value>"|null, ...]}}}}

The property "Oem/Hp/IPv4/DNSServers[]" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv4/StaticRoutes[]/Destination" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

An IPv4 static route subnet mask. Only writeable when use of DHCPv4-supplied static routes is disabled; otherwise this property is read-only indicating the value is provided by DHCPv4.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv4": {"StaticRoutes": [{"Destination": "<string-value>"}|null, ...]}}}}

The property "Oem/Hp/IPv4/StaticRoutes[]/Destination" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv4/StaticRoutes[]/Gateway" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Currently configured WINS servers in order of descending preference. Static values when not configured to use DHCPv4-supplied WINS servers; otherwise this property is read-only indicating the values are provided by DHCPv4.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv4": {"StaticRoutes": [{"Gateway": "<string-value>"}|null, ...]}}}}

The property "Oem/Hp/IPv4/StaticRoutes[]/Gateway" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv4/StaticRoutes[]/SubnetMask" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

An IPv4 static route gateway. Only writeable when use of DHCPv4-supplied static routes is disabled; otherwise this property is read-only indicating the value is provided by DHCPv4.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv4": {"StaticRoutes": [{"SubnetMask": "<string-value>"}|null, ...]}}}}

The property "Oem/Hp/IPv4/StaticRoutes[]/SubnetMask" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv4/WINSRegistration" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether WINS registration is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv4": {"WINSRegistration": true}}}}

The property "Oem/Hp/IPv4/WINSRegistration" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv4/WINSServers[]" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Currently configured WINS servers in order of descending preference. Static values when not configured to use DHCPv4-supplied WINS servers; otherwise this property is read-only indicating the values are provided by DHCPv4

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv4": {"WINSServers": ["<string-value>"|null, ...]}}}}

The property "Oem/Hp/IPv4/WINSServers[]" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv6/DDNSRegistration" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether IPv6 DDNS registration is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv6": {"DDNSRegistration": true}}}}

The property "Oem/Hp/IPv6/DDNSRegistration" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv6/DNSServers[]" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Currently configured IPv6 DNS servers in order of descending preference. Static values when not configured to use DHCPv6-supplied DNS servers; otherwise this property is read-only indicating the values are provided by DHCPv6.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv6": {"DNSServers": ["<string-value>"|null, ...]}}}}

The property "Oem/Hp/IPv6/DNSServers[]" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv6/SLAACEnabled" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether StateLess Address Auto-Configuration is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv6": {"SLAACEnabled": true}}}}

The property "Oem/Hp/IPv6/SLAACEnabled" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv6/StaticDefaultGateway" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

The IPv6 static default gateway entry.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv6": {"StaticDefaultGateway": "<string-value>"}}}}

The property "Oem/Hp/IPv6/StaticDefaultGateway" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv6/StaticRoutes[]/Destination" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

The IPv6 static route destination address.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv6": {"StaticRoutes": [{"Destination": "<string-value>"}|null, ...]}}}}

The property "Oem/Hp/IPv6/StaticRoutes[]/Destination" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv6/StaticRoutes[]/Gateway" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

The IPv6 static route gateway.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv6": {"StaticRoutes": [{"Gateway": "<string-value>"}|null, ...]}}}}

The property "Oem/Hp/IPv6/StaticRoutes[]/Gateway" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv6/StaticRoutes[]/PrefixLength" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

The prefix length of the IPv6 static route destination address.

 



JSON type:
 
Integer from 1 to 128. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"IPv6": {"StaticRoutes": [{"PrefixLength": <integer-value>}|null, ...]}}}}

The property "Oem/Hp/IPv6/StaticRoutes[]/PrefixLength" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/IPv6/StaticRoutes[]/Status" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Status of this static route entry.

 



JSON type:
 
String containing one of the following supported values: 
"Unknown"   
"Pending"   
"Active"   
"Failed"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/NICEnabled" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether this NIC is enabled or disabled. Enabling one NIC will disable the others. If no NIC is enabled, this management processor is not accessible over the network.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"NICEnabled": true}}}

The property "Oem/Hp/NICEnabled" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/NICSupportsIPv6" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether or not this NIC can support the IPv6 protocol.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/PingGatewayOnStartup" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether to ping the IPv4 gateway on startup.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"PingGatewayOnStartup": true}}}

The property "Oem/Hp/PingGatewayOnStartup" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SharedNetworkPortOptions/NIC" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Selects the system NIC that is to be shared with this management processor.

 



JSON type:
 
String containing one of the following supported values: 
"LOM"   
"FlexibleLOM"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SharedNetworkPortOptions": {"NIC": "FlexibleLOM"}}}}

The property "Oem/Hp/SharedNetworkPortOptions/NIC" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SharedNetworkPortOptions/Port" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

The network adapter port number that is used for sharing. This feature is only applicable on systems and network adapters that support it.

 



JSON type:
 
Integer from 1 to 2. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SharedNetworkPortOptions": {"Port": <integer-value>}}}}

The property "Oem/Hp/SharedNetworkPortOptions/Port" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SupportsFlexibleLOM" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether this system supports FlexibleLOM. Only applies to Shared Network Port.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/SupportsLOM" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether this system supports LOM. Only applies to Shared Network Port.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/VLANEnabled" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether VLAN is enabled. Only applies to Shared Network Port.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"VLANEnabled": true}}}

The property "Oem/Hp/VLANEnabled" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/VLANId" 


This property is a member of EthernetNetworkInterface only if the sibling property "Oem/Hp/Type" is "typename here" 

The VLAN ID/tag. Only applies to Shared Network Port.

 



JSON type:
 
Integer from 1 to 4094. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"VLANId": <integer-value>}}}

The property "Oem/Hp/VLANId" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SettingsResult/ETag" 


This property is a member of EthernetNetworkInterface

ETag of this resource after the settings have been applied.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"SettingsResult/Messages[]/Message" 


This property is a member of EthernetNetworkInterface

Human-readable message.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/MessageArgs[]" 


This property is a member of EthernetNetworkInterface

Array of message arguments. Each argument is substituted into the corresponding spaces in the message when looked up in the message registry.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/MessageID" 


This property is a member of EthernetNetworkInterface

Key for this message, which is used to look up the message in a message registry. The key is in the format <registry>.<majorver>.<minorver>:<messagekey>.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/PropertiesInError[]" 


This property is a member of EthernetNetworkInterface

Array of property names in the request body that caused the errors, if any.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/Resolution" 


This property is a member of EthernetNetworkInterface

Instructions for resolving the issue that caused the error.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/Severity" 


This property is a member of EthernetNetworkInterface

This is the severity of the errors.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Operation" 


This property is a member of EthernetNetworkInterface

Details about the results of applying the settings.

 



JSON type:
 
String containing one of the following supported values: 
"SettingsApply"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Time" 


This property is a member of EthernetNetworkInterface

Time at which the settings were applied.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"SpeedMbps" 


This property is a member of EthernetNetworkInterface

The link speed of the Ethernet interface. If Autosense is enabled, this property cannot be modified. This property can only be modified on a dedicated network port. It cannot be modified for blade servers.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SpeedMbps": <integer-value>}

The property "SpeedMbps" on resource type EthernetNetworkInterface may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Status/Health" 


This property is a member of EthernetNetworkInterface

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/HealthRollUp" 


This property is a member of EthernetNetworkInterface

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/State" 


This property is a member of EthernetNetworkInterface

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"UEFIDevicePath" 


This property is a member of EthernetNetworkInterface

The UEFI device path for this NIC.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"VLANEnable" 


This property is a member of EthernetNetworkInterface

Indicates if VLANs are enabled. If this NIC supports more than one VLAN, this property will not be present and the client should look for VLANs collection in the link section of this resource.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"VLANId" 


This property is a member of EthernetNetworkInterface

The VLAN identifier for this NIC. The VLANId is only present when the VLANEnable is used and when the NIC supports only a single VLAN.

 



JSON type:
 
Integer from 0 to 4095. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 


"ExtendedError" Resource Type 

Resource Instances 

See Resource Map for more details. 

This is the schema definition for the Extended Error. Extended errors can be included in the body of REST API operation responses. They augment the HTTP error codes with more meaningful information about why the error occurred.

 

"ExtendedError" defines the following properties specified in JSON-pointer syntax 

"Messages[]/Message" 


This property is a member of ExtendedError

The human readable message, if provided.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Messages[]/MessageArgs[]" 


This property is a member of ExtendedError

The message arguments array is substituted for the arguments in the message when looked up in the message registry.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Messages[]/MessageID" 


This property is a member of ExtendedError

The key for this message that can be used to look up the message in a message registry.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Messages[]/PropertiesInError[]" 


This property is a member of ExtendedError

The properties in the request body that caused the errors.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Messages[]/Resolution" 


This property is a member of ExtendedError

Provides suggestions for how to resolve the situation that caused the error.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Messages[]/Severity" 


This property is a member of ExtendedError

The severity of the errors.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HPPowerMeter" Resource Type 

Resource Instances 

/rest/v1/Chassis/{item}/PowerMetrics/FastPowerMeter 

/rest/v1/Chassis/{item}/PowerMetrics/PowerMeter 

See Resource Map for more details. 


 

"HPPowerMeter" defines the following properties specified in JSON-pointer syntax 

"Average" 


This property is a member of HPPowerMeter

Average power across all samples, over the last 24 hours.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Maximum" 


This property is a member of HPPowerMeter

Maximum power across all samples, taken from the 24 hour history.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Minimum" 


This property is a member of HPPowerMeter

Minimum power across all samples, taken from the 24 hour history.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/AmbTemp" 


This property is a member of HPPowerMeter

Ambient temperature, in degrees Celsius.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/Average" 


This property is a member of HPPowerMeter

Average power over the sample time.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/Cap" 


This property is a member of HPPowerMeter

Overall power cap for the power meter.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/CpuAvgFreq" 


This property is a member of HPPowerMeter

CPU average frequency of the power supply.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/CpuCapLim" 


This property is a member of HPPowerMeter

CPU cap limit for the power meter.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/CpuMax" 


This property is a member of HPPowerMeter

CPU maximum power consumed by the power meter.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/CpuPwrSavLim" 


This property is a member of HPPowerMeter

CPU power-saving limit for the power meter.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/CpuUtil" 


This property is a member of HPPowerMeter

CPU power utilization.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/Minimum" 


This property is a member of HPPowerMeter

Minimum power over the sample time.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/Peak" 


This property is a member of HPPowerMeter

Peak power over the sample time.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/PrMode" 


This property is a member of HPPowerMeter

Power regulator mode, which can be OS Control, Static High, Static Low or Dynamic.

 



JSON type:
 
String containing one of the following supported values: 
"dyn"   
"min"   
"max"   
"osc"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/PunCap" 


This property is a member of HPPowerMeter

Punitive cap for the power meter.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/Time" 


This property is a member of HPPowerMeter

Time at which the power detail was captured.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerDetail[]/UnachCap" 


This property is a member of HPPowerMeter

Unachievable cap for the power meter.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Samples" 


This property is a member of HPPowerMeter

Number of samples in the array.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HpBaseConfigs" Resource Type 

Resource Instances 

/rest/v1/Systems/{item}/Bios/BaseConfigs 

See Resource Map for more details. 


 

"HpBaseConfigs" defines the following properties specified in JSON-pointer syntax 

"Capabilities/BaseConfig" 


This property is a member of HpBaseConfigs

True if the provider supports PUT/PATCH of the named BaseConfig.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Capabilities/BaseConfigs" 


This property is a member of HpBaseConfigs

True if the provider supports PUT/PATCH of the named BaseConfigs.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HpBios" Resource Type 

Resource Instances 

/rest/v1/Systems/{item}/Bios 

/rest/v1/Systems/{item}/Bios/Settings 

See Resource Map for more details. 


 

"HpBios" defines the following properties specified in JSON-pointer syntax 

"AttributeRegistry" 


This property is a member of HpBios

This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format <schema>.<majorversion>.<minorversion>.<errataversion>.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/ETag" 


This property is a member of HpBios

ETag of this resource after the settings have been applied.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"SettingsResult/Messages[]/Message" 


This property is a member of HpBios

Human-readable message.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/MessageArgs[]" 


This property is a member of HpBios

Array of message arguments. Each argument is substituted into the corresponding spaces in the message when looked up in the message registry.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/MessageID" 


This property is a member of HpBios

Key for this message, which is used to look up the message in a message registry. The key is in the format <registry>.<majorver>.<minorver>:<messagekey>.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/PropertiesInError[]" 


This property is a member of HpBios

Array of property names in the request body that caused the errors, if any.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/Resolution" 


This property is a member of HpBios

Instructions for resolving the issue that caused the error.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/Severity" 


This property is a member of HpBios

This is the severity of the errors.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Operation" 


This property is a member of HpBios

Details about the results of applying the settings.

 



JSON type:
 
String containing one of the following supported values: 
"SettingsApply"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Time" 


This property is a member of HpBios

Time at which the settings were applied.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 


"HpBios Attributes" Resource Type 

Resource Instances 

/rest/v1/Systems/{item}/Bios 

/rest/v1/Systems/{item}/Bios/Settings 

See Resource Map for more details. 

This registry defines a representation of HP BIOS Attribute instances

 

"HpBios Attributes" defines the following properties specified in JSON-pointer syntax 

"AcpiRootBridgePxm" : Memory Proximity Reporting for I/O


Description

This property is a member of HpBios Attributes

When enabled, the System ROM reports the proximity relationship between I/O devices and system memory to the operating system. Most operating systems can use this information to efficiently assign memory resources for devices, such as network controllers and storage devices. Additionally, certain I/O devices might not be able to take advantage of I/O handling benefits if their OS drivers are not properly optimized to support this feature. See your operating system and I/O device documentation for more details.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AcpiSlit" : ACPI SLIT Preferences


Description

This property is a member of HpBios Attributes

The ACPI SLIT (System Locality Information Table) defines the relative access times between processors, memory subsystems, and I/O subsystems. Operating systems that support the SLIT can use this information to improve performance by allocating resources and workloads more efficiently.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AdjSecPrefetch" : Adjacent Sector Prefetch


Description

This property is a member of HpBios Attributes

Use this option to disable the processor Adjacent Sector Prefetch feature. In some cases, setting this option to disabled can improve performance. Typically, setting this option to enabled provides better performance. Only disable this option after performing application benchmarking to verify improved performance in the environment.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AdminEmail" : Administrator E-mail Address


Description

This property is a member of HpBios Attributes

Enter the server administrator's e-mail address.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AdminName" : Administrator Name


Description

This property is a member of HpBios Attributes

Enter the server administrator's name text.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AdminOtherInfo" : Administrator Other Information


Description

This property is a member of HpBios Attributes

Enter the server administrator's information text.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AdminPassword" : Set Admin Password


Description

This property is a member of HpBios Attributes

Use this option to enter the administrator password to protect the server configuration. When this option is enabled, you are prompted for this password before being allowed to modify the configuration.

 



JSON type:
 
Password
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AdminPhone" : Administrator Phone Number


Description

This property is a member of HpBios Attributes

Enter the server administrator's phone number text.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AdvancedMemProtection" : Advanced Memory Protection


Description

This property is a member of HpBios Attributes

Use this option to configure additional memory protection with ECC (Error Checking and Correcting). Options and support vary per system.Advanced ECC keeps all installed memory available for use while still protecting the system against all single-bit failures and certain multi-bit failures. Online Spare Memory enables a system to automatically map out a group of memory that is detected to be at an increased risk of receiving uncorrected memory errors based on an advanced analysis of corrected memory errors. The mapped out memory is automatically replaced by a spare group of memory without interrupting the system. Mirrored Memory provides the maximum protection against uncorrected memory errors that might otherwise result in a system failure. Lockstep Mode with DDDC Support keeps all installed memory available for use while error corrections are performed in cases of multiple DRAM device failures. This support enables protection beyond Advanced ECC. Enabling this option might impact memory performance.

 



JSON type:
 
String containing one of the following supported values: 
"AdvancedEcc"  Advanced ECC Support 
"OnlineSpareAdvancedEcc"  Online Spare with Advanced ECC Support 
"MirroredAdvancedEcc"  Mirrored Memory with Advanced ECC Support 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AsrStatus" : ASR Status


Description

This property is a member of HpBios Attributes

Use this option to configure the Automatic Server Recovery option, which enables the system to automatically reboot if the server locks up.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AsrTimeoutMinutes" : ASR Timeout


Description

This property is a member of HpBios Attributes

When Automatic Server Recovery is enabled, you can use this option to set the time to wait before rebooting the server in the event of an operating system crash or server lockup.

 



JSON type:
 
String containing one of the following supported values: 
"10"  10 Minutes 
"15"  15 Minutes 
"20"  20 Minutes 
"30"  30 Minutes 
"5"  5 Minutes 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AssetTagProtection" : Asset Tag Protection


Description

This property is a member of HpBios Attributes

Use this option to lock Asset Tag information. When set to lock, the Asset Tag is not erased if the default system settings are restored.

 



JSON type:
 
String containing one of the following supported values: 
"Locked"  Locked 
"Unlocked"  Unlocked 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"AutoPowerOn" : Automatic Power-On


Description

This property is a member of HpBios Attributes

Use this option to configure the server to automatically power on when AC power is applied to the system. By default, the system returns to its previous power state when AC power is restored after an AC power loss. This option causes the system to always returns to the "on" state whenever power is applied, even if the system is in the "off" state when power is lost.

 



JSON type:
 
String containing one of the following supported values: 
"AlwaysPowerOn"  Always Power on 
"AlwaysPowerOff"  Always Power Off 
"RestoreLastState"  Restore Last Power State 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"BootMode" : Boot Mode


Description

This property is a member of HpBios Attributes

Use this option to select the boot mode of the system. Selecting UEFI Mode configures the system to boot Unified Extensible Firmware Interface (UEFI) compatible operating systems. Selecting Legacy BIOS Mode configures the system to boot traditional operating systems in Legacy BIOS compatibility mode. The operating system can only boot in the mode in which it is installed. The following options require booting in UEFI Boot Mode: Secure Boot, IPv6 PXE Boot, boot > 2.2 TB Disks in AHCI SATA Mode, and Dynamic Smart Array RAID.

 



JSON type:
 
String containing one of the following supported values: 
"Uefi"  UEFI Mode 
"LegacyBios"  Legacy BIOS Mode 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"BootOrderPolicy" : Boot Order Policy


Description

This property is a member of HpBios Attributes

Use this option to configure how the system attempts to boot devices per the Boot Order when no bootable device is found. If configured to "Retry Boot Order Indefinitely," the system continuously attempts to process the Boot Order until a bootable device is found. If configured to "Attempt Boot Order Once," the system attempts to process all items in the Boot Order once. If configured for "Reset After Failed Boot Attempt," the system attempts to process all items in the Boot Order once, and then reboots the system.

 



JSON type:
 
String containing one of the following supported values: 
"RetryIndefinitely"  Retry Boot Order Indefinitely 
"AttemptOnce"  Attempt Boot Order Once 
"ResetAfterFailed"  Reset After Failed Boot Attempt 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ChannelInterleaving" : Channel Interleaving


Description

This property is a member of HpBios Attributes

You can only configure this option if the Power Profile is set to Custom. Use this option to modify the level of interleaving for which the memory system is configured. Typically, higher levels of memory interleaving result in maximum performance. However, reducing the level of interleaving can result in power savings.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"CollabPowerControl" : Collaborative Power Control


Description

This property is a member of HpBios Attributes

For operating systems that support the Processor Clocking Control (PCC) Interface, enabling this option enables the Operating System to request processor frequency changes even if the Power Regulator option on the server configured for Dynamic Power Savings Mode. For Operating Systems that do not support the PCC Interface, or when the Power Regulator Mode is not configured for Dynamic Power Savings Mode, this option has no effect on system operation.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ConsistentDevNaming" : Consistent Device Naming


Description

This property is a member of HpBios Attributes

Use this option to select the level of Consistent Device Naming. On supported operating systems, NIC ports are named based on their location in the system. CDN Support for LOMs Only names Embedded NICs and FlexibleLOMs. Existing NIC connections retain their name until reinstalled under the OS environment.

 



JSON type:
 
String containing one of the following supported values: 
"LomsOnly"  CDN Support for LOMs Only 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"CustomPostMessage" : Custom POST Message


Description

This property is a member of HpBios Attributes

Enter a message to be displayed during system startup.

 



JSON type:
 
String from 0 to 62 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"DcuIpPrefetcher" : DCU IP Prefetcher


Description

This property is a member of HpBios Attributes

Use this option to disable the processor DCU IP Prefetcher feature. In some cases, setting this option to disabled can improve performance. In most cases, the default value of enabled provides optimal performance. Only disable this option after performing application benchmarking to verify improved performance in the environment. 

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"DcuStreamPrefetcher" : DCU Stream Prefetcher


Description

This property is a member of HpBios Attributes

Use this option to disable the processor DCU Stream Prefetcher feature. In some cases, setting this option to disabled can improve performance. Typically, setting this option to enabled provides better performance. Only disable this option after performing application benchmarking to verify improved performance in your environment.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Dhcpv4" : DHCPv4


Description

This property is a member of HpBios Attributes

When enabled, this option enables obtaining the pre-boot network IPv4 configuration from a DHCP server. Individual settings are not available. When disabled, you must configure static IP address settings individually.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"DynamicPowerCapping" : Dynamic Power Capping Functionality


Description

This property is a member of HpBios Attributes

Use this option to configure when the System ROM executes power calibration during the boot process. In Auto mode, calibration is run the first time the server is booted and is then only run again when the server's hardware configuration or configuration settings change. When disabled, the calibration does not run and Dynamic Power Capping is not supported. When enabled, the calibration is run on every boot.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"DynamicPowerResponse" : Dynamic Power Savings Mode Response


Description

This property is a member of HpBios Attributes

Use this option to enable the System BIOS to control processor performance and power states depending on the processor workload. You can set the response time for switching between power states. - The Fast setting is optimal for most workloads where low latency response to an increase in processor demand is a requirement. - The Slow setting is optimal for workloads where a longer latency response to an increase in processing demand is an acceptable trade-off for reduced power consumption. Selecting this option can have a negative effect on performance, depending on the workload.

 



JSON type:
 
String containing one of the following supported values: 
"Fast"  Fast 
"Slow"  Slow 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbNicEnable" : Embedded NIC


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbSas1Boot" : Embedded SAS Controller 1


Description

This property is a member of HpBios Attributes

When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.

 



JSON type:
 
String containing one of the following supported values: 
"AllTargets"  Boot All Targets 
"ThreeTargets"  Boot Limit to 3 Targets 
"NoTargets"  Boot No Targets 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbSasEnable" : Embedded Storage


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbSata1Enable" : Embedded SATA Controller #1


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbSata2Enable" : Embedded SATA Controller #2


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbVideoConnection" : Embedded Video Connection


Description

This property is a member of HpBios Attributes

When configured for Auto mode, the external video connection to the embedded video controller is automatically disabled to save power when a monitor is not attached. It is automatically enabled when a monitor is attached, including when the server is operating. When configured for Always Disabled, the external video connection to the embedded video controller is disabled and a monitor connected to this port does not display except during system boot. This can be used for security reasons. When configured for Always Enabled, the external video connection to the embedded video controller is always enabled. This option is only required if a monitor is attached with a monitor detection that does not function properly (making AUTO mode not work properly). Note: This option does not affect Integrated Remote Console video. Also, if you press F9 or F11 during system boot, the configured video connector behavior is overridden and the video console remains enabled. This lets you reconfigure the Embedded Video Connection option even if the video is disabled.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"AlwaysDisabled"  Always Disabled 
"AlwaysEnabled"  Always Enabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbeddedDiagnostics" : Embedded Diagnostics


Description

This property is a member of HpBios Attributes

Use this option to enable or disable Embedded Diagnostics functionality. If disabled, you cannot launch Embedded Diagnostics. Enable this option to use the Embedded Diagnostics functionality.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbeddedDiagsMode" : Embedded Diagnostics Mode


Description

This property is a member of HpBios Attributes

Use this option to configure Embedded Diagnostics in Auto or Text Console mode.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"TextConsole"  Text Console 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbeddedSata" : Embedded SATA Configuration


Description

This property is a member of HpBios Attributes

Important: Dynamic Smart Array RAID is not supported when the Boot Mode is configured in Legacy BIOS Mode. Use this option to configure the embedded chipset SATA controller. When selecting the Advanced Host Controller Interface (AHCI) or RAID (if supported), make sure the proper operating system drivers are used for proper operation.

 



JSON type:
 
String containing one of the following supported values: 
"Ahci"  Enable SATA AHCI Support 
"Raid"  Enable Dynamic Smart Array RAID Support 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbeddedSerialPort" : Embedded Serial Port


Description

This property is a member of HpBios Attributes

Select this option to assign the logical COM Port address and associated default resources to the selected physical serial port. The operating system can overwrite this setting.

 



JSON type:
 
String containing one of the following supported values: 
"Com1Irq4"  COM 1; IRQ4; I/O: 3F8h-3FFh 
"Com2Irq3"  COM 2; IRQ3; I/O: 2F8h-2FFh 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbeddedUefiShell" : Embedded UEFI Shell


Description

This property is a member of HpBios Attributes

Use this option to enable or disable the Embedded UEFI Shell. If enabled, you can launch the Embedded UEFI Shell from the pre-boot environment. When enabled, you can add the Embedded UEFI Shell to the UEFI Boot Order if the boot mode is configured for UEFI by selecting the option entitled 'Add Embedded UEFI Shell to Boot Order'. When disabled, the Embedded UEFI Shell is not available in the pre-boot environment, and you cannot add it to the UEFI boot order. The Embedded UEFI Shell is a pre-boot command line environment that you can use for scripting and running UEFI applications. It provides CLI-based commands to configure the server, update the System ROM and other firmware, and obtain system information and error logs.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmbeddedUserPartition" : Embedded User Partition


Description

This property is a member of HpBios Attributes

Use this option to control the Embedded User Partition. The Embedded User Partition is a general purpose disk partition on non-volatile flash memory that is embedded on the system board.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EmsConsole" : EMS Console


Description

This property is a member of HpBios Attributes

Use this option to configure the ACPI serial port settings, which include redirecting the Windows Server Emergency Management console (EMS) through the serial port. If you select this option for redirecting EMS through a network connection, two options are available: 1) When redirecting EMS through a virtual serial port, select the value (COM1 or COM2) that corresponds to the resources assigned to the Virtual Serial Port in the System Options menu. 2) When redirecting EMS through a physical serial port, select the value (COM1 or COM2) that corresponds to the resources assigned to the embedded serial port in the System Options menu. EMS Console is not supported at 38400 BAUD.

 



JSON type:
 
String containing one of the following supported values: 
"Disabled"  Disabled 
"Com1Irq4"  COM 1; IRQ4; I/O: 3F8h-3FFh 
"Com2Irq3"  COM 2; IRQ3; I/O: 2F8h-2FFh 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EnergyPerfBias" : Energy/Performance Bias


Description

This property is a member of HpBios Attributes

You can only configure this option if the Power Profile is set to Custom. Use this option to configure several processor subsystems to optimize the performance and power usage of the processor. Balanced Performance provides optimum power efficiency and is recommended for most environments. Maximum Performance Mode is recommended for environments that require the highest performance and lowest latency but are not sensitive to power consumption. Only use Power Savings Mode in environments that are power sensitive and can accept reduced performance.

 



JSON type:
 
String containing one of the following supported values: 
"MaxPerf"  Maximum Performance 
"BalancedPerf"  Balanced Performance 
"BalancedPower"  Balanced Power 
"PowerSavingsMode"  Power Savings Mode 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"EraseUserDefaults" : Erase User Defaults


Description

This property is a member of HpBios Attributes

Select this option to erase the user defaults backup.

 



JSON type:
 
String containing one of the following supported values: 
"No"  No, Cancel 
"Yes"  Yes, erase the current settings. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ExtendedAmbientTemp" : Extended Ambient Temperature Support


Description

This property is a member of HpBios Attributes

Use this option to enable the server to operate at higher ambient temperatures than normally supported. These options are only supported with specific hardware configurations. See your server documentation before configuring the server to enable extended ambient temperature support. Improper system operation or damage to hardware components can result from enabling these options in unsupported configurations. Selecting Enabled for 40c Ambient (ASHRAE 3) enables the server to operate in environments with ambient temperatures up to 40 degrees Celsius. Selecting Enabled for 45c Ambient (ASHRAE 4) enables the server to operate in environments with ambient temperatures up to 45 degrees Celsius. Not all servers support both 40c Ambient (ASHRAE 3) and 45c Ambient (ASHRAE 4).

 



JSON type:
 
String containing one of the following supported values: 
"Disabled"  Disabled 
"ASHRAE3"  Enabled for 40c Ambient (ASHRAE 3) 
"ASHRAE4"  Enabled for 45c Ambient (ASHRAE 4) 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ExtendedMemTest" : Extended Memory Test


Description

This property is a member of HpBios Attributes

When enabled, the system validates memory during the memory initialization process. If uncorrectable memory errors are detected, the memory is mapped out and the failed DIMMs are logged to the Integrated Management Log (IML). Enabling this option can result in a significant increase in system boot time.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"F11BootMenu" : One-Time Boot Menu (F11 Prompt)


Description

This property is a member of HpBios Attributes

Use this option to disable the POST One-Time Boot F11 Prompt.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"FCScanPolicy" : Fibre Channel/FCoE Scan Policy


Description

This property is a member of HpBios Attributes

Use this option to change the default Fibre Channel or FCoE policy for scanning for boot targets. When configured for Scan All Targets, each installed FC/FCoE adapter scans all available targets. When configured for Scan Configured Targets Only, the FC/FCoE adapters scan only targets that are preconfigured in the devices settings. This option overrides any individual device settings configured in the device specific setup.

 



JSON type:
 
String containing one of the following supported values: 
"AllTargets"  Scan All Targets 
"CardConfig"  Scan Configured Targets Only 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"FanFailPolicy" : Fan Failure Policy


Description

This property is a member of HpBios Attributes

Use this option to configure how the server reacts when fans fail resulting in the server not having required fans in operation. When configured for "Shutdown/Halt on Critical Fan Failures," the server cannot boot or operate when it does not have required fans operating due to one or more fan failures. When configured for "Allow Operation with Critical Fan Failures," the server can boot and operate if it does not have required fans operating due to one or more fan failures. It is recommended that you configure the Fan Failure Policy to the default state of "Shutdown/Halt on Critical Fan Failures." Operating without the required fans operating can result in damage to hardware components.

 



JSON type:
 
String containing one of the following supported values: 
"Shutdown"  Shutdown/Halt on Critical Fan Failures 
"Allow"  Allow Operation with Critical Fan Failures 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"FanInstallReq" : Fan Installation Requirements


Description

This property is a member of HpBios Attributes

Use this option to configure how the server reacts when all required fans are not installed. When configured for Enable Messaging, the server displays messages and log events to the Integrated Management Log (IML) when required fans are not installed. The server can still boot and operate. When configured for Disable Messaging, the server does not display messages and log events when required fans are not installed. All indications that the server is operating without required fans are removed. It is recommended that you leave Fan Installation Requirements in the default state of Enable Messaging. Operating without the required fans can result in damage to hardware components.

 



JSON type:
 
String containing one of the following supported values: 
"EnableMessaging"  Enable Messaging 
"DisableMessaging"  Disable Messaging 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"FlexLom1Enable" : Embedded FlexibleLOM 1


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"HwPrefetcher" : HW Prefetcher


Description

This property is a member of HpBios Attributes

Use this option to disable the processor HW prefetch feature. In some cases, setting this option to disabled can improve performance. Typically, setting this option to enabled provides better performance. Only disable this option after performing application benchmarking to verify improved performance in the environment.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IntelDmiLinkFreq" : Intel DMI Link Frequency


Description

This property is a member of HpBios Attributes

Use this option to force the link speed between the processor and the southbridge to run at slower speeds to save power.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"DmiGen1"  Gen 1 Speed 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IntelNicDmaChannels" : Intel NIC DMA Channels (IOAT)


Description

This property is a member of HpBios Attributes

Use this option to select the Intel NIC DMA Channels support. This is a NIC acceleration option that runs only on Intel-based NICs.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IntelPerfMonitoring" : Intel Performance Monitoring Support


Description

This property is a member of HpBios Attributes

This option does not impact performance. When enabled, this option exposes certain chipset devices that can be used with the Intel Performance Monitoring Toolkit.

 



JSON type:
 
String containing one of the following supported values: 
"Disabled"  Disabled 
"Enabled"  Enabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IntelProcVtd" : Intel(R) VT-d


Description

This property is a member of HpBios Attributes

If enabled, a hypervisor or operating system supporting this option can use hardware capabilities provided by Intel's Virtualization Technology for Directed I/O. You can leave this set to enabled even if you are not using a hypervisor or an operating system that uses this option.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IntelQpiFreq" : Intel QPI Link Frequency


Description

This property is a member of HpBios Attributes

Use this option to set the QPI Link frequency to a lower speed. Running at a lower frequency can reduce power consumption, but can also affect system performance. You can only configure this option if two or more CPUs are present and the Power Profile is set to custom.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"MinQpiSpeed"  Min QPI Speed 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IntelQpiLinkEn" : Intel QPI Link Enablement


Description

This property is a member of HpBios Attributes

Use this option to configure the QPI topology to use fewer links between processors, when available. Changing from the default can reduce QPI bandwidth performance in exchange for less power consumption.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"SingleLink"  Single Link Operation 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IntelQpiPowerManagement" : Intel QPI Link Power Management


Description

This property is a member of HpBios Attributes

Use this option to place the Quick Path Interconnect (QPI) links into a low power state when the links are not being used. This lowers power usage with minimal effect on performance. You can only configure this option if two or more CPUs are present and the Power Profile is set to custom.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IntelTxt" : Intel(R) TXT Support


Description

This property is a member of HpBios Attributes

Use this option to modify Intel TXT support.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IntelligentProvisioning" : Intelligent Provisioning (F10 Prompt)


Description

This property is a member of HpBios Attributes

Use this option to enable or disable the Intelligent Provisioning functionality. When disabled, you are prevented from entering the Intelligent Provisioning environment by pressing F10 during server boot. You must set this option to enabled to use Intelligent Provisioning functionality.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"InternalSDCardSlot" : Internal SD Card Slot


Description

This property is a member of HpBios Attributes

Use this option to enable or disable the Internal SD Card Slot. When set to disabled, the SD card slot is disabled, regardless of whether an SD Card is installed or not. It will not be visible in the pre-boot environment or under the operating system.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"IoNonPostedPrefetching" : I/O Non-posted Prefetching


Description

This property is a member of HpBios Attributes

Disabling non-posted prefetching for I/O can significantly improve performance for a small set of configurations that require a balanced mix of read/write I/O traffic (for example, configurations that include Infiniband) or multiple x16 devices that utilize max bandwidth of the PCI-e bus. Disabling this feature does, however, have a slight impact on 100% I/O read bandwidth.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Ipv4Address" : IPv4 Address


Description

This property is a member of HpBios Attributes

Use this option to specify the pre-boot network IPv4 address. Enter a static IP addresses using dotted-decimal notation (for example, 127.0.0.1). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.

 



JSON type:
 
String from 0 to 15 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Ipv4Gateway" : IPv4 Gateway


Description

This property is a member of HpBios Attributes

Use this option to specify the pre-boot network gateway IPv4 address. Enter a static IP addresses using dotted-decimal notation (for example, 127.0.0.1). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.

 



JSON type:
 
String from 0 to 15 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Ipv4PrimaryDNS" : IPv4 Primary DNS


Description

This property is a member of HpBios Attributes

Use this option to specify the pre-boot network Primary DNS Server IPv4 address. Enter a static IP addresses using dotted-decimal notation (for example, 127.0.0.1). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.

 



JSON type:
 
String from 0 to 15 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Ipv4SecondaryDNS" : IPv4 Secondary DNS


Description

This property is a member of HpBios Attributes

Use this option to specify the pre-boot network Secondary DNS Server IPv4 address. Enter a static IP addresses using dotted-decimal notation (for example, 127.0.0.1). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.

 



JSON type:
 
String from 0 to 15 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Ipv4SubnetMask" : IPv4 Subnet Mask


Description

This property is a member of HpBios Attributes

Use this option to specify the pre-boot network subnet mask. Enter a static IP addresses using dotted-decimal notation (for example, 255.255.255.0). If DHCP is used (DHCPv4 option is enabled), this setting is unavailable because the value is supplied automatically.

 



JSON type:
 
String from 0 to 15 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"MaxMemBusFreqMHz" : Maximum Memory Bus Frequency


Description

This property is a member of HpBios Attributes

You can only configure this option if the Power Profile is set to Custom. Use this option to configure the memory system to run memory at a lower maximum speed than that supported by the installed processor and DIMM configuration. Setting this option to Auto configures the system to run memory at the maximum speed supported.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"1867"  1867 MHz 
"1600"  1600 MHz 
"1333"  1333 MHz 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"MaxPcieSpeed" : Maximum PCI Express Speed


Description

This property is a member of HpBios Attributes

You can only configure this option if the Power Profile is set to Custom. If a PCI Express device does not run properly at its optimal speed, lowering the speed at which the device is running can address this issue. This option enables you to lower the maximum PCI Express speed at which the server allows PCI Express devices to operate. You can also use it to address issues with problematic PCI Express devices. Setting this value to Maximum Supported configures the platform to run at the maximum speed supported by the platform or the PCIe device, whichever is lower.

 



JSON type:
 
String containing one of the following supported values: 
"MaxSupported"  Maximum Supported 
"PcieGen1"  PCIe Generation 1.0 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"MemFastTraining" : Memory Fast Training


Description

This property is a member of HpBios Attributes

Use this option to configure memory training on server reboots. When enabled, the platform uses the previously saved memory training parameters determined from the last cold boot of the server, which improves the server boot time. When disabled, the platform performs a full-memory training on every server reboot.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"MinProcIdlePkgState" : Minimum Processor Idle Power Package C-State


Description

This property is a member of HpBios Attributes

You can configure this option only if the Power Profile is set to Custom. Use this option to select the lowest idle package power state (C-state) of the processor. The processor automatically transitions into package C-states based on the Core C-states in which cores on the processor have transitioned. The higher the package C-state, the lower the power usage of that idle package state. (Package C6 (retention) is the lowest power idle package state supported by the processor).

 



JSON type:
 
String containing one of the following supported values: 
"C6Retention"  Package C6 (retention) State 
"C6NonRetention"  Package C6 (non-retention) State 
"NoState"  No Package State 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"MinProcIdlePower" : Minimum Processor Idle Power Core C-State


Description

This property is a member of HpBios Attributes

You can only configure this option if Power Profile is set to Custom. Use this option to select the lowest idle power state (C-state) of the processor that the operating system uses. The higher the C-state, the lower the power usage of that idle state. (C6 is the lowest power idle state supported by the processor).

 



JSON type:
 
String containing one of the following supported values: 
"C6"  C6 State 
"C3"  C3 State 
"C1E"  C1E State 
"NoCStates"  No C-states 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"MixedPowerSupplyReporting" : Mixed Power Supply Reporting


Description

This property is a member of HpBios Attributes

When enabled, the server logs a message that a mixed power supply configuration is present. When disabled, the server no longer logs messages that a mixed power supply configuration is present.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NetworkBootRetry" : Network Boot Retry Support


Description

This property is a member of HpBios Attributes

Use this option to disable the Network Boot Retry setting. By default, the System BIOS attempts to boot the Network device (such as a PXE device) up to 20 times before moving to the next IPL device.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot1" : Embedded NIC 1 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot10" : Embedded NIC 10 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot11" : Embedded NIC 11 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot12" : Embedded NIC 12 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot2" : Embedded NIC 2 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot3" : Embedded NIC 3 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot4" : Embedded NIC 4 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot5" : Embedded NIC 5 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot6" : Embedded NIC 6 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot7" : Embedded NIC 7 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot8" : Embedded NIC 8 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NicBoot9" : Embedded NIC 9 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable network boot (PXE, iSCSI, or FCoE) for the selected NIC. You might need to configure the NIC firmware for the boot option to be active.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NmiDebugButton" : NMI Debug Button


Description

This property is a member of HpBios Attributes

Use this option to generate an NMI via the NMI button/jumper.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NodeInterleaving" : Node Interleaving


Description

This property is a member of HpBios Attributes

Use this option to disable the NUMA architecture properties for the system. All operating system platforms support NUMA architectures. In most cases, optimum performance is obtained by disabling the Node Interleaving option. When this option is enabled, memory addresses are interleaved across the memory installed for each processor. Some workloads might experience improved performance when this option is enabled.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"NumaGroupSizeOpt" : NUMA Group Size Optimization


Description

This property is a member of HpBios Attributes

Use this option to configure how the System ROM reports the size of a NUMA node (number of logical processors), which assists the Operating System in grouping processors for application use (referred to as Kgroups). The default setting of Clustered provides better performance due to the resulting groups being optimized along NUMA boundaries. However, some applications might not be optimized to take advantage of processors spanning multiple groups. In such cases, selecting the Flat option might be necessary in order for those applications to utilize more logical processors.

 



JSON type:
 
String containing one of the following supported values: 
"Clustered"  Clustered 
"Flat"  Flat 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"OldAdminPassword" : Enter previous Admin Password


Description

This property is a member of HpBios Attributes

In order to set a new Admin Password, the previous Admin Password must be specified.

 



JSON type:
 
Password
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"OldPowerOnPassword" : Enter previous Power On Password


Description

This property is a member of HpBios Attributes

In order to set a new Power On Password, the previous Power On Password must be specified.

 



JSON type:
 
Password
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PciBusPadding" : PCI Bus Padding Options


Description

This property is a member of HpBios Attributes

Use this option to disable the default PCI Bus setting where each expansion slot is provided with an extra PCI Bus number. By default, the System BIOS pads one PCI bus per expansion slot so that expansion cards with PCI-PCI bridges do not effect current bus numbering schemes. Disabling this option works around issues with certain expansion cards. It is recommended that you do not disable this option unless a specific issue is encountered.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PciSlot1Enable" : PCIe Slot 1


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PciSlot2Enable" : PCIe Slot 2


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PciSlot3Enable" : PCIe Slot 3


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PciSlot4Enable" : PCIe Slot 4


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PciSlot5Enable" : PCIe Slot 5


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PciSlot6Enable" : PCIe Slot 6


Description

This property is a member of HpBios Attributes

Select this option to enable or disable PCI devices.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PostF1Prompt" : POST F1 Prompt


Description

This property is a member of HpBios Attributes

Use this option to configure the system to display the F1 key in the server POST screen. If an error is encountered, you can press the F1 key to continue with the server power-up sequence. Select one of the following options: Delayed 20 Seconds - If an error occurs, the system pauses for 20 seconds at the F1 prompt and continues to boot the OS. Delayed 2 Seconds - If an error occurs, the system pauses for 2 seconds at the F1 prompt and continues to boot the OS. Disabled - If an error occurs, the system bypasses the F1 prompt and continues to boot the OS. Note: For critical errors, the system pauses for 20 seconds at the F1 prompt, regardless of how this option is configured.

 



JSON type:
 
String containing one of the following supported values: 
"Delayed20Sec"  Delayed 20 seconds 
"Delayed2Sec"  Delayed 2 seconds 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PowerButton" : Power Button Mode


Description

This property is a member of HpBios Attributes

Disabling this option disables the momentary power button functionality. This option does not affect the four-second power button override or the remote power control functionality.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PowerOnDelay" : Power-On Delay


Description

This property is a member of HpBios Attributes

Use this option to delay the server from turning on for a specified time. Pressing the power button (using the Virtual Power Button), or Wake-ON LAN events, and RTC Wake-up events override the delay and immediately turn on the server. This enables staggering when servers power-up after a power loss to prevent power usage spikes.

 



JSON type:
 
String containing one of the following supported values: 
"None"  No Delay 
"Random"  Random Delay 
"15Sec"  15 Second Delay 
"30Sec"  30 Second Delay 
"45Sec"  45 Second Delay 
"60Sec"  60 Second Delay 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PowerOnLogo" : Power-On Logo


Description

This property is a member of HpBios Attributes

Use this option to disable the display of the logo during system boot. This option does not affect system boot times.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PowerOnPassword" : Set Power On Password


Description

This property is a member of HpBios Attributes

When the server powers on, a prompt is displayed to enter a password before continuing the boot process. In the event of an ASR reboot, the Power-On Password is bypassed and the server boots normally.

 



JSON type:
 
Password
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PowerProfile" : Power Profile


Description

This property is a member of HpBios Attributes

- Balanced Power and Performance: Provides the optimum settings to maximize power savings with minimal impact to performance for most operating systems and applications. - Minimum Power Usage: Enables power reduction mechanisms that can negatively affect performance. This mode guarantees a lower maximum power usage by the system. - Maximum Performance: Disables all power management options that can negatively affect performance.

 



JSON type:
 
String containing one of the following supported values: 
"BalancedPowerPerf"  Balanced Power and Performance 
"MinPower"  Minimum Power Usage 
"MaxPerf"  Maximum Performance 
"Custom"  Custom 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PowerRegulator" : Power Regulator


Description

This property is a member of HpBios Attributes

You can only configure this option if the Power Profile is set to Custom. Use this option to configure the following Power Regulator support: - Dynamic Power Savings Mode: Automatically varies processor speed and power usage based on processor utilization. Allows for the reduction of overall power consumption with little or no impact on performance. Does not require OS support. - Static Low Power Mode: Reduces processor speed and power usage. Guarantees a lower maximum power usage for the system. Performance impacts are greater for environments with higher processor utilization. - Static High Performance Mode: Processors run in their maximum power/performance state at all times regardless of the OS power management policy. - OS Control Mode: Processors run in their maximum power/performance state at all times unless the OS enables a power management policy.

 



JSON type:
 
String containing one of the following supported values: 
"DynamicPowerSavings"  Dynamic Power Savings Mode 
"StaticLowPower"  Static Low Power Mode 
"StaticHighPerf"  Static High Performance Mode 
"OsControl"  OS Control Mode 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"PreBootNetwork" : Pre-Boot Network Interface


Description

This property is a member of HpBios Attributes

Use this option to select the network interface used for pre-boot network connections. If the selected NIC has more than one port, only the first port with a network connection is used. When the selection is Auto, the system uses the first available port with a network connection.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"EmbNic"  Embedded NIC 
"FlexLom1"  Embedded FlexibleLOM 1 
"PciSlot1"  PCIe Slot 1 
"PciSlot2"  PCIe Slot 2 
"PciSlot3"  PCIe Slot 3 
"PciSlot4"  PCIe Slot 4 
"PciSlot5"  PCIe Slot 5 
"PciSlot6"  PCIe Slot 6 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ProcAes" : Processor AES-NI Support


Description

This property is a member of HpBios Attributes

Use this option to enable or disable the Advanced Encryption Standard Instruction Set (AES-NI) in the processor.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ProcCoreDisable" : Processor Core Disable


Description

This property is a member of HpBios Attributes

Use this option to disable processor cores using Intel's Core Multi-Processing (CMP) Technology. This option disables a specific number of the cores on each physical processor, which can reduce processor power usage and can improve performance for some applications, such as those that benefit from higher performance cores rather than more processing cores. This option also addresses issues with software that is licensed on a per-core basis. Enter a value equal to the number of enabled cores per socket.

 



JSON type:
 
Integer from 0 to 18. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ProcHyperthreading" : Intel(R) Hyperthreading Options


Description

This property is a member of HpBios Attributes

Use this option to enable or disable Intel Hyperthreading. When enabled, each physical processor core operates as two logical processor cores. When disabled, each physical processor core operates as only one logical processor core. Enabling this option can improve overall performance for applications that benefit from a higher processor core count.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ProcNoExecute" : No-Execute Protection


Description

This property is a member of HpBios Attributes

Use this option to protect your system against malicious code and viruses. Memory is marked as non-executable unless the location contains executable code. Some viruses attempt to insert and execute code from non-executable memory locations. Attacks are intercepted and an exception is generated. Your operating system must support this option. Certain operating systems (including Windows 2012 and Windows 2012 R2) require this option to be enabled and override this setting. See your operating system documentation for more details.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ProcTurbo" : Intel(R) Turbo Boost Technology


Description

This property is a member of HpBios Attributes

Turbo Boost Technology enables the processor to transition to a higher frequency than the processor's rated speed if the processor has available power and is within temperature specifications. Disabling this option reduces power usage and also reduces the system's maximum achievable performance under some workloads.

 



JSON type:
 
String containing one of the following supported values: 
"Disabled"  Disabled 
"Enabled"  Enabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ProcVirtualization" : Virtualization Technology


Description

This property is a member of HpBios Attributes

When enabled, a hypervisor or operating system supporting this option can use hardware capabilities provided by Intel's Virtualization Technology. Some hypervisors require thatyou enable Virtualization Technology. You can leave this set to enabled even if you are not using a hypervisor or an operating system that uses this option.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ProcX2Apic" : Processor x2APIC Support


Description

This property is a member of HpBios Attributes

x2APIC support enables operating systems to run more efficiently on high core count configurations. It also optimized interrupt distribution in virtualized environments. In most cases, set this option to enabled. This configures the operating system to optionally enable x2APIC support when it loads. Some older hypervisors and operating systems might have issues with optional x2APIC support, in which case disabling x2APIC might be necessary to address those issues. Additionally, some hypervisors and operating systems will not use X2APIC unless this option is set to Force Enabled prior to booting. The Force Enabled option also causes the Intel(R) VT-d setting to be set to enabled.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"ForceEnabled"  Force Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ProductId" : Product ID


Description

This property is a member of HpBios Attributes

Use this option to set the product ID. This value must always match the product ID sticker located on the chassis.

 



JSON type:
 
String from 0 to 16 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"QpiBandwidthOpt" : QPI Bandwidth Optimization (RTID)


Description

This property is a member of HpBios Attributes

The QPI link between two processors provides the best performance for most applications. The Balanced option provides the best performance for most applications and benchmarks. The optimized for I/O option can increase bandwidth from I/O devices, such as GPUs that rely on direct access to system memory. This option is only configurable if two or more CPUs are present.

 



JSON type:
 
String containing one of the following supported values: 
"Balanced"  Balanced 
"OptimizedForIo"  Optimized for I/O (Alternate RTID) 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"QpiSnoopConfig" : QPI Snoop Configuration


Description

This property is a member of HpBios Attributes

Use this option to select the snoop mode used by the processor and QPI bus. Changing this option can have an impact on memory performance. The Home Snoop option provides high-memory bandwidth in an average NUMA environment. The Cluster on Die option can provide increased memory bandwidth in highly optimized NUMA workloads. The Early Snoop option can decrease memory latency, but can also result in lower overall bandwidth as compared to the other modes. 

 



JSON type:
 
String containing one of the following supported values: 
"Standard"  Home Snoop 
"EarlySnoop"  Early Snoop 
"ClusterOnDie"  Cluster on Die 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"RedundantPowerSupply" : Redundant Power Supply Mode


Description

This property is a member of HpBios Attributes

Use this option to configure how the system handles redundant power supply configurations. Balanced Mode shares the power delivery equally between all installed power supplies. All High Efficiency Mode options provide the most power efficient operation with redundant power supplies by keeping half of the power supplies in standby mode at lower power usage levels. The High Efficiency Mode options enable the system to select which power supply to place in standby. Auto enables the system to select between the odd or even power supply based on a semi-random distribution within a group of systems.

 



JSON type:
 
String containing one of the following supported values: 
"BalancedMode"  Balanced Mode 
"HighEfficiencyAuto"  High Efficiency Mode (Auto) 
"HighEfficiencyOddStandby"  High Efficiency Mode (Odd Supply Standby) 
"HighEfficiencyEvenStandby"  High Efficiency Mode (Even Supply Standby) 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"RemovableFlashBootSeq" : Removable Flash Media Boot Sequence


Description

This property is a member of HpBios Attributes

Use this option to select which USB or SD Card devices you want to search for first when enumerating boot devices. You can select whether the systemboots to external USB drive keys, internal USB drive keys, or the internal SD card slot. This option does not override the device boot order in the Standard Boot Order (IPL) option. You can only configure this option when Boot Mode is set to Legacy BIOS.

 



JSON type:
 
String containing one of the following supported values: 
"InternalSdCardFirst"  Internal SD Card First 
"InternalKeysFirst"  Internal DriveKeys First 
"ExternalKeysFirst"  External DriveKeys First 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"RestoreDefaults" : Restore Default System Settings


Description

This property is a member of HpBios Attributes

Use this option to reset all configuration settings to their default values. Changes that have been made might be lost. You need to reboot the system for changes to take effect.

 



JSON type:
 
String containing one of the following supported values: 
"No"  No, cancel the restore procedure. 
"Yes"  Yes, restore the default settings. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"RestoreManufacturingDefaults" : Restore Default Manufacturing Settings


Description

This property is a member of HpBios Attributes

Use this option to reset all configuration settings to their default manufacturing values. Changes that have been made might be lost. If Secure Boot is enabled, related security settings might be lost. You need to reboot the system for changes to take effect.

 



JSON type:
 
String containing one of the following supported values: 
"No"  No, cancel restore procedure. 
"Yes"  Yes, restore the default settings. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"RomSelection" : ROM Selection


Description

This property is a member of HpBios Attributes

Use this option to revert the server to a previous BIOS ROM image. The backup image is the BIOS ROM image that was used prior to the last flash event.

 



JSON type:
 
String containing one of the following supported values: 
"CurrentRom"  Use Current ROM 
"BackupRom"  Switch to Backup ROM 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"SataSecureErase" : SATA Secure Erase


Description

This property is a member of HpBios Attributes

Use this option to control whether Secure Erase functionality is supported. When enabled, the Security Freeze Lock command is not sent to supported SATA hard drives, enabling Secure erase to function (the Secure Erase command is supported). This option is only supported when the SATA controller is in AHCI mode. Secure Erase only operates with hard drives that support the Secure Erase command.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"SaveUserDefaults" : Save User Defaults


Description

This property is a member of HpBios Attributes

Select this option to save the current settings as the system defaults.

 



JSON type:
 
String containing one of the following supported values: 
"No"  No, Cancel 
"Yes"  Yes, Save 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"SecureBootStatus" : Secure Boot Status


Description

This property is a member of HpBios Attributes

The current state of Secure Boot configuration.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SerialConsoleBaudRate" : BIOS Serial Console Baud Rate


Description

This property is a member of HpBios Attributes

This is the transfer rate at which data is transmitted through the serial port.

 



JSON type:
 
String containing one of the following supported values: 
"9600"  9600 
"19200"  19200 
"38400"  38400 
"57600"  57600 
"115200"  115200 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"SerialConsoleEmulation" : BIOS Serial Console Emulation Mode


Description

This property is a member of HpBios Attributes

Use this option to select the emulation mode type. The option you select depends on the emulation you want to use in your serial terminal program (such as Hyperterminal or Putty). The BIOS emulation mode must match the mode you select in your terminal program.

 



JSON type:
 
String containing one of the following supported values: 
"Vt100"  VT100 
"Ansi"  ANSI 
"Vt100Plus"  VT100+ 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"SerialConsolePort" : BIOS Serial Console Port


Description

This property is a member of HpBios Attributes

Use this option to re-direct video and keystrokes through the serial port to OS boot. This option can interfere with non-terminal devices attached to the serial port. In such cases, set this option to Disabled. This option is only supported in English language mode when running in the UEFI pre-boot System Utilities.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"Disabled"  Disabled 
"Physical"  Physical Serial Port 
"Virtual"  Virtual Serial Port 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"SerialNumber" : Serial Number


Description

This property is a member of HpBios Attributes

Use this option to set the system serial number. This value must always match the serial number sticker located on the chassis.

 



JSON type:
 
String from 0 to 16 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ServerAssetTag" : Server Asset Tag


Description

This property is a member of HpBios Attributes

Select this option to modify the Server Asset Tag text line.

 



JSON type:
 
String from 0 to 32 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ServerName" : Server Name


Description

This property is a member of HpBios Attributes

Select this option to modify the server name text line.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ServerOtherInfo" : Server Other Information


Description

This property is a member of HpBios Attributes

Use this option to modify the Other Server text line.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ServerPrimaryOs" : Server Primary OS


Description

This property is a member of HpBios Attributes

Use this option to modify the Server Primary OS text line.

 



JSON type:
 
String from 0 to 42 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ServiceEmail" : Service Contact E-mail Address


Description

This property is a member of HpBios Attributes

Enter the server service contact e-mail address.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ServiceName" : Service Contact Name


Description

This property is a member of HpBios Attributes

Enter the server service contact name text.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ServiceOtherInfo" : Service Contact Other Information


Description

This property is a member of HpBios Attributes

Enter the other server service contact information text.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ServicePhone" : Service Contact Phone Number


Description

This property is a member of HpBios Attributes

Enter the server service contact phone number text.

 



JSON type:
 
String from 0 to 28 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot1NicBoot1" : Slot 1 NIC Port 1 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot1NicBoot2" : Slot 1 NIC Port 2 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot1NicBoot3" : Slot 1 NIC Port 3 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot1NicBoot4" : Slot 1 NIC Port 4 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot1NicBoot5" : Slot 1 NIC Port 5 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot1NicBoot6" : Slot 1 NIC Port 6 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot1NicBoot7" : Slot 1 NIC Port 7 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot1NicBoot8" : Slot 1 NIC Port 8 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot1StorageBoot" : PCIe Slot 1


Description

This property is a member of HpBios Attributes

When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.

 



JSON type:
 
String containing one of the following supported values: 
"AllTargets"  Boot All Targets 
"ThreeTargets"  Boot Limit to 3 Targets 
"NoTargets"  Boot No Targets 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot2NicBoot1" : Slot 2 NIC Port 1 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot2NicBoot2" : Slot 2 NIC Port 2 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot2NicBoot3" : Slot 2 NIC Port 3 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot2NicBoot4" : Slot 2 NIC Port 4 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot2NicBoot5" : Slot 2 NIC Port 5 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot2NicBoot6" : Slot 2 NIC Port 6 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot2NicBoot7" : Slot 2 NIC Port 7 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot2NicBoot8" : Slot 2 NIC Port 8 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot2StorageBoot" : PCIe Slot 2


Description

This property is a member of HpBios Attributes

When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.

 



JSON type:
 
String containing one of the following supported values: 
"AllTargets"  Boot All Targets 
"ThreeTargets"  Boot Limit to 3 Targets 
"NoTargets"  Boot No Targets 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot3NicBoot1" : Slot 3 NIC Port 1 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot3NicBoot2" : Slot 3 NIC Port 2 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot3NicBoot3" : Slot 3 NIC Port 3 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot3NicBoot4" : Slot 3 NIC Port 4 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot3NicBoot5" : Slot 3 NIC Port 5 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot3NicBoot6" : Slot 3 NIC Port 6 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot3NicBoot7" : Slot 3 NIC Port 7 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot3NicBoot8" : Slot 3 NIC Port 8 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot3StorageBoot" : PCIe Slot 3


Description

This property is a member of HpBios Attributes

When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.

 



JSON type:
 
String containing one of the following supported values: 
"AllTargets"  Boot All Targets 
"ThreeTargets"  Boot Limit to 3 Targets 
"NoTargets"  Boot No Targets 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot4NicBoot1" : Slot 4 NIC Port 1 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot4NicBoot2" : Slot 4 NIC Port 2 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot4NicBoot3" : Slot 4 NIC Port 3 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot4NicBoot4" : Slot 4 NIC Port 4 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot4NicBoot5" : Slot 4 NIC Port 5 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot4NicBoot6" : Slot 4 NIC Port 6 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot4NicBoot7" : Slot 4 NIC Port 7 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot4NicBoot8" : Slot 4 NIC Port 8 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot4StorageBoot" : PCIe Slot 4


Description

This property is a member of HpBios Attributes

When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.

 



JSON type:
 
String containing one of the following supported values: 
"AllTargets"  Boot All Targets 
"ThreeTargets"  Boot Limit to 3 Targets 
"NoTargets"  Boot No Targets 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot5NicBoot1" : Slot 5 NIC Port 1 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot5NicBoot2" : Slot 5 NIC Port 2 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot5NicBoot3" : Slot 5 NIC Port 3 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot5NicBoot4" : Slot 5 NIC Port 4 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot5NicBoot5" : Slot 5 NIC Port 5 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot5NicBoot6" : Slot 5 NIC Port 6 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot5NicBoot7" : Slot 5 NIC Port 7 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot5NicBoot8" : Slot 5 NIC Port 8 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot5StorageBoot" : PCIe Slot 5


Description

This property is a member of HpBios Attributes

When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.

 



JSON type:
 
String containing one of the following supported values: 
"AllTargets"  Boot All Targets 
"ThreeTargets"  Boot Limit to 3 Targets 
"NoTargets"  Boot No Targets 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot6NicBoot1" : Slot 6 NIC Port 1 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot6NicBoot2" : Slot 6 NIC Port 2 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot6NicBoot3" : Slot 6 NIC Port 3 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot6NicBoot4" : Slot 6 NIC Port 4 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot6NicBoot5" : Slot 6 NIC Port 5 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot6NicBoot6" : Slot 6 NIC Port 6 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot6NicBoot7" : Slot 6 NIC Port 7 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot6NicBoot8" : Slot 6 NIC Port 8 Boot


Description

This property is a member of HpBios Attributes

Use this option to enable/disable UEFI network boot for the selected NIC card.This option applies only for PXE Boot and iSCSI Software Initiator boot attempts in UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"NetworkBoot"  Network Boot 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Slot6StorageBoot" : PCIe Slot 6


Description

This property is a member of HpBios Attributes

When Boot All Targets is selected, the UEFI BIOS will allow all valid boot targets attached to the storage controller to be made available in the UEFI Boot Order List. If Boot No Targets is selected, no boot targets from this storage controller will be made available in the UEFI Boot Order.If Boot Limit to 3 Targets is selected, 3 boot targets attached to the storage controller will be made available in the UEFI Boot Order.

 



JSON type:
 
String containing one of the following supported values: 
"AllTargets"  Boot All Targets 
"ThreeTargets"  Boot Limit to 3 Targets 
"NoTargets"  Boot No Targets 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Sriov" : SR-IOV


Description

This property is a member of HpBios Attributes

If enabled, SR-IOV support enables a hypervisor to create virtual instances of a PCI-express device, potentially increasing performance. If enabled, the BIOS allocates additional resources to PCI-express devices. You can leave this option set to enabled even if you are not using a hypervisor.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ThermalConfig" : Thermal Configuration


Description

This property is a member of HpBios Attributes

Use this option to select the fan cooling solution for the system. Optimal Cooling provides the most efficient solution by configuring fan speeds to the minimum required speedto provide adequate cooling. Increased Cooling runs fans at higher speeds to provide additional cooling. Select Increased Cooling when third-party storage controllers are cabled to the embedded hard drive cage, or if the system is experiencing thermal issues that cannot be resolved. Maximum cooling provides the maximum cooling available on this platform.

 



JSON type:
 
String containing one of the following supported values: 
"OptimalCooling"  Optimal Cooling 
"IncreasedCooling"  Increased Cooling 
"MaxCooling"  Maximum Cooling 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"ThermalShutdown" : Thermal Shutdown


Description

This property is a member of HpBios Attributes

Use this option to control the reaction of the system to caution level thermal events. When disabled, the System Management Firmware ignores thermal events and the system immediately powers off in data-destructive situations.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"TimeZone" : Time Zone


Description

This property is a member of HpBios Attributes

This option displays the current time zone setting for the system.

 



JSON type:
 
String containing one of the following supported values: 
"UtcM12"  UTC-12:00, International Date Line West 
"UtcM11"  UTC-11:00, Midway Island, Samoa 
"UtcM10"  UTC-10:00, Hawaii 
"UtcM9"  UTC-09:00, Alaska 
"UtcM8"  UTC-08:00, Pacific Time(US & Canada) 
"UtcM7"  UTC-07:00, Mountain Time (US & Canada) 
"UtcM6"  UTC-06:00, Central America, Central Time(US & Canada) 
"UtcM5"  UTC-05:00, Eastern Time(US & Canada) 
"UtcM430"  UTC-04:30, Caracas 
"UtcM4"  UTC-04:00, Atlantic Time(Canada), Caracas, Santiago 
"UtcM330"  UTC-03:30, Newfoundland 
"UtcM3"  UTC-03:00, Brasilia, Buenos Aires, Georgetown, Greenland 
"UtcM2"  UTC-02:00, Mid-Atlantic 
"UtcM1"  UTC-01:00, Azores, Cape Verde Is. 
"Utc0"  UTC-00:00, Greenwich Mean Time, Dublin, London 
"UtcP1"  UTC+01:00, Amsterdam, Berlin, Rome, Paris, West Central Africa 
"UtcP2"  UTC+02:00, Athens, Istanbul, Cairo, Jerusalem 
"UtcP3"  UTC+03:00, Baghdad, Kuwait, Riyadh, Moscow, Nairobi 
"UtcP330"  UTC+03:30, Tehran 
"UtcP4"  UTC+04:00, Abu Dhabi, Muscat, Baku, Tbilisi, Yerevan 
"UtcP430"  UTC+04:30, Kabul 
"UtcP5"  UTC+05:00, Ekaterinburg, Islamabad, Karachi, Tashkent 
"UtcP530"  UTC+05:30, Chennai, Kolkata, Mumbai, New Delhi 
"UtcP545"  UTC+05:45, Kathmandu 
"UtcP6"  UTC+06:00, Almaty, Novosibirsk, Astana, Dhaka 
"UtcP630"  UTC+06:30, Rangoon 
"UtcP7"  UTC+07:00, Bangkok, Hanio, Jakarta, Krasnoyarsk 
"UtcP8"  UTC+08:00, Taipei, Beijing, Chongqing, Hong Kong, Urumqi 
"UtcP9"  UTC+09:00, Osaka, Sapporo, Tokyo, Seoul, Yakutsk 
"UtcP930"  UTC+09:30, Adelaide, Darwin 
"UtcP10"  UTC+10:00, Canberra, Melbourne, Sydney, Guam, Hobart, Vladivostok 
"UtcP11"  UTC+11:00, Magadan, Solomon Is., New Caledonia 
"UtcP12"  UTC+12:00, Auckland, Wellington, Fiji, Kamchatka, Marshall Is. 
"UtcP13"  UTC+13:00, Nuku'alofa 
"UtcP14"  UTC+14:00, Line Islands 
"Unspecified"  Unspecified Time Zone 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"TmOperation" : TM 1.0 Operation


Description

This property is a member of HpBios Attributes

Use this option to enable the Trusted Module (TM) and BIOS secure startup. When enabled, the TM is fully functional. When disabled, the TM is visible; however, functionality is limited. This option also enables you to reset the TM to factory settings, which clears any assigned passwords, keys, or ownership data. Clearing the TM can prevent the server from booting to a TM-aware operating system if the operating system uses TM's measurements.

 



JSON type:
 
String containing one of the following supported values: 
"NoAction"  No Action 
"Enable"  Enable 
"Disable"  Disable 
"Clear"  Clear 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"TmVisibility" : TM 1.0 Visibility


Description

This property is a member of HpBios Attributes

Use this option to hide the Trusted Module (TM) from the operating system. When the TM is hidden, BIOS secure startup is disabled, and the TM does not respond to any commands. Intended use is for removing the TM option from the system without removing the actual hardware.

 



JSON type:
 
String containing one of the following supported values: 
"Hidden"  Hidden 
"Visible"  Visible 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"TpmBinding" : TPM Binding


Description

This property is a member of HpBios Attributes

Use this option to bind the TPM module to the system board by using a value that is unique to each server board. This option ensures that the TPM measurement in PCR[0] is unique for every server regardless of hardware and firmware configuration.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"TpmOperation" : TPM 1.2 Operation


Description

This property is a member of HpBios Attributes

Use this option to enable the Trusted Platform Module and BIOS secure startup. When enabled, the TPM is fully functional. When disabled, the TPM is visible; however, functionality is limited. This option also enables you to reset the TPM to factory settings, which clears any assigned passwords, keys, or ownership data. Clearing the TPM can prevent the server from booting to a TPM-aware operating system if the operating system uses TPM's measurements.

 



JSON type:
 
String containing one of the following supported values: 
"NoAction"  No Action 
"Enable"  Enable 
"Disable"  Disable 
"Clear"  Clear 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"TpmState" : Current TPM State


Description

This property is a member of HpBios Attributes

Current TPM device state: Not Present; Present and Disabled; Present and Enabled.

 



JSON type:
 
String containing one of the following supported values: 
"NotPresent"  Not Present 
"PresentDisabled"  Present and Disabled 
"PresentEnabled"  Present and Enabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"TpmType" : Current TPM Type


Description

This property is a member of HpBios Attributes

Current TPM device type.

 



JSON type:
 
String containing one of the following supported values: 
"NoTpm"  No TPM 
"Tpm12"  TPM 1.2 
"Tm10"  TM 1.0 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"TpmUefiOpromMeasuring" : TPM UEFI Option ROM Measurement


Description

This property is a member of HpBios Attributes

Use this option to enable measuring the UEFI PCI option ROMs. Disabling this option skips measuring the UEFI PCI option ROMs.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"TpmVisibility" : TPM 1.2 Visibility


Description

This property is a member of HpBios Attributes

Use this option to hide TPM from the operating system. When the TPM is hidden, BIOS secure startup is disabled, and the TPM does not respond to any commands. Intended use is for removing the TPM option from the system without removing the actual hardware.

 



JSON type:
 
String containing one of the following supported values: 
"Hidden"  Hidden 
"Visible"  Visible 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UefiOptimizedBoot" : UEFI Optimized Boot


Description

This property is a member of HpBios Attributes

When enabled, the System BIOS boots using native UEFI graphics drivers. When disabled, the System BIOS boots using INT10 legacy video support. You cannot disable this option if Secure Boot is enabled. You can only configure this option if Boot Mode is configured to UEFI. Set this option to disabled for compatibility with Microsoft Windows 2008 and Windows 2008 R2 operating systems on a system configured for UEFI Boot Mode. Set this option to enabled for compatibility with VMWare ESXi operating systems on a system configured for UEFI Boot Mode.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UefiPxeBoot" : UEFI PXE Boot Policy


Description

This property is a member of HpBios Attributes

Use this option to control the ordering of network boot targets in the UEFI Boot Order list. If configured for Auto, the order of the existing network boot targets is not modified in the UEFI Boot Order list. New network boot targets are added to the end of the list using the default policy of the System ROM. If configured for IPv4 then IPv6, the UEFI Boot Order is modified to list all existing IPv4 targets before any existing IPv6 targets. New network boot targets will have IPv4 targets added before IPv6 targets. If configured for IPv6 then IPv4, the UEFI Boot Order is modified to list all existing IPv6 targets before any existing IPv4 targets. If configured for IPv4, all existing IPv6 network boot targets are removed in the UEFI Boot Order. No new IPv6 network boot targets are added to the list. If configured for IPv6, all existing IPv4 network boot targets in the UEFI Boot Order are removed. No new IPv4 network boot targets are added to the list. When modifying these settings, changes to the UEFI Boot Order are not reflected until you reboot the system. You can configure this option only when Boot Mode is set to UEFI.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"IPv4ThenIPv6"  IPv4 then IPv6 
"IPv4"  IPv4 
"IPv6"  IPv6 
"IPv6ThenIPv4"  IPv6 then IPv4 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UefiShellBootOrder" : Add Embedded UEFI Shell to Boot Order


Description

This property is a member of HpBios Attributes

When enabled, this option adds the Embedded UEFI Shell as an entry in the UEFI Boot Order list. This option is only available when the Boot Mode is configured as UEFI, and the Embedded UEFI Shell is enabled.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UefiShellStartup" : UEFI Shell Script Auto-Start


Description

This property is a member of HpBios Attributes

Use this option to enable or disable automatic execution of the Embedded UEFI Shell startup script. You can store the script file on local media or access it from a network location. The script file must be named "startup.nsh" and must be placed on local media or a network location accessible to the server.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UefiShellStartupLocation" : Shell Auto-Start Script Location


Description

This property is a member of HpBios Attributes

Use this option to select the location of the Embedded UEFI Shell startup script. For the 'File Systems on Attached Media' option, you must name the script file "startup.nsh" and place it on a UEFI accessible local file system, such as a FAT32 partition on a USB disk or HDD. For the 'Network Location' option, the file must end with a .nsh extension, and must be placed at an HTTP or FTP location accessible to the server. When you select the 'Auto' option, the system attempts to retrieve the startup script from the network location first, followed by locally attached media.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"AttachedMedia"  File Systems on Attached Media 
"NetworkLocation"  Network Location 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UefiShellStartupUrl" : Network Location for Shell Auto-Start Script


Description

This property is a member of HpBios Attributes

Use this option to configure a network URL to a UEFI Shell startup script. URLs in HTTP or FTP formats are accepted using either an IPv4 server address or host name. For example, this can be http://192.168.0.0/file/file.nsh or http://example.com/file/file.nsh. IPv6 server addresses are not supported. The file must end with an .nsh extension. When configured, the Embedded UEFI Shell attempts to load and execute the startup script from the network location pointed to by this URL.

 



JSON type:
 
String from 0 to 255 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UrlBootFile" : Boot from URL


Description

This property is a member of HpBios Attributes

Use this option to configure a network URL to a bootable ISO or EFI file. URLs in HTTP or FTP formats are accepted using either an IPv4 server address or host name. For example, this can be http://192.168.0.0/file/image.iso or http://example.com/file/image.efi. IPv6 server addresses are not supported. When configured, this URL is listed as a boot option in the UEFI boot menu. Selecting the boot option downloads the file to the system memory and attempts booting from it. This setting requires configuring the pre-boot network settings to access the URL location. It is supported only in UEFI boot mode. Note: Booting from an ISO file is limited to files that enable the system to boot a preliminary OS environment (such as WinPE or a mini Linux) where further installation can proceed over an OS network connection. ISO files that contain the full OS installation media are not supported.

 



JSON type:
 
String from 0 to 254 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"Usb3Mode" : USB 3.0 Mode


Description

This property is a member of HpBios Attributes

Use this option to configure the operating mode of the USB 3.0 ports. If set to Auto Mode, USB 3.0 capable devices operate at USB 2.0 speeds in the pre-boot environment and during boot. When a USB 3.0 capable OS USB driver loads, USB 3.0 devices transition to USB 3.0 speeds. This mode provides compatibility with operating systems that do not support USB 3.0, while enabling USB 3.0 devices to operate at USB 3.0 speeds with current operating systems. If enabled, USB 3.0 capable devices operate at USB 3.0 speeds at all times (including the pre-boot environment) when in UEFI Boot Mode. Do not use this mode with operating systems that do not support USB 3.0. If operating in Legacy Boot Mode, the USB 3.0 ports do not function in the pre-boot environment, and are not bootable. If set to disabled, USB 3.0 capable devices function at USB 2.0 speeds at all times.

 



JSON type:
 
String containing one of the following supported values: 
"Auto"  Auto 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UsbBoot" : USB Boot Support


Description

This property is a member of HpBios Attributes

Set this option to disabled to prevent the system from booting to any USB devices connected to the server. This includes preventing boot to virtual media devices and the embedded SD or uSD card slot (if supported).

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UsbControl" : USB Control


Description

This property is a member of HpBios Attributes

USB Enabled: Enables all USB ports and embedded devices. External USB Ports Disabled: Disables only external USB ports.

 



JSON type:
 
String containing one of the following supported values: 
"UsbEnabled"  USB Enabled 
"ExternalUsbDisabled"  External USB Ports Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"UtilityLang" : Utility Language


Description

This property is a member of HpBios Attributes

Select this option to adjust the current language for the system.

 



JSON type:
 
String containing one of the following supported values: 
"English"  English 
"Japanese"  日本語 
"Chinese"  中文（简体） 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"VideoOptions" : Video Options


Description

This property is a member of HpBios Attributes

Use this option to configure video settings in the system. When set to Add-in Video Enabled, Embedded Video Disabled, the system only displays video to the first discovered add-in video controller. When set to Both Add-in and Embedded Video Enabled, the system displays video to both the embedded and the first discovered add-in video controllers. In both modes, early system startup video is displayed to the embedded video controller.

 



JSON type:
 
String containing one of the following supported values: 
"OptionalVideoOnly"  Add-in Video Enabled, Embedded Video Disabled 
"BothVideoEnabled"  Both Add-in and Embedded Video Enabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"VirtualInstallDisk" : Virtual Install Disk


Description

This property is a member of HpBios Attributes

Use this option to control the Virtual Install Disk. The Virtual Install Disk contains drivers specific to this server that an OS can use during installation. If enabled, the Virtual Install Disk appears as a drive in the operating system.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"VirtualSerialPort" : Virtual Serial Port


Description

This property is a member of HpBios Attributes

Use this option to assign the logical COM port address and associated default resources used by the Virtual Serial Port (VSP). VSP enables the Management Processor topresent an emulated serial port to support the BIOS Serial Console and operating system serial console.

 



JSON type:
 
String containing one of the following supported values: 
"Com1Irq4"  COM 1; IRQ4; I/O: 3F8h-3FFh 
"Com2Irq3"  COM 2; IRQ3; I/O: 2F8h-2FFh 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"VlanControl" : VLAN Control


Description

This property is a member of HpBios Attributes

Use this option to enable or disable VLAN tagging on all enabled network interfaces.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"VlanId" : VLAN ID


Description

This property is a member of HpBios Attributes

Use this option to set the global VLAN ID for all enabled network interfaces. Possible values are 0 to 4094.A value of 0 indicates that the device will send untagged frames.

 



JSON type:
 
Integer from 0 to 4094. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"VlanPriority" : VLAN Priority


Description

This property is a member of HpBios Attributes

Use this option to set the priority for the VLAN tagged frames. Possible values are 0 to 7.

 



JSON type:
 
Integer from 0 to 7. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

"WakeOnLan" : Wake-On LAN


Description

This property is a member of HpBios Attributes

You can configure the server to be powered on remotely when it receives a special packet. This option requires a NIC, NIC driver, and operating system that are WOL-capable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"  Enabled 
"Disabled"  Disabled 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  


"HpBiosMapping" Resource Type 

Resource Instances 

/rest/v1/Systems/{item}/Bios/Mappings 

See Resource Map for more details. 


 

"HpBiosMapping" defines the following properties specified in JSON-pointer syntax 

"AttributeRegistry" 


This property is a member of HpBiosMapping

This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format <schema>.<majorversion>.<minorversion>.<errataversion>.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BiosPciSettingsMappings[]/Associations[]" 


This property is a member of HpBiosMapping

The BIOS settings associated with the parent PCI device. The settings can be modified by looking them up in the HpBios pending settings resource. Settings can be listed as property names (of type 'string'), or property name/value pair (of type 'object')

 



JSON type:
 
Object
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BiosPciSettingsMappings[]/CorrelatableID" 


This property is a member of HpBiosMapping

Contains any CorrelatableIDs that represent this PCI device. The CorrelatableID values can be JSON Pointers or UEFI identifiers.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BiosPciSettingsMappings[]/Instance" 


This property is a member of HpBiosMapping

The instance number of the parent PCI device for this association set.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BiosPciSettingsMappings[]/Subinstances[]/Associations[]" 


This property is a member of HpBiosMapping

The BIOS settings associated with the child PCI device. These settings can be modified by looking them up in the HpBios pending settings resource.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BiosPciSettingsMappings[]/Subinstances[]/CorrelatableID" 


This property is a member of HpBiosMapping

Contains any CorrelatableIDs that represent this PCI device. The CorrelatableID values can be JSON Pointers or UEFI identifiers.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BiosPciSettingsMappings[]/Subinstances[]/Subinstance" 


This property is a member of HpBiosMapping

The sub-instance number of the child PCI device for this association set.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HpSecureBoot" Resource Type 

Resource Instances 

/rest/v1/Systems/{item}/SecureBoot 

See Resource Map for more details. 


 

"HpSecureBoot" defines the following properties specified in JSON-pointer syntax 

"ResetAllKeys" 


This property is a member of HpSecureBoot

If true, clear all Secure Boot keys on next boot.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"ResetAllKeys": true}

The property "ResetAllKeys" on resource type HpSecureBoot may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"ResetToDefaultKeys" 


This property is a member of HpSecureBoot

If true, reset to default Secure Boot keys on next boot.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"ResetToDefaultKeys": true}

The property "ResetToDefaultKeys" on resource type HpSecureBoot may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SecureBootCurrentState" 


This property is a member of HpSecureBoot

Current enabled state of Secure Boot

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SecureBootEnable" 


This property is a member of HpSecureBoot

Enable or disable UEFI Secure Boot (takes effect on next boot).

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SecureBootEnable": true}

The property "SecureBootEnable" on resource type HpSecureBoot may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 


"HpServerBootSettings" Resource Type 

Resource Instances 

/rest/v1/Systems/{item}/Bios/Boot 

/rest/v1/Systems/{item}/Bios/Boot/Settings 

See Resource Map for more details. 

The schema definition of the server UEFI Boot Order.

 

"HpServerBootSettings" defines the following properties specified in JSON-pointer syntax 

"AttributeRegistry" 


This property is a member of HpServerBootSettings

This object represents the type property. It represents the schema used for the resource and indicates the version of the schema in the format <schema>.<majorversion>.<minorversion>.<errataversion>.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BootSources[]/BootString" 


This property is a member of HpServerBootSettings

User-readable string that describes the UEFI boot option.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BootSources[]/CorrelatableID" 


This property is a member of HpServerBootSettings

Contains any CorrelatableIDs that represent this boot option. The correlatableID values can be JSON Pointers or UEFI identifiers.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BootSources[]/StructuredBootString" 


This property is a member of HpServerBootSettings

Uniquely identifies this boot option within the server.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BootSources[]/UEFIDevicePath" 


This property is a member of HpServerBootSettings

Standardized text representation of the UEFI device path for this boot option, in UTF-8 format.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"DefaultBootOrder[]" 


This property is a member of HpServerBootSettings

Default UEFI boot order device type. This is used to define the order in which UEFI boot order is reset to when a default configuration is requested.

 



JSON type:
 
String containing one of the following supported values: 
"UefiShell"   
"Floppy"   
"Cd"   
"Usb"   
"EmbeddedStorage"   
"PcieSlotStorage"   
"EmbeddedFlexLOM"   
"PcieSlotNic"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"DefaultBootOrder": ["EmbeddedStorage"]}

The property "DefaultBootOrder[]" on resource type HpServerBootSettings may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"DesiredBootDevices[]/CorrelatableID" 


This property is a member of HpServerBootSettings

Standardized text representation of the UEFI device path of the desired boot device, in UTF-8 format. For example 'PciRoot(0x0)/Pci(0x2,0x2)/Pci(0x0,0x0)'

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"DesiredBootDevices": [{"CorrelatableID": "<string-value>"}|null, ...]}

The property "DesiredBootDevices[]/CorrelatableID" on resource type HpServerBootSettings may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"DesiredBootDevices[]/Lun" 


This property is a member of HpServerBootSettings

The Logical Unit Number (LUN) of the desired boot device. This value must be a hexadecimal string with an even number of 2 to 16 characters, excluding the first two characters, 0x (for example, '0x01').

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"DesiredBootDevices": [{"Lun": "<string-value>"}|null, ...]}

The property "DesiredBootDevices[]/Lun" on resource type HpServerBootSettings may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"DesiredBootDevices[]/Wwn" 


This property is a member of HpServerBootSettings

The Fibre Channel World Wide Name (WWN) of the desired boot device. This value must be a hexadecimal string with an even number of 2 to 16 characters, excluding the first two characters, 0x (for example, '0x0001020304050607').

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"DesiredBootDevices": [{"Wwn": "<string-value>"}|null, ...]}

The property "DesiredBootDevices[]/Wwn" on resource type HpServerBootSettings may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"DesiredBootDevices[]/iScsiTargetName" 


This property is a member of HpServerBootSettings

The iSCSI node target name of the desired boot device. The value must be a string based on IETF RFC 3270, and can be up to 244 characters in length (for example, 'iqn.1991-05.com.microsoft:iscsitarget-iscsidisk-target').

 



JSON type:
 
String from 0 to 244 characters in length. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"DesiredBootDevices": [{"iScsiTargetName": "<string-value>"}|null, ...]}

The property "DesiredBootDevices[]/iScsiTargetName" on resource type HpServerBootSettings may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"PersistentBootConfigOrder[]" 


This property is a member of HpServerBootSettings

The structured boot string that references a corresponding entry in the BootSources array.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"PersistentBootConfigOrder": ["<string-value>"|null, ...]}

The property "PersistentBootConfigOrder[]" on resource type HpServerBootSettings may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SettingsResult/ETag" 


This property is a member of HpServerBootSettings

ETag of this resource after the settings have been applied.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"SettingsResult/Messages[]/Message" 


This property is a member of HpServerBootSettings

Human-readable message.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/MessageArgs[]" 


This property is a member of HpServerBootSettings

Array of message arguments. Each argument is substituted into the corresponding spaces in the message when looked up in the message registry.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/MessageID" 


This property is a member of HpServerBootSettings

Key for this message, which is used to look up the message in a message registry. The key is in the format <registry>.<majorver>.<minorver>:<messagekey>.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/PropertiesInError[]" 


This property is a member of HpServerBootSettings

Array of property names in the request body that caused the errors, if any.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/Resolution" 


This property is a member of HpServerBootSettings

Instructions for resolving the issue that caused the error.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Messages[]/Severity" 


This property is a member of HpServerBootSettings

This is the severity of the errors.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Operation" 


This property is a member of HpServerBootSettings

Details about the results of applying the settings.

 



JSON type:
 
String containing one of the following supported values: 
"SettingsApply"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SettingsResult/Time" 


This property is a member of HpServerBootSettings

Time at which the settings were applied.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 


"HpServerPCISlot" Resource Type 

Resource Instances 

/rest/v1/Systems/{item}/PCISlots/{item} 

See Resource Map for more details. 


 

"HpServerPCISlot" defines the following properties specified in JSON-pointer syntax 

"Length" 


This property is a member of HpServerPCISlot

PCI slot length

 



JSON type:
 
String containing one of the following supported values: 
"Short"   
"Long"   
"Other"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LinkLanes" 


This property is a member of HpServerPCISlot

Bandwidth capacity of the slot, measured by the number of PCI Express Lanes present. Also known as the slot width.

 



JSON type:
 
String containing one of the following supported values: 
"8 bit"   
"16 bit"   
"32 bit"   
"64 bit"   
"128 bit"   
"x1"   
"x2"   
"x4"   
"x8"   
"x16"   
"x32"   
"Other"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/EnabledState" 


This property is a member of HpServerPCISlot

Specifies whether the slot is enabled or disabled.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/OperationalStatus[]/Status" 


This property is a member of HpServerPCISlot

Current usage status of the slot: InUse or Empty

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SupportsHotPlug" 


This property is a member of HpServerPCISlot

Specifies whether the slot supports hot-plug devices.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Technology" 


This property is a member of HpServerPCISlot

PCI technology

 



JSON type:
 
String containing one of the following supported values: 
"PCIExpressGen3"   
"PCIExpressGen2"   
"PCIExpress"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"UEFIDevicePath" 


This property is a member of HpServerPCISlot

Standardized text representation of the UEFI device path, in UTF-8 format

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HpServerPciDevice" Resource Type 

Resource Instances 

/rest/v1/Systems/{item}/PCIDevices/{item} 

See Resource Map for more details. 


 

"HpServerPciDevice" defines the following properties specified in JSON-pointer syntax 

"BayNumber" 


This property is a member of HpServerPciDevice

Bay number value.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"BusNumber" 


This property is a member of HpServerPciDevice

PCI device bus number value.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"ClassCode" 


This property is a member of HpServerPciDevice

PCI class code of the endpoint.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"DeviceID" 


This property is a member of HpServerPciDevice

PCI device ID of the device.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"DeviceInstance" 


This property is a member of HpServerPciDevice

PCI device instance value.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"DeviceLocation" 


This property is a member of HpServerPciDevice

PCI device location.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"DeviceNumber" 


This property is a member of HpServerPciDevice

PCI device number value.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"DeviceSubInstance" 


This property is a member of HpServerPciDevice

PCI device sub-instance value.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"DeviceType" 


This property is a member of HpServerPciDevice

Device type value.

 



JSON type:
 
String containing one of the following supported values: 
"Flexible LOM"   
"Embedded LOM"   
"NIC"   
"HDD Not attached to a SA Controller"   
"HDD Attached to a SA Controller"   
"Other PCI Device"   
"Unknown"   
"Other"   
"Video"   
"SCSI Controller"   
"Ethernet"   
"Token Ring"   
"Sound"   
"PATA Controller"   
"SATA Controller"   
"SAS Controller"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"EnclosureNumber" 


This property is a member of HpServerPciDevice

Enclosure number value.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"FunctionNumber" 


This property is a member of HpServerPciDevice

PCI device function number value.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SegmentNumber" 


This property is a member of HpServerPciDevice

PCI segment group number value.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"StructuredName" 


This property is a member of HpServerPciDevice

PCI device structured name in UTF-8 format.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SubclassCode" 


This property is a member of HpServerPciDevice

PCI sub class code of the endpoint.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SubsystemDeviceID" 


This property is a member of HpServerPciDevice

PCI subsystem device ID of the device.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SubsystemVendorID" 


This property is a member of HpServerPciDevice

PCI subsystem vendor ID of the device.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"UEFIDevicePath" 


This property is a member of HpServerPciDevice

Standardized text representation of the UEFI device path, in UTF-8 format.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"VendorID" 


This property is a member of HpServerPciDevice

PCI vendor ID of the device.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HpiLOActiveHealthSystem" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/ActiveHealthSystem 

See Resource Map for more details. 


 

"HpiLOActiveHealthSystem" defines the following properties specified in JSON-pointer syntax 

"AHSEnabled" 


This property is a member of HpiLOActiveHealthSystem

Determines whether HP Active Health System logging is enabled or disabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"AHSEnabled": true}

The property "AHSEnabled" on resource type HpiLOActiveHealthSystem may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"LocationParameters/case_no" 


This property is a member of HpiLOActiveHealthSystem

This query parameter may be added to the AHS location URI to insert the case number into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&&case_no=abc123.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LocationParameters/co_name" 


This property is a member of HpiLOActiveHealthSystem

This query parameter may be added to the AHS location URI to insert the company name into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&&co_name=myCompany.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LocationParameters/contact_name" 


This property is a member of HpiLOActiveHealthSystem

This query parameter may be added to the AHS location URI to insert the contact name into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&&contact_name=JohnDoe.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LocationParameters/downloadAll" 


This property is a member of HpiLOActiveHealthSystem

This query parameter should be used to download entire AHS log. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LocationParameters/email" 


This property is a member of HpiLOActiveHealthSystem

This query parameter may be added to the AHS location URI to insert the contacts email address into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&&email=abc@xyz.com.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LocationParameters/from" 


This property is a member of HpiLOActiveHealthSystem

This query parameter may be added with the 'to' query parameter to the AHS location URI to limit the range of data returned. The default range is the last seven days of the log and the format is (yyyy-mm-dd). 'downloadAll' parameter should not be used with this query parameter. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?from=2014-03-01&&to=2014-03-30.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LocationParameters/phone" 


This property is a member of HpiLOActiveHealthSystem

This query parameter may be added to the AHS location URI to insert the contacts phone number into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&&contact_name=JohnDoe&&phone=555-555-5555.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LocationParameters/to" 


This property is a member of HpiLOActiveHealthSystem

This query parameter may be added with the 'from' query parameter to the AHS location URI to limit the range of data returned. The default range is the last seven days of the log and the format is (yyyy-mm-dd). 'downloadAll' parameter should not be used with this query parameter. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?from=2014-03-01&&to=2014-03-30.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/AHSLocation/extref" 


This property is a member of HpiLOActiveHealthSystem

The URI of an external resource.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


POST Action "ClearLog" 

Example

HTTP POST to resource with request JSON:

{ "Action": "ClearLog"} 

"HpiLODateTime" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/DateTime 

See Resource Map for more details. 

The management processor date and time.

 

"HpiLODateTime" defines the following properties specified in JSON-pointer syntax 

"ConfigurationSettings" 


This property is a member of HpiLODateTime

The state of the currently displayed configuration settings.

 



JSON type:
 
String containing one of the following supported values: 
"Current"   
"SomePendingReset"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"DateTime" 


This property is a member of HpiLODateTime

The date and time used by management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"NTPServers[]" 


This property is a member of HpiLODateTime

The current NTP server's IPv4 address, IPv6 address, or FQDN. The value either comes from DHCP or is static depending on the DHCP settings.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PropagateTimeToHost" 


This property is a member of HpiLODateTime

Determines whether the server time is synchronized with the management processor time during the first POST after AC power is applied.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"PropagateTimeToHost": true}

The property "PropagateTimeToHost" on resource type HpiLODateTime may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"StaticNTPServers[]" 


This property is a member of HpiLODateTime

The static NTP server's IPv4 address, IPv6 address, or FQDN. To set this property, management processor must not be configured to use NTP servers provided by DHCPv4 or DHCPv6.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"StaticNTPServers": ["<string-value>"|null, ...]}

The property "StaticNTPServers[]" on resource type HpiLODateTime may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"TimeZone/Index" 


This property is a member of HpiLODateTime

The index of the current time zone. To set a new time zone, specify a different time zone index. This property can be set only when DHCPv4 or DHCPv6 supplied time settings are disabled. Since the time zone list might vary from one firmware version to another (which often leads to differences in time zone indices), setting the time zone by name is recommended over setting by index, for better compatibility.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"TimeZone": {"Index": <integer-value>}}

The property "TimeZone/Index" on resource type HpiLODateTime may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"TimeZone/UtcOffset" 


This property is a member of HpiLODateTime

The UTC offset of the current time zone, in the format {+/-}hh:mm

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"TimeZone/Value" 


This property is a member of HpiLODateTime

The environment variable value.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"TimeZoneList[]/Index" 


This property is a member of HpiLODateTime

The time zone index.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"TimeZoneList[]/UtcOffset" 


This property is a member of HpiLODateTime

The UTC offset of the time zone, in the format {+/-}hh:mm

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"TimeZoneList[]/Value" 


This property is a member of HpiLODateTime

The environment variable value.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HpiLOEmbeddedMedia" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/EmbeddedMedia 

See Resource Map for more details. 


 

"HpiLOEmbeddedMedia" defines the following properties specified in JSON-pointer syntax 

"Controller/Firmware/Current/VersionString" 


This property is a member of HpiLOEmbeddedMedia

The current version of the embedded media controller.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Controller/Status/Health" 


This property is a member of HpiLOEmbeddedMedia

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Controller/Status/HealthRollUp" 


This property is a member of HpiLOEmbeddedMedia

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Controller/Status/State" 


This property is a member of HpiLOEmbeddedMedia

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SDCard/HpCertified" 


This property is a member of HpiLOEmbeddedMedia

True if this is an HP-certified SD card.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SDCard/LBACount" 


This property is a member of HpiLOEmbeddedMedia

The LBA count.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SDCard/SizeString" 


This property is a member of HpiLOEmbeddedMedia

The size of the SD card present in the server, in a readable format.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SDCard/Status/Health" 


This property is a member of HpiLOEmbeddedMedia

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SDCard/Status/HealthRollUp" 


This property is a member of HpiLOEmbeddedMedia

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SDCard/Status/State" 


This property is a member of HpiLOEmbeddedMedia

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SDCard/WriteCount" 


This property is a member of HpiLOEmbeddedMedia

The number of writes on the SD card. Rendered only if this is an HP-certified SD card. 

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HpiLOFederatedGroupCapping" Resource Type 

Resource Instances 

/rest/v1/Chassis/{item}/PowerMetrics/FederatedGroupCapping 

See Resource Map for more details. 


 

"HpiLOFederatedGroupCapping" defines the following properties specified in JSON-pointer syntax 

"CapWatts" 


This property is a member of HpiLOFederatedGroupCapping

The configured power cap for all servers in a group. This value is 0 if the power cap is not configured.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"CapacityWatts" 


This property is a member of HpiLOFederatedGroupCapping

The total power supply capacity for all servers in a group.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Throttle" 


This property is a member of HpiLOFederatedGroupCapping

High, Med, or Low based on the percentage of power usage.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HpiLOFederationGroup" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/FederationGroups/{item} 

See Resource Map for more details. 


 

"HpiLOFederationGroup" defines the following properties specified in JSON-pointer syntax 

"Key" 


This property is a member of HpiLOFederationGroup

The password used by the Federation Group.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Key": "<string-value>"}

The property "Key" on resource type HpiLOFederationGroup may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Privileges/LoginPriv" 


This property is a member of HpiLOFederationGroup

Login privileges.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Privileges": {"LoginPriv": true}}

The property "Privileges/LoginPriv" on resource type HpiLOFederationGroup may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Privileges/RemoteConsolePriv" 


This property is a member of HpiLOFederationGroup

Remote console privileges.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Privileges": {"RemoteConsolePriv": true}}

The property "Privileges/RemoteConsolePriv" on resource type HpiLOFederationGroup may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Privileges/UserConfigPriv" 


This property is a member of HpiLOFederationGroup

User configuration privileges.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Privileges": {"UserConfigPriv": true}}

The property "Privileges/UserConfigPriv" on resource type HpiLOFederationGroup may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Privileges/VirtualMediaPriv" 


This property is a member of HpiLOFederationGroup

Virtual media privileges.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Privileges": {"VirtualMediaPriv": true}}

The property "Privileges/VirtualMediaPriv" on resource type HpiLOFederationGroup may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Privileges/VirtualPowerAndResetPriv" 


This property is a member of HpiLOFederationGroup

Virtual power and reset privileges.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Privileges": {"VirtualPowerAndResetPriv": true}}

The property "Privileges/VirtualPowerAndResetPriv" on resource type HpiLOFederationGroup may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Privileges/iLOConfigPriv" 


This property is a member of HpiLOFederationGroup

The management processor configuration privileges.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Privileges": {"iLOConfigPriv": true}}

The property "Privileges/iLOConfigPriv" on resource type HpiLOFederationGroup may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 


"HpiLOFederationPeers" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/FederationPeers/{item} 

See Resource Map for more details. 


 

"HpiLOFederationPeers" defines the following properties specified in JSON-pointer syntax 

"Peers[]/HttpErrorCode" 


This property is a member of HpiLOFederationPeers

Error code for success or failure.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Peers[]/ManagerIPAddress" 


This property is a member of HpiLOFederationPeers

Manager IP address of the federation peer.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Peers[]/Time" 


This property is a member of HpiLOFederationPeers

Time when the federation peer was added.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Peers[]/URL" 


This property is a member of HpiLOFederationPeers

URL of the federation peer.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Peers[]/UUID" 


This property is a member of HpiLOFederationPeers

UUID peers that are part of the federation group.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"HpiLOFirmwareUpdate" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/UpdateService 

See Resource Map for more details. 


 

"HpiLOFirmwareUpdate" defines the following properties specified in JSON-pointer syntax 

"Bootleg" 


This property is a member of HpiLOFirmwareUpdate

Supplied bootleg text, if any, otherwise blank.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Copyright" 


This property is a member of HpiLOFirmwareUpdate

The copyright date of the firmware image.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Details" 


This property is a member of HpiLOFirmwareUpdate

Details about the current firmware flash status.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Flags" 


This property is a member of HpiLOFirmwareUpdate

Other flags.

 



JSON type:
 
String containing one of the following supported values: 
"NONE"   
"RESET_ILO"   
"REQUEST_SYSTEM_COLD_BOOT"   
"REQUEST_SYSTEM_WARM_BOOT"   
"DEFERRED_AUX_PWR_CYCLE"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"ImageSizeInBytes" 


This property is a member of HpiLOFirmwareUpdate

The size of the firmware image (including any signatures) in bytes.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"ImageType" 


This property is a member of HpiLOFirmwareUpdate

Firmware flash image type.

 



JSON type:
 
String containing one of the following supported values: 
"NO_DEVICE"   
"ILO_DEVICE"   
"ILO_DEVICE_FIRMWARE"   
"ILO_DEVICE_LANGPK"   
"ILO_DEVICE_DEBUGGER"   
"BIOS_DEVICE"   
"SCD_DEVICE"   
"CPLD_DEVICE"   
"CARB_DEVICE"   
"PM_DEVICE"   
"UNKNOWN"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"ProgressPercent" 


This property is a member of HpiLOFirmwareUpdate

Firmware flash progress.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"State" 


This property is a member of HpiLOFirmwareUpdate

Current state of the firmware flash.

 



JSON type:
 
String containing one of the following supported values: 
"IDLE"   
"UPLOADING"   
"PROGRESSING"   
"COMPLETED"   
"ERROR"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"links/UpdateUri/extref" 


This property is a member of HpiLOFirmwareUpdate

The URI of an external resource.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


POST Action "InstallFromURI" 

Parameter "FirmwareURI" 

"FirmwareURI" may be one of the following values: 

Example

HTTP POST to resource with request JSON:

{ "Action": "InstallFromURI", "FirmwareURI": ""} 

"HpiLOLicense" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/LicenseService/{item} 

See Resource Map for more details. 



 
You may install an iLO license by POSTing a JSON object containing {"LicenseKey": "key-string"} to the license service collection. PATCHing an existing LicenseKey property does not alter the license.



"HpiLOLicense" defines the following properties specified in JSON-pointer syntax 

"License" 


This property is a member of HpiLOLicense

The name of the license installed on this management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LicenseExpire" 


This property is a member of HpiLOLicense

The expiration information of the installed management processor license.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LicenseKey" 


This property is a member of HpiLOLicense

The license key installed on this management processor. License keys are 25 characters in length and contain both letters and numbers.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"LicenseType" 


This property is a member of HpiLOLicense

The type of license installed on this management processor.

 



JSON type:
 
String containing one of the following supported values: 
"Unlicensed"   
"Evaluation"   
"Perpetual"   
"Subscription"   
"Internal"   
"Duration"   
"Expired"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"LogEntry" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/Logs/IEL/Entries/{item} 

/rest/v1/Systems/{item}/Logs/IML/Entries/{item} 

See Resource Map for more details. 


 

"LogEntry" defines the following properties specified in JSON-pointer syntax 

"Created" 


This property is a member of LogEntry

The date and time when the log entry was created, for example, 2014-04-15T00:38:00Z.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"EntryType" 


This property is a member of LogEntry

The log entry type.

 



JSON type:
 
String containing one of the following supported values: 
"Oem"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Message" 


This property is a member of LogEntry

The log entry details.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Number" 


This property is a member of LogEntry

The number of duplicate log entries, with the possible exception of timestamps, that are not in the collection.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Class" 


This property is a member of LogEntry only if the sibling property "Oem/Hp/Type" is "typename here" 

The IML event class.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Code" 


This property is a member of LogEntry only if the sibling property "Oem/Hp/Type" is "typename here" 

The IML event code.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Repaired" 


This property is a member of LogEntry only if the sibling property "Oem/Hp/Type" is "typename here" 

The repaired status of the IML event.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"Repaired": true}}}

The property "Oem/Hp/Repaired" on resource type LogEntry may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/Updated" 


This property is a member of LogEntry only if the sibling property "Oem/Hp/Type" is "typename here" 

The date and time of the latest log entry update, for example, 2014-04-15T00:38:00Z.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"OemRecordFormat" 


This property is a member of LogEntry

The format of an OEM record.

 



JSON type:
 
String containing one of the following supported values: 
"Hp-IML"   
"Hp-iLOEventLog"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"RecordId" 


This property is a member of LogEntry

The log entry ID.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Severity" 


This property is a member of LogEntry

The log entry severity.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"LogService" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/Logs/IEL 

/rest/v1/Systems/{item}/Logs/IML 

See Resource Map for more details. 


 

"LogService" defines the following properties specified in JSON-pointer syntax 

"MaxNumberOfRecords" 


This property is a member of LogService

The maximum number of log entries.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"OverWritePolicy" 


This property is a member of LogService

When the log is full, the overwrite policy is enforced.

 



JSON type:
 
String containing one of the following supported values: 
"Unknown"   
"WrapsWhenFull"   
"NeverOverwrites"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


POST Action "ClearLog" 

Example

HTTP POST to resource with request JSON:

{ "Action": "ClearLog"} 

"Manager" Resource Type 

Resource Instances 

/rest/v1/Managers/{item} 

See Resource Map for more details. 

This is the schema definition for a manager. Examples of managers are BMCs, Enclosure Managers, Management Controllers and other subsystems assigned manageability functions.

 

"Manager" defines the following properties specified in JSON-pointer syntax 

"CommandShell/ConnectTypesSupported[]" 


This property is a member of Manager

This object is used to enumerate the Command Shell connection types allowed by the implementation. 

 



JSON type:
 
String containing one of the following supported values: 
"SSH"   
"Telnet"   
"IPMI"   
"Oem"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"CommandShell/Enabled" 


This property is a member of Manager

Indicates if the Command Shell service is enabled for this manager.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"CommandShell": {"Enabled": true}}

The property "CommandShell/Enabled" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"CommandShell/MaxConcurrentSessions" 


This property is a member of Manager

This is the maximum number of Command Shell sessions, regardless of protocol, that this manager supports.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"FWVersion/VersionString" 


This property is a member of Manager

This string represents the version of the firmware image.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"GraphicalConsole/ConnectTypesSupported[]" 


This property is a member of Manager

This object is used to enumerate the Graphical Console connection types allowed by the implementation. 

 



JSON type:
 
String containing one of the following supported values: 
"KVMIP"   
"Oem"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"GraphicalConsole/Enabled" 


This property is a member of Manager

Indicates if the Graphical Console service is enabled for this manager.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"GraphicalConsole": {"Enabled": true}}

The property "GraphicalConsole/Enabled" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"GraphicalConsole/MaxConcurrentSessions" 


This property is a member of Manager

Indicates the maximum number of Graphical Console sessions, regardless of protocol, this manager supports.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"ManagerType" 


This property is a member of Manager

This property is the manager type for this resource.

 



JSON type:
 
String containing one of the following supported values: 
"ManagementController"   
"EnclosureManager"   
"BMC"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Model" 


This property is a member of Manager

Model name of the manager.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Oem/Hp/FederationConfig/IPv6MulticastScope" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

The IPv6 network scope of multicast announcements.

 



JSON type:
 
String containing one of the following supported values: 
"Link"   
"Site"   
"Organization"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"FederationConfig": {"IPv6MulticastScope": "Site"}}}}

The property "Oem/Hp/FederationConfig/IPv6MulticastScope" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/FederationConfig/MulticastAnnouncementInterval" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

The frequency in Seconds at which the iLO system announces itself on the network. A value of 0 disables multicast announcments.

 



JSON type:
 
Integer from 0 to 1800. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"FederationConfig": {"MulticastAnnouncementInterval": <integer-value>}}}}

The property "Oem/Hp/FederationConfig/MulticastAnnouncementInterval" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/FederationConfig/MulticastDiscovery" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

Enables or Disables Multicast Discovery for the local iLO system.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"FederationConfig": {"MulticastDiscovery": "Disabled"}}}}

The property "Oem/Hp/FederationConfig/MulticastDiscovery" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/FederationConfig/MulticastTimeToLive" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

The maximum number of switches a multicast announcement will traverse before being discarded.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"FederationConfig": {"MulticastTimeToLive": <integer-value>}}}}

The property "Oem/Hp/FederationConfig/MulticastTimeToLive" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/FederationConfig/iLOFederationManagement" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

Enables or Disables iLO Federation features for the local iLO system.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"FederationConfig": {"iLOFederationManagement": "Disabled"}}}}

The property "Oem/Hp/FederationConfig/iLOFederationManagement" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/License/LicenseKey" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

The installed license key.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/License/LicenseString" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

Describes the type of license installed on management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/License/LicenseType" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether the license is Perpetual or Evaluation.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/RequiredLoginForiLORBSU" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether a user-credential prompt is displayed when a user accesses the iLO RBSU or the iLO 4 Configuration Utility. The following settings are valid: Enabled-A login dialog box opens when a user accesses the iLO RBSU or the iLO 4 Configuration Utility. Disabled (default)-No login is required when a user accesses the iLO RBSU or the iLO 4 Configuration Utility.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"RequiredLoginForiLORBSU": true}}}

The property "Oem/Hp/RequiredLoginForiLORBSU" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SerialCLISpeed" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

Serial command line interface speed in bits/second.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SerialCLISpeed": <integer-value>}}}

The property "Oem/Hp/SerialCLISpeed" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SerialCLIStatus" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

Status of serial command line interface.

 



JSON type:
 
String containing one of the following supported values: 
"Disabled"   
"EnabledNoAuth"   
"EnabledAuthReq"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SerialCLIStatus": "EnabledNoAuth"}}}

The property "Oem/Hp/SerialCLIStatus" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/VSPLogDownloadEnabled" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

This property enables or disables download of Virtual Serial Port (VSP) log.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"VSPLogDownloadEnabled": true}}}

The property "Oem/Hp/VSPLogDownloadEnabled" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/iLOSelfTestResults[]/Notes" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

Additional Information (if any) about the Self Test.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/iLOSelfTestResults[]/SelfTestName" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

iLO Self Test Name.

 



JSON type:
 
String containing one of the following supported values: 
"CryptographicHardware"   
"Memory"   
"WebServerCryptography"   
"MiscCryptography"   
"UART"   
"NVRAMInterface"   
"NVRAMData"   
"NIC"   
"EmbeddedFlash/SDCard"   
"StaticRAM"   
"EEPROM"   
"I2C"   
"BootBlock"   
"ThreadInit"   
"Infrastructure"   
"HostRom"   
"SupportedHost"   
"EEPROMContent"   
"PowerManagementController"   
"CPLDPAL0"   
"CPLDPAL1"   
"CPLDPAL2"   
"CPLDPAL3"   
"CPLDPAL4"   
"CPLDPAL5"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/iLOSelfTestResults[]/Status" 


This property is a member of Manager only if the sibling property "Oem/Hp/Type" is "typename here" 

Status of the Self Test.

 



JSON type:
 
String containing one of the following supported values: 
"NA"   
"OK"   
"Informational"   
"Degraded"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Redundancy/ActiveCorrelatableIDs[]" 


This property is a member of Manager

Contains any CorrelatableIDs that represent components of this redundancy set. The correlatableID values can be JSON Pointers or UEFI identifiers, for example.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Redundancy/MaxNumSupported" 


This property is a member of Manager

The maximum number of members allowed in the redundancy group, including this member.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Redundancy/MinNumNeeded" 


This property is a member of Manager

The minimum number of members allowed in the redundancy group for the current redundancy mode to still be fault tolerant.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Redundancy/Mode" 


This property is a member of Manager

This is the redundancy mode of the group. Failover indicates a master/subordinate type arrangement where status indicates the role of this manager. N+1 indicates an arrangement where the redundancy set needs MaxNumSupported-1 number of resources in order to be redundant. Load Balanced indicates all members are active. However, their functionality is not independent of each other. Their functioning is determined by some sort of load balancing algorithm and sparing is implied (i.e. each member can be a spare for the others). Sparing indicates that all members are active and are aware of each other. However, their functionality is independent until failover. Each member can be a spare for the other(s). Limited Sparing indicates that all members are active, and they may or may not be aware of each and they are not spares for each other.

 



JSON type:
 
String containing one of the following supported values: 
"Failover"   
"N+1"   
"LoadBalanced"   
"Sparing"   
"LimitedSparing"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SerialConsole/ConnectTypesSupported[]" 


This property is a member of Manager

This object is used to enumerate the Serial Console connection types allowed by the implementation. 

 



JSON type:
 
String containing one of the following supported values: 
"SSH"   
"Telnet"   
"IPMI"   
"Oem"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"SerialConsole/Enabled" 


This property is a member of Manager

Indicates if the Serial Console service is enabled for this manager.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SerialConsole": {"Enabled": true}}

The property "SerialConsole/Enabled" on resource type Manager may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SerialConsole/MaxConcurrentSessions" 


This property is a member of Manager

This is the maximum number of Serial Console sessions, regardless of protocol, that this manager supports.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/Health" 


This property is a member of Manager

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/HealthRollUp" 


This property is a member of Manager

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/State" 


This property is a member of Manager

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"UUID" 


This property is a member of Manager

This is a universally unique identifier that software (for example, HP SIM) uses to uniquely identify this manager. The UUID is assigned when the system is manufactured.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 


POST Action "Reset" 

Example

HTTP POST to resource with request JSON:

{ "Action": "Reset"} 

POST Action "ClearRestApiState" 

Parameter "Target" 

"Target" may be one of the following values: 

"/Oem/Hp"  

Example

HTTP POST to resource with request JSON:

{ "Action": "ClearRestApiState", "Target": "/Oem/Hp"} 

"ManagerAccount" Resource Type 

Resource Instances 

/rest/v1/AccountService/Accounts/{item} 

See Resource Map for more details. 


 

"ManagerAccount" defines the following properties specified in JSON-pointer syntax 

"Oem/Hp/LoginName" 


This property is a member of ManagerAccount only if the sibling property "Oem/Hp/Type" is "typename here" 

Descriptive login name that helps to easily identify the owner of each user name. The login name does not have to be the same as the user name and must use printable characters. The maximum length for a user name is 39 characters.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"LoginName": "<string-value>"}}}

The property "Oem/Hp/LoginName" on resource type ManagerAccount may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/Privileges/LoginPriv" 


This property is a member of ManagerAccount only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to log in to management processor. All local accounts have the login privilege. This privilege is added automatically if it is not specified.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"Privileges": {"LoginPriv": true}}}}

The property "Oem/Hp/Privileges/LoginPriv" on resource type ManagerAccount may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/Privileges/RemoteConsolePriv" 


This property is a member of ManagerAccount only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to remotely access the host system Remote Console, including video, keyboard, and mouse control.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"Privileges": {"RemoteConsolePriv": true}}}}

The property "Oem/Hp/Privileges/RemoteConsolePriv" on resource type ManagerAccount may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/Privileges/UserConfigPriv" 


This property is a member of ManagerAccount only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to add, edit, and delete local management processor user accounts. A user with this privilege can change privileges for all users.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"Privileges": {"UserConfigPriv": true}}}}

The property "Oem/Hp/Privileges/UserConfigPriv" on resource type ManagerAccount may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/Privileges/VirtualMediaPriv" 


This property is a member of ManagerAccount only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to use the Virtual Media feature on the host system.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"Privileges": {"VirtualMediaPriv": true}}}}

The property "Oem/Hp/Privileges/VirtualMediaPriv" on resource type ManagerAccount may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/Privileges/VirtualPowerAndResetPriv" 


This property is a member of ManagerAccount only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to power-cycle or reset the host system. These activities interrupt system availability. A user with this privilege can diagnose the system by using the Generate NMI to System button.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"Privileges": {"VirtualPowerAndResetPriv": true}}}}

The property "Oem/Hp/Privileges/VirtualPowerAndResetPriv" on resource type ManagerAccount may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/Privileges/iLOConfigPriv" 


This property is a member of ManagerAccount only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to configure most management processor settings, including security settings, and to remotely update the management processor firmware. This privilege does not enable local user account administration.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"Privileges": {"iLOConfigPriv": true}}}}

The property "Oem/Hp/Privileges/iLOConfigPriv" on resource type ManagerAccount may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Password" 


This property is a member of ManagerAccount

The password used to log in to the management processor. The maximum length for a password is 39 characters. The minimum length for a password is specified in the MinPasswordLength property of the AccountService schema.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Password": "<string-value>"}

The property "Password" on resource type ManagerAccount may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"UserName" 


This property is a member of ManagerAccount

The name used to log in to the management processor. The user name does not have to be the same as the login name. The maximum length for the user name is 39 characters. The user name must use printable characters.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"UserName": "<string-value>"}

The property "UserName" on resource type ManagerAccount may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 


"ManagerNetworkService" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/NetworkService 

See Resource Map for more details. 

This resource is used to obtain or modify the network services managed by this manager.


 
iLO 4 automatically resets when the following properties are PATCHed:
•"HTTP/Port"
•"HTTPS/Port"
•"SSH/Enabled"
•"SSH/Port"

Client software should PATCH these properties together in one PATCH operation at a time where an iLO reset is best accomodated.



"ManagerNetworkService" defines the following properties specified in JSON-pointer syntax 

"FQDN" 


This property is a member of ManagerNetworkService

The fully-qualified domain name of the manager that is obtained by DNS and includes the host name and top-level domain name.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"HTTP/Enabled" 


This property is a member of ManagerNetworkService

Indicates whether HTTP is enabled or disabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"HTTP/Port" 


This property is a member of ManagerNetworkService

The HTTP port number. NOTE: When this field is modified, the Manager will reset automatically.


 
iLO 4 automatically resets when this property is PATCHed.   Client software should PATCH this property together with other properties that cause an iLO reset as the last operation before iLO becomes unavailable for a few seconds as it reboots. A new session must be created after iLO resets. 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"HTTP": {"Port": <integer-value>}}

The property "HTTP/Port" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"HTTPS/Enabled" 


This property is a member of ManagerNetworkService

Indicates whether HTTPS/SSL is enabled or disabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"HTTPS/Port" 


This property is a member of ManagerNetworkService

The HTTPS/SSL port number. NOTE: When this field is modified, the Manager will reset automatically.


 
iLO 4 automatically resets when this property is PATCHed.   Client software should PATCH this property together with other properties that cause an iLO reset as the last operation before iLO becomes unavailable for a few seconds as it reboots. A new session must be created after iLO resets. 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"HTTPS": {"Port": <integer-value>}}

The property "HTTPS/Port" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"HostName" 


This property is a member of ManagerNetworkService

The host name of the manager that is obtained by DNS and does not include any domain information.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"HostName": "<string-value>"}

The property "HostName" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"IPMI/Enabled" 


This property is a member of ManagerNetworkService

Indicates whether IPMI over LAN is enabled for the manager.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"IPMI": {"Enabled": true}}

The property "IPMI/Enabled" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"IPMI/Port" 


This property is a member of ManagerNetworkService

The IPMI over LAN port number.

 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"KVMIP/Enabled" 


This property is a member of ManagerNetworkService

Indicates whether KVM-IP is enabled for the manager.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"KVMIP/Port" 


This property is a member of ManagerNetworkService

The KVM-IP port number.

 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"KVMIP": {"Port": <integer-value>}}

The property "KVMIP/Port" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/AlertMailEmail" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

The destination email address for email alerts.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"AlertMailEmail": "<string-value>"}}}

The property "Oem/Hp/AlertMailEmail" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/AlertMailEnabled" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether AlertMail is enabled. This can be enabled only when the properties AlertMailEmail, AlertMailSenderDomain and AlertMailSMTPServer are set or not empty.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"AlertMailEnabled": true}}}

The property "Oem/Hp/AlertMailEnabled" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/AlertMailSMTPPort" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

The SMTP server port number.

 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"AlertMailSMTPPort": <integer-value>}}}

The property "Oem/Hp/AlertMailSMTPPort" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/AlertMailSMTPServer" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

The IP address or DNS name of the SMTP server or the Mail Submission Agent (MSA).

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"AlertMailSMTPServer": "<string-value>"}}}

The property "Oem/Hp/AlertMailSMTPServer" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/AlertMailSenderDomain" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

The domain name for the sender email address.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"AlertMailSenderDomain": "<string-value>"}}}

The property "Oem/Hp/AlertMailSenderDomain" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/ConfigurationSettings" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

State of the currently displayed configuration settings.

 



JSON type:
 
String containing one of the following supported values: 
"Current"   
"SomePendingReset"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/EnforceAES3DESEncryption" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether AES/3DES encryption is enforced for the management processor. When enabled, the management processor accepts only those connections that use AES or 3DES ciphers. The management processor will automatically reset when this field is modified.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"EnforceAES3DESEncryption": true}}}

The property "Oem/Hp/EnforceAES3DESEncryption" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/FederationEnabled" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether management processor federation management is enabled or disabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"FederationEnabled": true}}}

The property "Oem/Hp/FederationEnabled" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/FederationSupported" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether management processor federation is supported.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/HPSystemManagementHomepageAddress" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

The IP address or FQDN of the HP System Management Homepage (HP SMH) server.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"HPSystemManagementHomepageAddress": "<string-value>"}}}

The property "Oem/Hp/HPSystemManagementHomepageAddress" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/RemoteSyslogEnabled" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether Remote Syslog is enabled. When enabled, management processor sends notification messages to the specified Syslog server. This can be enabled only when the property RemoteSyslogServer is set or not empty.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"RemoteSyslogEnabled": true}}}

The property "Oem/Hp/RemoteSyslogEnabled" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/RemoteSyslogPort" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

The port number through which the Syslog server is listening.

 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"RemoteSyslogPort": <integer-value>}}}

The property "Oem/Hp/RemoteSyslogPort" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/RemoteSyslogServer" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

The IP address, FQDN, IPv6 name, or short name of the server running the Syslog service.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"RemoteSyslogServer": "<string-value>"}}}

The property "Oem/Hp/RemoteSyslogServer" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SNMPTrapPort" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

The SNMP trap port number.

 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SNMPTrapPort": <integer-value>}}}

The property "Oem/Hp/SNMPTrapPort" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SerialOverLanLogging" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether Serial Over LAN (SOL) or Virtual Serial Port (VSP) logging is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SerialOverLanLogging": true}}}

The property "Oem/Hp/SerialOverLanLogging" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/XMLResponseEnabled" 


This property is a member of ManagerNetworkService only if the sibling property "Oem/Hp/Type" is "typename here" 

Determines whether management processor responds to anonymous XML discovery requests.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"XMLResponseEnabled": true}}}

The property "Oem/Hp/XMLResponseEnabled" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SNMP/Enabled" 


This property is a member of ManagerNetworkService

Indicates whether SNMP is enabled for the manager.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SNMP": {"Enabled": true}}

The property "SNMP/Enabled" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SNMP/Port" 


This property is a member of ManagerNetworkService

The SNMP port number.

 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SNMP": {"Port": <integer-value>}}

The property "SNMP/Port" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SSDP/Enabled" 


This property is a member of ManagerNetworkService

Indicates whether SSDP is enabled for the manager.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SSDP": {"Enabled": true}}

The property "SSDP/Enabled" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SSDP/NotifyIPv6Scope" 


This property is a member of ManagerNetworkService

The scope for IPv6 Notify messages for SSDP.

 



JSON type:
 
String containing one of the following supported values: 
"Link"   
"Site"   
"Organization"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SSDP": {"NotifyIPv6Scope": "Site"}}

The property "SSDP/NotifyIPv6Scope" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SSDP/NotifyMulticastIntervalSeconds" 


This property is a member of ManagerNetworkService

Indicates how often multicast is performed for SSDP.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SSDP": {"NotifyMulticastIntervalSeconds": <integer-value>}}

The property "SSDP/NotifyMulticastIntervalSeconds" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SSDP/NotifyTTL" 


This property is a member of ManagerNetworkService

The Time to Live (TTL) hop count for SSDP Notify messages.

 



JSON type:
 
Integer greater than or equal to 1. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SSDP": {"NotifyTTL": <integer-value>}}

The property "SSDP/NotifyTTL" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SSDP/Port" 


This property is a member of ManagerNetworkService

The SSDP port number.

 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"SSH/Enabled" 


This property is a member of ManagerNetworkService

Indicates whether SSH is enabled for the manager. NOTE: When this field is modified, the Manager will reset automatically.


 
iLO 4 automatically resets when this property is PATCHed.   Client software should PATCH this property together with other properties that cause an iLO reset as the last operation before iLO becomes unavailable for a few seconds as it reboots. A new session must be created after iLO resets. 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SSH": {"Enabled": true}}

The property "SSH/Enabled" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SSH/Port" 


This property is a member of ManagerNetworkService

The SSH port number. NOTE: When this field is modified, the Manager will reset automatically.


 
iLO 4 automatically resets when this property is PATCHed.   Client software should PATCH this property together with other properties that cause an iLO reset as the last operation before iLO becomes unavailable for a few seconds as it reboots. A new session must be created after iLO resets. 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SSH": {"Port": <integer-value>}}

The property "SSH/Port" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SessionTimeoutMinutes" 


This property is a member of ManagerNetworkService

The session timeout (minutes). A zero value indicates infinite timeout.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SessionTimeoutMinutes": <integer-value>}

The property "SessionTimeoutMinutes" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Status/Health" 


This property is a member of ManagerNetworkService

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/HealthRollUp" 


This property is a member of ManagerNetworkService

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/State" 


This property is a member of ManagerNetworkService

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"VirtualMedia/Enabled" 


This property is a member of ManagerNetworkService

Indicates whether Virtual Media is enabled for the manager.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"VirtualMedia/Port" 


This property is a member of ManagerNetworkService

The Virtual Media port number.

 



JSON type:
 
Integer from 1 to 65535. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"VirtualMedia": {"Port": <integer-value>}}

The property "VirtualMedia/Port" on resource type ManagerNetworkService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 


POST Action "SendTestSyslog" 

Parameter "Target" 

"Target" may be one of the following values: 

"/Oem/Hp"  

Example

HTTP POST to resource with request JSON:

{ "Action": "SendTestSyslog", "Target": "/Oem/Hp"} 

"PowerMetrics" Resource Type 

Resource Instances 

/rest/v1/Chassis/{item}/PowerMetrics 

See Resource Map for more details. 


 

"PowerMetrics" defines the following properties specified in JSON-pointer syntax 

"Oem/Hp/SNMPPowerThresholdAlert/DurationInMin" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

Sets the length of time, in minutes, that power consumption must remain above the warning threshold before an SNMP alert is triggered. The maximum duration is 240 minutes, and the duration must be a multiple of 5.

 



JSON type:
 
Integer from 0 to 240. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SNMPPowerThresholdAlert": {"DurationInMin": <integer-value>}}}}

The property "Oem/Hp/SNMPPowerThresholdAlert/DurationInMin" on resource type PowerMetrics may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SNMPPowerThresholdAlert/ThresholdWatts" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

Sets the power consumption threshold (watts). If power consumption exceeds this value for the specified time duration, an SNMP alert is triggered.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SNMPPowerThresholdAlert": {"ThresholdWatts": <integer-value>}}}}

The property "Oem/Hp/SNMPPowerThresholdAlert/ThresholdWatts" on resource type PowerMetrics may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SNMPPowerThresholdAlert/Trigger" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

Trigger determines whether alerts are based on peak power consumption, average power consumption, or if they are disabled. Trigger property can only be enabled if the ThresholdWatts and DurationInMin values are specified/configured.

 



JSON type:
 
String containing one of the following supported values: 
"Disabled"   
"AveragePowerConsumption"   
"PeakPowerConsumption"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SNMPPowerThresholdAlert": {"Trigger": "AveragePowerConsumption"}}}}

The property "Oem/Hp/SNMPPowerThresholdAlert/Trigger" on resource type PowerMetrics may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"PowerAllocatedWatts" 


This property is a member of PowerMetrics

The total power (Watts) allocated to the chassis.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerAvailableWatts" 


This property is a member of PowerMetrics

Amount of power (Watts) not already budgeted and therefore available for additional allocation. (PowerCapacity - PowerAllocated). This indicates how much reserve power capacity is left.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerCapacityWatts" 


This property is a member of PowerMetrics

The total power (Watts) available to the chassis from all power supplies (adjusting for redundancy settings).

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerConsumedWatts" 


This property is a member of PowerMetrics

The latest observed power (Watts) being drawn by this chassis. The update interval may vary depending upon implementation but is usually measured in seconds.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerLimit/CorrectionInMs" 


This property is a member of PowerMetrics

Time in milliseconds that it takes for the limiting process to react and correct the power consumption below the limit.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerLimit/CorrelatableID" 


This property is a member of PowerMetrics

The value of this property shall represent a reference to the resource that is being limited.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerLimit/LimitException" 


This property is a member of PowerMetrics

Action that is taken if the power cannot be maintained below the LimitInWatts.

 



JSON type:
 
String containing one of the following supported values: 
"NoAction"   
"HardPowerOff"   
"LogEventOnly"   
"Oem"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"PowerLimit": {"LimitException": "LogEventOnly"}}

The property "PowerLimit/LimitException" on resource type PowerMetrics may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"PowerLimit/LimitInWatts" 


This property is a member of PowerMetrics

The Power (Watts) limit (also known as 'Power Cap'). Set to null to disable the power cap.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"PowerLimit": {"LimitInWatts": <integer-value>}}

The property "PowerLimit/LimitInWatts" on resource type PowerMetrics may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"PowerMetrics/AverageConsumedWatts" 


This property is a member of PowerMetrics

The average power consumed during the interval specified by 'IntervalInMin'.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerMetrics/IntervalInMin" 


This property is a member of PowerMetrics

The interval between power metric evaluation in minutes.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerMetrics/MaxConsumedWatts" 


This property is a member of PowerMetrics

The maximum power consumed during the interval specified by 'IntervalInMin'.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerMetrics/MinConsumedWatts" 


This property is a member of PowerMetrics

The minimum power consumed during the interval specified by 'IntervalInMin'.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerRequestedWatts" 


This property is a member of PowerMetrics

Potential power (Watts) that the chassis is requesting that might be higher than the current level being consumed. This is because the requested power includes budget that the chassis has reserved for future use.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/CorrelatableID" 


This property is a member of PowerMetrics

CorrelatableID for this power supply.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/FirmwareVersion" 


This property is a member of PowerMetrics

The power supply firmware version.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/LastPowerOutputWatts" 


This property is a member of PowerMetrics

The average power (Watts) consumed.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/LineInputVoltage" 


This property is a member of PowerMetrics

Line input voltage at which the power supply is operating at this moment (in Volts).

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/LineInputVoltageType" 


This property is a member of PowerMetrics

Line voltage type: ACLowLine, ACMidLine, ACHighLine, DCNeg48V, DC420V, or Unknown.

 



JSON type:
 
String containing one of the following supported values: 
"Unknown"   
"ACLowLine"   
"ACMidLine"   
"ACHighLine"   
"DCNeg48V"   
"HighVoltageDC"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/Model" 


This property is a member of PowerMetrics

The power supply model name.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/Oem/Hp/AveragePowerOutputWatts" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The latest observed average power being drawn by the power supply (Watts). This is usually updated every 10 seconds but the period can vary in some circumstances.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Oem/Hp/BayNumber" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The power supply bay number.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Oem/Hp/HotplugCapable" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

If true, this power supply (and power supply bay) is capable of being hot-plugged.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Oem/Hp/MaxPowerOutputWatts" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The latest observed maximum output power being drawn by the power supply (Watts). This is usually updated every 10 seconds but the period can vary in some circumstances.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Oem/Hp/Mismatched" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

If true, this power supply is mismatched with others in the system.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Oem/Hp/iPDU/IPAddress" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The IP address of the iPDU connected to this power supply.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/Oem/Hp/iPDU/Id" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The iPDU ID.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Oem/Hp/iPDU/MacAddress" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The Ethernet MAC address of the iPDU connected to this power supply.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/Oem/Hp/iPDU/Model" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The model number of the iPDU connected to this power supply.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Oem/Hp/iPDU/SerialNumber" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The serial number of the iPDU connected to this power supply.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Oem/Hp/iPDUCapable" 


This property is a member of PowerMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

If true, this power supply is capable of being connected to an iPDUs.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/PartNumber" 


This property is a member of PowerMetrics

The power supply part number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/PowerCapacityWatts" 


This property is a member of PowerMetrics

The power capacity of the power supply, in Watts.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/PowerSupplyType" 


This property is a member of PowerMetrics

The power supply type: AC, DC, or Unknown.

 



JSON type:
 
String containing one of the following supported values: 
"Unknown"   
"AC"   
"DC"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/SerialNumber" 


This property is a member of PowerMetrics

The power supply serial number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/SparePartNumber" 


This property is a member of PowerMetrics

The power supply spare part number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"PowerSupplies[]/Status/Health" 


This property is a member of PowerMetrics

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Status/HealthRollUp" 


This property is a member of PowerMetrics

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"PowerSupplies[]/Status/State" 


This property is a member of PowerMetrics

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/Health" 


This property is a member of PowerMetrics

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/HealthRollUp" 


This property is a member of PowerMetrics

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/State" 


This property is a member of PowerMetrics

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"ServiceRoot" Resource Type 

Resource Instances 

/rest/v1 

See Resource Map for more details. 

This object represents the HP RESTful API root service.

 

"ServiceRoot" defines the following properties specified in JSON-pointer syntax 

"Oem/Hp/Manager[]/Blade/BayNumber" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies the location of the blade in the enclosure.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/Blade/EnclosureName" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies the name of the enclosure in which the blade is present.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/Blade/RackName" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies the name of the rack in which the enclosure is present.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/DefaultLanguage" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Default language used for the Web interface.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/FQDN" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Fully qualified domain name of the management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/HostName" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The name of management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/IPManager" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

This object represents the extended HP RESTful API root service.

 



JSON type:
 
Object
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Oem/Hp/Manager[]/Languages[]/Language" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies one of the languages supported by the management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/Languages[]/TranslationName" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies one of the languages supported by the management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/Languages[]/Version" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies the version of the management processor in the respective language.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/ManagerFirmwareVersion" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The major and minor management processor version numbers.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/ManagerFirmwareVersionPass" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The build or pass number of the management processor version.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Manager[]/ManagerType" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The type of the service manager.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/CertCommonName" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The name of the management processor as it appears in the digital certificate when a secure web GUI session is established to the management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/KerberosEnabled" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies whether Kerberos login is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/LDAPAuthLicenced" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies whether a valid license is installed for LDAP use.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/LDAPEnabled" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies whether LDAP login is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/LocalLoginEnabled" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies whether local users can log in.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/LoginFailureDelay" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The delay (seconds) when a management processor login attempt has failed.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/LoginHint/Hint" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The information on how to log in to the management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/LoginHint/HintPOSTData/Password" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The password for logging in to the management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/LoginHint/HintPOSTData/UserName" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The user name for logging in to the management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/SecurityMessage" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The login security banner message that is displayed on the management processor Login page.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/SecurityOverride" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

Specifies whether the security override switch is enabled.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Sessions/ServerName" 


This property is a member of ServiceRoot only if the sibling property "Oem/Hp/Type" is "typename here" 

The name of the server that this management processor is managing.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"ServiceVersion" 


This property is a member of ServiceRoot

The web service version. This is different from the version of the data model.

 



JSON type:
 
String containing one of the following supported values: 
"0.9.5"   
"0.91.0"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Time" 


This property is a member of ServiceRoot

The current web service time.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"UUID" 


This property is a member of ServiceRoot

Unique identifier for a service instance. This value should be an exact match of the UUID value returned in a 200OK from an SSDP M-SEARCH request during discovery.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 


"Session" Resource Type 

Resource Instances 

/rest/v1/Sessions/{item} 

See Resource Map for more details. 


 

"Session" defines the following properties specified in JSON-pointer syntax 

"Oem/Hp/AccessTime" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

User session last-access time

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/LoginTime" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

User session login time

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/MySession" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates whether this is a session I own.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Privileges/LoginPriv" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to log in to the management processor. All local accounts have the login privilege. This privilege is added automatically if it is not specified.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Privileges/RemoteConsolePriv" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to remotely access the host system Remote Console, including video, keyboard, and mouse control.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Privileges/UserConfigPriv" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to add, edit, and delete local management processor user accounts. A user with this privilege can change privileges for all users.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Privileges/VirtualMediaPriv" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to use the Virtual Media feature on the host system.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Privileges/VirtualPowerAndResetPriv" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to power-cycle or reset the host system. These activities interrupt system availability. A user with this privilege can diagnose the system by using the Generate NMI to System button.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/Privileges/iLOConfigPriv" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

This privilege enables a user to configure most management processor settings, including security settings, and to remotely update the management processor firmware. This privilege does not enable local user account administration.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/UserAccount" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

Login details of the user

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/UserDistinguishedName" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

LDAP user is identified by its distinguished name (DN).

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/UserExpires" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

User session expire time

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/UserIP" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

IP address of the user

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/UserTag" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

Session source

 



JSON type:
 
String containing one of the following supported values: 
"Web UI"   
"RBSU"   
"Remote Console"   
"SSH"   
"IPMI/RMCP"   
"SM-CLP"   
"RIBCL"   
"Unknown"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/UserType" 


This property is a member of Session only if the sibling property "Oem/Hp/Type" is "typename here" 

User type

 



JSON type:
 
String containing one of the following supported values: 
"Local"   
"Directory"   
"Single Sign On"   
"Kerberos"   
"Trusted Key"   
"Security Override"   
"System"   
"Federation"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"UserName" 


This property is a member of Session

Name to use to log in to the management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  


"SnmpService" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/SnmpService 

See Resource Map for more details. 


 

"SnmpService" defines the following properties specified in JSON-pointer syntax 

"AlertDestinations[]" 


This property is a member of SnmpService

The IP addresses or FQDNs of up to 3 remote management systems that receive SNMP alerts from the management processor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"AlertDestinations": ["<string-value>"|null, ...]}

The property "AlertDestinations[]" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"AlertsEnabled" 


This property is a member of SnmpService

The alert conditions that the management processor detects independently of the host operating system can be sent to specified SNMP alert destinations, such as HP SIM.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"AlertsEnabled": true}

The property "AlertsEnabled" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Contact" 


This property is a member of SnmpService

The string of up to 49 characters that specifies the system administrator or server owner. The string can include a name, email address, or phone number.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Contact": "<string-value>"}

The property "Contact" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Location" 


This property is a member of SnmpService

The string of up to 49 characters that specifies the physical location of the server.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Location": "<string-value>"}

The property "Location" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Mode" 


This property is a member of SnmpService

Agentless Management Mode (default): Use SNMP agents running on the management processor to manage the server. SNMP Pass-thru Mode: Use SNMP agents running on the host operating system to manage the server. This setting does not affect alerts.

 



JSON type:
 
String containing one of the following supported values: 
"Agentless"   
"Passthru"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Mode": "Passthru"}

The property "Mode" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SNMPColdStartTrapBroadcast" 


This property is a member of SnmpService only if the sibling property "Oem/Hp/Type" is "typename here" 

If set to true, the Cold Start Trap will be enabled. The Cold Start Trap is broadcast to a subnet broadcast address if there are no trap destinations configured in the SNMP Alert Destination(s) boxes.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SNMPColdStartTrapBroadcast": true}}}

The property "Oem/Hp/SNMPColdStartTrapBroadcast" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Oem/Hp/SNMPForwardInsightManagerAgentAlerts" 


This property is a member of SnmpService only if the sibling property "Oem/Hp/Type" is "typename here" 

If set to true, the alert conditions detected by the host management agents are forwarded to SNMP alert destinations through the management processor. These alerts are generated by the Insight Management Agents, which are available for each supported operating system. Insight Management Agents must be installed on the host server to receive these alerts.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"SNMPForwardInsightManagerAgentAlerts": true}}}

The property "Oem/Hp/SNMPForwardInsightManagerAgentAlerts" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"ReadCommunities[]" 


This property is a member of SnmpService

The configured SNMP read-only community string (for example, public). User can configure up to 3 SNMP read-only communities.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"ReadCommunities": ["<string-value>"|null, ...]}

The property "ReadCommunities[]" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Role" 


This property is a member of SnmpService

The string of up to 64 characters that describes the server role or function.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Role": "<string-value>"}

The property "Role" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"RoleDetail" 


This property is a member of SnmpService

The string of up to 512 characters that describes specific tasks that the server might perform.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"RoleDetail": "<string-value>"}

The property "RoleDetail" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SNMPv1Traps" 


This property is a member of SnmpService

When enabled, SNMPv1 traps are sent to the remote management systems configured in the SNMP Alert Destination(s) boxes.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SNMPv1Traps": true}

The property "SNMPv1Traps" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"SNMPv3EngineID" 


This property is a member of SnmpService

The SNMPv3 Engine ID is the unique identifier of an SNMP engine that belongs to an SNMP agent entity. This value must be a hexadecimal string with an even number of 6 to 32 characters, excluding the first two characters, 0x (for example, 0x01020304abcdef).

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"SNMPv3EngineID": "<string-value>"}

The property "SNMPv3EngineID" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Status/Health" 


This property is a member of SnmpService

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/HealthRollUp" 


This property is a member of SnmpService

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/State" 


This property is a member of SnmpService

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"TrapCommunities[]" 


This property is a member of SnmpService

The configured SNMP trap community string. User can configure up to 3 SNMP trap communities.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"TrapCommunities": ["<string-value>"|null, ...]}

The property "TrapCommunities[]" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"TrapSourceHostname" 


This property is a member of SnmpService

Determines the host name that is used in the SNMP-defined sysName variable when the management processor generates SNMP traps.

 



JSON type:
 
String containing one of the following supported values: 
"Manager"   
"System"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"TrapSourceHostname": "System"}

The property "TrapSourceHostname" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Users[]/AuthPassphrase" 


This property is a member of SnmpService

Sets the passphrase to use for sign operations. Enter a value of 8 to 49 characters.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Users": [{"AuthPassphrase": "<string-value>"}|null, ...]}

The property "Users[]/AuthPassphrase" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Users[]/AuthProtocol" 


This property is a member of SnmpService

Sets the message digest algorithm to use for encoding the authorization passphrase. The message digest is calculated over an appropriate portion of an SNMP message, and is included as part of the message sent to the recipient. Select MD5 (Message Digest) or SHA (Secure Hash Algorithm).

 



JSON type:
 
String containing one of the following supported values: 
"MD5"   
"SHA"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Users": [{"AuthProtocol": "SHA"}|null, ...]}

The property "Users[]/AuthProtocol" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Users[]/PrivacyPassphrase" 


This property is a member of SnmpService

Sets the passphrase to use for encrypt operations. Enter a value of 8 to 49 characters.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Users": [{"PrivacyPassphrase": "<string-value>"}|null, ...]}

The property "Users[]/PrivacyPassphrase" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Users[]/PrivacyProtocol" 


This property is a member of SnmpService

Sets the encryption algorithm to use for encoding the privacy passphrase. A portion of an SNMP message is encrypted before transmission. Select AES (Advanced Encryption Standard) or DES (Data Encryption Standard).

 



JSON type:
 
String containing one of the following supported values: 
"DES"   
"AES"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Users": [{"PrivacyProtocol": "AES"}|null, ...]}

The property "Users[]/PrivacyProtocol" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"Users[]/SecurityName" 


This property is a member of SnmpService

The user profile name. Enter an alphanumeric string of 1 to 32 characters.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Users": [{"SecurityName": "<string-value>"}|null, ...]}

The property "Users[]/SecurityName" on resource type SnmpService may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 


POST Action "SendSNMPTestAlert" 

Example

HTTP POST to resource with request JSON:

{ "Action": "SendSNMPTestAlert"} 

"ThermalMetrics" Resource Type 

Resource Instances 

/rest/v1/Chassis/{item}/ThermalMetrics 

See Resource Map for more details. 

The schema definition for the Thermal Metrics. It represents the properties for temperature and cooling.

 

"ThermalMetrics" defines the following properties specified in JSON-pointer syntax 

"Fans[]/Context" 


This property is a member of ThermalMetrics

The area or device to which this temperature measurement applies.

 



JSON type:
 
String containing one of the following supported values: 
"System"   
"System Board"   
"I/O Board"   
"CPU"   
"Memory"   
"Storage"   
"Removable Media"   
"Power Supply"   
"Ambient"   
"Chassis"   
"Bridge Board"   
"Exhaust"   
"Processor Bay"   
"IO Bay"   
"Blade Slot"   
"Virtual"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Fans[]/CorrelatableID" 


This property is a member of ThermalMetrics

The CorrelatableID for this fan.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/CurrentReading" 


This property is a member of ThermalMetrics

The current speed of the fan.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/FanName" 


This property is a member of ThermalMetrics

The name of the fan sensor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/LowerThresholdCritical" 


This property is a member of ThermalMetrics

Below normal range but not yet fatal.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/LowerThresholdFatal" 


This property is a member of ThermalMetrics

Below normal range and is fatal.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/LowerThresholdNonCritical" 


This property is a member of ThermalMetrics

Below normal range.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/MaximumValue" 


This property is a member of ThermalMetrics

Maximum value for CurrentReading.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/MinimumValue" 


This property is a member of ThermalMetrics

Minimum value for CurrentReading.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/Oem/Hp/Location" 


This property is a member of ThermalMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

Indicates the component (i.e. CPU, Memory, and Storage) that the fan is being used to cool.

 



JSON type:
 
String containing one of the following supported values: 
"System"   
"System Board"   
"I/O Board"   
"CPU"   
"Memory"   
"Storage"   
"Removable Media"   
"Power Supply"   
"Ambient"   
"Chassis"   
"Bridge Board"   
"Exhaust"   
"Processor Bay"   
"IO Bay"   
"Blade Slot"   
"Virtual"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Fans[]/Status/Health" 


This property is a member of ThermalMetrics

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Fans[]/Status/HealthRollUp" 


This property is a member of ThermalMetrics

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Fans[]/Status/State" 


This property is a member of ThermalMetrics

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Fans[]/Units" 


This property is a member of ThermalMetrics

Units for the CurrentReading.

 



JSON type:
 
String containing one of the following supported values: 
"RPM"   
"Percent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/UpperThresholdCritical" 


This property is a member of ThermalMetrics

Above normal range but not yet fatal.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/UpperThresholdFatal" 


This property is a member of ThermalMetrics

Above normal range and is fatal.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Fans[]/UpperThresholdNonCritical" 


This property is a member of ThermalMetrics

Above normal range.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Status/Health" 


This property is a member of ThermalMetrics

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/HealthRollUp" 


This property is a member of ThermalMetrics

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Status/State" 


This property is a member of ThermalMetrics

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Temperatures[]/Context" 


This property is a member of ThermalMetrics

The area or device to which this temperature measurement applies.

 



JSON type:
 
String containing one of the following supported values: 
"System"   
"System Board"   
"I/O Board"   
"CPU"   
"Memory"   
"Storage"   
"Removable Media"   
"Power Supply"   
"Ambient"   
"Chassis"   
"Bridge Board"   
"Exhaust"   
"Processor Bay"   
"IO Bay"   
"Blade Slot"   
"Virtual"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Temperatures[]/CorrelatableID" 


This property is a member of ThermalMetrics

The CorrelatableID for this temperature sensor.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/CurrentReading" 


This property is a member of ThermalMetrics

The current reading of the temperature sensor.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/LowerThresholdCritical" 


This property is a member of ThermalMetrics

Below normal range but not yet fatal.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/LowerThresholdFatal" 


This property is a member of ThermalMetrics

Below normal range and is fatal.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/LowerThresholdNonCritical" 


This property is a member of ThermalMetrics

Below normal range.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/MaximumValue" 


This property is a member of ThermalMetrics

Maximum value for CurrentReading.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/MinimumValue" 


This property is a member of ThermalMetrics

Minimum value for CurrentReading.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/Number" 


This property is a member of ThermalMetrics

A numerical identifier to represent the temperature sensor.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/Oem/Hp/LocationXmm" 


This property is a member of ThermalMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The location of the sensor, in millimeters, along the X axis from the logical reference point.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Temperatures[]/Oem/Hp/LocationYmm" 


This property is a member of ThermalMetrics only if the sibling property "Oem/Hp/Type" is "typename here" 

The location of the sensor, in millimeters, along the Y axis from the logical reference point.

 



JSON type:
 
Integer greater than or equal to 0. 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Temperatures[]/Status/Health" 


This property is a member of ThermalMetrics

Indicates the health state of this resource without considering its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Temperatures[]/Status/HealthRollUp" 


This property is a member of ThermalMetrics

Indicates the overall health state of this resource and its dependent resources.

 



JSON type:
 
String containing one of the following supported values: 
"OK"   
"Warning"   
"Critical"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Temperatures[]/Status/State" 


This property is a member of ThermalMetrics

Indicates the known state of this resource (for example, if the resource is enabled). Enabled indicates that the resource is available. Disabled indicates that the resource has been made unavailable intentionally, but it can be enabled. Offline indicates that the resource is unavailable intentionally and requires action to be made available. InTest indicates that the component is undergoing testing. Starting indicates that the resource is on its way to becoming available. Absent indicates that the resource is physically unavailable.

 



JSON type:
 
String containing one of the following supported values: 
"Enabled"   
"Disabled"   
"Offline"   
"InTest"   
"Starting"   
"Absent"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Temperatures[]/Units" 


This property is a member of ThermalMetrics

The temperature sensor's units.

 



JSON type:
 
String containing one of the following supported values: 
"Celsius"   
"Fahrenheit"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/UpperThresholdCritical" 


This property is a member of ThermalMetrics

Above normal range but not yet fatal.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/UpperThresholdFatal" 


This property is a member of ThermalMetrics

Above normal range and is fatal.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Temperatures[]/UpperThresholdNonCritical" 


This property is a member of ThermalMetrics

The noncritical temperature threshold.

 



JSON type:
 
Integer
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 


"VirtualMedia" Resource Type 

Resource Instances 

/rest/v1/Managers/{item}/VirtualMedia/{item} 

See Resource Map for more details. 

This is the schema definition for the Virtual Media service.

 

"VirtualMedia" defines the following properties specified in JSON-pointer syntax 

"ConnectedVia" 


This property is a member of VirtualMedia

Specifies how the virtual media is connected to the server.

 



JSON type:
 
String containing one of the following supported values: 
"NotConnected"   
"URI"   
"Applet"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Image" 


This property is a member of VirtualMedia

The valid URI indicating the image that is mounted on this server. A null value indicates that no image exists.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Image": "<string-value>"}

The property "Image" on resource type VirtualMedia may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"ImageName" 


This property is a member of VirtualMedia

The name of the image that is mounted on this server. This is usually provided when a URL image is mounted through scripted virtual media.

 



JSON type:
 
String
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"Inserted" 


This property is a member of VirtualMedia

Indicates whether the virtual media is mounted on the server.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 

"MediaTypes[]" 


This property is a member of VirtualMedia

The array of supported media types for this connection.

 



JSON type:
 
String containing one of the following supported values: 
"CD"   
"Floppy"   
"USBStick"   
"DVD"   
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  

"Oem/Hp/BootOnNextServerReset" 


This property is a member of VirtualMedia only if the sibling property "Oem/Hp/Type" is "typename here" 

If set to true, the server will boot to this image on the next server reboot. The image will be ejected automatically on the second server reboot so that the server does not boot to this image twice.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not.  
PATCH  This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.  

PATCH Example

HTTP PATCH to resource with request JSON:

{"Oem": {"Hp": {"BootOnNextServerReset": true}}}

The property "Oem/Hp/BootOnNextServerReset" on resource type VirtualMedia may not support PATCH of all values and may result in an HTTP 400 error with response of Type ExtendedError. Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON. To address an array entry other than the first, insert nulls as placeholders on skipped array entries. 

"WriteProtected" 


This property is a member of VirtualMedia

Indicates whether the virtual media is protected against write operations.

 



JSON type:
 
Boolean ('true' or 'false') 
 
 
HTTP Operations

GET  Rendered if supported by the implementation or omitted if not. The value of this property may also be null if it is unavailable at the time of the request. 


Message Reference

This section documents the MessageID values that may be returned in ExtendedError responses to HTTP operations.


 
Base.0.10.AccessDenied


While attempting to access, connect to, or transfer to/from another resource, the service was denied access.

Severity: Critical

Resolution: Verify that the URI is correct and that the service has the appropriate credentials.

Base.0.10.AccountForSessionNoLongerExists


The account for current session is removed and the current session is also removed.

Severity: OK

Resolution: Attempt to connect using a valid account.

Base.0.10.AccountModified


The account was modified successfully.

Severity: OK

Resolution: None.

Base.0.10.AccountNotModified


The request was unable to modify the account.

Severity: Warning

Resolution: If the operation did not complete, check the authorization or the request body for issues and resubmit the request.

Base.0.10.AccountRemoved


The account was removed successfully.

Severity: OK

Resolution: None.

Base.0.10.ActionNotSupported


The action supplied in the POST operation is not supported by the resource.

Severity: Critical

Resolution: The action was invalid or the wrong resource was the target. See the implementation documentation for assistance.

Base.0.10.ActionParameterDuplicate


The action was submitted with a duplicate parameter in the request body.

Severity: Warning

Resolution: Resubmit the action with only one instance of the parameter in the request body.

Base.0.10.ActionParameterMissing


The requested action is missing a parameter that is required to process the action.

Severity: Critical

Resolution: Resubmit the action with the required parameter in the request body.

Base.0.10.ActionParameterNotSupported


The action parameter is not supported on the target resource.

Severity: Warning

Resolution: If the operation did not complete, remove the parameter and resubmit the request.

Base.0.10.ActionParameterUnknown


An action was submitted, but a supplied parameter did not match any of the known parameters.

Severity: Warning

Resolution: If the operation did not complete, correct the invalid parameter and resubmit the request.

Base.0.10.ActionParameterValueFormatError


The value type is correct, but the format is not supported or the size/length is exceeded

Severity: Warning

Resolution: If the operation did not complete, correct the parameter value in the request body and resubmit the request.

Base.0.10.ActionParameterValueTypeError


The parameter contains an incorrect value type. For example, a number value for a string parameter type.

Severity: Warning

Resolution: If the operation did not complete, correct the parameter value in the request body and resubmit the request.

Base.0.10.CouldNotEstablishConnection


An attempt to access the resource, image, or file at the URI was unsuccessful because a session could not be established.

Severity: Critical

Resolution: Verify that the URI contains a valid and reachable node name, protocol information, and other URI components.

Base.0.10.CreateFailedMissingReqProperties


A create operation was attempted on a resource, but a required property was missing from the request.

Severity: Critical

Resolution: If the operation did not complete, include the required property with a valid value in the request body and resubmit the request.

Base.0.10.CreateLimitReachedForResource


No more resources can be created.

Severity: Critical

Resolution: If the operation did not complete, delete resources and resubmit the request.

Base.0.10.Created


The resource has been created successfully.

Severity: OK

Resolution: None

Base.0.10.EventSubscriptionLimitExceeded


The event subscription establishment has been requested, but the operation did not complete because the number of simultaneous subscriptions exceeded the maximum number allowed by the implementation.

Severity: Critical

Resolution: Before attempting to establish the event subscription, reduce the number of subscriptions or increase the maximum number of simultaneous subscriptions allowed (if supported).

Base.0.10.InsufficientPrivilege


The account or credentials associated with the current session are not authorized to perform the requested operation.

Severity: Critical

Resolution: Retry the operation with an authorized account or credentials.

Base.0.10.InternalError


The request did not complete due to an unknown internal error, but the service is still operational.

Severity: Critical

Resolution: Resubmit the request. If the problem persists, consider resetting the service.

Base.0.10.InvalidObject


The object is not valid.

Severity: Critical

Resolution: If the operation did not complete, the object is malformed or the URI is incorrect. Make the appropriate corrections and resubmit the request.

Base.0.10.MalformedJSON


The request body contains malformed JSON.

Severity: Critical

Resolution: Verify that the request body is valid JSON and resubmit the request.

Base.0.10.NoValidSession


The operation did not complete because a valid session is required in order to access resources.

Severity: Critical

Resolution: Establish a session before attempting any operations.

Base.0.10.PropertyDuplicate


A duplicate property is in the request body.

Severity: Warning

Resolution: If the operation did not complete, remove the duplicate property from the request body and resubmit the request.

Base.0.10.PropertyMissing


The request does not include a required property.

Severity: Warning

Resolution: If the operation did not complete, verify the property is in the request body and has a valid value.

Base.0.10.PropertyNotWritable


The request included a value for a read-only property.

Severity: Warning

Resolution: If the operation did not complete, remove the property from the request body and resubmit the request.

Base.0.10.PropertyUnknown


An unknown property is in the request body.

Severity: Warning

Resolution: If the operation did not complete, remove the unknown property from the request body and resubmit the request.

Base.0.10.PropertyValueFormatError


The value type is correct, but the format is not supported or the size/length is exceeded.

Severity: Warning

Resolution: If the operation did not complete, correct the property value in the request body and resubmit the request.

Base.0.10.PropertyValueNotInList


The value type is correct, but the value is not supported.

Severity: Warning

Resolution: If the operation did not complete, choose a value from the enumeration list and resubmit your request.

Base.0.10.PropertyValueTypeError


The property value contains an incorrect property type. For example, a number value for a string property type.

Severity: Warning

Resolution: If the operation did not complete, correct the property value in the request body and resubmit the request.

Base.0.10.QueryNotSupported


The query is not supported by the implementation.

Severity: Warning

Resolution: If the operation did not complete, remove the query parameter and resubmit the request.

Base.0.10.QueryNotSupportedOnResource


The query is not supported on the resource. For example, a start/count query is attempted on a resource that is not a collection.

Severity: Warning

Resolution: If the operation did not complete, remove the query parameters and resubmit the request.

Base.0.10.QueryParameterOutOfRange


The query parameter value is out of range for the resource. For example, a page is requested that is outside the valid page range.

Severity: Warning

Resolution: Specify a query parameter value that is within range. For example, a page that is within the valid range of pages.

Base.0.10.QueryParameterValueFormatError


The value type is correct, but the format is not supported or the size/length was exceeded.

Severity: Warning

Resolution: If the operation did not complete, correct the value for the query parameter in the request body and resubmit the request.

Base.0.10.QueryParameterValueTypeError


The query parameter contains an incorrect value type. For example, a number supplied for a query parameter that requires a string.

Severity: Warning

Resolution: If the operation did not complete, correct the value for the query parameter in the request body and resubmit the request.

Base.0.10.ResourceAlreadyExists


The create resource operation did not complete because the resource already exists.

Severity: Critical

Resolution: Do not attempt the create operation because the resource already exists.

Base.0.10.ResourceAtUriInUnknownFormat


The URI is valid, but the resource or image at that URI is in a format that is not supported by the service.

Severity: Critical

Resolution: Place a resource, image, or file that is supported by the service at the URI.

Base.0.10.ResourceAtUriUnauthorized


An attempt to access the resource, image, or file at the URI is unauthorized.

Severity: Critical

Resolution: Verify that the appropriate access is provided for the service to access the URI.

Base.0.10.ResourceCannotBeDeleted


A delete operation was attempted on a resource that cannot be deleted.

Severity: Critical

Resolution: Do not attempt to delete a resource that does not support the REST API DELETE operation.

Base.0.10.ResourceInUse


The request to change the resource was rejected because the resource was in use or in transition.

Severity: Warning

Resolution: If the operation did not complete, wait until the resource is free and resubmit the request.

Base.0.10.ResourceMissingAtURI


The operation expected an image or resource at the provided URI, but found none.

Severity: Critical

Resolution: Place a valid resource at the URI or correct the URI and resubmit the request.

Base.0.10.ServiceInUnknownState


The operation did not complete because the service is in an unknown state and cannot take incoming requests.

Severity: Critical

Resolution: If the operation did not complete, restart the service and resubmit the request.

Base.0.10.ServiceShuttingDown


The operation did not complete because the service is shutting down.

Severity: Critical

Resolution: If the operation did not complete, resubmit the request when the service is available.

Base.0.10.ServiceTemporarilyUnavailable


The service is temporarily unavailable.

Severity: Critical

Resolution: Wait for the indicated retry duration and retry the operation.

Base.0.10.SessionLimitExceeded


Session establishment has been requested, but the operation did not complete because the number of simultaneous sessions exceeded the maximum number allowed by the implementation.

Severity: Critical

Resolution: Before attempting to establish the session, reduce the number of sessions or increase the maximum number of simultaneous sessions allowed (if supported).

Base.0.10.SourceDoesNotSupportProtocol


While attempting to access, connect to, or transfer from another location, the other end of the connection did not support the specified protocol.

Severity: Critical

Resolution: Change protocols or URIs. 

Base.0.10.Success


The operation completed successfully.

Severity: OK

Resolution: None

Base.0.10.UnrecognizedRequestBody


The service detected a request body with malformed JSON.

Severity: Warning

Resolution: If the operation did not complete, correct the request body and resubmit the request.

HpCommon.0.10.ArrayPropertyOutOfBound


The items in the array exceed the maximum number supported.

Severity: Warning

Resolution: Retry the operation using the correct number of items for the array.

HpCommon.0.10.ConditionalSuccess


A property value was successfully changed but the change may be reverted upon system reset.

Severity: Warning

Resolution: Check the "SettingsResult" messages after the system has reset for errors referring to the corresponding property.

HpCommon.0.10.InternalErrorWithParam


The operation was not successful due to an internal service error (shown), but the service is still operational.

Severity: Critical

Resolution: Retry the operation. If the problem persists, consider resetting the service.

HpCommon.0.10.InvalidConfigurationSpecified


The specified configuration is not valid.

Severity: Warning

Resolution: Correct the configuration, and then retry the operation.

HpCommon.0.10.PropertyValueExceedsMaxLength


The value for the property exceeds the maximum length.

Severity: Warning

Resolution: Correct the value for the property in the request body, and then retry the operation.

HpCommon.0.10.PropertyValueIncompatible


The value for the property is the correct type, but this value is incompatible with the current value of another property.

Severity: Warning

Resolution: Correct the value for the property in the request body, and then retry the operation.

HpCommon.0.10.PropertyValueOutOfRange


The value for the property is out of range.

Severity: Warning

Resolution: Correct the value for the property in the request body, and then retry the operation.

HpCommon.0.10.ResetInProgress


A device or service reset is in progress.

Severity: Warning

Resolution: Wait for device or service reset to complete, and then retry the operation.

HpCommon.0.10.ResetRequired


One or more properties were changed, but these changes will not take effect until the device or service is reset.

Severity: Warning

Resolution: To enable the changed properties, reset the device or service.

HpCommon.0.10.ResourceNotReadyRetry


The resource is present but is not ready to perform operations due to an internal condition such as initialization or reset.

Severity: Warning

Resolution: Retry the operation when the resource is ready.

HpCommon.0.10.SuccessFeedback


The operation completed successfully

Severity: OK

Resolution: None

HpCommon.0.10.TaskCreated


A task was created in response to the operation.

Severity: OK

Resolution: Perform an HTTP GET request on the supplied URI for task status.

HpCommon.0.10.UnsupportedHwConfiguration


A previously requested property value change was reverted because the current hardware configuration does not support it.

Severity: Warning

Resolution: Ensure that the system's hardware configuration supports the property value.

iLO.0.10.AHSDisabled


Modifying AHS properties is not possible with AHS disabled.

Severity: Warning

Resolution: Enable AHS, and then modify the AHS properties.

iLO.0.10.Accepted


Indicates that one or more properties were correctly changed, but may not be in effect yet.

Severity: OK

Resolution: None

iLO.0.10.ActionParameterValueNotInList


Indicates that the correct value type was supplied for the action parameter, but the value is not supported. (The value is not in the enumeration list.)

Severity: Warning

Resolution: Choose a value from the enumeration list and resubmit the request if the operation failed.

iLO.0.10.ArrayPropertyOutOfBound


The number of items in the array exceeds the maximum number supported.

Severity: Warning

Resolution: Retry the operation using the correct number of items for the array.

iLO.0.10.CannotRemoveLicense


Cannot remove iLO Standard/iLO Standard for BladeSystem license.

Severity: Warning

Resolution: None.

iLO.0.10.DemoLicenseKeyPreviouslyInstalled


A demo license was previously installed.

Severity: Warning

Resolution: None.

iLO.0.10.DeviceResetRequired


Indicates that one or more properties were correctly changed, but will not take effect until device is reset.

Severity: Warning

Resolution: Reset the device for the settings to take effect.

iLO.0.10.DiagsTestAlreadyRunning


A diagnostics self test is already running.

Severity: Warning

Resolution: Stop the running test and try again.

iLO.0.10.ESKMServersNotConfigured


Enterprise Secure Key Manager Servers are not configured.

Severity: OK

Resolution: None.

iLO.0.10.ETagTooLong


The supplied ETag is too long. The maximum supported ETag length is 63 bytes.

Severity: Warning

Resolution: Retry the operation using an ETag with a length of 63 bytes or less.

iLO.0.10.EmptyDNSName


DNS name is empty.

Severity: Warning

Resolution: Retry the request with a valid DNS name.

iLO.0.10.ErrorIntializingESKM


Failed to initialize ESKM.

Severity: Warning

Resolution: Check if Account Group, Local CA Certificate Name, Login Name and Password are correct and try again.

iLO.0.10.EventLogCleared


Event log cleared successfully.

Severity: OK

Resolution: None.

iLO.0.10.EventSubscriptionModified


The event subscription was modified successfully.

Severity: OK

Resolution: None.

iLO.0.10.EventSubscriptionRemoved


The event subscription was removed successfully.

Severity: OK

Resolution: None.

iLO.0.10.FirmwareFlashAlreadyInProgress


A firmware upgrade operation is already in progress.

Severity: Warning

Resolution: Wait for the current firmware flash to complete, and then retry the operation.

iLO.0.10.GeneratingCertificate


Generating the X509 Certificate.

Severity: OK

Resolution: None.

iLO.0.10.ICRUNotSupported


ICRU feature or function is not supported on the system.

Severity: Warning

Resolution: None.

iLO.0.10.IPv6ConfigurationError


The specified IPv6 configuration caused an error.

Severity: Warning

Resolution: Resolve the indicated error in the configuration data.

iLO.0.10.ImportCertificateFailed


Failed importing Certificate.

Severity: Warning

Resolution: Retry the operation with proper Certificate information.

iLO.0.10.ImportSSOParamError


Not a valid parameter.

Severity: Warning

Resolution: Retry the request with valid parameters.

iLO.0.10.ImportSSOUriError


Not a valid Uri to import SSO certificate.

Severity: Warning

Resolution: Retry the request with valid URI.

iLO.0.10.IndicatorLedInvalidStateChange


The request to change the state of the Indicator LED cannot be granted because the current state is either Blinking or is Unknown.

Severity: Warning

Resolution: Please wait until the server has completed its reserved state.

iLO.0.10.InternalErrorWithParam


The operation was not successful due to an internal service error (shown), but the service is still operational.

Severity: Critical

Resolution: Retry the operation. If the problem persists, consider resetting the service.

iLO.0.10.InvalidConfigurationSpecified


The specified configuration is not valid.

Severity: Warning

Resolution: Correct the configuration, and then retry the operation.

iLO.0.10.InvalidConfigurationSpecifiedForFederation


iLO Federation Management cannot be supported in the current configuration.

Severity: Warning

Resolution: Review the iLO network settings or Onboard Administrator settings and refer to the iLO User Guide.

iLO.0.10.InvalidEngineID


EngineID should be a hexadecimal number starting with 0x (for example, 0x0102030405abcdef). The string length should be an even number, greater than or equal to 6 characters (excluding the "0x"), and less than or equal to 32 characters.

Severity: Warning

Resolution: Retry the operation using an EngineID within the specified parameters.

iLO.0.10.InvalidIndex


The Index is not valid.

Severity: Warning

Resolution: Adhere to the indexes supported in the self links.

iLO.0.10.InvalidLicenseKey


The license key is not valid.

Severity: Warning

Resolution: Retry the operation using a valid license key.

iLO.0.10.InvalidOperationForSystemState


The operation was not successful due to the current power state (for example, attempting to turn the power off when it is already off).

Severity: Warning

Resolution: Verify that the system is in the correct power state, and then retry the operation.

iLO.0.10.InvalidPassphraseLength


The passphrase must contain 8 to 49 characters.

Severity: Warning

Resolution: Correct the passphrase, and then retry the operation.

iLO.0.10.InvalidPasswordLength


The password length is not valid.

Severity: Critical

Resolution: Retry the operation using a corrected password.

iLO.0.10.LicenseKeyNotSupported


The use of a license key is not supported on this system.

Severity: Warning

Resolution: None.

iLO.0.10.LicenseKeyRequired


An iLO license key is required to use this operation or feature.

Severity: Warning

Resolution: Install a license key (Advanced or Scale Out) to use this feature.

iLO.0.10.LoginAttemptDelayed


The login was not successful, so the service enforces a delay before another login is allowed.

Severity: Warning

Resolution: Wait for the delay time to expire, and then retry the login.

iLO.0.10.LoginAttemptDelayedSeconds


The login was not successful, so the service enforces a delay before another login is allowed.

Severity: Warning

Resolution: None.

iLO.0.10.MaxProviders


The maximum number of providers are already registered.

Severity: Warning

Resolution: None.

iLO.0.10.MaxVirtualMediaConnectionEstablished


No more Virtual Media connections are available, because the maximum number of connections are already established.

Severity: Warning

Resolution: Close an established Virtual Media connection, and then retry creating or opening another connection.

iLO.0.10.MembistVariablesNotSupported


Membist variables are not supported on the system.

Severity: Warning

Resolution: None.

iLO.0.10.NoSNMPAlertDestinationsConfigured


No SNMP alert destinations are configured.

Severity: Warning

Resolution: Disable SNMP pass-thru, modify the property, and then re-enable SNMP pass-thru.

iLO.0.10.NoSamples


No power history samples are available.

Severity: OK

Resolution: To accumulate power history samples, power on the server, and then wait at least 5 minutes.

iLO.0.10.NoSpaceforDNSName


No space to store DNS name.

Severity: Warning

Resolution: Make sure SSO database has enough space to store DNS name.

iLO.0.10.NoVirtualMediaConnectionAvailable


No Virtual Media connections exist to perform the operation.

Severity: Warning

Resolution: Create or open a Virtual Media connection, and then retry the operation.

iLO.0.10.NotSupportedOnNIC


This property is not supported by the indicated network port.

Severity: Warning

Resolution: Do not specify this property on the indicated network port.

iLO.0.10.NotValidIPAddrOrDNS


The value for the property is not a valid IPv4/v6 address or DNS name.

Severity: Warning

Resolution: Correct the IPv4/v6 address or DNS name, and then retry the operation.

iLO.0.10.NotValidIPAddress


The value for the property is not a valid IP address.

Severity: Warning

Resolution: Use a valid IP address.

iLO.0.10.NotValidSubnetMask


The value for the property is not a valid subnet mask.

Severity: Warning

Resolution: Use a valid subnet mask.

iLO.0.10.PowerCapOACntrld


The enclosure Onboard Administrator is currently managing the power cap.

Severity: Warning

Resolution: Use Onboard Administrator to Manage the PowerCap

iLO.0.10.PowerValueBadParam


The power cap value is not valid.

Severity: Warning

Resolution: Retry the operation using a corrected value.

iLO.0.10.PowerValueInvalidCalibrationData


The request to set the power cap failed. Invalid power cap calibration data. The Power Cap feature is currently unavailable.

Severity: Warning

Resolution: Restart the server to retrieve calibration data from initial POST.

iLO.0.10.PowerValueNotOptimal


Power caps set for less than 50% of the difference between maximum and minimum power may become unreachable due to changes in the server. Power caps set for less than 20% are not recommended.

Severity: Warning

Resolution: Please provide an optimal value in integer considering the power cap range.

iLO.0.10.PowerValueUnAvailable


Advanced power capping is not currently available due to the system configuration or state.

Severity: Warning

Resolution: Change the system configuration or wait for the system to become fully initialized, and then retry the operation.

iLO.0.10.PowerValueUnSupported


Advanced power capping is not supported on this system.

Severity: Warning

Resolution: None.

iLO.0.10.PrimaryESKMServerAccessible


Only the primary ESKM server is accessible.

Severity: OK

Resolution: None.

iLO.0.10.PrimarySecondaryAddressesResolveToSameServer


Primary and secondary ESKM server addresses resolve to the same server.

Severity: OK

Resolution: None.

iLO.0.10.PrimarySecondaryESKMServersAccessible


Both primary and secondary ESKM servers are accessible.

Severity: OK

Resolution: None.

iLO.0.10.PropertyValueBadParam


The property value is not valid.

Severity: Warning

Resolution: Retry the operation using a corrected value.

iLO.0.10.PropertyValueExceedsMaxLength


The value for the property exceeds the maximum length.

Severity: Warning

Resolution: Correct the value for the property in the request body, and then retry the operation.

iLO.0.10.PropertyValueIncompatible


The value for the property is the correct type, but this value is incompatible with the current value of another property.

Severity: Warning

Resolution: Correct the value for the property in the request body, and then retry the operation.

iLO.0.10.PropertyValueOutOfRange


The value for the property is out of range.

Severity: Warning

Resolution: Correct the value for the property in the request body, and then retry the operation.

iLO.0.10.PropertyValueRequired


Indicates that a property was required but not specified.

Severity: Warning

Resolution: Include the required property in the request body and then retry the operation.

iLO.0.10.RepairNotSupported


IML event with this severity is not supported to be repaired. IML events with Critical or Warning severities can marked as repaired.

Severity: Warning

Resolution: Please do not try to repair IML events with severity other than Critical or Warning.

iLO.0.10.RequiredPropertyMissing


Indicates that a required property is not specified.

Severity: Warning

Resolution: Include the required property in the request body and then retry the operation.

iLO.0.10.ResetInProgress


An iLO reset is in progress.

Severity: Warning

Resolution: Wait for iLO reset to complete, and then retry the operation.

iLO.0.10.ResetRequired


One or more properties were changed, but these changes will not take effect until the iLO is reset.

Severity: Warning

Resolution: To enable the changed properties, reset the iLO.

iLO.0.10.ResourceBeingFlashed


The change to the requested resource failed because the resource is being flashed.

Severity: Warning

Resolution: Retry the operation when the firmware upgrade has completed.

iLO.0.10.ResourceInUseWithDetail


The change could not be made because the resource was in use or in a transitioning state.

Severity: Warning

Resolution: Retry the request.

iLO.0.10.ResourceTemporarilyUnavailable


The resource is temporarily unavailable because the firmware is being flashed.

Severity: Warning

Resolution: Retry the operation when the firmware upgrade has completed.

iLO.0.10.SMBIOSRecordNotFound


The SMBIOS record type is not found or is not supported on the system.

Severity: Warning

Resolution: Reset the system to update the SMBIOS records. If the problem persists then the SMBIOS record type is not supported.

iLO.0.10.SNMPAgentlessEnabled


Modifying SNMP properties is not possible while SNMP is configured in Agentless mode.

Severity: Warning

Resolution: Disable Agentless mode, modify the properties, and then re-enable Agentless mode.

iLO.0.10.SNMPAlertDisabled


The operation could not be completed because SNMP alerts are disabled.

Severity: Warning

Resolution: Enable SNMP alerts and retry the operation.

iLO.0.10.SNMPDisabled


Modifying SNMP properties is not possible with SNMP disabled.

Severity: Warning

Resolution: Enable SNMP, and then modify the SNMP properties.

iLO.0.10.SNMPPassthruEnabled


Modifying SNMP properties is not possible while SNMP is configured in pass-thru mode.

Severity: Warning

Resolution: Configure SNMP 'Agentless' mode, modify the property, and then re-configure SNMP for 'Passthru' mode.

iLO.0.10.SNMPTestAlertFailed


The SNMP Test Alert did not send successfully.

Severity: Warning

Resolution: Verify the test alert content and retry.

iLO.0.10.SSOCertficateEmpty


SSO Certificate is Empty.

Severity: Warning

Resolution: None.

iLO.0.10.SSOCertificateReadError


SSO Certificate Read Error.

Severity: Warning

Resolution: Retry the request with valid SSO certificate.

iLO.0.10.SSONoSpaceError


No space to store SSO certificate.

Severity: Warning

Resolution: Make sure SSO database has enough space to store SSO certificate.

iLO.0.10.SSORecordNotFound


SSO Record Not Found.

Severity: Warning

Resolution: None.

iLO.0.10.SecondaryESKMServerAccessible


Only the secondary ESKM server is accessible.

Severity: OK

Resolution: None.

iLO.0.10.SuccessFeedback


The operation completed successfully.

Severity: OK

Resolution: None

iLO.0.10.SyslogFeatureDisabled


Remote Syslog feature is disabled.

Severity: Warning

Resolution: Enable remote syslog feature to send test syslog message.

iLO.0.10.SystemResetRequired


The system properties were correctly changed, but will not take effect until the system is reset.

Severity: Warning

Resolution: Reset system for the settings to take effect.

iLO.0.10.TokenRequired


Proper 'X-HPRESTFULAPI-AuthToken' authorization token not provided.

Severity: Critical

Resolution: Create proper 'X-HPRESTFULAPI-AuthToken' authorization token. Send token in using the proper HTTP header.

iLO.0.10.UnableModifyRights


Unable to modify user rights.

Severity: Warning

Resolution: None.

iLO.0.10.UnableToModifyDueToMissingComponent


The value for the property cannot be changed because a related hardware component is not installed.

Severity: Warning

Resolution: Install the hardware component and retry the operation.

iLO.0.10.UnableToModifyDuringSystemPOST


The value for the property cannot be changed while the computer system BIOS is in POST.

Severity: Warning

Resolution: After the computer system is either fully booted or powered off, retry the operation.

iLO.0.10.UnauthorizedLoginAttempt


The login was not successful, because the supplied credentials could not be authorized.

Severity: Warning

Resolution: Log in with authorized user name and password credentials.

iLO.0.10.UnsupportedOperation


This operation is not supported by RIS for the current system.

Severity: Warning

Resolution: None.

iLO.0.10.UnsupportedOperationInLegacyBootMode


This operation is not supported when the system Boot Mode is set to Legacy BIOS.

Severity: Warning

Resolution: Change the Boot Mode to UEFI and retry the operation.

iLO.0.10.UnsupportedOperationInSystemBIOS


This operation is not supported by the current version of the system BIOS.

Severity: Warning

Resolution: None.

iLO.0.10.UserAlreadyExist


The user or login user name already exists.

Severity: Warning

Resolution: Try a different user or login user name.

iLO.0.10.UserNameAlreadyExists


Duplicate SNMPv3 User.

Severity: Warning

Resolution: Enter a different name and try again.

iLOEvents.0.9.CorrectableOrUncorrectableMemoryErrors


Correctable or uncorrectable Memory Errors Detected. Correctable errors have been corrected, but the memory module should be replaced. Value 0 for CPU means memory is not Processor based.

Severity: Warning

Resolution: Replace the failing memory module.

iLOEvents.0.9.DeviceDiscoveryStatus


The server device discovery status has changed.

Severity: OK

Resolution: None.

iLOEvents.0.9.FanDegraded


The fault tolerant fan condition has been set to degraded for the specified chassis and fan.

Severity: Critical

Resolution: Replace the failing fan.

iLOEvents.0.9.FanFailed


The fault tolerant fan condition has been set to failed for the specified chassis and fan.

Severity: Critical

Resolution: Replace the failed fan.

iLOEvents.0.9.FanInserted


A fault tolerant fan has been inserted into the specified chassis and fan location.

Severity: OK

Resolution: None.

iLOEvents.0.9.FanRedundancyLost


The fault tolerant fans have lost redundancy for the specified chassis.

Severity: Warning

Resolution: Check the system fans for a failure.

iLOEvents.0.9.FanRedundancyRestored


The fault tolerant fans have returned to a redundant state for the specified chassis.

Severity: OK

Resolution: None.

iLOEvents.0.9.FanRemoved


A fault tolerant fan has been removed from the specified chassis and fan location.

Severity: Warning

Resolution: None.

iLOEvents.0.9.FirmwareFlashStatusChanged


The firmware flash status has changed

Severity: OK

Resolution: None.

iLOEvents.0.9.ILOToInsightRemoteSupportCommunicationFailure


iLO to Insight Remote Support or Insight Online communication failed.

Severity: Warning

Resolution: Please check the connectivity to Insight Remote Support or Insight Online Host.

iLOEvents.0.9.IndicatorLEDStateChanged


The state of the indicator LED has changed

Severity: OK

Resolution: None.

iLOEvents.0.9.MirroredMemoryEngaged


Advanced Memory Protection Mirrored Memory Engaged. The Advanced Memory Protection subsystem has detected a memory fault. Mirrored Memory has been activated. 

Severity: Warning

Resolution: Replace the faulty memory.

iLOEvents.0.9.POSTErrorsOccurred


One or more POST errors occurred. Power On Self-Test (POST) errors occur during the server restart process. Details of the POST error messages can be found in Integrated Management Log 

Severity: Warning

Resolution: Refer to the Integrated Management Log for details on the Power on self-test error.

iLOEvents.0.9.PowerRedundancyLost


The fault tolerant power supplies have lost redundancy for the specified chassis.

Severity: Warning

Resolution: Check the system power supplies for a failure.

iLOEvents.0.9.PowerRedundancyRestored


The fault tolerant power supplies have returned to a redundant state for the specified chassis.

Severity: OK

Resolution: None.

iLOEvents.0.9.PowerSupplyACPowerLoss


Power supply AC power loss for the specified chassis and bay location.

Severity: Critical

Resolution: Check the power source for the specified power supply.

iLOEvents.0.9.PowerSupplyDegraded


The fault tolerant power supply condition has been set to degraded for the specified chassis and bay location.

Severity: Critical

Resolution: Replace the failing power supply.

iLOEvents.0.9.PowerSupplyFailed


The fault tolerant power supply condition has been set to failed for the specified chassis and bay location.

Severity: Critical

Resolution: Replace the failed power supply.

iLOEvents.0.9.PowerSupplyInserted


A fault tolerant power supply has been inserted into the specified chassis and bay location.

Severity: OK

Resolution: None.

iLOEvents.0.9.PowerSupplyOK


The fault tolerant power supply condition has been set back to the OK state for the specified chassis and bay location.

Severity: OK

Resolution: None.

iLOEvents.0.9.PowerSupplyRemoved


A fault tolerant power supply has been removed from the specified chassis and bay location.

Severity: Warning

Resolution: None.

iLOEvents.0.9.ResourceAdded


Resource added.

Severity: OK

Resolution: None.

iLOEvents.0.9.ResourceRemoved


Resource removed.

Severity: OK

Resolution: None.

iLOEvents.0.9.ResourceStatusChanged


Resource status changed.

Severity: OK

Resolution: None.

iLOEvents.0.9.ResourceUpdated


Resource updated.

Severity: OK

Resolution: None.

iLOEvents.0.9.SNMPAuthenticationFailure


An unauthorized user attempted to access the iLO via SNMP

Severity: OK

Resolution: None.

iLOEvents.0.9.SecurityOverrideDisengaged


Security override disengaged. iLO firmware has detected the security override jumper has been toggled to the disengaged position.

Severity: OK

Resolution: None.

iLOEvents.0.9.SecurityOverrideEngaged


Security override engaged. iLO firmware has detected the security override jumper has been toggled to the engaged position.

Severity: OK

Resolution: None.

iLOEvents.0.9.ServerHardwareSignatureChanged


The server hardware signature has changed. This can be caused by addition or removal of Mezziane cards or relocation of the server.

Severity: OK

Resolution: None.

iLOEvents.0.9.ServerOperational


The server is operational again. The server has previously been shutdown due to a thermal anomaly on the server and has just become operational again.

Severity: Warning

Resolution: None.

iLOEvents.0.9.ServerPostComplete


The server has reached Power On Self Test complete.

Severity: OK

Resolution: None.

iLOEvents.0.9.ServerPowerOnFailure


A request was made to power on the server, however the server could not be powered on due to a failure condition.

Severity: Critical

Resolution: None.

iLOEvents.0.9.ServerPoweredOff


The server has been powered off.

Severity: OK

Resolution: None.

iLOEvents.0.9.ServerPoweredOn


The server has been powered on.

Severity: OK

Resolution: None.

iLOEvents.0.9.ServerResetDetected


Server Reset Detected. iLO firmware has detected a server reset.

Severity: Critical

Resolution: None.

iLOEvents.0.9.SystemBatteryFailed


The system battery condition has been set to failed for the specified chassis and index location.

Severity: Warning

Resolution: Replace the failed battery.

iLOEvents.0.9.SystemBatteryRemoved


The system battery condition has removed for the specified chassis and index location.

Severity: Warning

Resolution: None.

iLOEvents.0.9.ThermalStatusDegradedSysContinue


The temperature status has been set to degraded in the specified chassis and location. The server's temperature is outside of the normal operating range.

Severity: Critical

Resolution: Check the system for hardware failures and verify the environment is properly cooled.

iLOEvents.0.9.ThermalStatusDegradedSysShutdown


The temperature status has been set to degraded in the specified chassis and location. The server's temperature is outside of the normal operating range.

Severity: Critical

Resolution: Check the system for hardware failures and verify the environment is properly cooled.

iLOEvents.0.9.ThermalStatusOK


The temperature status has been set to ok in the specified chassis and location. The server's temperature has returned to the normal operating range.

Severity: OK

Resolution: None.

iLOEvents.0.9.UnauthorizedLoginAttempts


iLO firmware has detected multiple unauthorized login attempts.

Severity: OK

Resolution: Check the iLO log for more information on the login failure.

iLOEvents.0.9.iLOReset


iLO reset pending

Severity: OK

Resolution: None.
