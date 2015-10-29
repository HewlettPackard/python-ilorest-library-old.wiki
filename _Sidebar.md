**Home**


<a href="http://hp.com/go/restfulapi">About HP ProLiant REST API</a><br />
<a href="http://hp.com/go/restfulapi">About the Python-Proliant-SDK Project</a><br />
<a href="http://h17007.www1.hpe.com/us/en/enterprise/servers/solutions/info-library/index.aspx?cat=hp_restful_interface&subcat=restful_interface_tool#.VieXyE2FOM8">Detailed Technical Documentation on Python-Proliant-SDK
</a>

**Getting Started**

* [Introduction][introduction]
* [Redfish 1.0 Conformance][redfish 1.0 Conformance]
* [Learning about REST APIs Architected using HATEOAS][learning about REST APIs Architected using HATEOAS]
  * [Key Benefits of the HP RESTful API][key Benefits of the HP RESTful API]
  * [Resource Operations][resource Operations]
  * [Return codes][Return codes]
* [Get Started using the HP RESTful API][Get Started using the HP RESTful API]
  * [HP RESTful Interface Tool and Python Examples][hP RESTful Interface Tool and Python Examples]
  * [Perform your First REST API Operation][perform your First REST API Operation]
  * [Using CURL][using CURL]
  * [HTTP response headers][hTTP response headers]
  * [Root JSON object][root JSON object]
    * [Type and Resource Version][type and Resource Version]
    * [HP OneView Information][hP OneView Information]
    * [Links][links]
    * [Navigating the Data Model][navigating the Data Model]
    * [Fixed Entry Point URIs in the Data Model][fixed Entry Point URIs in the Data Model]
  * [Systems][systems]
    * [Chassis][chassis]
    * [Managers][managers]
  * [Basic Authentication][basic Authentication]
  * [A Look at ExtendedError/ExtendedInfo Responses][a Look at ExtendedError/ExtendedInfo Responses]
  * [Session Management][session Management]
  * [Logging In and Out][logging In and Out]
  * [Navigating the Data Model][navigating the Data Model]
  * [Collections][collections]
    * [Example collection][example collection]
  * [Computer System][computer System]
  * [Chassis][chassis]
    * [Manager][manager]
    * [Schemas][schemas]
    * [Finding Message Registries and Schema][finding Message Registries and Schema]
    * [Offline .zip File in HP Service Pack for ProLiant][offline .zip File in HP Service Pack for ProLiant]
    * [Handling Schema Version: Forward and Backward Compatibility][Handling Schema Version: Forward and Backward Compatibility]
* [Examples using the HP RESTful API for iLO][examples using the HP RESTful API for iLO]
  * [Accessing the HP RESTful API for iLO Using Python][accessing the HP RESTful API for iLO Using Python]
  * [BIOS][bIOS]
  * [About BIOS][about BIOS]
    * [Changing Settings and Understanding SettingsResults][changing Settings and Understanding SettingsResults]
  * [Reading BIOS Defaults][reading BIOS Defaults]
    * [Attribute Registry][attribute Registry]
    * [Updating the Administrator BIOS Password Example][updating the Administrator BIOS Password Example]
    * [Update the BIOS settings example][update the BIOS settings example]
      * [Prerequisites][prerequisites]
    * [Enable BIOS UEFI Secure Boot Example][enable BIOS UEFI Secure Boot Example]
      * [Prerequisites][prerequisites]
  * [Revert BIOS UEFI Settings to Default Example][revert BIOS UEFI Settings to Default Example]
      * [Prerequisites][prerequisites]
  * [Configure the iSCSI Software Initiator Example][configure the iSCSI Software Initiator Example]
  * [Boot Settings][boot Settings]
    * [UEFI boot structured name string][uEFI boot structured name string]
    * [Change UEFI Boot Order Example][change UEFI Boot Order Example]
      * [Prerequisites][Prerequisites]
   * [BIOS Administrator Password Considerations][bIOS Administrator Password Considerations]
   * [Reset all BIOS and boot order settings to factory defaults][reset all BIOS and boot order settings to factory defaults]
  * [Power][power]
    * [Reset a server example][reset a server example]
      * [Prerequisites][prerequisites]
* [Error messages and registries in the HP RESTful API for iLO][error messages and registries in the HP RESTful API for iLO]
* [Creating clients and avoiding incorrect assumptions][creating clients and avoiding incorrect assumptions]
  * [API Architecture][aPI Architecture]
  * [Traversing the data model to find URIs][traversing the data model to find URIs]
  * [On HTTP POST to Create new Resources][on HTTP POST to Create new Resources]
  * [HTTP Redirect][hTTP Redirect]
  * [FUTURE: Asynchronous tasks][fUTURE: Asynchronous tasks]
  * [Schema vs. Implementation][schema vs. Implementation]
* [Additional client information][additional client information]
* [RESTful Events and the Event Service][RESTful Events and the Event Service]
  * [Subscribing for Events][subscribing for Events]
* [Troubleshooting][troubleshooting]
  * [Resetting the HP RESTful API][resetting the HP RESTful API]
* [HP RESTful API functionality for Gen9 servers][hP RESTful API functionality for Gen9 servers]
* [Support and other resources][support and other resources]
  * [Information to collect before you contact HP][information to collect before you contact HP]
  * [How to contact HP][how to contact HP]
  * [Software Technical Support and Update Service][software Technical Support and Update Service]
  * [How to use Software Technical Support and Update Service][how to use Software Technical Support and Update Service]
  * [HP Support Center][hP Support Center]
  * [HP Authorized Resellers][hP Authorized Resellers]
  * [Related information][related information]
    * [Documents][documents]
    * [Websites][websites]
* [Documentation feedback][documentation feedback]

**HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance**

* [Prerequisites and Audience][prerequisites and Audience]
* [First Things][first Things]
* [Key Benefits of the HP RESTful API][key Benefits of the HP RESTful API]
* [Requirements for using the HP RESTful API][requirements for using the HP RESTful API]
* [Redfish 1.0][redfish 1.0]
* [How to Use This Document][how to Use This Document]
* [Resource Map][resource Map]

  **Data Model Type Reference**

* [ "AccountService" Resource Type][ "accountService" Resource Type]
* ["BaseNetworkAdapter" Resource Type]["baseNetworkAdapter" Resource Type]
* ["Chassis" Resource Type ]["chassis" Resource Type ]
* ["Collection" Resource Type ]["collection" Resource Type ]
* ["ComputerSystem" Resource Type ]["computerSystem" Resource Type ]
* ["EthernetNetworkInterface" Resource Type]["EthernetNetworkInterface" Resource Type]
* ["EventService" Resource Type ]["EventService" Resource Type ]
* ["ExtendedInfo" Resource Type]["ExtendedInfo" Resource Type]
* ["FwSwVersionInventory" Resource Type]["FwSwVersionInventory" Resource Type]
* ["HPPowerMeter" Resource Type]["HPPowerMeter" Resource Type]
* ["HpBaseConfigs" Resource Type ]["HpBaseConfigs" Resource Type ]
* ["HpBios" Resource Type ]["HpBios" Resource Type ]
* ["HpBios Attributes" Resource Type]["HpBios Attributes" Resource Type]
* ["HpBiosMapping" Resource Type]["HpBiosMapping" Resource Type]
* ["HpESKM" Resource Type]["HpESKM" Resource Type]
* ["HpHttpsCert" Resource Type ]["HpHttpsCert" Resource Type ]
* ["HpMemory" Resource Type ]["HpMemory" Resource Type ]
* ["HpSecureBoot" Resource Type ]["HpSecureBoot" Resource Type ]
* ["HpSecurityService" Resource Type]["HpSecurityService" Resource Type]
* ["HpServerBootSettings" Resource Type]["HpServerBootSettings" Resource Type]
* ["HpServerPCISlot" Resource Type ]["HpServerPCISlot" Resource Type ]
* ["HpServerPciDevice" Resource Type]["HpServerPciDevice" Resource Type]
* ["HpSmartStorage" Resource Type ]["HpSmartStorage" Resource Type ]
* ["HpSmartStorageArrayController" Resource Type ]["HpSmartStorageArrayController" Resource Type ]
* ["HpSmartStorageDiskDrive" Resource Type]["HpSmartStorageDiskDrive" Resource Type]
* ["HpSmartStorageLogicalDrive" Resource Type]["HpSmartStorageLogicalDrive" Resource Type]
* ["HpSmartStorageStorageEnclosure" Resource Type ]["HpSmartStorageStorageEnclosure" Resource Type ]
* ["HpiLOActiveHealthSystem" Resource Type]["HpiLOActiveHealthSystem" Resource Type]
* ["HpiLODateTime" Resource Type ]["HpiLODateTime" Resource Type ]
* ["HpiLOEmbeddedMedia" Resource Type ]["HpiLOEmbeddedMedia" Resource Type ]
* ["HpiLOFederationGroup" Resource Type ]["HpiLOFederationGroup" Resource Type ]
* ["HpiLOFederationPeers" Resource Type ]["HpiLOFederationPeers" Resource Type ]
* ["HpiLOFirmwareUpdate" Resource Type ]["HpiLOFirmwareUpdate" Resource Type ]
* ["HpiLOLicense" Resource Type ]["HpiLOLicense" Resource Type ]
* ["HpiLOResourceDirectory" Resource Type ]["HpiLOResourceDirectory" Resource Type ]
* ["HpiLOSSO" Resource Type ]["HpiLOSSO" Resource Type ]
* ["HpiSCSISoftwareInitiator" Resource Type ]["HpiSCSISoftwareInitiator" Resource Type ]
* ["LogEntry" Resource Type ]["LogEntry" Resource Type ]
* ["LogService" Resource Type]["LogService" Resource Type]
* ["Manager" Resource Type ]["Manager" Resource Type ]
* ["ManagerNetworkService" Resource Type ]["ManagerNetworkService" Resource Type ]
* ["PowerMetrics" Resource Type ]["PowerMetrics" Resource Type ]
* ["ServiceRoot" Resource Type ]["ServiceRoot" Resource Type ]
* ["Session" Resource Type]["Session" Resource Type]
* ["SessionService" Resource Type ]["SessionService" Resource Type ]
* ["SnmpService" Resource Type ]["SnmpService" Resource Type ]
* ["ThermalMetrics" Resource Type]["ThermalMetrics" Resource Type]
* ["VirtualMedia" Resource Type ]["VirtualMedia" Resource Type ]

**Message Reference**

* [Message Reference][Message Reference]
















[Introduction]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#introduction
[Redfish 1.0 Conformance]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#2-redfish-10-conformance
[Learning about REST APIs Architected using HATEOAS]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#3-learning-about-rest-apis-architected-using-hateoas
[Resource Operations]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#resource-operations
[Key Benefits of the HP RESTful API]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#key-benefits-of-the-hp-restful-api
[Return codes]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#return-codes
[Get Started using the HP RESTful API]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#hp-restful-interface-tool-and-python-examples
[HP RESTful Interface Tool and Python Examples]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#hp-restful-interface-tool-and-python-examples
[Perform your First REST API Operation]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#perform-your-first-rest-api-operation
[Using CURL]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#using-curl
[HTTP response headers]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#http-response-headers
[Root JSON object]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#root-json-object
[Type and Resource Version]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#type-and-resource-version
[HP OneView Information]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#hp-oneview-information
[Links]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#links
[Navigating the Data Model]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#navigating-the-data-model
[Fixed Entry Point URIs in the Data Model]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#fixed-entry-point-uris-in-the-data-model
[Systems]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#systems
[Chassis]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#chassis
[Managers]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#managers
[Basic Authentication]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#basic-authentication
[A Look at ExtendedError/ExtendedInfo Responses]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#a-look-at-extendederrorextendedinfo-responses
[Session Management]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#session-management
[Logging In and Out]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#logging-in-and-out
[Navigating the Data Model]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#navigating-the-data-model-1
[Collections]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#collections
[Example collection]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#example-collection
[Computer System]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#computer-system
[Chassis]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#chassis-1
[Manager]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#manager
[Schemas]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#schemas
[Finding Message Registries and Schema]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#finding-message-registries-and-schema
[Offline .zip File in HP Service Pack for ProLiant]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#offline-zip-file-in-hp-service-pack-for-proliant
[Handling Schema Version: Forward and Backward Compatibility]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#handling-schema-version-forward-and-backward-compatibility
[Examples using the HP RESTful API for iLO]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#examples-using-the-hp-restful-api-for-ilo
[Accessing the HP RESTful API for iLO Using Python]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#accessing-the-hp-restful-api-for-ilo-using-python
[BIOS]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#bios
[About BIOS]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#about-bios
[Changing Settings and Understanding SettingsResults]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#changing-settings-and-understanding-settingsresults
[Reading BIOS Defaults]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#reading-bios-defaults
[Attribute Registry]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#attribute-registry
[Updating the Administrator BIOS Password Example]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#updating-the-administrator-bios-password-example
[Update the BIOS settings example]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#update-the-bios-settings-example
[Prerequisites]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#prerequisites
[Enable BIOS UEFI Secure Boot Example]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#enable-bios-uefi-secure-boot-example
[Prerequisites]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#prerequisites-1
[Revert BIOS UEFI Settings to Default Example]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#revert-bios-uefi-settings-to-default-example
[Prerequisites]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#prerequisites-2
[Configure the iSCSI Software Initiator Example]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#configure-the-iscsi-software-initiator-example
[Boot Settings]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#boot-settings
[UEFI boot structured name string]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#uefi-boot-structured-name-string
[Change UEFI Boot Order Example]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#change-uefi-boot-order-example
[BIOS Administrator Password Considerations]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#bios-administrator-password-considerations
[Reset all BIOS and boot order settings to factory defaults]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#reset-all-bios-and-boot-order-settings-to-factory-defaults
[Power]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#power
[Reset a server example]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#reset-a-server-example
[Prerequisites]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#prerequisites-4
[Error messages and registries in the HP RESTful API for iLO]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#error-messages-and-registries-in-the-hp-restful-api-for-ilo
[Creating clients and avoiding incorrect assumptions]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#creating-clients-and-avoiding-incorrect-assumptions
[API Architecture]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#api-architecture
[Traversing the data model to find URIs]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#traversing-the-data-model-to-find-uris
[On HTTP POST to Create new Resources]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#on-http-post-to-create-new-resources
[HTTP Redirect]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#on-http-post-to-create-new-resources
[FUTURE: Asynchronous tasks]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#future-asynchronous-tasks
[Schema vs. Implementation]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#schema-vs-implementation
[Additional client information]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#additional-client-information
[RESTful Events and the Event Service]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#restful-events-and-the-event-service
[Subscribing for Events]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#subscribing-for-events
[Troubleshooting]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#troubleshooting[]: 
[Resetting the HP RESTful API]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#resetting-the-hp-restful-api
[HP RESTful API functionality for Gen9 servers]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#hp-restful-api-functionality-for-gen9-servers
[Support and other resources]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#support-and-other-resources
[Information to collect before you contact HP]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#information-to-collect-before-you-contact-hp
[How to contact HP]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#how-to-contact-hp
[Software Technical Support and Update Service]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#software-technical-support-and-update-service
[How to use Software Technical Support and Update Service]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#how-to-use-software-technical-support-and-update-service
[HP Support Center]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#hp-support-center
[HP Authorized Resellers]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#hp-authorized-resellers
[Related information]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#related-information
[Documents]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#documents
[Websites]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#websites
[Documentation feedback]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#documentation-feedback
[Prerequisites and Audience]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#prerequisites-and-audience
[First Things]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#first-things
[Key Benefits of the HP RESTful API]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#key-benefits-of-the-hp-restful-api
[Requirements for using the HP RESTful API]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#requirements-for-using-the-hp-restful-api
[Redfish 1.0]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#redfish-10
[How to Use This Document]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#how-to-use-this-document
[Resource Map]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map
[ "AccountService" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(AccountServiceType)#accountservice-resource-type
[https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(BaseNetworkAdapter-Resource-Type)#basenetworkadapter-resource-type]: 
["BaseNetworkAdapter" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(BaseNetworkAdapter-Resource-Type)#basenetworkadapter-resource-type
["Chassis" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Chassis-Resource-Type)#chassis-resource-type
["Collection" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Collection-Resource-Type)#collection-resource-type
["ComputerSystem" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ComputerSystem-Resource-Type)#computersystem-resource-type
["EthernetNetworkInterface" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EthernetNetworkInterface-Resource-Type)#ethernetnetworkinterface-resource-type
["EventService" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(EventService-Resource-Type)#eventservice-resource-type
["ExtendedInfo" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ExtendedInfo-Resource-Type)#extendedinfo-resource-type
["FwSwVersionInventory" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(FwSwVersionInventory-Resource-Type)#fwswversioninventory-resource-type
["HPPowerMeter" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type
["HpBaseConfigs" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBaseConfigs-Resource-Type)#hpbaseconfigs-resource-type
["HpBios" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Resource-Type)#hpbios-resource-type
["HpBios Attributes" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBios-Attributes-Resource-Type)#hpbios-attributes-resource-type
["HpBiosMapping" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpBiosMappin-Resource-Type)#hpbiosmapping-resource-type
["HpESKM" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpESKM-Resource-Type)#hpeskm-resource-type
["HpHttpsCert" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpHttpsCert-Resource-Type)#hphttpscert-resource-type
["HpMemory" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpMemory-Resource-Type)#hpmemory-resource-type
["HpSecureBoot" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSecureBoot-Resource-Type)#hpsecureboot-resource-type
["HpSecurityService" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSecurityService-Resource-Type)#hpsecurityservice-resource-type
["HpServerBootSettings" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerBootSettings-Resource-Type)#hpserverbootsettings-resource-type
["HpServerPCISlot" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerPCISlot-Resource-Type)#hpserverpcislot-resource-type
["HpServerPciDevice" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpServerPciDevice-Resource-Type)#hpserverpcidevice-resource-type
["HpSmartStorage" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorage-Resource-Type)#hpsmartstorage-resource-type
["HpSmartStorageArrayController" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageArrayController-Resource-Type)#hpsmartstoragearraycontroller-resource-type
["HpSmartStorageDiskDrive" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageDiskDrive-Resource-Type)#hpsmartstoragediskdrive-resource-type
["HpSmartStorageLogicalDrive" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageLogicDrive-Resource-Type)#hpsmartstoragelogicaldrive-resource-type
["HpSmartStorageStorageEnclosure" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpSmartStorageStorageEnclosure-Resource-Type)#hpsmartstoragestorageenclosure-resource-type
["HpiLOActiveHealthSystem" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------
["HpiLODateTime" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLODateTime-Resource-Type)#hpilodatetime-resource-type
["HpiLOEmbeddedMedia" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOEmbeddedMedia-Resource-Type)#hpiloembeddedmedia-resource-type
["HpiLOFederationGroup" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFederationGroup-Resource-Type)#hpilofederationgroup-resource-type[]: 
["HpiLOFederationPeers" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFederationGroup-Resource-Type)#hpilofederationpeers-resource-type[]: 
["HpiLOFirmwareUpdate" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOFirmwareUpdate-Resource-Type)#hpilofirmwareupdate-resource-type
["HpiLOLicense" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOLicense-Resource-Type)#hpilolicense-resource-type
["HpiLOResourceDirectory" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOResourceDirectory-Resource-Type)#hpiloresourcedirectory-resource-type
["HpiLOSSO" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOSSO-Resource-Type)#hpilosso-resource-type
["HpiSCSISoftwareInitiator" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiSCSISoftwareInitiator-Resource-Type)#hpiscsisoftwareinitiator-resource-type
["LogEntry" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogEntry-Resource-Type)#logentry-resource-type
["LogService" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(LogService-Resource-Type)#logservice-resource-type
["Manager" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Manager-Resource-Type)#manager-resource-type
["ManagerNetworkService" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ManagerNetworkService-Resource-Type)#managernetworkservice-resource-type
["PowerMetrics" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(PowerMetrics-Resource-Type)#powermetrics-resource-type
["ServiceRoot" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ServiceRoot-Resource-Type)#serviceroot-resource-type
["Session" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(Session-Resource-Type)#session-resource-type
["SessionService" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(SessionService-Resource-Type)#sessionservice-resource-type
["SnmpService" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(SnmpServic-Resource-Type)#snmpservice-resource-type
["ThermalMetrics" Resource Type]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(ThermalMetrics-Resource-Type)#thermalmetrics-resource-type
["VirtualMedia" Resource Type ]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(VirtualMedia-Resource-Type)#virtualmedia-resource-type
[Message Reference]: https://github.com/HewlettPackard/python-proliant-sdk/wiki/Message-Reference#message-reference