# Managing HP Servers Using the HP RESTful API for ILO

# Contents
* [Introduction][introduction]
* [Redfish 1.0][redfish 1.0]
* [Learning about REST APIs architected using HATEOAS][Learning about REST APIs architected using HATEOAS]
* [Key benefits of the HP RESTful API][Key benefits of the HP RESTful API]
* [Resource Operations][Resource Operations]
* [Return codes][Return codes]
* [HP RESTful Interface Tool and Python Examples][HP RESTful Interface Tool and Python Examples]
* [Perform your first REST API operation][Perform your first REST API operation]
* [Using CURL][Using CURL]
* [HTTP response headers][HTTP response headers]
* [Root JSON object][Root JSON object]
* [Type and resource version][Type and resource version]
* [HP OneView Information][HP OneView Information]
* [Links][Links]
* [Navigating the data model][Navigating the data model]
* [Basic Authentication][Basic Authentication]
* [Session management][Session management]
* [Navigating the data model][Navigating the data model]
* [Collections][Collections]
* [Computer System][Computer System]
* [Chassis][Chassis]
* [Manager][Manager]
* [Schemas][Schemas]
* [Finding message registries and schema][Finding message registries and schema]
* [Offline .zip file in HP Service Pack for ProLiant][Offline .zip file in HP Service Pack for ProLiant]
* [5 Examples using the HP RESTful API for iLO][5 Examples using the HP RESTful API for iLO]
* [Accessing the HP RESTful API for iLO using Python][Accessing the HP RESTful API for iLO using Python]
* [BIOS][BIOS]
* [About BIOS][About BIOS]
* [Changing settings and understanding Settings Results][Changing settings and understanding Settings Results]
* [Reading BIOS Defaults][Reading BIOS Defaults]
* [Attribute registry][Attribute registry]
* [Update the BIOS Password Example][Update the BIOS Password Example]
* [Update the BIOS Settings Example][Update the BIOS Settings Example]
* [Enable BIOS UEFI Secure Boot example][Enable BIOS UEFI Secure Boot example]
* [Revert BIOS UEFI settings to default example][Revert BIOS UEFI settings to default example]
* [Configure the iSCSI Software Initiator example][Configure the iSCSI Software Initiator example]
* [Boot Settings][Boot Settings]
* [UEFI boot structured name string][UEFI boot structured name string]
* [Change UEFI boot order example][Change UEFI boot order example]
* [BIOS administrator password considerations][BIOS administrator password considerations]
* [Reset all BIOS and boot order settings to factory defaults][Reset all BIOS and boot order settings to factory defaults]
* [Power][Power]
* [Reset a Server Example][Reset a Server Example]
* [Error messages and registries in the HP RESTful API for iLO][Error messages and registries in the HP RESTful API for iLO]
* [Creating clients and avoiding incorrect assumptions][Creating clients and avoiding incorrect assumptions]
* [RESTful Events and the Event Service][RESTful Events and the Event Service]
* [Subscribing for Events][Subscribing for Events]
* [Troubleshooting][Troubleshooting]
* [Resetting the HP RESTful API][Resetting the HP RESTful API]
* [HP RESTful API functionality for Gen9 servers][HP RESTful API functionality for Gen9 servers]
* [Support and other resources][Support and other resources]
* [Information to collect before you contact HP][Information to collect before you contact HP]
* [How to contact HP][How to contact HP]
* [Software Technical Support and Update Service][Software Technical Support and Update Service]
* [How to use Software Technical Support and Update Service][How to use Software Technical Support and Update Service]
* [HP Support Center][HP Support Center]
* [HP authorized resellers][HP authorized resellers]
* [Related information][Related information]
* [Documentation feedback][Documentation feedback]


[introduction]: https://github.com/myproject/wiki/Home
[redfish 1.0]: https://github.com/myproject/wiki/Technical-documentation
[Learning about REST APIs architected using HATEOAS]: https://github.com/myproject/wiki/User-manual
[Key benefits of the HP RESTful API]: https://github.com/myproject/wiki/Home
[Resource Operations]: https://github.com/myproject/wiki/User-manual
[Return codes]: https://github.com/myproject/wiki/User-manual
[Get started using the HP RESTful API]: https://github.com/myproject/wiki/User-manual
[HP RESTful Interface Tool and Python Examples]: https://github.com/myproject/wiki/User-manual
[Perform your first REST API operation]: https://github.com/myproject/wiki/User-manual
[Using CURL]: https://github.com/myproject/wiki/User-manual
[HTTP response headers]: https://github.com/myproject/wiki/User-manual
[Root JSON object]: https://github.com/myproject/wiki/User-manual
[Type and resource version]: https://github.com/myproject/wiki/User-manual
[HP OneView Information]: https://github.com/myproject/wiki/User-manual
[Links]: https://github.com/myproject/wiki/Home
[Navigating the data model]: https://github.com/myproject/wiki/Home
[Basic Authentication]: https://github.com/myproject/wiki/Home
[Session management]: https://github.com/myproject/wiki/Home
[Navigating the data model]: https://github.com/myproject/wiki/Home
[Collections]: https://github.com/myproject/wiki/Home
[Computer System]: https://github.com/myproject/wiki/Home
[Chassis]: https://github.com/myproject/wiki/Home
[Manager]: https://github.com/myproject/wiki/Home
[Schemas]: https://github.com/myproject/wiki/Home
[Finding message registries and schema]: https://github.com/myproject/wiki/Home
[Offline .zip file in HP Service Pack for ProLiant]: https://github.com/myproject/wiki/Home
[Handling Schema Version: Forward and backward compatibilit]: https://github.com/myproject/wiki/Home
[5 Examples using the HP RESTful API for iLO]: https://github.com/myproject/wiki/Ho
[Accessing the HP RESTful API for iLO using Python]: https://github.com/myproject/wiki/Home
[BIOS]: https://github.com/myproject/wiki/Home
[About BIOS]: https://github.com/myproject/wiki/Home
[Changing settings and understanding Settings Results]: https://github.com/myproject/wiki/Home
[Reading BIOS Defaults]: https://github.com/myproject/wiki/Home
[Attribute registry]: https://github.com/myproject/wiki/Home
[Update the BIOS Passwords Example]: https://github.com/myproject/wiki/Home
[Update the BIOS Settings Example]: https://github.com/myproject/wiki/Home
[Enable BIOS UEFI Secure Boot example]: https://github.com/myproject/wiki/Home
[Revert BIOS UEFI settings to default example]: https://github.com/myproject/wiki/Home
[Configure the iSCSI Software Initiator example]: https://github.com/myproject/wiki/Home
[Boot Settings]: https://github.com/myproject/wiki/Home
[UEFI boot structured name string]: https://github.com/myproject/wiki/Home
[Change UEFI boot order example]: https://github.com/myproject/wiki/Home
[BIOS administrator password considerations]: https://github.com/myproject/wiki/Home
[Reset all BIOS and boot order settings to factory defaults]: https://github.com/myproject/wiki/Home
[Power]: https://github.com/myproject/wiki/Home
[Reset a Server Example]: https://github.com/myproject/wiki/Home
[Error messages and registries in the HP RESTful API for iLO]: https://github.com/myproject/wiki/Home
[Creating clients and avoiding incorrect assumptions]: https://github.com/myproject/wiki/Home
[RESTful Events and the Event Service]: https://github.com/myproject/wiki/Home
[Subscribing for Events]: https://github.com/myproject/wiki/Home
[Troubleshooting]: https://github.com/myproject/wiki/Home
[Resetting the HP RESTful API]: https://github.com/myproject/wiki/Home
[HP RESTful API functionality for Gen9 servers]: https://github.com/myproject/wiki/Home
[Support and other resources]: https://github.com/myproject/wiki/Home
[Information to collect before you contact HP]: https://github.com/myproject/wiki/Home
[How to contact HP]: https://github.com/myproject/wiki/Home
[Software Technical Support and Update Service]: https://github.com/myproject/wiki/Home
[How to use Software Technical Support and Update Service]: https://github.com/myproject/wiki/Home
[HP Support Center]: https://github.com/myproject/wiki/Home
[HP authorized resellers]: https://github.com/myproject/wiki/Home
[Related information]: https://github.com/myproject/wiki/Home
[Documentation feedback]: https://github.com/myproject/wiki/Home


# 1 Introduction
The HP RESTful API for iLO 4 and iLO Chassis Management Module is a programming
interface enabling state-of-the-art server management. This document contains helpful information
about how to interact with the HP RESTful API. The HP RESTful API uses the basic HTTP operations
(GET, PUT, POST, DELETE, and PATCH) to submit or return a JSON formatted resource to or from
a URI on iLO 4 or Moonshot iLO Chassis Management Module.

With modern scripting languages, you can easily write simple REST clients for RESTful APIs. Most
languages, like Python, can transform JSON into internal-data structures, like dictionaries, allowing
for easy access to data. This enables you to write custom code directly to the HP RESTful API,
instead of using intermediate tools such as HP’s HPQLOCFG or CONREP.

This document has been updated with examples from iLO 4 version 2.30 firmware.

# 2 Redfish 1.0 Conformance
The HP RESTful API was first released with iLO 4 2.00 on HP Gen9 servers. The HP RESTful API
also functioned as the starting point for the new Redfish 1.0 DMTF standard (see http://
www.dmtf.org/standards/redfish).

Since the introduction of the HP RESTful API, a number of changes were introduced into the Redfish
standard by the DMTF SPMF members. At a high level, the changes include:
* Use of OData annotations throughout the data to communicate meta-data
* Revision of Error structures
* Removal or Rename of certain JSON properties
* Use of different collection schema
* Use of a different set of entry-point URIs (/redfish/v1/ vs. /rest/v1)

iLO 4 2.30 is Redfish 1.0 conformant while remaining backward compatible with the existing HP
RESTful API. Moving forward, the HP RESTful API will become the iLO 4 enhanced implementation
of Redfish. While conforming to the Redfish 1.0 standard, the HP RESTful API is extended with
HP-specific features such as BIOS configuration. You should plan to update your client code to
confirm to the Redfish standard. iLO will eventually remove any properties that do not match the
Redfish schema definitions (while preserving the OEM extensions.)
iLO 4 2.30 achieves Redfish 1.0 conformance and backward compatibility by:

1. Mirroring the resource model at both /redfish/v1/ and /rest/v1.
2. Returning both compatibility and Redfish properties by default.
3. Returning only Redfish conformant properties (with HP extensions) if the Redfish-required OData
header is included in the request (OData-Version: 4.0).

# 3 Learning about REST APIs architected using HATEOAS
Representational State Transfer (REST) is a web service that uses basic CRUD (Create, Read, Update,
Delete, and Patch) operations performed on resources using HTTP commands such as POST, GET,
PUT, PATCH, and DELETE. The HP RESTful API is designed using a REST architecture called
HATEOS (Hypermedia as the Engine of Application State). This architecture allows the client to
interact with iLO through a simple fixed URL (rest/v1) and several other top-level URIs documented
in the iLO Data Model. The rest of the data model is discoverable by following clearly identified
“links” in the data. This has the advantage that the client does not need to know a set of fixed
URLs. When you create a script to automate tasks using the HP RESTful API, you only need to
hardcode this simple URL and design the script to discover the REST API URLs that are needed to
complete a task. To learn more about REST and HATEOAS concepts, see:
* http://en.wikipedia.org/wiki/Representational_state_transfer 
* http://en.wikipedia.org/wiki/HATEOAS

## Key benefits of the HP RESTful API
The HP RESTful API is becoming the main management interface for iLO 4 and Moonshot iLO
Chassis Management Module-based HP servers. Its feature set will become larger than the existing
iLO XML API (RIBCL) and IPMI interfaces. Using the HP RESTful API, you can take full inventory of
the server, control power and reset, configure BIOS and iLO settings, fetch event logs, as well as
many other functions.
The HP RESTful API follows the trend of the Internet in moving to a common pattern for new software
interfaces. Many web services in a variety of industries use REST APIs because they are easy to
implement, easy to consume, and offer scalability advantages over previous technologies. HP
OneView, OpenStack, and many other server management APIs are now REST APIs. Most HP
Management software offerings, as well as the entire Software Defined Infrastructure, are built
upon REST APIs.
The HP RESTful API has the additional advantage of consistency across all present and projected
server architectures. The same data model works for traditional rack-mount servers, blades, as well
as newer types of systems like Moonshot. This advantage comes because the data model is designed
to self-describe the service’s capabilities to the client and has room for flexibility designed in from
the start.
## Resource operations

| Operation  | HTTP Verb  | Description |
| :------------ |:---------------:| -----:|
| create      | POST resource URI (payload = resource data) | Creates a new resource or invokes a custom action. A synchronous POST returns the newly created resource. |
| read      | GET Resource URI        |   Returns the requested resource representation. |
| update | PATCH or PUT resource URI (payload = update data)        |    Updates an existing resource. You can only PATCH properties that are marked readonly = false in the schema. |
| Delete | DELETE resource URI        |    Deletes the specified resource. |

## Return codes

Return code  | Description
------------- | -------------
2xx  | Successful operation
4xx  | Client-side error with error message returned
5xx  | iLO error with error message returned

**NOTE:** If an error occurs, indicated by a return code 4xx or 5xx, an ExtendedError JSON
response is returned. The expected resource is not returned.

# 4 Get started using the HP RESTful API
The HP RESTful API for iLO is available on HP ProLiant Gen9 servers running iLO 4 2.00 or later
with the iLO Standard license, although some features in the data might not be available without
an Advanced license. The HP RESTful API for Moonshot iLO Chassis Management Module is
available on Moonshot servers running iLO Chassis Manager 1.30 or later and does not require
a license.
To access the HP RESTful API, you need an HTTPS-capable client, such as a web browser with the
Postman REST Client plugin extension or CURL (a popular command line HTTP utility).

## HP RESTful Interface Tool and Python Examples
Although not a requirement, you can use the HP RESTful Interface Tool with the HP RESTful API.
This command line tool provides a level of abstraction and convenience above direct access to
the HP RESTful API. For details see: www.hp.com/go/restfulapi.
Also, HP published example Python code that implements a number of common operations in an
HP RESTful API client. This code can be downloaded at https://github.com/HewlettPackard/
python-proliant-sdk. In some cases the examples in this document may refer to examples in the
Python code with this notation:

_Python: See ex1_functionname() in the Python example code. This means look for the specified function name in_
_the python example code._

If you prefer not to implement a client in Python, this serves as a good pseudocode implementing
the logic required to perform an operation.

## Perform your first REST API operation
Let’s perform our first GET operation using the HP RESTful API. We will do an HTTP GET on the
iLO HTTPS port, typically port 443 (although it could be different if you have previously configured
iLO to use another port). Your client should be prepared to handle the HTTPS certificate challenge.
The interface is not available over open HTTP (port 80), so you must use HTTPS.

Our GET operation will be against a resource at /rest/v1 (without a trailing slash):
• Correct: GET https://myilo/rest/v1
• Incorrect: GET https://myilo/rest/v1/

It is best to perform this initial GET with a tool like the CURL or the Postman REST Client mentioned
above. Later you will want to do this with your own scripting code, but for now it’s useful to see
the HTTP header information exchanged using a browser.

**NOTE:** This tutorial contains pseudocode for accessing resources in the HP RESTful API on iLO.
To best follow this code, we highly recommend you perform the operations in the Postman REST
client or CURL so you can easily see how the data structures match the pseudocode. The same
principles illustrated here also apply to Moonshot iLO Chassis Management Module.

**Redfish:** Redfish changes the entry point URI to /redfish/v1/.
The trailing slash must be included and iLO returns an HTTP redirect status (308) to the client if the clients accesses the following URIs:
* /redfish
* /redfish/
* /redfish/v1
In the future, iLO 4 will respond to all /rest/v1/ style URIs with 308 redirect to /redfish/v1/ equivalent URIs.

## Using CURL
CURL is a command line utility available for many Operating Systems that enables easy access to
the HP RESTful API. CURL is available at http://curl.haxx.se/. Note that all the CURL examples
will use a flag –insecure. This causes CURL to bypass validation of the HTTPS certificate. In real
use iLO should be configured to use a user-supplied certificate and this option is not necessary.
Notice also that we use the –L option to force CURL to follow HTTP redirect responses. If iLO
changes URI locations for various items, it can indicate to the client where the new location is and
automatically follow the new link.

_> curl https://myilo/rest/v1 -i --insecure -L_
_-i returns HTTP response headers, --insecure bypasses TLS/SSL certification verification, -L follows redirects_
_{"@odata.context":"/redfish/v1/metadata#ServiceRoot","@odata.id":"/redfish/v1/","@odata.type":"#ServiceRoot.1.0.0.ServiceRoot","Id":"v1","Name":"HP RESTful Root Service","Oem":{},"ServiceVersion":"0.9.5","Time":"2014-08-05T13:12:02Z","Type":"ServiceRoot.1.0.0", "UUID":"627490fe-bded-5d10-8176-0af0927c690e","links":{"AccountService":{"href":"/rest/v1/AccountService"},"Chassis":{"href":"/rest/v1/Chassis"},"EventService":{"href":"/rest/v1/EventService"},"JSONSchema":{"href":"/rest/v1/Schemas"},"Managers":{"href":"/rest/v1/Managers"},_
_"Registries":{"href":"/rest/v1/Registries"},"Schemas":{"href":"/rest/v1/Schemas"},"SessionService":{"href":"/rest/v1/SessionService"}, "Sessions":{"href":"/rest/v1/SessionService/Sessions"},"Systems":{"href":"/rest/v1/Systems"},"self":{"href":"/rest/v1"}}}_

## HTTP response headers
When you perform a GET operation, you receive a response JSON object. Take a look at this
JSON object and the HTTP headers returned above.
The first lines are the response HTTP headers identifying the content. Following that is the JSON
response in compressed form. Even though it looks messy, JSON is highly structured and can be
“pretty-printed” into easy to read documents.

**Z:\Wiki Graphics**

The first detail to notice is a couple of the response headers. The ETag header is a digest of the
JSON content. ETag handing is an advanced topic, so we will ignore it for now, except to say
that the string value of an ETag is not intended to be parsed by the client. It is an opaque string
and iLO might change its ETag generation algorithm in a future version.
The second interesting header is the Allow header. Allow is supplied on all GET operations by
the HP RESTful API and indicates which HTTP operations are allowed on this resource. You will
10 Get started using the HP RESTful API
notice that only GET is allowed against /rest/v1. This means it is a read-only object because
you cannot use PATCH, PUT, or DELETE (the modification operations.) On many resources, you
will discover that the interface supports PATCH. PATCH is specifically intended to update an existing
object instead of replacing it (like PUT would.) This enables you to PATCH a partial object and
not worry that you are removing any properties you omitted.
Root JSON object
Here is the full version of the above JSON response (edited for length):
{
"@odata.context": "/redfish/v1/$metadata#ServiceRoot",
"@odata.id": "/redfish/v1/",
"@odata.type": "#ServiceRoot.1.0.0.ServiceRoot",
"Id": "v1",
"Name": "HP RESTful Root Service",
"Oem": {},
"ServiceVersion": "0.9.5",
"Time": "2014-08-05T13:12:02Z",
"Type": "ServiceRoot.1.0.0",
"UUID": "627490fe-bded-5d10-8176-0af0927c690e",
"links": {
"AccountService": {
"href": "/rest/v1/AccountService"
},
"Chassis": {
"href": "/rest/v1/Chassis"
},
"EventService": {
"href": "/rest/v1/EventService"
},
"JSONSchema": {
"href": "/rest/v1/Schemas"
},
"Managers": {
"href": "/rest/v1/Managers"
},
"Registries": {
"href": "/rest/v1/Registries"
},
"Schemas": {
"href": "/rest/v1/Schemas"
},
"SessionService": {
"href": "/rest/v1/SessionService"
},
"Sessions": {
"href": "/rest/v1/SessionService/Sessions"
},
"Systems": {
"href": "/rest/v1/Systems"
},
"self": {
"href": "/rest/v1"
}
}
}

In JSON, there is no strong ordering of property names, so iLO may return JSON properties in
any order. Likewise, iLO cannot assume the order of properties in any submitted JSON. This is
why the best scripting data structure for a RESTful client is a dictionary: a simple set of unordered
key/value pairs. This lack of ordering is also the reason you see embedded structure within objects
(objects within objects). This allows us to keep related data together that is more logically organized,
aesthetically pleasing to view, and helps avoid property name conflicts or ridiculously long property
names. It also allows us to use identical blocks of JSON in many places in the data model, like
status.

### Type and resource version
Notice that the JSON response has a property named Type with a value of
“ServiceRoot.1.0.0”. Type is very important in the HP RESTful API. It is the key to understanding
what all of the other properties in the object mean. Resources that have the same type follow the
same _schema definition _(meaning that like-named properties mean the same thing.)
Type includes a name (“ServiceRoot”) as well as version information (“1.0.0”). Version
information is formatted as major.minor.errata. Future iLO firmware releases will certainly
expand the data included in its various resources, so as a client, you should be prepared to see
different versions of a Type. Anything but a major version is backward compatible, so a new
property added to an object might result in minor Type increments (for example, Chassis.1.0.0
becomes Chassis.1.1.0). Moving to a major version change (for example, Chassis.2.0.0)
is a breaking change without any guarantee of backward compatibility.
The initial releases of the HP RESTful API contained many resources of type version 0.9.5 where
major version is 0. However, as of iLO 4 2.30 many types are transitioning to version 1.0.0. We
have maintained backward compatibility with previous versions of iLO 4, so this type changes
from 0 to 1 do not indicate breaking changes in this case but a maturing of the HP RESTful API
data model.

_Redfish: In Redfish, Type has been replaced with @odata.type. In a few cases, the type name string changed as_
_well (e.g. PowerMetrics is now simply Power). Note that if you include the OData-Version header specified in the_
_Redfish specification, you will not see a Type property in the response but only the @odata.type. Without this header you will see both. In the future when iLO removes non-Redfish content, Type will be removed leaving @odata.type as the type indicator._

## HP OneView Information
If the server is managed by HP OneView, information about the HP OneView instance is included
in this root resource. See the property at JSON pointer path
/rest/v1#/Oem/Hp/Manager/0/IPManager. The content of this sub-object includes a reference
back to the HP OneView server.

**NOTE: **If the server is managed by HP OneView, many of the settings are specifically configured
for HP OneView use. Use care in modifying any properties in the HP RESTful API directly when
the server is managed by HP OneView as it might result in the server being out of sync with HP
OneView’s view of the system for some time.

## Links
Finally, let’s take a look at the links property. In the HP RESTful API, the navigation of the data is
included in the data itself, not in the spec, and can therefore adapt as needed to different servers
over time without the specification changes. This is called a hypermedia API where the navigation
is built into the data (like web pages). The links property contains the pointers to other related
resources. Inside the links objects are various defined relationship types, like Systems, Managers,
Chassis, or Sessions. Each of these contain a property called href that is the URI of the related
resource. A relationship type (for example, Systems) distinguishes the various links by what they
navigate to. For instance, Systems navigates to a collection of ComputerSystem resources.

## Navigating the data model
The HP RESTful API does not define all of the URIs to various items, like temperatures or power
supplies on a server. You cannot assume the BIOS version information is always at a particular
URI. This is more complex for the client, but is necessary to make sure the data model can change
to accommodate various future server architectures without requiring specification changes. As an
example, if the BIOS version is at /rest/v1/Systems/1, and a client assumed it is always
there, the client would then break when the interface is implemented on a Moonshot with 180
compute nodes, each with its own BIOS version. Defining pointers to specific features in the
specification makes the HP RESTful API too rigid. For this reason, only a select few URIs are published
and guaranteed to be stable starting points. Client code must not assume anything about the URIs
that you see in the data model. You must treat them as opaque strings or your client will not
interoperate with other implementations of the HP RESTful API.
Do not hardcode URI parsing templates in your client. Instead, you should start at /rest/v1 or one
of the fixed entry point URIs below and crawl the data model using the defined relationship types
and find instances of types that interest you.

_**Redfish:** Redfish uses the @odata.id property to indicate a link to another resource. These links may be in a “Links” section (for related resources) or in the root object itself (for child resources.) Note that Redfish uses a “Links” (capital L) vs. “links” for the compatibility HP RESTful API. iLO will render either Links or links based upon the presence or absence of the OData-Version HTTP header in the request._

## Fixed Entry Point URIs in the Data Model
The following URIs are fixed in the data model and client software may start with any of these as
it accesses the HP RESTful API.
* /rest/v1
  The root resource.
* /rest/v1/Systems
  The collection of compute nodes.
* /rest/v1/Chassis
  The collection of chassis.
* /rest/v1/Managers
  The collection of management processors (iLO).
* /rest/v1/Sessions
  The Session management API.
* /rest/v1/Registries
  The collection of Registries.
*/rest/v1/Schemas
  The collection of Schema.
Let’s look at some of the links:

### Systems
This is a link to the system node collection. Systems are compute nodes (the terminology came from
DMTF) with, for example, CPUs, memory, expansion slots, power management, and BIOS version.
A DL or BL server has a single compute node in the Systems collection while Moonshot might have
up to 180 items in the collection.
You should think of the System link as your portal into the logical view of the server or servers. The
collection of Systems is documented to be /rest/v1/Systems.

### Chassis
This is the physical view. A Chassis should be thought of as a physical container. The Chassis
relationship type is a link to the collection of Chassis. On a ProLiant DL/ML/BL server, this will
be a collection of one chassis. A Moonshot Chassis collection might include the cartridges, as
well as the enclosure (as cartridges are a type of chassis.)
Perform your first REST API operation 13
Chassis are containers that often have power supplies, temperature sensors, and have a physical
location. Chassis contain logical computer nodes (systems) but can also contain another chassis
(consider: a Moonshot chassis contains cartridges that are another kind of chassis, each containing
nodes). Also, there is no 1:1 relationship between chassis and systems to accommodate multi-node
systems and systems that spread across more than one chassis.
The collection of Chassis is documented to be /rest/v1/Chassis.

### Managers
This is a link into the iLO 4 or Moonshot iLO Chassis Management Module itself for iLO management
tasks traditionally done with RIBCL. For example, network settings, license administration, and iLO
firmware management.
The collection of Chassis is documented to be /rest/v1/Managers.

## Basic Authentication
The following shows the error displayed on GET /rest/v1/Systems when no authentication
is attempted:
### A Look at ExtendedError/ExtendedInfo Responses
{
"@odata.type": "#ExtendedInfo.ExtendedInfo",
"Messages": [
{
"MessageID": "Base.0.10.NoValidSession",
}
],
"Type": "ExtendedError.1.0.0",
"error": {
"@Message.ExtendedInfo": [
{
"MessageId": "Base.0.10.NoValidSession"
}
],
"code": "iLO.0.10.GeneralError",
"message": "A general error has occurred. See ExtendedInfo for more information."
}
}
**Redfish:** The above response is the combination of compatibility and Redfish response. The Redfish properties are highlighted. If the request includes the OData-Version header, the non-Redfish properties will be hidden. Also, the response is compatibility type “ExtendedError”, but is Redfish type “ExtendedInfo”.

To add Basic Authentication in Postman:
1. Click the **Basic Auth** tab.
2. Enter the **Username** and **Password**.
3. Click **Refresh** headers.
**Result:** This generates the Basic Authentication Base64 hash.
4. Click **Send**.

**ADD IMAGE**

To add Basic Authentication to a CURL command line, add the following parameter:
-u username:password
For example:
> curl https://myilo/rest/v1/Systems -i --insecure -u username:password -L
HTTP/1.1 200 OK
Allow: GET, HEAD
Cache-Control: no-cache
Content-length: 437
Content-type: application/json
Date: Tue, 05 Aug 2014 14:39:56 GMT
ETag: W/"9349EA93"
Link: </rest/v1/SchemaStore/en/ComputerSystemCollection.json>; rel=describedby
Server: HP-iLO-Server/1.30
X-Frame-Options: sameorigin
X_HP-CHRP-Service-Version: 1.0.3
{"@odata.context":"/redfish/v1/$metadata#Systems","@odata.id":"/redfish/v1/Systems/"
,"@odata.type":"#ComputerSystemCollection.ComputerSystemCollection","Description":"Computer Systems view",
"MemberType":"ComputerSystem.1","Members":[{"@odata.id":"/redfish/v1/Systems/1/"}],"Members@odata.count":1,
"Name":"Computer Systems","Total":1,"Type":"Collection.1.0.0","links":{"Member":[{"href":"/rest/v1/Syst
ems/1"}],"self":"/rest/v1/Systems"}}

## Session management
If you perform a GET on any other resource other than the root /rest/v1 resource, you receive
an HTTP 401 (Forbidden) error indicating that you don’t have the authentication needed to access
the resource.
The HP RESTful API allows you to use HTTP Basic Authentication if you wish for one-time operations.
This is one reason the Postman plugin or CURL is so useful. These tools can easily insert the correct
base64 encoding for basic authentication credentials into your requests.

### Logging In and Out
For more complex multi-resource operations, you should log in and establish a session. To log in,
iLO has a session manager object at the documented URI /rest/v1/Sessions. To create a
session we need to POST a JSON object to the Session manager:
Session management 15
POST /rest/v1/Sessions with the required HTTP headers and a body containing
{
"UserName": "username",
"Password": "password"
}
**IMPORTANT:** You must include the HTTP header Content-Type: application/json for
all RESTful API operations that include a request body in JSON format.

If the session is created successfully, you receive an HTTP 201 (Created) response from iLO. There
will also be two additional HTTP headers.

| Header  | Value  | Description |
| :------------ |:---------------:| -----:|
|  X-Auth-Token      | Your session token (string). | This is a unique string for your login session. It must be included as a header in all subsequent HTTP operations in the session. |
| Location      | The URI of the newly created session resource.        |   iLO allocates a new session resource describing your session. This is the URI that you must DELETE against in order to log out. If you lose this location URI, you can find it by crawling the HREF links in the Sessions collection. Store this URI to facilitate logging out. |

## Navigating the Data Model

Once you can log in, you may now traverse the entire data model. Because the model is linked
together by href links, it is easy to create a client that can crawl the entire model by simply iterating
on each object (with recursion for sub-objects and arrays) looking for hrefs within links objects.

Note that even though you start at a well-known URI, the data model is not, strictly speaking, a
tree because there can be cross references throughout the data model (for example, from chassis
to system and vice versa), so you will need to build a dictionary of visited URIs as you crawl the
model to avoid infinite traversal. As you GET a URI, add it to this dictionary, and then if you see
that URI again, do not perform another GET. As additional advice, you should keep the visited
dictionary URI keys as lowercase, for example, tolower(). URIs in the data model should use
consistent lowercase and uppercase conventions, but bugs happen, and if there is inconsistency
in casing, keeping the dictionary keyed as lowercase URI strings protects the traversal algorithm.
As you crawl the data model, you will notice a large number of objects are of type Collection.

## Collections

### Example collection
> curl https://myilo/rest/v1/Systems -i --insecure -u username:password -L
{
"@odata.context": "/redfish/v1/$metadata#Systems",
"@odata.id": "/redfish/v1/Systems/",
"@odata.type": "#ComputerSystemCollection.ComputerSystemCollection",
"Description": "Computer Systems view",
"MemberType": "ComputerSystem.1",
"Members": [
{
"@odata.id": "/redfish/v1/Systems/1/"
}
],
"Members@odata.count": 1,
"Name": "Computer Systems",
"Total": 1,
"Type": "Collection.1.0.0",
"links": {
"Member": [
{
16 Get started using the HP RESTful API
"href": "/rest/v1/Systems/1"
}
]
}
}
**Redfish:** Redfish no longer has a generic “Collection” type. Collections still all look alike but there is no common
type. Instead there is a ComputerSystemCollection and a ChassisCollection, etc, eliminating the need for
the MemberType property. The Members array is now in the root of the object and the Total is now replaced by
Members@odata.count. The Redfish specific properties are **highlighted** and non-Redfish properties are hidden if
the client supplies the OData-Version header. The Redfish properties communicate the same information as the compatible properties but in a different form.

Collections are a frequently used type of object in the HP RESTful API. Collections always have a
generic type of Collection (which means they all conform to the same schema and share the same
property names). Collections are very versatile and are distinguished by a property called
MemberType that indicates the type of the members it collects. The MemberType only specifies
down to the type name and major version, allowing mixing of minor versions of the same type in
the same collection.

Collections are very flexible in implementation and can present members in several different ways.
The two basic data structures in a collection: the links to the members of the collection
(/links/Member array) and the Items array. Depending on how the collection is implemented,
you might see either the Members or Items array omitted from a collection:


|  | Contains /links/Member array? | /links/Member array has hrefs to child resources? | Contains Items array? | /links/Member array has frags to Items elements? | Collection operations (if supported)? | Child resource operations (if supported)? |
| ------------- | ------------- | -----------  | -----------  | -----------  | -----------  | -----------  |
| Form 1 Links to Child Resources  | Yes  | Yes | No | n/a | GET POST to create | GET PATCH DELETE |
| Form 2 Links to Child Resources & Embedded Items | Yes  | Yes | Yes Each is full MemberType representative (item peek)| Yes | GET POST to create | GET PATCH DELETE |
| Form 3 Embedded Items only (read only) | Might be omitted  | n/a | Yes Each is full MemberType representative | Might be omitted | GET | n/a |


Child resource
operations (if
supported)?
Collection
operations (if
supported)?
/links/Member
array has
frags to Items
elements?
Contains Items
array?
/links/Member
array has hrefs
to child
resources?
Contains
/links/Member
array?
Form 1 Yes Yes No n/a GET GET
Links to Child
Resources
PATCH
DELETE
POST
to create
Yes Yes GET GET
Each is full
MemberType
Form 2 Yes Yes
Links to Child
Resources &
Embedded
Items
PATCH
DELETE
POST
to create
representative
(item peek)
Might be GET n/a
omitted
Yes
Each is full
MemberType
representative
Might be n/a
omitted
Form 3
Embedded
Items only
(read only)
A description of each form follows:
• Form 1 is a fully modifiable collection that requires you to iterate by using the GET command
for each href in the Member array. This is the most flexible and generic form, but is less efficient
because it requires more HTTP operations to fully iterate. Collections of this form might allow
POST to create items, and the child resources might allow DELETE to remove items. The
children might allow PATCH to modify items. This form of a collection is used with Sessions
and Accounts for which creation and deletion of members are supported and iteration of the
collection is less important.
• Form 2 is a variant of Form 1 and includes an Items array that contains either a subset or
the full item representation in the collection object itself, as well as a link to the child resource.
If the subset of the member is well chosen by the implementer, you might peek at collection
members by looking at the top-level information in the Items array, and decide to do a
Navigating the data model 17
separate GET for items of interest (drill down). This increases scalability by enabling the client
to better determine which children to GET. The Items array representation does not need to
be fully compliant with the MemberType schema because it might omit items to save space.
The Items array does not replace the child resource, but provides a peek at the key
differentiating data.
• Form 3 is for read-only collections (for example, PCI Devices or Slots) where item creation,
deletion, or modification is not needed. There are no child resources and there might not be
a links section. The Items array carries entire schema-compliant members. The advantages
are size efficiency, no links section, and no need to iterate using separate GET operations.
This is ideal for things that are best represented as read-only arrays.
To iterate collection in the HP RESTful API see collection() in the Python example code—this
is a Python generator function that returns each collection member using the yield keyword.
Computer system
ComputerSystems represent compute nodes in the data model. A ProLiant DL rack server may have
a single compute node while a fully loaded Moonshot chassis may contain 180 compute nodes.
For an example of how to iterate all the ComputerSystem resources in the data mode:
Python: See ex1_change_bios_setting() in the Python example code. This uses the top-level loop using the
collection iteration function with /rest/v1/Systems.
Chassis
Chassis represent physical or virtual containers for compute resources. For instance, a ProLiant DL
rack server has a single chassis representing the metal container of the server. Chassis resources
describe the physical aspects of the server. For an example of how to iterate all the Chassis resources
in the data mode:
NOTE: Python: See ex29_get_PowerMetrics_Average() in the Python example code.
18 Get started using the HP RESTful API
After you GET a chassis object, you can see the attributes, including ChassisType, shared
properties from the system (for example, AssetTag), and dimension information.
The ChassisType is overloaded to a variety of things, so Chassis can be within another
Chassis. For example, a blade chassis is within a blade enclosure chassis, which is within a
rack—also considered a chassis. The contains and contained by relationships are in the
links section of the chassis object.
Manager
The Manager resource represents iLO 4 itself. For an example of how to iterate all the Manager
resources in the data mode:
Python: See ex7_find_iLO_MAC_address() in the Python example code.
NOTE: The top level loop using the collection iteration function with /rest/v1/Managers.
After you GET the iLO object, including Manager, you can see the attributes, including Model
and Firmware information and links to various iLO services. Services include the license service,
network service, and iLO NIC information and configuration resources.
Schemas
Each resource type has a schema file that defines the form of the object, allowed properties,
required properties, types, and other information. The data model uses the draft 4 JSON Schema
standard to do this. For more information, see: http://json-schema.org. To download a package
for Python schema validation see: https://github.com/Julian/jsonschema. Packages are available
for other languages to validate resources against the corresponding schema. This is part of the
strategy to leverage industry-standard tool chains.
Schema defines the class of resource and each instance of the class might implement a subset of
the available properties. A client must be aware that not every property in the schema is implemented
in every instance. Omissions might be the result of one or more of the following:
• The property might not apply to a specific HP server model.
NOTE: Each property is identified as readonly = true or readonly = false. This indicates
that a PATCH operation can be performed on the property, but only if the resource has an Allow
header that allows PATCH. Two resources might share the same Type but have different Allow
headers, that allow or disallow a PATCH operation, even for properties that are readonly =
false.
Finding message registries and schema
There are two methods, online and offline, for finding the schema defines the data in the HP RESTful
API. Online, means the schema information is available by performing a GET operation to iLO.
Offline means the schema files are available on the HP ProLiant Support Pack DVD.
Offline .zip file in HP Service Pack for ProLiant
The HP Service Pack for ProLiant (SPP) contains a folder called hp_restful_api which contains
several ZIP files consisting of the schema and registries of the HP RESTful API.
Within this .zip file is a structure identical to the structure found in the RESTful interface on iLO
except that you begin the search by reading either /Schemas/index.json or
/Registries/index.json. The format of these two index.json files matches the
SchemaFile.0.9.5 format of the iLO resources referenced by /rest/v1.Schemas/href.
In addition, the SPP contains a .zip file of the published schemas and registries for the UEFI BIOS
of each supported ProLiant server. Those .zip files are named as
Schemas 19
hp-rest-classes-bios-P89-1.00_07_11_2014.zip, where the P89 is the ROM family
name (for each ProLiant system), and the 1.00-07_011_2014 is the ROM version and date.
To download the offline schema and registry .zip files, see: www.hp.com.
Handling Schema Version: Forward and backward compatibility
Resources in the HP RESTful API are typed by name and version (e.g. “ServiceRoot.1.0.0”).
This provides enough information to identify not only the correct schema but also the precise version.
There are cases where the precise schema version may not be available either online or offline
(for example a BIOS update may use a newer schema than iLO presents in its schema repository.)
For this reason it is necessary for client code to perform some form of best match when searching
schemas. For instance, a resource may be of type “HpBaseConfigs.1.1.0” and the only
schema available is “HpBaseConfigs.1.0.3” or vice versa.
In order to facilitate best match, the following guidance is offered:
1. A schema file (offline in a folder) is typically named for the schema with a .json extension,
but this is not the official name of the schema. The official name base name of the schema is
included in the title property of the schema object. Additionally, because of some type
renames in Redfish, sometimes an old name of the schema is available in an oldtitle
property. For example:
"title": "EthernetInterface.1.0.0",
"oldtitle": "EthernetNetworkInterface.0.92.0",
2. The major version of a schema, along with the name, defines a compatible family of schema.
For example, EthernetInterface.2.x.y is not necessarily compatible with
EthernetInterface.1.x.y. The exception is version 1 should be considered forward
compatible with version 0 schema because the version 0 to 1 transition is a maturing of the
initial versions of the schema.
3. Higher minor and errata version numbers indicate forward compatible differences. For example,
EthernetInterface1.1.1 is a superset of EthernetInterface.1.0.0, so if a client
is only using 1.0.0 property definitions, the client may use the 1.1.1 schema as easily as the
1.0.0 schema. However, if the client needs to use properties new to 1.1.1, the new data is
not present in a resource of type 1.0.0.
One possible best-match schema algorithm might attempt to calculate the mathematical difference
between the version of a resource and all candidate schema, and choose the schema with the
smallest difference.
20 Get started using the HP RESTful API
5 Examples using the HP RESTful API for iLO
This section contains examples to complete a specific task using the HP REST API for iLO.
Accessing the HP RESTful API for iLO using Python
Python is a popular language for REST API development and includes powerful tools for rest queries.
The following is a simple example of a python query to the ServiceRoot resource:
This is a simple request example that shows the basic libraries involved and how to properly form
the request. There are many additional parameters that can be used to tighten or loosen the security
around SSL and the certificate verification process. The httplib documentation provides a more
robust picture of the libraries capabilities.
Beyond the built-in libraries like httplib, there are many other popular libraries available for Python
to perform REST operations. The requests library is one of the most popular HTTP python libraries
available today, and is also well suited for REST API development.
To see a more complete set of how to use Python with the HP RESTful API, review the set of examples
at https://github.com/HewlettPackard/python-proliant-sdk .
BIOS
The examples in this section are not applicable to Moonshot servers running iLO Chassis Manager.
Python: See ex1_change_bios_setting() in the Python example code this demonstrates finding the BIOS settings
and PATCHing new values.
NOTE: The HP RESTful API for iLO can be used to change BIOS settings on HP ProLiant Gen9
servers or later.
About BIOS
To GET the current BIOS configuration:
The HP RESTful API for iLO enables a UEFI BIOS configuration. BIOS is a system-level entity on
current architectures. The link to the BIOS configuration is from the computer system node object.
SystemCollection = GET /rest/v1/Systems
For each item in SystemCollection.links.Member # this is a collection
System = GET item.href
BIOS = GET System.Oem.Hp.links.BIOS.href
Accessing the HP RESTful API for iLO using Python 21
The result of the GET BIOS operation is in a flat object. You cannot use PATCH to update a property
value. You can only perform GET operations on this resource.
Changing settings and understanding SettingsResults
The current configuration object for BIOS is read only. This object contains a link to a Settings
resource that you can perform a PATCH operation on, which is the pending settings. If you GET
the Settings resource, you will see that it allows PATCH commands. You can change properties
and then PATCH them back to the Settings URI. Changes to settings do not take effect until the
server is reset. Before the server is reset, the current and pending settings are independently
available. After the server is reset, the pending settings are applied and you can view any errors
in the SettingsResults property on the main object.
Using two separate resources offers the following benefits:
• Enables offline components (for example, BIOS) to process changes to settings in a deferred
manner.
• Allows current and pending values to remain available for review until the offline component
processes the pending settings.
• Avoids the need for complex job queues.
Reading BIOS Defaults
The BIOS current configuration object contains a link to a separate read-only object, the
BaseConfigs, which list the BIOS default settings. You can GET the BIOS BaseConfigs resource:
SystemCollection = GET /rest/v1/Systems
For each item in SystemCollection.links.Member # this is a collection
System = GET item.href
BIOS = GET System.Oem.Hp.links.BIOS.href
BaseConfig = GET BIOS.links.BaseConfigs.href
22 Examples using the HP RESTful API for iLO
Notice that BaseConfigs contains an array of default sets (or base configuration sets). Each
base config set contains a list of BIOS properties and their default values. The default base config
set contains the BIOS manufacturing defaults. It is possible for BaseConfigs to contain other sets,
like default.user for user custom defaults.
Attribute registry
The BIOS resources are formatted differently than most other resources. BIOS resources do conform
to a schema type as all objects do. However, BIOS settings vary widely across server types and
BIOS revisions, so it is extremely difficult to publish a standard schema defining all the possible
BIOS setting properties. Furthermore, it is not possible to communicate some of the advanced
settings such as inter-setting dependencies, and menu structure in json-schema. Therefore, BIOS
uses an Attribute Registry.
When you GET the BIOS configuration object, observe that it still has the basic structure including
a Type. However, it also has a property called AttributeRegistry. This property points to a
registry file. This file contains a set of data for each BIOS setting (for example, PowerProfile)
including menu structure information, any dependencies with other settings, and other information.
To find the BIOS Attribute registry resource:
SystemCollection = GET /rest/v1/Systems
For each item in SystemCollection.links.Member # this is a collection
System = GET item.href
BIOS = GET System.Oem.Hp.links.BIOS.href
AttributeRegistryName = the value of the "AttributeRegistry" property in BIOS object
RegistryCollection = GET /rest/v1/Registries
For each item in RegistryCollection.links.Member # this is a collection
BIOS 23
Registry = GET item.href
If Registry.Schema beginswith AttributeRegistryName
For each language in Registry.Location
If language.Language == "en" # or choose another
AttributeRegistry = GET language.Uri.extref
Due to their size, BIOS Attribute Registries are compressed JSON resources (gzip), so the returned
HTTP headers indicate a content-encoding of gzip. The REST client will need to decompress the
resource. This is done automatically when using a web client (like the Postman plugin).
24 Examples using the HP RESTful API for iLO
• Attributes: List of BIOS attributes (settings) and their meta-data, including:
◦ Type of each BIOS attribute (enum, string, numeric, or Boolean).
◦ Possible values for enum type attributes.
◦ Display strings (localized to the registry language) for the attributes and their possible
values.
◦ Help text and warning text (localized).
◦ Location and display order information, including menu hierarchy for an attribute.
◦ Value limits, including maximum, minimum, and step values for numeric attributes, and
minimum and maximum character lengths, as well as regular expressions for string
attributes.
◦ And other meta-data.
The BIOS Attribute Registries contains three top-level arrays:
• Menus: Array containing the BIOS attributes menus and their hierarchy. This can be used (for
instance) to build a user interface that resembles the local BIOS Setup, or to group properties
that are related such as ProcessorOptions and UsbOptions.
• Dependencies: Array containing a list of dependencies of BIOS attributes on this server. This
includes inter-setting dependencies that might cause one BIOS setting to change its value or
BIOS 25
its ReadOnly property based on the value of another BIOS setting.
• BaseConfigs: Array containing a list of default manufacturing settings of BIOS attributes. This
is equivalent to reading the BaseConfigs resource and parsing the object named default.
Update the BIOS passwords example
To change the Administrator and Power On passwords, you must change two properties for each
password:
• Administrator password: Set AdminPassword to the new password and OldAdminPassword
to the old password.
• Power On password: Set PowerOnPassword to the new password and
OldPowerOnPassword with the old password.
If you the old password is not set, you must use a blank string ("") for the old password property.
Updating the Administrator BIOS password example
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem.
Result = {ilo-ip-address}/rest/v1/Systems/1/BIOS
2. Find a link in the Oem/Hp/links called Bios and note the BiosURI.
3. GET BiosObj from BiosURI and note that it only allows GET (this is the current settings).
4. Find a link in BiosObj called Settings and note this URI.
5. Create a new JSON object with the AdminPassword and OldAdminPassword property changed
to{"AdminPassword":"@Pa$$w0rd", "OldAdminPassword":""}.
6. Update the BIOS settings. You only need to send the updated AdminName property in the request body.
PATCH {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
When the server is reset, the BIOS settings are validated and adopted.
Update the BIOS settings example
Prerequisites
• Minimum required session ID privileges: Configure
Updating the BIOS settings example
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem.
Result = {ilo-ip-address}/rest/v1/Systems/1/BIOS
2. Find a link in the Oem/Hp/links called Bios and note the BiosURI.
3. GET BiosObj from BiosURI and note that it only allows GET (this is the current settings).
4. Find a link in BiosObj called Settings and note this URI.
5. Obtain the BIOS settings using the URI from step 4.
GET {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
6. Create a new JSON object with the AdminName property changed to{"AdminName":"Joe Smith"}.
7. Update the BIOS settings. You only need to send the updated AdminName property in the request body.
PATCH {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
8. Obtain the BIOS settings to verify you made the change to the AdminName property.
GET {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
When the server is reset, the BIOS settings are validated and adopted.
Python: See ex1_change_bios_setting() in the Python example code—this demonstrates finding the BIOS
settings and PATCHing new values.
26 Examples using the HP RESTful API for iLO
Enable BIOS UEFI Secure Boot example
Prerequisites
• Minimum required session ID privileges: Configure
Enabling BIOS UEFI Secure Boot example
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child resource of type
HpSecureBoot that allows PATCH operations (there might be more than one but for this exercise, just choose the
first one).
{ilo-ip-address}/rest/v1/Systems/1/SecureBoot
2. Obtain the secure boot settings.
GET {ilo-ip-address}/rest/v1/Systems/1/SecureBoot
3. Create a new JSON object with the SecureBootEnable property changed to {"SecureBootEnable":true}.
4. Update the secure boot settings. You only need to send the updated SecureBootEnable property in the request
body.
PATCH {ilo-ip-address}/rest/v1/Systems/1/SecureBoot
When the sever is reset, the boot settings are validated and adopted.
Revert BIOS UEFI settings to default example
The BIOS Settings resource supports a special feature that allows you to revert BIOS settings to
default for the selected resource. This is accomplished by performing the PATCH or PUT operation
on a special property in the BIOS settings object: {"BaseConfig": "default"}. This can be
combined with other property sets to first set default values and then set specific settings all in one
operation.
NOTE: The BaseConfig property might not already exist in the BIOS or BIOS Settings resources.
To determine if the BIOS resource supports reverting the settings to default, GET the BIOS
BaseConfigs resource, and view the Capabilities property.
Prerequisites
• Minimum required session ID privileges: Configure
Revert BIOS UEFI settings to default example
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child resource of type
HpBios that allows PUT operations (there might be more than one but for this exercise, just choose the first one).
{ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
2. Obtain the BIOS UEFI settings.
GET {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
3. Change or add the BaseConfig property to {"BaseConfig":"default"} in the response body.
4. Update the BIOS UEFI settings.
PUT {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
When the sever is reset, the BIOS UEFI settings are reverted to default.
NOTE:
• You might also view the default values for BIOS settings by finding the resource type HpBaseConfigs.
{ilo-ip-address}/rest/v1/Systems/1/BIOS/BaseConfigs
• BaseConfig can be combined with other property values to first reset everything to default and then apply some
specific settings in one operation.
BIOS 27
Configure the iSCSI Software Initiator example
The iSCSI Software Initiator allows you to configure an iSCSI target device to be used as a boot
source. The BIOS current configuration object contains a link to a separate resource of type
HpiSCSISoftwareInitiator. The BIOS current configuration resource and the iSCSI Software
Initiator current configuration resources are read-only. To change iSCSI settings, you need to follow
another link to the Settings resource, which allows PUT and PATCH operations.
The iSCSI target configurations are represented in an iSCSIBootSources property, that is an
array of objects, each containing the settings for a single target. The size of the array represents
the total number of iSCSI boot sources that can be configured at the same time. Many mutable
properties exist, including iSCSIBootAttemptInstance, which can be set to a unique integer
in the range [1, N], where N is the boot sources array size. By default, this instance number is 0
for all objects, indicating that the object should be ignored when configuring iSCSI.
Each object also contains two read-only properties—StructuredBootString and
UEFIDevicePath, which are only populated after the target has been successfully configured
as a boot source. More information about each property is available in the corresponding schema.
The iSCSI initiator name is represented by the iSCSIInitiatorName property.
An additional read-only property, iSCSINicSources, is only shown in the iSCSI current
configuration resource. This property is an array of strings representing the possible NIC instances
that can be used as targets for iSCSI boot configuration. To confirm which NIC device each string
corresponds to, it is recommended to cross-reference two other resources:
• A resource of type HpBiosMapping can be found through a Mappings link in the BIOS
current configurations resource. Within its BiosPciSettingsMappings property is an
array of mappings between BIOS-specific device strings (such as the NIC source string) and
a CorrelatableID string that can be used to refer to the same device in non-BIOS contexts.
• A collection of HpServerPciDevices may be found through a PCIDevices link in the
ComputerSystem resource. The specific PCI device corresponding to the NIC instance can
be found by searching for the CorrelatableID that will usually match a UEFIDevicePath.
Once the HpServerPciDevice resource is found, you have access to all the human-readable
properties useful for describing a NIC source.
Changing the iSCSIBootSources and iSCSIInitiatorName settings can be done through
PATCH operations, very similar to how HpBios settings are changed. However, whereas all BIOS
settings are located in a single flat object, iSCSI settings are nested into arrays and sub-objects.
When doing a PATCH operation, use empty objects ({}) in place of those boot source objects that
you do not want to alter.
28 Examples using the HP RESTful API for iLO
Example 1 Configuring the iSCSI Software Initiator example
This example covers a situation where you have configured two iSCSI boot sources, and you would
like to edit some existing settings, and add a third source.
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child
resource of type HpiSCSISoftwareInitiator that allows PATCH operations.
{ilo-address}/rest/v1/Systems/1/BIOS/iSCSI/Settings
2. Inspect the existing iSCSIBootSources array. You need to inspect the
iSCSIBootAttemptInstance property of each object to find the boot sources you are
prefer to change.
Existing example resource:
{
"iSCSIBootSources": [
{
"iSCSIBootAttemptInstance": 1,
...
},
{
"iSCSIBootAttemptInstance": 2,
...
},
{
"iSCSIBootAttemptInstance": 0,
...
},
{
"iSCSIBootAttemptInstance": 0,
...
}
],
...
}
3. Create a new JSON object with the iSCSIBootSources property.
{
"iSCSIBootSources": [
{},
{
"iSCSIConnectRetry": 2
},
{
"iSCSIBootAttemptInstance": 3,
"iSCSIBootAttemptName": "Name",
"iSCSINicSource": "NicBootX",
...
},
{}
]
}
Use an empty object in the position of instance 1 to indicate that it should not be modified.
Use an object in the position of instance 2 containing the properties that should be modified—all
omitted properties will remain unmodified.
To add a new boot source, find any position of instance 0 and replace it with an object
containing all the new settings, and most importantly, a new unique value of
iSCSIBootAttemptInstance.
4. Change the iSCSI software initiator settings.
PATCH {ilo-address}/rest/v1/Systems/1/BIOS/iSCSI/Settings
Boot settings 29
Boot settings
UEFI boot structured name string
This UEFI boot structured name string is unique and represents each UEFI boot option in the system.
Software can identify and manipulate devices using the string’s fixed format as defined in this
specification. Software can assume that the string unique for each boot device in the UEFI BootOrder.
The UEFI boot structured name string is divided into sections separated by ‘.’ characters, using the
following format:
<DeviceType>.<Location>.<Instance>.<Sub-instance>.<Qualifier>
• DeviceType: The first section describes the device type (For example, HD, CD, NIC, and PCI.).
• Location: The second and the third section together describes the location of the device (For
example, Slot.7 or Emb.4).
• Instance: The third section is used with the Location section to describe the device location
(for example, the slot number or embedded instance number).
• Sub-instance: The fourth section is optional, and is used as a sub-instance number in case of
multiple boot options using the same instance. For example, this can be the port number for
a multi-port NIC.
• Qualifier: The fifth section is optional, and describes the logical protocol (for example, IPv4,
IPv6, and iSCSI).
The Structured Boot String information is part of the BootSources[]property in the
HpServerBootSettings object and the StructuredName property in the
HpServerPciDevice object.
Table 1 Examples
The second instance of a hard drive in embedded SA
controller bay 4
HD.Emb.4.2
Port 2 of a NIC in PCIe slot 7, which is enabled for PXE
IPv4
NIC.Slot.7.2.IPv4
Port 1 of an embedded NIC FlexLOM, which is enabled
for PXE IPv6
NIC.FlexLOM.1.1.IPv6
PCI.Slot.6.1 PCIe card in slot 6
HD.FrontUSB.2.2 Second partition of a flash drive in front USB port 2
Table 2 Examples of currently supported Structured Boot Strings
Structure Boot String
Device Type Location Instance Sub instance Qualifier Examples
Incremental by HD.Emb.1.1
LUN
Smart Array Hard Embedded Bay number
Drive
Incremental by HD.Slot.1.1
LUN
Slot Slot number
Smart Array Embedded Controller Instance 1 RAID.Emb.1.1
Controller
Slot Slot number 1 RAID.Slot.1.1
Dynamic Smart Embedded 1 1 Storage.Emb.1.1
Array Controller
(Software RAID)
Dynamic Smart Slot Controller Instance 1 Storage.Slot.1.1
Array Controller
(Software RAID)
30 Examples using the HP RESTful API for iLO
Table 2 Examples of currently supported Structured Boot Strings (continued)
Structure Boot String
Device Type Location Instance Sub instance Qualifier Examples
SATA Hard Drive Embedded SATA port # 1 HD.Emb.1.1
SATA Controller Embedded Controller Instance 1 SATA.Emb.1.1
All other storage Embedded 1 1 Storage.Emb.1.1
controllers (FC,
SAS, etc…) Slot Slot # 1 Storage.Slot.1.1
Network Adapter LOM NIC number Port number IPv4 or IPv6 or NIC.LOM.1.2.IPv4
1 for 1st NIC iSCSI or NIC.LOM.1.2.IPv6
2 for 2nd NIC FCoE
FlexibleLOM Port number IPv4 or IPv6 or NIC.FlexLOM.2.1.IPv4
number
FlexibleLOM
iSCSI or NIC.FlexLOM.2.1.IPv6
1 for 1st FlexLOM FCoE
2 for 2nd FlexLOM
Slot Slot number Port number IPv4 or IPv6 or NIC.Slot.3.2.Ipv4
iSCSI or
FCoE
Fiber Channel Slot Slot number Port number IPv4 or IPv6 or PCI.Slot.3.1
Adapter iSCSI or
FCoE
OS Boot entry Slot Incremental HD.Emb.1.2
(such as Embedded HD.Slot.1.2
“Windows Boot
Manager”)
Incremental by HD.FrontUSB.1.1
LUN
USB Key Front USB USB Port #
Incremental by HD.RearUSB.1.1
LUN
Rear USB USB Port #
Internal USB USB Port # HD.InternalUSB.1.1
iLO virtual media HD.Virtual.1.1
ISO image iLO virtual media CD.Virtual.2.1
Virtual Install Disk Embedded store USB Port # HD.VirtualUSB.1.1
(VID)
Embedded User Embedded store USB Port # HD.VirtualUSB.2.1
Partition
USB CD/DVD Front USB USB Port # CD.FrontUSB.1.1
Rear USB USB Port # CD.RearUSB.1.1
Internal USB USB Port # CD.InternalUSB.1.1
SD card SD slot USB Port # HD.SD.1.1
Floppy Front USB USB Port # FD.FrontUSB.1.1
Rear USB FD.RearUSB.1.1
Embedded UEFI Embedded 1 1 Shell.Emb.1.1
Shell
Boot settings 31
Table 2 Examples of currently supported Structured Boot Strings (continued)
Structure Boot String
Device Type Location Instance Sub instance Qualifier Examples
UEFI applications Embedded 1 Incremental App.Emb.1.1
(embedded in the
ROM firmware)
App.Emb.1.2
App.Emb.1.3
(Diag, System
Utility, etc..)
File URL Different URL 1 File.URL.1.1
Increased by 1
HP RAM Disk RAM Memory 1 Port number RAMDisk.Emb.1.1
Device
Any USB device in 1 Generic.USB.1.1
the system
Special USB
device class with
Device Path:
UsbClass(0xFFFF,
0xFFFF, 0xFF,
0xFF, 0xFF)
Empty slot, no Slot Slot number 1 PCI.Slot.2.1
device
Unknown device Embedded Slot number or 1 Incremental Unknown.Slot.1.1
Slot Unknown.Unknown.1.1
Unknown location
NVMe drive NVMe.Slot.1.1
number (The
NVMe Slot Slot number
number is based
on bus
enumeration
sequence).
1 (Each drive bay NVMe.Emb.1.1
has 1 NVMe
drive.)
NVMe Embedded Bay number
Change UEFI boot order example
The BIOS current configuration object contains a link to a separate read-only resource of type
HpServerBootSettings that lists the UEFI Boot Order current configuration. This is the system
boot order when the system is configured in the UEFI Boot Mode. The UEFI Boot Order current
configuration resource contains a BootSources property, which is an array of UEFI boot sources.
Each object in that array has a unique StructuredBootString, among other properties that
identify that boot source.
The UEFI boot order list itself is represented in a separate PersistentBootConfigOrder
property that is an ordered array of boot sources, each referenced by its
StructuredBootString. In addition, a DesiredBootDevices property lists a separate
ordered list of desired boot sources that might not be listed in the BootSources property. This is
useful for configuring boot from a specific SCSI or FC LUN or iSCSI target that might have not
been configured (and discovered by BIOS) yet.
As with the BIOS current configuration resource, the UEFI Boot Order current configuration resource
is read only (as evident by the allow header, which do not list PATCH as an allowed operation).
To change the UEFI Boot Order, you need to follow the link to a separate Settings resource that
you can perform a PATCH operation on that contains the pending UEFI Boot Order settings, and
32 Examples using the HP RESTful API for iLO
update that PersistentBootConfigOrder and/or the DesiredBootDevices properties in
that Settings resource. The settings remain pending until next reboot, and the results are reflected
back in the SettingsResults property in the UEFI Boot Order current configuration resource.
Prerequisites
• Minimum required session ID privileges: Configure
Changing UEFI boot order example
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child resource of type
HpServerBootSettings that allows PATCH operations (there might be more than one but for this exercise, just
choose the first one).
{ilo-ip-address}/rest/v1/Systems/1/BIOS/Boot/Settings
2. Obtain the UEFI boot order.
GET {ilo-ip-address}/rest/v1/Systems/1/BIOS/Boot/Settings
3. Create a new JSON object with the PersistentBootConfigOrder property and change the boot order.
4. Change the UEFI boot order. You only need to send the updated PersistentBootConfigOrder property in
the request body.
PATCH {ilo-ip-address}/rest/v1/Systems/1/BIOS/Boot/Settings
When the sever is reset, the new boot order is validated and used.
BIOS administrator password considerations
If you have enabled a BIOS administrator password, you must supply extra information upon a
BIOS Settings PATCH or PUT operation. The PATCH or PUT operation must include an extra HTTP
header:
HTTP Header Name Value
A string consisting of the uppercase SHA256 hex digest of the administrator password.
In Python this is
hashlib.sha256(bios_password.encode()).hexdigest().upper().
X-HPRESTFULAPI-AuthToken
Reset all BIOS and boot order settings to factory defaults
Reseting all BIOS and boot order settings to factory defaults
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child resource of type
HpBios that allows PATCH operations (there might be more than one but for this exercise, just choose the first one).
{ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
2. Obtain the BIOS and boot order settings.
GET {ilo-ip-address}/rest/v1/Systems/1/BIOS
3. Create a new JSON object with the RestoreManufacturingDefaults property and change the value to yes.
4. Reset the BIOS and boot order settings. You only need to send the updated RestoreManufacturingDefaults
property in the request body.
PATCH {ilo-ip-address}/rest/v1/Systems/1/BIOS
Power
Reset a server example
Python: See ex2_reset_server() in the Python example code.
Power 33
Server power control is a system-node-level entity, not a chassis-level control. For example, you
can turn on one node in a multi-node chassis. You control power by performing an HTTP operation
on a computer system node object. For more information about computer system node objects,
see “Computer system” (page 18).
Some operations in the interface are not truly RESTful GET, PUT, POST, DELETE, or PATCH. They
are called custom actions and are performed with an HTTP POST containing a specific request
payload. Typically, actions are defined when the action you want to perform is not adequately
represented by the properties available in the type. For example, a power button is not readable,
so you cannot GET the status of the power button. In this case, pressing the power button is an
action.
Actions are POST operations with an Action property that names the action to perform and zero
or more parameter properties.
Prerequisites
• Minimum required session ID privileges: Configure
Resetting a server example
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem that allows POST operations.
{ilo-ip-address}/rest/v1/Systems/1
2. Construct an Action object to submit to iLO.
{"Action":"Reset","ResetType":"ForceRestart"}
3. Change the Action and ResetType properties to {"Action":"Reset","ResetType":"ForceRestart"}.
4. Reset the server.
POST {ilo-ip-address}/rest/v1/Systems/1
The server resets and reboots.
34 Examples using the HP RESTful API for iLO
6 Error messages and registries in the HP RESTful API for
iLO
Error messages appear in several places in the HP RESTful API for iLO.
• An immediate response to an HTTP operation.
• A SettingsResult in the data model where other providers, such as BIOS, processed the
settings at some point and want to communicate status in the model.
All error cases use a basic error JSON structure called ExtendedError (ExtendedInfo in
Redfish), which has a Type of ExtendedError.0.9.5. The most important property in
ExtendedError is MessageID, a string containing a lookup key into a message registry.
MessageID helps to keep the iLO service small by keeping much of the explanatory text for an
error out of the code. Instead, iLO supplies an ExtendedError response, where the MessageID
provides enough information so that you can look up more details from another file.
For example, if you POST to the iLO license service to install an iLO license, but you supply an
incorrect key string, iLO responds with an error similar to the following:
HTTP response 400
{
"Type": "ExtendedError.0.9.5",
"MessageID": "iLO.1.0.InvalidLicenseKey"
}
HTTP response 400 is the standard RESTful API response to an error. In the example above, the
error is easy to understand, but some errors are not easy to understand. To display a more
meaningful error message, parse the string iLO.0.9.InvalidLicenseKey into the following
components:
• iLO.0.9—This is the base name of the message registry to consult. Look for a matching
registry file.
• InvalidLicenseKey—This is the lookup key into the message registry.
The search returns a result similar to the following:
"InvalidLicenseKey":{
"Description": "The supplied license key is not valid.",
"Message": "The supplied license key is not valid.",
"Severity": "Warning",
"NumberofArgs": 0,
"ParamTypes": [],
"Resolution": "Provide a valid license key."
}
Many error messages can also return parameters. These parameters might be plugged into the
strings in the registry to form detailed messages tailored to the instance of the error message.
Redfish: Redfish has an alternate error response. Consult the Redfish 1.0 specification and consult the ExtendedInfo
schema.
35
7 Creating clients and avoiding incorrect assumptions
When developing a client for the HP RESTful API, be sure to not code based upon assumptions
that are not guaranteed. The reason avoiding these assumptions is so important is that
implementations may vary across systems and firmware versions, and we want your code to work
consistently.
API Architecture
The HP RESTful API is a hypermedia API by design. This is to avoid building in restrictive assumptions
to the data model that will make it difficult to adapt to future hardware implementations. A
hypermedia API avoids these assumptions by making the data model discoverable via links between
resources.
The client should not interact with a URI as if it will remain static. Only specific top-level URIs (any
URI in this sample code) can be assumed as static.
All URIs, with the exception of known top-level URIs, must be discovered dynamically by following
the href links in the data model. Clients should not make assumptions about the URIs for the resource
members of a collection. For instance, the URI of a collection member will NOT always be
/rest/v1/.../collection/1, or 2. On Moonshot a System collection member might be
/rest/v1/Systems/C1N1.
Traversing the data model to find URIs
Although the resources in the data model are linked together, because of cross link references
between resources, a client may not assume the resource model is a tree. It is a graph instead, so
any crawl of the data model should keep track of visited resources to avoid an infinite traversal
loop.
A reference to another resource is any property called href (@odata.id in Redfish) no matter
whereit occurs in a resource.
An external reference to a resource outside the data model is referred to by a property called
"extref". Any resource referred to by extref should not be assumed to follow the conventions of the
API.
Type Names and Versions
Each resource has a Type property with a value of the format Typename.x.y.z where:
• x = major version - incrementing this is a breaking change to the schema.
• y = minor version - incrementing this is a non-breaking additive change to the schema.
• z = errata - non-breaking change. . For example alternate description text, spelling fixes, and
so forth.
On HTTP POST to Create new Resources
When POSTing to create a resource (e.g. create an account or session), a successful response
includes a Location HTTP header indicating the resource URI of the newly created resource. The
POST may also include a representation of the newly created object in a JSON response body
but may not. Do not assume the response body, but test it. It may also be an ExtendedError
object.
HTTP Redirect
All clients must correctly handle HTTP redirect (e.g. 308, 301, and so on.) iLO 4 will use redirection
as a way to alias portions of the data model and to migrate the data model to the Redfish specified
URIs (for example, /redfish/…).
36 Creating clients and avoiding incorrect assumptions
FUTURE: Asynchronous tasks
In the future some operations may start asynchronous tasks. In this case, the client should recognized
and handle HTTP 202 if needed and the Location header will point to a resource with task
information and status.
Schema vs. Implementation
The json-schema available at /rest/v1/Schemas governs the content of the resources, but keep
in mind:
• not every property in the schema is implemented in every implementation.
• some properties are schemed to allow both null and another type like string or integer.
Robust client code should check both the existence and type of interesting properties and fail
gracefully if expectations are not met.
Additional client information
Clients should always be prepared for:
• Unimplemented properties (for example, a property doesn't apply in a particular case)
• Null values in some cases if the value of a property is not currently known due to system
conditions
• HTTP status codes other than 200 OK. Can your code handle an HTTP 500 Internal Server
Error with no other info?
• URIs are case insensitive
• HTTP header names are case insensitive
• JSON Properties and Enum values are case sensitive
• A client should be tolerant of any set of HTTP headers the service returns
37
8 RESTful Events and the Event Service
Starting with iLO 4 2.30, iLO now features a new event subscription service that enables you to
subscribe to receive notifications when the REST data changes or when certain alerts occur. These
notifications are in the form of HTTPS POST operations to a URI of your choice.
The event service is located in the data model at /rest/v1/EventService. This resource includes a
link to a collection of subscriptions (called EventSubscriptions located at
/rest/v1/EventService/EventSubscriptions).
Subscribing for Events
In order to receive events, you must provide an HTTPS server accessible to iLO’s network with a
URI you designate as the target for iLO-initiated HTTPS POST operations.
Construct a JSON object conforming to the type ListenerDestination (see example) and
POST this to the collection indicated by the EventSubscriptions link at
/rest/v1/EventService/EventSubscriptions. If you receive an HTTP 201 Created
response, a new subscription has been added. Note that iLO does not test the destination URI
during this phase, so if the indicated URI is not valid, this will not be flagged until events are emitted
and the connection to the destination fails.
Example 2 Example POST payload to EventSubscriptions collection (ListenerDestination)
{
"Destination": "https://myeventreciever/eventreceiver",
"EventTypes": [
"ResourceAdded",
"ResourceRemoved",
"ResourceUpdated",
"StatusChange",
"Alert"
],
"HttpHeaders": {
"Header”:”HeaderValue”
},
"TTLCount": 1440,
"TTLUnits": "minutes",
"Context": "context string",
"Oem": {
"Hp": {
"DeliveryRetryIntervalInSeconds": 30,
"RequestedMaxEventsToQueue": 20,
"DeliveryRetryAttempts": 5,
"RetireOldEventInMinutes": 10
}
}
}
Much of the above content depends entirely upon your needs and setup:
• Destination must be an HTTPS URI accessible to iLO’s network.
• EventTypes in the example is everything but you could remove types from the array.
• HttpHeaders gives you an opportunity to specify any arbitrary HTTP headers you need for
the event POST operation. Note that the subscription is readable via GET to an authorized
iLO user.
• Context may be any string.
38 RESTful Events and the Event Service
Consult the ListenerDestination schema for more details on each property. The subscription
will automatically expire after the TTL information specified and must be renewed.
Subscribing for Events 39
9 Troubleshooting
Resetting the HP RESTful API
HP ProLiant Gen9 servers could possibly experience a RESTful API error during system boot that
results in inability to configure the BIOS settings using the RESTful API and you can use this
workaround to resolve it. In addition, the following persistent error message might display during
system boot (POST) and is logged to the Integrated Management Log:
335 HP RESTful API Error- RESTful API PUT request failed (HTTP: Status
Code = 404)
With iLO firmware v2.20 or later, you can reset the HP REST API. You do this through the HP
RESTful API using any 3rd party REST web client, the HP RESTful interface tool, or from the HP
Embedded UEFI shell restclient command.
Procedure 1 Resolution 1: resetting the HP RESTful API using a 3rd party REST web client:
1. Execute a POST operation to the resource at URI <ilo-ip>/rest/v1/managers/1 with
the following JSON in the request body.
--------------- Copy Start ----------------
{
"Action":"ClearRestApiState",
"Target":"/Oem/Hp"
}
---------------- Copy End -----------------
2. Restart the server.
For more information on how to use a 3rd party REST web client, see Managing HP Servers Using
the HP RESTful API at http://www.hp.com/go/restfulapi.
Procedure 2 Resolution 2: Resetting the HP RESTful API using the HP RESTful Interface Tool
1. Download and install the HP RESTful Interface Tool. For more information on using this tool,
refer to http://www.hp.com/go/resttool.
2. Copy and paste the following JSON into a text file and save it as
hprest_tool_clear_api.json.
--------------- Copy Start ----------------
{
"path": "/rest/v1/managers/1",
"body": {
"Action":"ClearRestApiState",
"Target":"/Oem/Hp"
}
}
---------------- Copy End -----------------
3. Start the hprest tool.
hprest
4. Log in to iLO.
hprest> login <ilo-ip>
5. Run the following command, pointing to the hprest_tool_clear_api.json file.
hprest> rawpost hprest_tool_clear_api.json
6. Restart the server.
Procedure 3 Resolution 3: resetting the HP RESTful API using the HP Embedded UEFI Shell
restclient command
1. Enter the Embedded UEFI Shell. For more information, refer to the HP UEFI Shell User Guide
at http://www.hp.com/go/proliant/uefi.
40 Troubleshooting
2. Copy and paste the following JSON into an ASCII text file save it as clear_api.json on
FAT formatted USB media.
--------------- Copy Start ----------------
{
"Action":"ClearRestApiState",
"Target":"/Oem/Hp"
}
--------------- Copy End ------------------
3. Attach the USB media to the server.
4. Turn on the server and boot to the HP Embedded UEFI Shell.
5. At the UEFI shell prompt, use the partitions command to find the file system that corresponds
to the USB media. For example, FS0, FS1, and so on.
6. To switch to the file system, type the file system name (for example, shell>FS0: ).
7. Execute the following command:
Fs0:> restclient –m POST –uri “/rest/v1/managers/1” –i clear_api.json
8. Restart the server.
Procedure 4 Resolution 4: Resetting the HP RESTful API using the iLO SSH CLI
1. Open an SSH connection with iLO, log in using an account with administrator privileges. For
more information, see the HP iLO 4 Scripting and Command Line Guide at http://
www.hp.com/go/iLO.
2. At the CLI prompt, execute the command oemhp_clearRESTAPIstate. Note that this
command might take a few seconds to complete.
3. Restart the server.
Resetting the HP RESTful API 41
10 HP RESTful API functionality for Gen9 servers
The following table lists the additional REST API functionality available for Gen9 servers running
iLO 4 2.30 as compared to Gen8 servers running iLO 4 2.30.
# UEFI enhanced memory detail
/rest/v1/Systems/{item}/Memory/{item} HpMemory.1.0.0 #/Manufacturer
# UEFI enhanced PCI Device detail
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/ClassCode
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/DeviceID
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/DeviceInstance
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/DeviceSubInstance
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/SegmentNumber
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/StructuredName
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/SubclassCode
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/SubsystemDeviceID
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/SubsystemVendorID
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/UEFIDevicePath
/rest/v1/Systems/{item}/PCIDevices/{item} HpServerPciDevice.1.0.0 #/VendorID
# UEFI PCI Slot Detail
/rest/v1/Systems/{item}/PCISlots/{item} HpServerPCISlot.1.0.0 #/UEFIDevicePath
# BIOS-related resources
/rest/v1/Systems/{item}/SecureBoot HpSecureBoot.1.0.0
/rest/v1/Systems/{item}/bios HpBios.1.2.0
/rest/v1/Systems/{item}/bios/Settings HpBios.1.2.0
/rest/v1/Systems/{item}/bios/iScsi/Settings HpiSCSISoftwareInitiator.1.1.0
/rest/v1/Systems/{item}/bios/Mappings HpBiosMapping.1.2.0
/rest/v1/Systems/{item}/bios/iScsi/BaseConfigs HpBaseConfigs.0.10.0
/rest/v1/Systems/{item}/bios/iScsi HpiSCSISoftwareInitiator.1.1.0
/rest/v1/Systems/{item}/bios/Boot/Settings HpServerBootSettings.1.2.0
/rest/v1/Systems/{item}/bios/BaseConfigs HpBaseConfigs.0.10.0
# PCI Device firmware versions
FwSwVersionInventory.1.0.0
#/Current/{PCIDeviceID}[]/ImageSizeBytes
/rest/v1/Systems/{item}/FirmwareInventory
FwSwVersionInventory.1.0.0
#/Current/{PCIDeviceID}[]/Key
/rest/v1/Systems/{item}/FirmwareInventory
FwSwVersionInventory.1.0.0
#/Current/{PCIDeviceID}[]/Location
/rest/v1/Systems/{item}/FirmwareInventory
FwSwVersionInventory.1.0.0
#/Current/{PCIDeviceID}[]/Updateable
/rest/v1/Systems/{item}/FirmwareInventory
42 HP RESTful API functionality for Gen9 servers
FwSwVersionInventory.1.0.0
#/Current/{PCIDeviceID}[]/VersionString
/rest/v1/Systems/{item}/FirmwareInventory
# Gen9 new firmware components
FwSwVersionInventory.1.0.0
#/Current/SASProgrammableLogicDevice[]/Location
/rest/v1/Systems/{item}/FirmwareInventory
FwSwVersionInventory.1.0.0
#/Current/SASProgrammableLogicDevice[]/VersionString
/rest/v1/Systems/{item}/FirmwareInventory
FwSwVersionInventory.1.0.0
#/Current/StorageBattery[]/Location
/rest/v1/Systems/{item}/FirmwareInventory
FwSwVersionInventory.1.0.0
#/Current/StorageBattery[]/VersionString
/rest/v1/Systems/{item}/FirmwareInventory
HpServerChassis.1.0.0
#/Oem/Hp/Firmware/SASProgrammableLogicDevice/Current/VersionString
/rest/v1/Chassis/{item}
43
11 Support and other resources
Information to collect before you contact HP
Be sure to have the following information available before you contact HP:
• Software product name
• Hardware product model number
• Operating system type and version
• Applicable error message
• Third-party hardware or software
• Technical support registration number (if applicable)
How to contact HP
Use the following methods to contact HP technical support:
• See the Contact HP worldwide website:
http://www.hp.com/go/assistance
• Use the Get Help from HP link on the HP Support Center website:
http://www.hp.com/go/hpsc
• In the United States, call +1 800 334 5144 to contact HP by telephone. This service is available
24 hours a day, 7 days a week. For continuous quality improvement, conversations might be
recorded or monitored.
Software Technical Support and Update Service
All HP iLO licenses include one or three years of 24x7 HP Software Technical Support and Update
Service. This service provides access to HP technical resources for help in resolving software
implementation or operational problems. The service also provides access to software updates
and reference manuals either in electronic form or on physical media as they are made available
from HP.
For more information, see the iLO QuickSpecs document at the following website: http://
www.hp.com/go/qs.
How to use Software Technical Support and Update Service
After you are registered, you will receive a service contract in the mail. The contract contains the
Customer Service phone number and your SAID. You will need your SAID when you call for
technical support. By using your SAID, you can also go to the HP Support Center website to view
your contract online.
HP Support Center
Join the discussion. The HP Support Center at http://www.hp.com/go/hpsc is a community-based,
user-supported tool for HP customers to participate in discussions among the customer community
about HP products. For discussions related to iLO Advanced and iLO Advanced for BladeSystem
software, see the Management Software and System Tools area.
44 Support and other resources
HP authorized resellers
For the name of the nearest HP authorized reseller, see the following sources:
• In the United States, see the HP U.S. service locator website:
http://www.hp.com/service_locator
• In other locations, see the Contact HP worldwide website:
http://www.hp.com/go/assistance
Related information
Documents
• HP RESTful API Data Model Reference
• HP iLO 4 Scripting and Command Line Guide
• HP iLO 4 Release Notes
• HP UEFI System Utilities User Guide
• HP ProLiant Gen9 Troubleshooting Guide, Volume I: Troubleshooting
• HP iLO Federation User Guide
• HP Service Pack for ProLiant Quick Start Guide
Websites
• HP ProLiant Gen9 Server Management: http://www.hp.com/go/proliantgen9/docs
• HP UEFI: http://www.hp.com/go/ProLiantUEFI/docs
• HP Insight Remote Support: www.hp.com/go/insightremotesupport/docs
• HP Service Pack for ProLiant: http://www.hp.com/go/spp/documentation
• HP iLO 4: http://www.hp.com/go/ilo/docs
• HP iLO University videos: http://www.hp.com/go/ilo/videos
• HP Systems Insight Manager: http://www.hp.com/go/hpsim
• HP Onboard Administrator: http://www.hp.com/go/oa
• HP VMware Vibs Depot:http://vibsdepot.hp.com
HP authorized resellers 45
12 Documentation feedback
HP is committed to providing documentation that meets your needs. To help us improve the
documentation, send any errors, suggestions, or comments to Documentation Feedback
(docsfeedback@hp.com). Include the document title and part number, version number, or the URL
when submitting your feedback.
46 Documentation feedback