# Managing HP Servers Using the HP RESTful API for ILO

# Contents

<A href="displays.html#5">Introduction<br></a><A href="displays.html#6">Redfish 1.0 conformance<br></a><A href="displays.html#7">Learning about REST APIs architected using HATEOAS</a><br>
<A href="displays.html#7">Key benefits of the HP RESTful API<br>Resource operations<br></a><A href="displays.html#8">Return codes</a><br>
<A href="displays.html#9">Get started using the HP RESTful API</a><br>
<A href="displays.html#9">HP RESTful Interface Tool and Python Examples<br>Perform your first REST API operation</a><br>
<A href="displays.html#10">Using CURL<br>HTTP response headers<br></a><A href="displays.html#11">Root JSON object</a><br>
<A href="displays.html#12">Type and resource version<br>HP OneView Information<br>Links<br>Navigating the data model</a><br>
<A href="displays.html#14">Basic Authentication<br></a><A href="displays.html#15">Session management<br></a><A href="displays.html#16">Navigating the data model</a><br>
<A href="displays.html#16">Collections<br></a><A href="displays.html#18">Computer system<br>Chassis<br></a><A href="displays.html#19">Manager</a><br>
<A href="displays.html#19">Schemas</a><br>
<A href="displays.html#19">Finding message registries and schema</a><br>
<A href="displays.html#19">Offline .zip file in HP Service Pack for ProLiant</a><br>
<A href="displays.html#20">Handling Schema Version: Forward and backward compatibility</a><br>
<A href="displays.html#21">Examples using the HP RESTful API for iLO</a><br>
<A href="displays.html#21">Accessing the HP RESTful API for iLO using Python<br>BIOS</a><br>
<A href="displays.html#21">About BIOS</a><br>
<A href="displays.html#22">Changing settings and understanding SettingsResults<br>Reading BIOS Defaults<br></a><A href="displays.html#23">Attribute registry</a><br>
<A href="displays.html#26">Update the BIOS passwords example<br>Update the BIOS settings example<br></a><A href="displays.html#27">Enable BIOS UEFI Secure Boot example<br>Revert BIOS UEFI settings to default example<br></a><A href="displays.html#28">Configure the iSCSI Software Initiator example</a><br>
<A href="displays.html#29">Boot settings</a><br>
<A href="displays.html#30">UEFI boot structured name string<br></a><A href="displays.html#32">Change UEFI boot order example<br></a><A href="displays.html#33">BIOS administrator password considerations<br>Reset all BIOS and boot order settings to factory defaults</a><br>
<A href="displays.html#33">Power</a><br>
<A href="displays.html#33">Reset a server example</a><br>
<A name=4></a><A href="displays.html#35">Error messages and registries in the HP RESTful API for iLO<br></a><A href="displays.html#36">Creating clients and avoiding incorrect assumptions<br></a><A href="displays.html#38">8 RESTful Events and the Event Service</a><br>
<A href="displays.html#38">Subscribing for Events</a><br>
<A href="displays.html#40">Troubleshooting</a><br>
<A href="displays.html#40">Resetting the HP RESTful API</a><br>
<A href="displays.html#42">HP RESTful API functionality for Gen9 servers<br></a><A href="displays.html#44"> Support and other resources</a><br>
<A href="displays.html#44">Information to collect before you contact HP<br>How to contact HP<br>Software Technical Support and Update Service</a><br>
<A href="displays.html#44">How to use Software Technical Support and Update Service</a><br>
<A href="displays.html#44">HP Support Center<br></a><A href="displays.html#45">HP authorized resellers<br>Related information</a><br>
<A href="displays.html#46">Documentation feedback</a><br>
<hr></p>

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

<p><br>
<a href="https://cloud.githubusercontent.com/assets/14893045/10441360/c25f7956-7115-11e5-9268-02335335b388.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/14893045/10441360/c25f7956-7115-11e5-9268-02335335b388.PNG" alt="basic authentication" style="max-width:100%;"></a><br></p>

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

## Root JSON object
Here is the full version of the above JSON response (edited for length):
<p><br>
<a href="https://cloud.githubusercontent.com/assets/14893045/10441352/c2524bbe-7115-11e5-820f-11bc5e0619bd.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/14893045/10441352/c2524bbe-7115-11e5-820f-11bc5e0619bd.PNG" alt="root json object" style="max-width:100%;"></a><br></p>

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
<br>
<a href="https://cloud.githubusercontent.com/assets/14893045/10441360/c25f7956-7115-11e5-9268-02335335b388.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/14893045/10441360/c25f7956-7115-11e5-9268-02335335b388.PNG" alt="basic authentication" style="max-width:100%;"></a><br>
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

A description of each form follows:
* Form 1 is a fully modifiable collection that requires you to iterate by using the GET command
for each href in the Member array. This is the most flexible and generic form, but is less efficient
because it requires more HTTP operations to fully iterate. Collections of this form might allow
POST to create items, and the child resources might allow DELETE to remove items. The
children might allow PATCH to modify items. This form of a collection is used with Sessions
and Accounts for which creation and deletion of members are supported and iteration of the
collection is less important.
* Form 2 is a variant of Form 1 and includes an Items array that contains either a subset or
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

## Computer system
ComputerSystems represent compute nodes in the data model. A ProLiant DL rack server may have
a single compute node while a fully loaded Moonshot chassis may contain 180 compute nodes.
For an example of how to iterate all the ComputerSystem resources in the data mode:

Python: See ex1_change_bios_setting() in the Python example code. This uses the top-level loop using the
collection iteration function with /rest/v1/Systems.

<p><br>
<a href="https://cloud.githubusercontent.com/assets/14893045/10441347/c24812b6-7115-11e5-8744-5b4094546d1a.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/14893045/10441347/c24812b6-7115-11e5-8744-5b4094546d1a.PNG" alt="computer system" style="max-width:100%;"></a><br></p>

## Chassis
Chassis represent physical or virtual containers for compute resources. For instance, a ProLiant DL
rack server has a single chassis representing the metal container of the server. Chassis resources
describe the physical aspects of the server. For an example of how to iterate all the Chassis resources
in the data mode:
**NOTE: **Python: See ex29_get_PowerMetrics_Average() in the Python example code.

After you GET a chassis object, you can see the attributes, including ChassisType, shared
properties from the system (for example, AssetTag), and dimension information.
The ChassisType is overloaded to a variety of things, so Chassis can be within another
Chassis. For example, a blade chassis is within a blade enclosure chassis, which is within a
rack—also considered a chassis. The contains and contained by relationships are in the
links section of the chassis object.

# Manager
The Manager resource represents iLO 4 itself. For an example of how to iterate all the Manager
resources in the data mode:
Python: See ex7_find_iLO_MAC_address() in the Python example code.

**NOTE: **The top level loop using the collection iteration function with /rest/v1/Managers.
After you GET the iLO object, including Manager, you can see the attributes, including Model
and Firmware information and links to various iLO services. Services include the license service,
network service, and iLO NIC information and configuration resources.

# Schemas
Each resource type has a schema file that defines the form of the object, allowed properties,
required properties, types, and other information. The data model uses the draft 4 JSON Schema
standard to do this. For more information, see: http://json-schema.org. To download a package
for Python schema validation see: https://github.com/Julian/jsonschema. Packages are available
for other languages to validate resources against the corresponding schema. This is part of the
strategy to leverage industry-standard tool chains.
Schema defines the class of resource and each instance of the class might implement a subset of
the available properties. A client must be aware that not every property in the schema is implemented
in every instance. Omissions might be the result of one or more of the following:
* The property might not apply to a specific HP server model.

**NOTE: **Each property is identified as readonly = true or readonly = false. This indicates
that a PATCH operation can be performed on the property, but only if the resource has an Allow
header that allows PATCH. Two resources might share the same Type but have different Allow
headers, that allow or disallow a PATCH operation, even for properties that are readonly =
false.

### Finding message registries and schema
There are two methods, online and offline, for finding the schema defines the data in the HP RESTful
API. Online, means the schema information is available by performing a GET operation to iLO.
Offline means the schema files are available on the HP ProLiant Support Pack DVD.

### Offline .zip file in HP Service Pack for ProLiant
The HP Service Pack for ProLiant (SPP) contains a folder called hp_restful_api which contains
several ZIP files consisting of the schema and registries of the HP RESTful API.
Within this .zip file is a structure identical to the structure found in the RESTful interface on iLO
except that you begin the search by reading either /Schemas/index.json or
/Registries/index.json. The format of these two index.json files matches the
SchemaFile.0.9.5 format of the iLO resources referenced by /rest/v1.Schemas/href.
In addition, the SPP contains a .zip file of the published schemas and registries for the UEFI BIOS
of each supported ProLiant server. Those .zip files are named as
hp-rest-classes-bios-P89-1.00_07_11_2014.zip, where the P89 is the ROM family
name (for each ProLiant system), and the 1.00-07_011_2014 is the ROM version and date.
To download the offline schema and registry .zip files, see: www.hp.com.

### Handling Schema Version: Forward and backward compatibility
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
property. 
For example: "title": "EthernetInterface.1.0.0", "oldtitle": "EthernetNetworkInterface.0.92.0",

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

# Examples using the HP RESTful API for iLO
This section contains examples to complete a specific task using the HP REST API for iLO.

## Accessing the HP RESTful API for iLO using Python
Python is a popular language for REST API development and includes powerful tools for rest queries.
The following is a simple example of a python query to the ServiceRoot resource:

<p><br>
<a href="https://cloud.githubusercontent.com/assets/14893045/10441354/c258fa68-7115-11e5-9dc4-12654aa90f60.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/14893045/10441354/c258fa68-7115-11e5-9dc4-12654aa90f60.PNG" alt="accessing the hp restful api for ilo using python - copy" style="max-width:100%;"></a><br></p>

This is a simple request example that shows the basic libraries involved and how to properly form
the request. There are many additional parameters that can be used to tighten or loosen the security
around SSL and the certificate verification process. The httplib documentation provides a more
robust picture of the libraries capabilities.
Beyond the built-in libraries like httplib, there are many other popular libraries available for Python
to perform REST operations. The requests library is one of the most popular HTTP python libraries
available today, and is also well suited for REST API development.
To see a more complete set of how to use Python with the HP RESTful API, review the set of examples
at https://github.com/HewlettPackard/python-proliant-sdk .

## BIOS
The examples in this section are not applicable to Moonshot servers running iLO Chassis Manager.

Python: See ex1_change_bios_setting() in the Python example code this demonstrates finding the BIOS settings
and PATCHing new values.

**NOTE:** The HP RESTful API for iLO can be used to change BIOS settings on HP ProLiant Gen9
servers or later.

## About BIOS
To GET the current BIOS configuration:
The HP RESTful API for iLO enables a UEFI BIOS configuration. BIOS is a system-level entity on
current architectures. The link to the BIOS configuration is from the computer system node object.
SystemCollection = GET /rest/v1/Systems
For each item in SystemCollection.links.Member # this is a collection
System = GET item.href
BIOS = GET System.Oem.Hp.links.BIOS.href
Accessing the HP RESTful API for iLO using Python 21

<p><br>
<a href="https://cloud.githubusercontent.com/assets/14893045/10441353/c258f7de-7115-11e5-9508-c271e023b1e6.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/14893045/10441353/c258f7de-7115-11e5-9508-c271e023b1e6.PNG" alt="about bios" style="max-width:100%;"></a><br></p>
The result of the GET BIOS operation is in a flat object. You cannot use PATCH to update a property
value. You can only perform GET operations on this resource.

### Changing settings and understanding SettingsResults
The current configuration object for BIOS is read only. This object contains a link to a Settings
resource that you can perform a PATCH operation on, which is the pending settings. If you GET
the Settings resource, you will see that it allows PATCH commands. You can change properties
and then PATCH them back to the Settings URI. Changes to settings do not take effect until the
server is reset. Before the server is reset, the current and pending settings are independently
available. After the server is reset, the pending settings are applied and you can view any errors
in the SettingsResults property on the main object.
Using two separate resources offers the following benefits:
* Enables offline components (for example, BIOS) to process changes to settings in a deferred
manner.
* Allows current and pending values to remain available for review until the offline component
processes the pending settings.
* Avoids the need for complex job queues.

## Reading BIOS Defaults
The BIOS current configuration object contains a link to a separate read-only object, the
BaseConfigs, which list the BIOS default settings. You can GET the BIOS BaseConfigs resource:
SystemCollection = GET /rest/v1/Systems
For each item in SystemCollection.links.Member # this is a collection
System = GET item.href
BIOS = GET System.Oem.Hp.links.BIOS.href
BaseConfig = GET BIOS.links.BaseConfigs.href

<p><br>
<a href="https://cloud.githubusercontent.com/assets/14893045/10441357/c25e9d60-7115-11e5-9d8b-7ca2e4cc4f86.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/14893045/10441357/c25e9d60-7115-11e5-9d8b-7ca2e4cc4f86.PNG" alt="attribute registry" style="max-width:100%;"></a><br></p>

Notice that BaseConfigs contains an array of default sets (or base configuration sets). Each
base config set contains a list of BIOS properties and their default values. The default base config
set contains the BIOS manufacturing defaults. It is possible for BaseConfigs to contain other sets,
like default.user for user custom defaults.

## Attribute registry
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
  
**IMAGE**


* **Attributes**: List of BIOS attributes (settings) and their meta-data, including:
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
* **Menus**: Array containing the BIOS attributes menus and their hierarchy. This can be used (for
instance) to build a user interface that resembles the local BIOS Setup, or to group properties
that are related such as ProcessorOptions and UsbOptions.
* **Dependencies**: Array containing a list of dependencies of BIOS attributes on this server. This
includes inter-setting dependencies that might cause one BIOS setting to change its value or
its ReadOnly property based on the value of another BIOS setting.
• **BaseConfigs**: Array containing a list of default manufacturing settings of BIOS attributes. This
is equivalent to reading the BaseConfigs resource and parsing the object named default.
Update the BIOS passwords example
To change the Administrator and Power On passwords, you must change two properties for each
password:
• **Administrator password**: Set AdminPassword to the new password and OldAdminPassword
to the old password.
• **Power On password**: Set PowerOnPassword to the new password and
OldPowerOnPassword with the old password.
If you the old password is not set, you must use a blank string ("") for the old password property.

## Updating the Administrator BIOS password example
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

## Update the BIOS settings example
### Prerequisites
• Minimum required session ID privileges: Configure
**Updating the BIOS settings example**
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

## Enable BIOS UEFI Secure Boot example
### Prerequisites
• Minimum required session ID privileges: Configure
**Enabling BIOS UEFI Secure Boot example**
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

## Revert BIOS UEFI settings to default example
The BIOS Settings resource supports a special feature that allows you to revert BIOS settings to
default for the selected resource. This is accomplished by performing the PATCH or PUT operation
on a special property in the BIOS settings object: {"BaseConfig": "default"}. This can be
combined with other property sets to first set default values and then set specific settings all in one
operation.

**NOTE: The BaseConfig property might not already exist in the BIOS or BIOS Settings resources.**
To determine if the BIOS resource supports reverting the settings to default, GET the BIOS
BaseConfigs resource, and view the Capabilities property.

### Prerequisites
• Minimum required session ID privileges: Configure
**Revert BIOS UEFI settings to default example**
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child resource of type
HpBios that allows PUT operations (there might be more than one but for this exercise, just choose the first one).
{ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
2. Obtain the BIOS UEFI settings.
GET {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
3. Change or add the BaseConfig property to {"BaseConfig":"default"} in the response body.
4. Update the BIOS UEFI settings.
PUT {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
When the sever is reset, the BIOS UEFI settings are reverted to default.
**NOTE**:
* You might also view the default values for BIOS settings by finding the resource type HpBaseConfigs.
{ilo-ip-address}/rest/v1/Systems/1/BIOS/BaseConfigs
* BaseConfig can be combined with other property values to first reset everything to default and then apply some
specific settings in one operation.

## Configure the iSCSI Software Initiator example

The iSCSI Software Initiator allows you to configure an iSCSI target device to be used as a boot<br>source. The BIOS current configuration object contains a link to a separate resource of type<br>HpiSCSISoftwareInitiator. The BIOS current configuration resource and the iSCSI Software<br>Initiator current configuration resources are read-only. To change iSCSI settings, you need to follow<br>another link to the Settings resource, which allows PUT and PATCH operations.<br>

The iSCSI target configurations are represented in an iSCSIBootSources property, that is an<br>array of objects, each containing the settings for a single target. The size of the array represents<br>the total number of iSCSI boot sources that can be configured at the same time. Many mutable<br>properties exist, including iSCSIBootAttemptInstance, which can be set to a unique integer<br>in the range [1, <i>N</i>], where <i>N </i>is the boot sources array size. By default, this <i>instance number </i>is 0<br>for all objects, indicating that the object should be ignored when configuring iSCSI.<br>

Each object also contains two read-only properties--StructuredBootString and<br>UEFIDevicePath, which are only populated after the target has been successfully configured<br>as a boot source. More information about each property is available in the corresponding schema.<br>

The iSCSI initiator name is represented by the iSCSIInitiatorName property.<br>
An additional read-only property, iSCSINicSources, is only shown in the iSCSI current<br>configuration resource. This property is an array of strings representing the possible NIC instances<br>that can be used as targets for iSCSI boot configuration. To confirm which NIC device each string<br>corresponds to, it is recommended to cross-reference two other resources:<br><br>
* A resource of type HpBiosMapping can be found through a Mappings link in the BIOS<br>current configurations resource. Within its BiosPciSettingsMappings property is an<br>array of mappings between BIOS-specific device strings (such as the NIC source string) and<br>a CorrelatableID string that can be used to refer to the same device in non-BIOS contexts.<br>
<br>
* A collection of HpServerPciDevices may be found through a PCIDevices link in the<br>ComputerSystem resource. The specific PCI device corresponding to the NIC instance can<br>be found by searching for the CorrelatableID that will usually match a UEFIDevicePath.<br>Once the HpServerPciDevice resource is found, you have access to all the human-readable<br>properties useful for describing a NIC source.<br>

Changing the iSCSIBootSources and iSCSIInitiatorName settings can be done through<br>PATCH operations, very similar to how HpBios settings are changed. However, whereas all BIOS<br>settings are located in a single flat object, iSCSI settings are nested into arrays and sub-objects.<br>When doing a PATCH operation, use empty objects ({}) in place of those boot source objects that<br>you do not want to alter.<br>
28<br>
Examples using the HP RESTful API for iLO<br>
<hr>
<A name=29></a>**Example 1 Configuring the iSCSI Software Initiator example**<br>
This example covers a situation where you have configured two iSCSI boot sources, and you would<br>like to edit some existing settings, and add a third source.

1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child<br>resource of type HpiSCSISoftwareInitiator that allows PATCH operations.<br>
{ilo-address}/rest/v1/Systems/1/BIOS/iSCSI/Settings<br>
2. Inspect the existing iSCSIBootSources array. You need to inspect the<br>iSCSIBootAttemptInstance property of each object to find the boot sources you are<br>prefer to change.<br>
Existing example resource:<br>
{<br> &quot;iSCSIBootSources&quot;: [<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 1,<br> ...<br> },<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 2,<br> ...<br> },<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 0,<br> ...<br> },<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 0,<br> ...<br> }<br> ],<br> ...<br> }<br>
3. Create a new JSON object with the iSCSIBootSources property.<br>
{<br> &quot;iSCSIBootSources&quot;: [<br> {},<br> {<br> &quot;iSCSIConnectRetry&quot;: 2<br> },<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 3,<br> &quot;iSCSIBootAttemptName&quot;: &quot;Name&quot;,<br> &quot;iSCSINicSource&quot;: &quot;NicBootX&quot;,<br> ...<br> },<br> {}<br> ]<br> }<br>
Use an empty object in the position of instance 1 to indicate that it should not be modified.<br>Use an object in the position of instance 2 containing the properties that should be modified--all<br>omitted properties will remain unmodified.<br>
To add a new boot source, find any position of instance 0 and replace it with an object<br>containing all the new settings, and most importantly, a new unique value of<br>iSCSIBootAttemptInstance.<br>
4. Change the iSCSI software initiator settings.<br>
PATCH {ilo-address}/rest/v1/Systems/1/BIOS/iSCSI/Settings<br>

## Boot settings<br>
29<br>
<hr>
<A name=30></a>Boot settings<br>
### UEFI boot structured name string<br>
This UEFI boot structured name string is unique and represents each UEFI boot option in the system.<br>Software can identify and manipulate devices using the string's fixed format as defined in this<br>specification. Software can assume that the string unique for each boot device in the UEFI BootOrder.<br>
The UEFI boot structured name string is divided into sections separated by `.' characters, using the<br>following format:<br>
<i>&lt;DeviceType&gt;</i>.<i>&lt;Location&gt;</i>.<i>&lt;Instance&gt;</i>.<i>&lt;Sub-instance&gt;</i>.<i>&lt;Qualifier&gt;</i><br>
*** DeviceType**: The first section describes the device type (For example, HD, CD, NIC, and PCI.).<br>
* **Location**: The second and the third section together describes the location of the device (For<br>example, Slot.7 or Emb.4).<br>
* **Instance**: The third section is used with the <i>Location </i>section to describe the device location<br>(for example, the slot number or embedded instance number).<br>
* **Sub-instance**: The fourth section is optional, and is used as a sub-instance number in case of<br>multiple boot options using the same instance. For example, this can be the port number for<br>a multi-port NIC.<br>
* **Qualifier**: The fifth section is optional, and describes the logical protocol (for example, IPv4,<br>IPv6, and iSCSI).<br>
The Structured Boot String information is part of the BootSources[]property in the<br>HpServerBootSettings object and the StructuredName property in the<br>HpServerPciDevice object.<br>


**Table 1 Examples**

Table 1 Examples | 
------------- | -------------
HD.Emb.4.2  | Successful operation
NIC.Slot.7.2.IPv4  | Client-side error with error message returned
5xx  | iLO error with error message returned


<A name=31></a>Table 2 Examples of currently supported Structured Boot Strings <i>(continued)</i><br>
Structure Boot String<br>
Device Type<br>
Location<br>
Instance<br>
Sub instance<br>
Qualifier<br>
Examples<br>
SATA Hard Drive Embedded<br>
SATA port # 1<br>
HD.Emb.1.1<br>
SATA Controller<br>
Embedded<br>
Controller Instance 1<br>
SATA.Emb.1.1<br>
All other storage<br>
Embedded<br>
1<br>
1<br>
Storage.Emb.1.1<br>
controllers (FC,<br>SAS, etc...)<br>
Slot<br>
Slot #<br>
1<br>
Storage.Slot.1.1<br>
Network Adapter LOM<br>
NIC number<br>
Port number<br>
IPv4 or IPv6 or<br>
NIC.LOM.1.2.IPv4<br>
1 for 1st NIC<br>
iSCSI or<br>
NIC.LOM.1.2.IPv6<br>
2 for 2nd NIC<br>
FCoE<br>
FlexibleLOM<br>
FlexibleLOM<br>
Port number<br>
IPv4 or IPv6 or<br>
NIC.FlexLOM.2.1.IPv4<br>
number<br>
iSCSI or<br>
NIC.FlexLOM.2.1.IPv6<br>
1 for 1st FlexLOM<br>
FCoE<br>
2 for 2nd FlexLOM<br>
Slot<br>
Slot number<br>
Port number<br>
IPv4 or IPv6 or<br>
NIC.Slot.3.2.Ipv4<br>
iSCSI or<br>
FCoE<br>
Fiber Channel<br>
Slot<br>
Slot number<br>
Port number<br>
IPv4 or IPv6 or<br>
PCI.Slot.3.1<br>
Adapter<br>
iSCSI or<br>
FCoE<br>
OS Boot entry<br>
Slot<br>
Incremental<br>
HD.Emb.1.2<br>
(such as<br>
Embedded<br>
HD.Slot.1.2<br>
"Windows Boot<br>Manager")<br>
USB Key<br>
Front USB<br>
USB Port #<br>
Incremental by<br>
HD.FrontUSB.1.1<br>
LUN<br>
Rear USB<br>
USB Port #<br>
Incremental by<br>
HD.RearUSB.1.1<br>
LUN<br>
Internal USB<br>
USB Port #<br>
HD.InternalUSB.1.1<br>
iLO virtual media<br>
HD.Virtual.1.1<br>
ISO image<br>
iLO virtual media<br>
CD.Virtual.2.1<br>
Virtual Install Disk Embedded store<br>
USB Port #<br>
HD.VirtualUSB.1.1<br>
(VID)<br>
Embedded User<br>
Embedded store<br>
USB Port #<br>
HD.VirtualUSB.2.1<br>
Partition<br>
USB CD/DVD<br>
Front USB<br>
USB Port #<br>
CD.FrontUSB.1.1<br>
Rear USB<br>
USB Port #<br>
CD.RearUSB.1.1<br>
Internal USB<br>
USB Port #<br>
CD.InternalUSB.1.1<br>
SD card<br>
SD slot<br>
USB Port #<br>
HD.SD.1.1<br>
Floppy<br>
Front USB<br>
USB Port #<br>
FD.FrontUSB.1.1<br>
Rear USB<br>
FD.RearUSB.1.1<br>
Embedded UEFI<br>
Embedded<br>
1<br>
1<br>
Shell.Emb.1.1<br>
Shell<br>
Boot settings<br>
31<br>
<hr>
<A name=32></a>Table 2 Examples of currently supported Structured Boot Strings <i>(continued)</i><br>
Structure Boot String<br>
Device Type<br>
Location<br>
Instance<br>
Sub instance<br>
Qualifier<br>
Examples<br>
UEFI applications Embedded<br>
1<br>
Incremental<br>
App.Emb.1.1<br>
(embedded in the<br>
App.Emb.1.2<br>
ROM firmware)<br>
App.Emb.1.3<br>
(Diag, System<br>Utility, etc..)<br>
File<br>
URL<br>
Different URL<br>
1<br>
File.URL.1.1<br>
Increased by 1<br>
HP RAM Disk<br>
RAM Memory<br>
1<br>
Port number<br>
RAMDisk.Emb.1.1<br>
Device<br>
Special USB<br>
Any USB device in 1<br>
Generic.USB.1.1<br>
device class with<br>
the system<br>
Device Path:<br>
UsbClass(0xFFFF,<br>
0xFFFF, 0xFF,<br>
0xFF, 0xFF)<br>
Empty slot, no<br>
Slot<br>
Slot number<br>
1<br>
PCI.Slot.2.1<br>
device<br>
Unknown device<br>
Embedded<br>
Slot number or 1<br>
Incremental<br>
Unknown.Slot.1.1<br>
Slot<br>
Unknown.Unknown.1.1<br>
Unknown location<br>
NVMe<br>
Slot<br>
Slot number<br>
NVMe drive<br>
NVMe.Slot.1.1<br>
number (The<br>number is based<br>on bus<br>enumeration<br>sequence).<br>
NVMe<br>
Embedded<br>
Bay number<br>
1 (Each drive bay<br>
NVMe.Emb.1.1<br>
has 1 NVMe<br>drive.)<br>
Change UEFI boot order example<br>
The BIOS current configuration object contains a link to a separate read-only resource of type<br>HpServerBootSettings that lists the UEFI Boot Order current configuration. This is the system<br>boot order when the system is configured in the UEFI Boot Mode. The UEFI Boot Order current<br>configuration resource contains a BootSources property, which is an array of UEFI boot sources.<br>Each object in that array has a unique StructuredBootString, among other properties that<br>identify that boot source.<br>
The UEFI boot order list itself is represented in a separate PersistentBootConfigOrder<br>property that is an ordered array of boot sources, each referenced by its<br>StructuredBootString. In addition, a DesiredBootDevices property lists a separate<br>ordered list of desired boot sources that might not be listed in the BootSources property. This is<br>useful for configuring boot from a specific SCSI or FC LUN or iSCSI target that might have not<br>been configured (and discovered by BIOS) yet.<br>
As with the BIOS current configuration resource, the UEFI Boot Order current configuration resource<br>is read only (as evident by the allow header, which do not list PATCH as an allowed operation).<br>To change the UEFI Boot Order, you need to follow the link to a separate Settings resource that<br>you can perform a PATCH operation on that contains the pending UEFI Boot Order settings, and<br>
32<br>
Examples using the HP RESTful API for iLO<br>
<hr>
<A name=33></a>update that PersistentBootConfigOrder and/or the DesiredBootDevices properties in<br>that Settings resource. The settings remain pending until next reboot, and the results are reflected<br>back in the SettingsResults property in the UEFI Boot Order current configuration resource.<br>
Prerequisites<br>
·<br>
Minimum required session ID privileges: Configure<br>
Changing UEFI boot order example<br>
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child resource of type<br>
HpServerBootSettings that allows PATCH operations (there might be more than one but for this exercise, just<br>choose the first one).<br>
<i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS/Boot/Settings<br>
2. Obtain the UEFI boot order.<br>
GET <i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS/Boot/Settings<br>
3. Create a new JSON object with the PersistentBootConfigOrder property and change the boot order.<br>4. Change the UEFI boot order. You only need to send the updated PersistentBootConfigOrder property in<br>
the request body.<br>
PATCH <i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS/Boot/Settings<br>
When the sever is reset, the new boot order is validated and used.<br>
BIOS administrator password considerations<br>
If you have enabled a BIOS administrator password, you must supply extra information upon a<br>BIOS Settings PATCH or PUT operation. The PATCH or PUT operation must include an extra HTTP<br>header:<br>
HTTP Header Name<br>
Value<br>
X-HPRESTFULAPI-AuthToken<br>
A string consisting of the uppercase SHA256 hex digest of the administrator password.<br>In Python this is<br>hashlib.sha256(bios_password.encode()).hexdigest().upper().<br>
Reset all BIOS and boot order settings to factory defaults<br>
Reseting all BIOS and boot order settings to factory defaults<br>
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child resource of type<br>
HpBios that allows PATCH operations (there might be more than one but for this exercise, just choose the first one).<br>
<i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS/Settings<br>
2. Obtain the BIOS and boot order settings.<br>
GET <i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS<br>
3. Create a new JSON object with the RestoreManufacturingDefaults property and change the value to yes.<br>4. Reset the BIOS and boot order settings. You only need to send the updated RestoreManufacturingDefaults<br>
property in the request body.<br>
PATCH <i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS<br>
Power<br>
Reset a server example<br>
Python: See ex2_reset_server() in the Python example code.<br>
Power<br>
33<br>
<hr>
<A name=34></a>Server power control is a system-node-level entity, not a chassis-level control. For example, you<br>can turn on one node in a multi-node chassis. You control power by performing an HTTP operation<br>on a computer system node object. For more information about computer system node objects,<br>see <A href="displays.html#18">"Computer system" (page 18).</a><br>
Some operations in the interface are not truly RESTful GET, PUT, POST, DELETE, or PATCH. They<br>are called custom actions and are performed with an HTTP POST containing a specific request<br>payload. Typically, actions are defined when the action you want to perform is not adequately<br>represented by the properties available in the type. For example, a power button is not readable,<br>so you cannot GET the status of the power button. In this case, pressing the power button is an<br>action.<br>
Actions are POST operations with an Action property that names the action to perform and zero<br>or more parameter properties.<br>
Prerequisites<br>
·<br>
Minimum required session ID privileges: Configure<br>
Resetting a server example<br>
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem that allows POST operations.<br>
<i>{ilo-ip-address}</i>/rest/v1/Systems/1<br>
2. Construct an Action object to submit to iLO.<br>
{&quot;Action&quot;:&quot;Reset&quot;,&quot;ResetType&quot;:&quot;ForceRestart&quot;}<br>
3. Change the Action and ResetType properties to {&quot;Action&quot;:&quot;Reset&quot;,&quot;ResetType&quot;:&quot;ForceRestart&quot;}.<br>4. Reset the server.<br>
POST <i>{ilo-ip-address}</i>/rest/v1/Systems/1<br>
The server resets and reboots.<br>
34<br>
Examples using the HP RESTful API for iLO<br>
<hr>
<A name=35></a>6 Error messages and registries in the HP RESTful API for<br>
iLO<br>
Error messages appear in several places in the HP RESTful API for iLO.<br>·<br>
An immediate response to an HTTP operation.<br>
·<br>
A SettingsResult in the data model where other providers, such as BIOS, processed the<br>settings at some point and want to communicate status in the model.<br>
All error cases use a basic error JSON structure called ExtendedError (ExtendedInfo in<br>Redfish), which has a Type of ExtendedError.0.9.5. The most important property in<br>ExtendedError is MessageID, a string containing a lookup key into a message registry.<br>
MessageID helps to keep the iLO service small by keeping much of the explanatory text for an<br>error out of the code. Instead, iLO supplies an ExtendedError response, where the MessageID<br>provides enough information so that you can look up more details from another file.<br>
For example, if you POST to the iLO license service to install an iLO license, but you supply an<br>incorrect key string, iLO responds with an error similar to the following:<br>
HTTP response 400<br>{<br> &quot;Type&quot;: &quot;ExtendedError.0.9.5&quot;,<br> &quot;MessageID&quot;: &quot;iLO.1.0.InvalidLicenseKey&quot;<br>}<br>
HTTP response 400 is the standard RESTful API response to an error. In the example above, the<br>error is easy to understand, but some errors are not easy to understand. To display a more<br>meaningful error message, parse the string iLO.0.9.InvalidLicenseKey into the following<br>components:<br>·<br>
iLO.0.9--This is the base name of the message registry to consult. Look for a matching<br>registry file.<br>
·<br>
InvalidLicenseKey--This is the lookup key into the message registry.<br>
The search returns a result similar to the following:<br>
&quot;InvalidLicenseKey&quot;:{<br> &quot;Description&quot;: &quot;The supplied license key is not valid.&quot;,<br> &quot;Message&quot;: &quot;The supplied license key is not valid.&quot;,<br> &quot;Severity&quot;: &quot;Warning&quot;,<br> &quot;NumberofArgs&quot;: 0,<br> &quot;ParamTypes&quot;: [],<br> &quot;Resolution&quot;: &quot;Provide a valid license key.&quot;<br>}<br>
Many error messages can also return parameters. These parameters might be plugged into the<br>strings in the registry to form detailed messages tailored to the instance of the error message.<br>
Redfish: Redfish has an alternate error response. Consult the Redfish 1.0 specification and consult the ExtendedInfo<br>schema.<br>
35<br>
<hr>
<A name=36></a>7 Creating clients and avoiding incorrect assumptions<br>
When developing a client for the HP RESTful API, be sure to not code based upon assumptions<br>that are not guaranteed. The reason avoiding these assumptions is so important is that<br>implementations may vary across systems and firmware versions, and we want your code to work<br>consistently.<br>
API Architecture<br>The HP RESTful API is a hypermedia API by design. This is to avoid building in restrictive assumptions<br>to the data model that will make it difficult to adapt to future hardware implementations. A<br>hypermedia API avoids these assumptions by making the data model discoverable via links between<br>resources.<br>
The client should not interact with a URI as if it will remain static. Only specific top-level URIs (any<br>URI in this sample code) can be assumed as static.<br>
All URIs, with the exception of known top-level URIs, must be discovered dynamically by following<br>the href links in the data model. Clients should not make assumptions about the URIs for the resource<br>members of a collection. For instance, the URI of a collection member will NOT always be<br>/rest/v1/.../collection/1, or 2. On Moonshot a System collection member might be<br>/rest/v1/Systems/C1N1.<br>
Traversing the data model to find URIs<br>Although the resources in the data model are linked together, because of cross link references<br>between resources, a client may not assume the resource model is a tree. It is a graph instead, so<br>any crawl of the data model should keep track of visited resources to avoid an infinite traversal<br>loop.<br>
A reference to another resource is any property called href (@odata.id in Redfish) no matter<br>whereit occurs in a resource.<br>
An external reference to a resource outside the data model is referred to by a property called<br>&quot;extref&quot;. Any resource referred to by extref should not be assumed to follow the conventions of the<br>API.<br>
Type Names and Versions<br>Each resource has a Type property with a value of the format Typename.x.y.z where:<br>·<br>
x = major version - incrementing this is a breaking change to the schema.<br>
·<br>
y = minor version - incrementing this is a non-breaking additive change to the schema.<br>
·<br>
z = errata - non-breaking change. . For example alternate description text, spelling fixes, and<br>so forth.<br>
On HTTP POST to Create new Resources<br>When POSTing to create a resource (e.g. create an account or session), a successful response<br>includes a Location HTTP header indicating the resource URI of the newly created resource. The<br>POST may also include a representation of the newly created object in a JSON response body<br>but may not. Do not assume the response body, but test it. It may also be an ExtendedError<br>object.<br>
HTTP Redirect<br>All clients must correctly handle HTTP redirect (e.g. 308, 301, and so on.) iLO 4 will use redirection<br>as a way to alias portions of the data model and to migrate the data model to the Redfish specified<br>URIs (for example, /redfish/...).<br>
36<br>
Creating clients and avoiding incorrect assumptions<br>
<hr>
<A name=37></a>FUTURE: Asynchronous tasks<br>In the future some operations may start asynchronous tasks. In this case, the client should recognized<br>and handle HTTP 202 if needed and the Location header will point to a resource with task<br>information and status.<br>
Schema vs. Implementation<br>The json-schema available at /rest/v1/Schemas governs the content of the resources, but keep<br>in mind:<br>·<br>
not every property in the schema is implemented in every implementation.<br>
·<br>
some properties are schemed to allow both null and another type like string or integer.<br>
Robust client code should check both the existence and type of interesting properties and fail<br>gracefully if expectations are not met.<br>
Additional client information<br>Clients should always be prepared for:<br>·<br>
Unimplemented properties (for example, a property doesn't apply in a particular case)<br>
·<br>
Null values in some cases if the value of a property is not currently known due to system<br>conditions<br>
·<br>
HTTP status codes other than 200 OK. Can your code handle an HTTP 500 Internal Server<br>Error with no other info?<br>
·<br>
URIs are case insensitive<br>
·<br>
HTTP header names are case insensitive<br>
·<br>
JSON Properties and Enum values are case sensitive<br>
·<br>
A client should be tolerant of any set of HTTP headers the service returns<br>
37<br>

# RESTful Events and the Event Service<br>
Starting with iLO 4 2.30, iLO now features a new event subscription service that enables you to<br>subscribe to receive notifications when the REST data changes or when certain alerts occur. These<br>notifications are in the form of HTTPS POST operations to a URI of your choice.<br>
The event service is located in the data model at /rest/v1/EventService. This resource includes a<br>link to a collection of subscriptions (called EventSubscriptions located at<br>/rest/v1/EventService/EventSubscriptions).<br>
Subscribing for Events<br>
In order to receive events, you must provide an HTTPS server accessible to iLO's network with a<br>URI you designate as the target for iLO-initiated HTTPS POST operations.<br>
Construct a JSON object conforming to the type ListenerDestination (see example) and<br>POST this to the collection indicated by the EventSubscriptions link at<br>/rest/v1/EventService/EventSubscriptions. If you receive an HTTP 201 Created<br>response, a new subscription has been added. Note that iLO does not test the destination URI<br>during this phase, so if the indicated URI is not valid, this will not be flagged until events are emitted<br>and the connection to the destination fails.<br>
Example 2 Example POST payload to EventSubscriptions collection (ListenerDestination)<br>
{<br> &quot;Destination&quot;: &quot;https://myeventreciever/eventreceiver&quot;,<br> &quot;EventTypes&quot;: [<br> &quot;ResourceAdded&quot;,<br> &quot;ResourceRemoved&quot;,<br> &quot;ResourceUpdated&quot;,<br> &quot;StatusChange&quot;,<br> &quot;Alert&quot;<br> ],<br> &quot;HttpHeaders&quot;: {<br> &quot;Header":"HeaderValue"<br> },<br> &quot;TTLCount&quot;: 1440,<br> &quot;TTLUnits&quot;: &quot;minutes&quot;,<br> &quot;Context&quot;: &quot;context string&quot;,<br> &quot;Oem&quot;: {<br> &quot;Hp&quot;: {<br> &quot;DeliveryRetryIntervalInSeconds&quot;: 30,<br> &quot;RequestedMaxEventsToQueue&quot;: 20,<br> &quot;DeliveryRetryAttempts&quot;: 5,<br> &quot;RetireOldEventInMinutes&quot;: 10<br> }<br> }<br>}<br>
Much of the above content depends entirely upon your needs and setup:<br>·<br>
<b>Destination </b>must be an HTTPS URI accessible to iLO's network.<br>
·<br>
<b>EventTypes </b>in the example is everything but you could remove types from the array.<br>
·<br>
<b>HttpHeaders </b>gives you an opportunity to specify any arbitrary HTTP headers you need for<br>the event POST operation. Note that the subscription is readable via GET to an authorized<br>iLO user.<br>
·<br>
<b>Context </b>may be any string.<br>
38<br>
RESTful Events and the Event Service<br>
<hr>
<A name=39></a>Consult the <b>ListenerDestination </b>schema for more details on each property. The subscription<br>will automatically expire after the TTL information specified and must be renewed.<br>
Subscribing for Events<br>
39<br>
<hr>
<A name=40></a>9 Troubleshooting<br>
Resetting the HP RESTful API<br>
HP ProLiant Gen9 servers could possibly experience a RESTful API error during system boot that<br>results in inability to configure the BIOS settings using the RESTful API and you can use this<br>workaround to resolve it. In addition, the following persistent error message might display during<br>system boot (POST) and is logged to the Integrated Management Log:<br>
335 HP RESTful API Error- RESTful API PUT request failed (HTTP: Status<br>
Code = 404)<br>
With iLO firmware v2.20 or later, you can reset the HP REST API. You do this through the HP<br>RESTful API using any 3rd party REST web client, the HP RESTful interface tool, or from the HP<br>Embedded UEFI shell restclient command.<br>
Procedure 1 Resolution 1: resetting the HP RESTful API using a 3rd party REST web client:<br>
1.<br>
Execute a POST operation to the resource at URI &lt;ilo-ip&gt;/rest/v1/managers/1 with<br>the following JSON in the request body.<br>
--------------- Copy Start ----------------<br>{<br> &quot;Action&quot;:&quot;ClearRestApiState&quot;,<br> &quot;Target&quot;:&quot;/Oem/Hp&quot;<br>}<br>---------------- Copy End -----------------<br>
2.<br>
Restart the server.<br>
For more information on how to use a 3rd party REST web client, see <i>Managing HP Servers Using<br>the HP RESTful API </i>at <A href="http://www.hp.com/go/restfulapi">http://www.hp.com/go/restfulapi</a>.<br>
Procedure 2 Resolution 2: Resetting the HP RESTful API using the HP RESTful Interface Tool<br>
1.<br>
Download and install the HP RESTful Interface Tool. For more information on using this tool,<br>refer to <A href="http://www.hp.com/go/resttool">http://www.hp.com/go/resttool.</a><br>
2.<br>
Copy and paste the following JSON into a text file and save it as<br>hprest_tool_clear_api.json.<br>
--------------- Copy Start ----------------<br>{<br> &quot;path&quot;: &quot;/rest/v1/managers/1&quot;,<br> &quot;body&quot;: {<br> &quot;Action&quot;:&quot;ClearRestApiState&quot;,<br> &quot;Target&quot;:&quot;/Oem/Hp&quot;<br> }<br>}<br>---------------- Copy End -----------------<br>
3.<br>
Start the hprest tool.<br>
hprest<br>
4.<br>
Log in to iLO.<br>
hprest&gt; login &lt;ilo-ip&gt;<br>
5.<br>
Run the following command, pointing to the hprest_tool_clear_api.json file.<br>
hprest&gt; rawpost hprest_tool_clear_api.json<br>
6.<br>
Restart the server.<br>
Procedure 3 Resolution 3: resetting the HP RESTful API using the HP Embedded UEFI Shell<br>restclient command<br>
1.<br>
Enter the Embedded UEFI Shell. For more information, refer to the <i>HP UEFI Shell User Guide<br></i>at <A href="http://www.hp.com/go/proliant/uefi">http://www.hp.com/go/proliant/uefi.</a><br>
40<br>
Troubleshooting<br>
<hr>
<A name=41></a>2.<br>
Copy and paste the following JSON into an ASCII text file save it as clear_api.json on<br>FAT formatted USB media.<br>
--------------- Copy Start ----------------<br>{<br> &quot;Action&quot;:&quot;ClearRestApiState&quot;,<br> &quot;Target&quot;:&quot;/Oem/Hp&quot;<br>}<br>--------------- Copy End ------------------<br>
3.<br>
Attach the USB media to the server.<br>
4.<br>
Turn on the server and boot to the HP Embedded UEFI Shell.<br>
5.<br>
At the UEFI shell prompt, use the partitions command to find the file system that corresponds<br>to the USB media. For example, FS0, FS1, and so on.<br>
6.<br>
To switch to the file system, type the file system name (for example, shell&gt;FS0: ).<br>
7.<br>
Execute the following command:<br>
Fs0:&gt; restclient ­m POST ­uri "/rest/v1/managers/1" ­i clear_api.json<br>
8.<br>
Restart the server.<br>
Procedure 4 Resolution 4: Resetting the HP RESTful API using the iLO SSH CLI<br>
1.<br>
Open an SSH connection with iLO, log in using an account with administrator privileges. For<br>more information, see the <i>HP iLO 4 Scripting and Command Line Guide </i>at <A href="http://www.hp.com/go/iLO">http://<br>www.hp.com/go/iLO</a>.<br>
2.<br>
At the CLI prompt, execute the command oemhp_clearRESTAPIstate. Note that this<br>command might take a few seconds to complete.<br>
3.<br>
Restart the server.<br>
Resetting the HP RESTful API<br>
41<br>
<hr>
<A name=42></a>10 HP RESTful API functionality for Gen9 servers<br>
The following table lists the additional REST API functionality available for Gen9 servers running<br>iLO 4 2.30 as compared to Gen8 servers running iLO 4 2.30.<br></p>
<h1 id="uefi-enhanced-memory-detailwzxhzdk1019">UEFI enhanced memory detail<br></h1>
<p>/rest/v1/Systems/{item}/Memory/{item}<br>
HpMemory.1.0.0 #/Manufacturer<br></p>
<h1 id="uefi-enhanced-pci-device-detailwzxhzdk1022">UEFI enhanced PCI Device detail<br></h1>
<p>/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/ClassCode<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/DeviceID<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/DeviceInstance<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/DeviceSubInstance<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/SegmentNumber<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/StructuredName<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/SubclassCode<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/SubsystemDeviceID<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/SubsystemVendorID<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/UEFIDevicePath<br>
/rest/v1/Systems/{item}/PCIDevices/{item}<br>
HpServerPciDevice.1.0.0 #/VendorID<br></p>
<h1 id="uefi-pci-slot-detailwzxhzdk1045">UEFI PCI Slot Detail<br></h1>
<p>/rest/v1/Systems/{item}/PCISlots/{item}<br>
HpServerPCISlot.1.0.0 #/UEFIDevicePath<br></p>
<h1 id="bios-related-resourceswzxhzdk1048">BIOS-related resources<br></h1>
<p>/rest/v1/Systems/{item}/SecureBoot<br>
HpSecureBoot.1.0.0<br>
/rest/v1/Systems/{item}/bios<br>
HpBios.1.2.0<br>
/rest/v1/Systems/{item}/bios/Settings<br>
HpBios.1.2.0<br>
/rest/v1/Systems/{item}/bios/iScsi/Settings<br>
HpiSCSISoftwareInitiator.1.1.0<br>
/rest/v1/Systems/{item}/bios/Mappings<br>
HpBiosMapping.1.2.0<br>
/rest/v1/Systems/{item}/bios/iScsi/BaseConfigs<br>
HpBaseConfigs.0.10.0<br>
/rest/v1/Systems/{item}/bios/iScsi<br>
HpiSCSISoftwareInitiator.1.1.0<br>
/rest/v1/Systems/{item}/bios/Boot/Settings<br>
HpServerBootSettings.1.2.0<br>
/rest/v1/Systems/{item}/bios/BaseConfigs<br>
HpBaseConfigs.0.10.0<br></p>
<h1 id="pci-device-firmware-versionswzxhzdk1067">PCI Device firmware versions<br></h1>
<p>/rest/v1/Systems/{item}/FirmwareInventory<br>
FwSwVersionInventory.1.0.0<br>#/Current/{PCIDeviceID}[]/ImageSizeBytes<br>
/rest/v1/Systems/{item}/FirmwareInventory<br>
FwSwVersionInventory.1.0.0<br>#/Current/{PCIDeviceID}[]/Key<br>
/rest/v1/Systems/{item}/FirmwareInventory<br>
FwSwVersionInventory.1.0.0<br>#/Current/{PCIDeviceID}[]/Location<br>
/rest/v1/Systems/{item}/FirmwareInventory<br>
FwSwVersionInventory.1.0.0<br>#/Current/{PCIDeviceID}[]/Updateable<br>
42<br>
HP RESTful API functionality for Gen9 servers<br>
<hr>
<A name=43></a>/rest/v1/Systems/{item}/FirmwareInventory<br>
FwSwVersionInventory.1.0.0<br>#/Current/{PCIDeviceID}[]/VersionString<br></p>
<h1 id="gen9-new-firmware-componentswzxhzdk1088">Gen9 new firmware components<br></h1>
<p>/rest/v1/Systems/{item}/FirmwareInventory<br>
FwSwVersionInventory.1.0.0<br>#/Current/SASProgrammableLogicDevice[]/Location<br>
/rest/v1/Systems/{item}/FirmwareInventory<br>
FwSwVersionInventory.1.0.0<br>#/Current/SASProgrammableLogicDevice[]/VersionString<br>
/rest/v1/Systems/{item}/FirmwareInventory<br>
FwSwVersionInventory.1.0.0<br>#/Current/StorageBattery[]/Location<br>
/rest/v1/Systems/{item}/FirmwareInventory<br>
FwSwVersionInventory.1.0.0<br>#/Current/StorageBattery[]/VersionString<br>
/rest/v1/Chassis/{item}<br>
HpServerChassis.1.0.0<br>#/Oem/Hp/Firmware/SASProgrammableLogicDevice/Curent/VersionString<br>
43<br>
<hr>
<A name=44></a>11 Support and other resources<br>
Information to collect before you contact HP<br>
Be sure to have the following information available before you contact HP:<br>·<br>
Software product name<br>
·<br>
Hardware product model number<br>
·<br>
Operating system type and version<br>
·<br>
Applicable error message<br>
·<br>
Third-party hardware or software<br>
·<br>
Technical support registration number (if applicable)<br>
How to contact HP<br>
Use the following methods to contact HP technical support:<br>·<br>
See the Contact HP worldwide website:<br>
<A href="http://www.hp.com/go/assistance">http://www.hp.com/go/assistance</a><br>
·<br>
Use the Get Help from HP link on the HP Support Center website:<br>
<A href="http://www.hp.com/go/hpsc">http://www.hp.com/go/hpsc</a><br>
·<br>
In the United States, call +1 800 334 5144 to contact HP by telephone. This service is available<br>24 hours a day, 7 days a week. For continuous quality improvement, conversations might be<br>recorded or monitored.<br>
Software Technical Support and Update Service<br>
All HP iLO licenses include one or three years of 24x7 HP Software Technical Support and Update<br>Service. This service provides access to HP technical resources for help in resolving software<br>implementation or operational problems. The service also provides access to software updates<br>and reference manuals either in electronic form or on physical media as they are made available<br>from HP.<br>
For more information, see the iLO QuickSpecs document at the following website: <A href="http://www.hp.com/go/qs">http://<br>www.hp.com/go/qs.</a><br>
How to use Software Technical Support and Update Service<br>
After you are registered, you will receive a service contract in the mail. The contract contains the<br>Customer Service phone number and your SAID. You will need your SAID when you call for<br>technical support. By using your SAID, you can also go to the HP Support Center website to view<br>your contract online.<br>
HP Support Center<br>
Join the discussion. The HP Support Center at <A href="http://www.hp.com/go/hpsc">http://www.hp.com/go/hpsc </a>is a community-based,<br>user-supported tool for HP customers to participate in discussions among the customer community<br>about HP products. For discussions related to iLO Advanced and iLO Advanced for BladeSystem<br>software, see the Management Software and System Tools area.<br>
44<br>
Support and other resources<br>
<hr>
<A name=45></a>HP authorized resellers<br>
For the name of the nearest HP authorized reseller, see the following sources:<br>·<br>
In the United States, see the HP U.S. service locator website:<br>
<A href="http://www.hp.com/service_locator">http://www.hp.com/service_locator</a><br>
·<br>
In other locations, see the Contact HP worldwide website:<br>
<A href="http://www.hp.com/go/assistance">http://www.hp.com/go/assistance</a><br>
Related information<br>
Documents<br>·<br>
HP RESTful API Data Model Reference<br>
·<br>
<i>HP iLO 4 Scripting and Command Line Guide</i><br>
·<br>
<i>HP iLO 4 Release Notes</i><br>
·<br>
<i>HP UEFI System Utilities User Guide</i><br>
·<br>
<i>HP ProLiant Gen9 Troubleshooting Guide, Volume I: Troubleshooting</i><br>
·<br>
<i>HP iLO Federation User Guide</i><br>
·<br>
<i>HP Service Pack for ProLiant Quick Start Guide</i><br>
Websites<br>·<br>
HP ProLiant Gen9 Server Management: <A href="http://www.hp.com/go/proliantgen8/docs">http://www.hp.com/go/proliantgen9/docs</a><br>
·<br>
HP UEFI: <A href="http://www.hp.com/go/ProLiantUEFI/docs">http://www.hp.com/go/ProLiantUEFI/docs</a><br>
·<br>
HP Insight Remote Support: <A href="www.hp.com/go/insightremotesupport/docs">www.hp.com/go/insightremotesupport/docs</a><br>
·<br>
HP Service Pack for ProLiant: <A href="http://www.hp.com/go/spp/documentation">http://www.hp.com/go/spp/documentation</a><br>
·<br>
HP iLO 4: <A href="http://www.hp.com/go/ilo/docs">http://www.hp.com/go/ilo/docs</a><br>
·<br>
HP iLO University videos: <A href="http://www.hp.com/go/ilo/videos">http://www.hp.com/go/ilo/videos</a><br>
·<br>
HP Systems Insight Manager: <A href="http://www.hp.com/go/hpsim">http://www.hp.com/go/hpsim</a><br>
·<br>
HP Onboard Administrator: <A href="http://www.hp.com/go/oa">http://www.hp.com/go/oa</a><br>
·<br>
HP VMware Vibs Depo<A href="http://vibsdepot.hp.com">t:http://vibsdepot.hp.com</a><br>
HP authorized resellers<br>
45<br>
<hr>
<A name=46></a>12 Documentation feedback<br>
HP is committed to providing documentation that meets your needs. To help us improve the<br>documentation, send any errors, suggestions, or comments to Documentation Feedback<br>(<A href="mailto:docsfeedback@hp.com">docsfeedback@hp.com)</a>. Include the document title and part number, version number, or the URL<br>when submitting your feedback.<br>
46<br>
Documentation feedback<br>
<hr>
<A name="outline"></a><h1>Document Outline</h1>
<ul><li><A href="displays.html#1">Managing HP Servers Using the HP RESTful API</A>
<li><A href="displays.html#3">Contents</A>
<li><A href="displays.html#5">1 Introduction</A>
<li><A href="displays.html#6">2 Redfish 1.0 conformance</A>
<li><A href="displays.html#7">3 Learning about REST APIs architected using HATEOAS</A>
<ul><li><A href="displays.html#7">Key benefits of the HP RESTful API</A>
<li><A href="displays.html#7">Resource operations</A>
<li><A href="displays.html#8">Return codes</A>
</ul><li><A href="displays.html#9">4 Get started using the HP RESTful API</A>
<ul><li><A href="displays.html#9">HP RESTful Interface Tool and Python Examples</A>
<li><A href="displays.html#9">Perform your first REST API operation</A>
<ul><li><A href="displays.html#10">Using CURL</A>
<li><A href="displays.html#10">HTTP response headers</A>
<li><A href="displays.html#11">Root JSON object</A>
<ul><li><A href="displays.html#12">Type and resource version</A>
<li><A href="displays.html#12">HP OneView Information</A>
<li><A href="displays.html#12">Links</A>
<li><A href="displays.html#12">Navigating the data model</A>
</ul></ul><li><A href="displays.html#14">Basic Authentication</A>
<li><A href="displays.html#15">Session management</A>
<li><A href="displays.html#16">Navigating the data model</A>
<ul><li><A href="displays.html#16">Collections</A>
<li><A href="displays.html#18">Computer system</A>
<li><A href="displays.html#18">Chassis</A>
<li><A href="displays.html#19">Manager</A>
</ul><li><A href="displays.html#19">Schemas</A>
<ul><li><A href="displays.html#19">Finding message registries and schema</A>
<ul><li><A href="displays.html#19">Offline .zip file in HP Service Pack for ProLiant</A>
</ul><li><A href="displays.html#20">Handling Schema Version: Forward and backward compatibility</A>
</ul></ul><li><A href="displays.html#21">5 Examples using the HP RESTful API for iLO</A>
<ul><li><A href="displays.html#21">Accessing the HP RESTful API for iLO using Python</A>
<li><A href="displays.html#21">BIOS</A>
<ul><li><A href="displays.html#21">About BIOS</A>
<ul><li><A href="displays.html#22">Changing settings and understanding SettingsResults</A>
<li><A href="displays.html#22">Reading BIOS Defaults</A>
<li><A href="displays.html#23">Attribute registry</A>
</ul><li><A href="displays.html#26">Update the BIOS passwords example</A>
<li><A href="displays.html#26">Update the BIOS settings example</A>
<li><A href="displays.html#27">Enable BIOS UEFI Secure Boot example</A>
<li><A href="displays.html#27">Revert BIOS UEFI settings to default example</A>
<li><A href="displays.html#28">Configure the iSCSI Software Initiator example</A>
</ul><li><A href="displays.html#29">Boot settings</A>
<ul><li><A href="displays.html#30">UEFI boot structured name string</A>
<li><A href="displays.html#32">Change UEFI boot order example</A>
<li><A href="displays.html#33">BIOS administrator password considerations</A>
<li><A href="displays.html#33">Reset all BIOS and boot order settings to factory defaults</A>
</ul><li><A href="displays.html#33">Power</A>
<ul><li><A href="displays.html#33">Reset a server example</A>
</ul></ul><li><A href="displays.html#35">6 Error messages and registries in the HP RESTful API for iLO</A>
<li><A href="displays.html#36">7 Creating clients and avoiding incorrect assumptions</A>
<li><A href="displays.html#38">8 RESTful Events and the Event Service</A>
<ul><li><A href="displays.html#38">Subscribing for Events</A>
</ul><li><A href="displays.html#40">9 Troubleshooting</A>
<ul><li><A href="displays.html#40">Resetting the HP RESTful API</A>
</ul><li><A href="displays.html#42">10 HP RESTful API functionality for Gen9 servers</A>
<li><A href="displays.html#44">11 Support and other resources</A>
<ul><li><A href="displays.html#44">Information to collect before you contact HP</A>
<li><A href="displays.html#44">How to contact HP</A>
<li><A href="displays.html#44">Software Technical Support and Update Service</A>
<ul><li><A href="displays.html#44">How to use Software Technical Support and Update Service</A>
</ul><li><A href="displays.html#44">HP Support Center</A>
<li><A href="displays.html#45">HP authorized resellers</A>
<li><A href="displays.html#45">Related information</A>
</ul><li><A href="displays.html#46">12 Documentation feedback</A>
</ul><hr></p>