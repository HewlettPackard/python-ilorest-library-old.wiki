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
* [Examples using the HP RESTful API for iLO][Examples using the HP RESTful API for iLO]
* [][]
* [][]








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
[]: 
[]: 
[]: 
