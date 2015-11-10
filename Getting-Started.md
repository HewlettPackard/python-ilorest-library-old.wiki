# Managing HPE Servers Using the RESTful API for ILO

# Introduction
The RESTful API for iLO 4 and iLO Chassis Management Module is a programming
interface enabling state-of-the-art server management. This document contains helpful information
about how to interact with the RESTful API. The RESTful API uses the basic HTTP operations
<code>(GET, PUT, POST, DELETE, and PATCH)</code> to submit or return a JSON formatted resource to or from
a URI on iLO 4 or Moonshot iLO Chassis Management Module.

With modern scripting languages, you can easily write simple REST clients for RESTful APIs. Most
languages, like Python, can transform JSON into internal-data structures, like dictionaries, allowing
for easy access to data. This enables you to write custom code directly to the RESTful API,
instead of using intermediate tools such as HPE’s HPQLOCFG or CONREP.

This document has been updated with examples from iLO 4 version 2.30 firmware.

# 2 Redfish 1.0 Conformance
The RESTful API was first released with iLO 4 2.00 on HPE Gen9 servers. The RESTful API
also functioned as the starting point for the new Redfish 1.0 DMTF standard (see http://
www.dmtf.org/standards/redfish).

Since the introduction of the RESTful API, a number of changes were introduced into the Redfish
standard by the DMTF SPMF members. At a high level, the changes include:
* Use of OData annotations throughout the data to communicate meta-data
* Revision of Error structures
* Removal or Rename of certain JSON properties
* Use of different collection schema
* Use of a different set of entry-point URIs <code>(/redfish/v1/ vs. /rest/v1)</code>

iLO 4 2.30 is Redfish 1.0 conformant while remaining backward compatible with the existing RESTful API. Moving forward, the RESTful API will become the iLO 4 enhanced implementation
of Redfish. While conforming to the Redfish 1.0 standard, the RESTful API is extended with
HPE-specific features such as BIOS configuration. You should plan to update your client code to
confirm to the Redfish standard. iLO will eventually remove any properties that do not match the
Redfish schema definitions (while preserving the OEM extensions.)
iLO 4 2.30 achieves Redfish 1.0 conformance and backward compatibility by:

1. Mirroring the resource model at both <code>/redfish/v1/ and /rest/v1</code>.
2. Returning both compatibility and Redfish properties by default.
3. Returning only Redfish conformant properties (with HPE extensions) if the Redfish-required OData
header is included in the request (OData-Version: 4.0).

# 3 Learning about REST APIs Architected using HATEOAS
Representational State Transfer (REST) is a web service that uses basic CRUD (Create, Read, Update,
Delete, and Patch) operations performed on resources using HTTP commands such as <code>POST, GET,
PUT, PATCH, and DELETE</code>. The RESTful API is designed using a REST architecture called
HATEOS (Hypermedia as the Engine of Application State). This architecture allows the client to
interact with iLO through a simple fixed URL <code>(rest/v1)</code> and several other top-level URIs documented
in the iLO Data Model. The rest of the data model is discoverable by following clearly identified
“links” in the data. This has the advantage that the client does not need to know a set of fixed
URLs. When you create a script to automate tasks using the RESTful API, you only need to
hardcode this simple URL and design the script to discover the REST API URLs that are needed to
complete a task. 

To learn more about REST and HATEOAS concepts, see:
* http://en.wikipedia.org/wiki/Representational_state_transfer 
* http://en.wikipedia.org/wiki/HATEOAS

## Key Benefits of the RESTful API
The RESTful API is becoming the main management interface for iLO 4 and Moonshot iLO
Chassis Management Module-based HPE servers. Its feature set will become larger than the existing
iLO XML API (RIBCL) and IPMI interfaces. Using the RESTful API, you can take full inventory of
the server, control power and reset, configure BIOS and iLO settings, fetch event logs, as well as
many other functions.

The RESTful API follows the trend of the Internet in moving to a common pattern for new software
interfaces. Many web services in a variety of industries use REST APIs because they are easy to
implement, easy to consume, and offer scalability advantages over previous technologies. HPE
OneView, OpenStack, and many other server management APIs are now REST APIs. Most HPE
Management software offerings, as well as the entire Software Defined Infrastructure, are built
upon REST APIs.

The RESTful API has the additional advantage of consistency across all present and projected
server architectures. The same data model works for traditional rack-mount servers, blades, as well
as newer types of systems like Moonshot. This advantage comes because the data model is designed
to self-describe the service’s capabilities to the client and has room for flexibility designed in from
the start.

## Resource Operations

[[images/Resource Operations.PNG]]

## Return codes

[[images/Return Codes.PNG]]

**NOTE:** If an error occurs, indicated by a return code 4xx or 5xx, an ExtendedError JSON
response is returned. The expected resource is not returned.

# 4 Get Started using the RESTful API
The RESTful API for iLO is available on HPE ProLiant Gen9 servers running iLO 4 2.00 or later
with the iLO Standard license, although some features in the data might not be available without
an Advanced license. The RESTful API for Moonshot iLO Chassis Management Module is
available on Moonshot servers running iLO Chassis Manager 1.30 or later and does not require
a license.
To access the RESTful API, you need an HTTPS-capable client, such as a web browser with the
Postman REST Client plugin extension or CURL (a popular command line HTTP utility).

## HPE RESTful Interface Tool and Python Examples
Although not a requirement, you can use the HPE RESTful Interface Tool with the RESTful API.
This command line tool provides a level of abstraction and convenience above direct access to
the RESTful API. For details see: https://github.com/HewlettPackard/python-proliant-sdk.
Also, HPE published example Python code that implements a number of common operations in a RESTful API client. This code can be downloaded at https://github.com/HewlettPackard/python-proliant-sdk. In some cases the examples in this document may refer to examples in the
Python code with this notation:

[[images/Python Examples.PNG]]

If you prefer not to implement a client in Python, this serves as a good pseudocode implementing
the logic required to perform an operation.

## Perform your First REST API Operation
Let’s perform our first GET operation using the RESTful API. We will do an HTTP GET on the
iLO HTTPS port, typically port 443 (although it could be different if you have previously configured
iLO to use another port). Your client should be prepared to handle the HTTPS certificate challenge.
The interface is not available over open HTTP (port 80), so you must use HTTPS.

Our GET operation will be against a resource at <code>/rest/v1</code> (without a trailing slash):
• Correct: GET https://myilo/rest/v1
• Incorrect: GET https://myilo/rest/v1/

It is best to perform this initial <code>GET</code> with a tool like the CURL or the Postman REST Client mentioned
above. Later you will want to do this with your own scripting code, but for now it’s useful to see
the HTTP header information exchanged using a browser.

**NOTE:** This tutorial contains pseudocode for accessing resources in the RESTful API on iLO.
To best follow this code, we highly recommend you perform the operations in the Postman REST
client or CURL so you can easily see how the data structures match the pseudocode. The same
principles illustrated here also apply to Moonshot iLO Chassis Management Module.

[[images/Redfish.PNG]]

## Using CURL
CURL is a command line utility available for many Operating Systems that enables easy access to
the RESTful API. CURL is available at http://curl.haxx.se/. Note that all the CURL examples
will use a flag –insecure. This causes CURL to bypass validation of the HTTPS certificate. In real
use iLO should be configured to use a user-supplied certificate and this option is not necessary.
Notice also that we use the –L option to force CURL to follow HTTP redirect responses. If iLO
changes URI locations for various items, it can indicate to the client where the new location is and
automatically follow the new link.

[[images/Using Curl.PNG]]

## HTTP response headers
When you perform a GET operation, you receive a response JSON object. Take a look at this
JSON object and the HTTP headers returned above.
The first lines are the response HTTP headers identifying the content. Following that is the JSON
response in compressed form. Even though it looks messy, JSON is highly structured and can be
“pretty-printed” into easy to read documents.

[[images/HTTP Response Headers.PNG]]

The first detail to notice is a couple of the response headers. The ETag header is a digest of the
JSON content. <code>ET</code>ag handing is an advanced topic, so we will ignore it for now, except to say
that the string value of an <code>ET</code>ag is not intended to be parsed by the client. It is an opaque string
and iLO might change its <code>ET</code>ag generation algorithm in a future version.

The second interesting header is the <code>Allow</code> header. Allow is supplied on all <code>GET</code> operations by the RESTful API and indicates which HTTP operations are allowed on this resource. You will
10 Get started using the RESTful API notice that only <code>GET</code> is allowed against <code>/rest/v1</code>. This means it is a read-only object because you cannot use <code>PATCH</code>, <code>PUT</code>, or <code>DELETE</code> (the modification operations.) On many resources, you
will discover that the interface supports <code>PATCH</code>. <code>PATCH</code> is specifically intended to update an existing object instead of replacing it (like <code>PUT</code> would.) This enables you to <code>PATCH</code> a partial object and not worry that you are removing any properties you omitted.

## Root JSON object
Here is the full version of the above JSON response (edited for length):
<br>
[[images/Root JSON object.PNG]]

In JSON, there is no strong ordering of property names, so iLO may return JSON properties in
any order. Likewise, iLO cannot assume the order of properties in any submitted JSON. This is
why the best scripting data structure for a RESTful client is a dictionary: a simple set of unordered
key/value pairs. This lack of ordering is also the reason you see embedded structure within objects
(objects within objects). This allows us to keep related data together that is more logically organized,
aesthetically pleasing to view, and helps avoid property name conflicts or ridiculously long property
names. It also allows us to use identical blocks of JSON in many places in the data model, like
status.

#### Type and Resource Version
Notice that the JSON response has a property named <code>Type</code> with a value of
<code>"ServiceRoot.1.0.0”. </code> Type is very important in the RESTful API. It is the key to understanding
what all of the other properties in the object mean. Resources that have the same type follow the
same _schema definition _(meaning that like-named properties mean the same thing.)

Type includes a name <code>(“ServiceRoot”)</code>  as well as version information <code>(“1.0.0”)</code>. Version
information is formatted as <code>major.minor.errata</code>. Future iLO firmware releases will certainly
expand the data included in its various resources, so as a client, you should be prepared to see
different versions of a Type. Anything but a major version is backward compatible, so a new
property added to an object might result in minor Type increments (for example, <code>Chassis.1.0.0</code> 
becomes <code>Chassis.1.1.0</code>). Moving to a major version change (for example, <code>Chassis.2.0.0</code>)
is a breaking change without any guarantee of backward compatibility.

The initial releases of the RESTful API contained many resources of type version 0.9.5 where
major version is 0. However, as of iLO 4 2.30 many types are transitioning to version 1.0.0. We
have maintained backward compatibility with previous versions of iLO 4, so this type changes
from 0 to 1 do not indicate breaking changes in this case but a maturing of the RESTful API
data model.

[[images/Redfish 2.PNG]]

#### HPE OneView Information
If the server is managed by HPE OneView, information about the HPE OneView instance is included
in this root resource. See the property at JSON pointer path <code>/rest/v1#/Oem/Hp/Manager/0/IPManager</code> . The content of this sub-object includes a reference back to the HPE OneView server.

**NOTE: **If the server is managed by HPE OneView, many of the settings are specifically configured
for HPE OneView use. Use care in modifying any properties in the RESTful API directly when
the server is managed by HPE OneView as it might result in the server being out of sync with HPE
OneView’s view of the system for some time.

#### Links
Finally, let’s take a look at the links property. In the RESTful API, the navigation of the data is
included in the data itself, not in the spec, and can therefore adapt as needed to different servers
over time without the specification changes. This is called a hypermedia API where the navigation
is built into the data (like web pages). The links property contains the pointers to other related
resources. Inside the links objects are various defined relationship types, like Systems, Managers,
Chassis, or Sessions. Each of these contain a property called href that is the URI of the related
resource. A relationship type (for example, <code>Systems</code>) distinguishes the various links by what they
navigate to. For instance, Systems navigates to a collection of <code>ComputerSystem</code> resources.

#### Navigating the Data Model
The RESTful API does not define all of the URIs to various items, like temperatures or power
supplies on a server. You cannot assume the BIOS version information is always at a particular
URI. This is more complex for the client, but is necessary to make sure the data model can change
to accommodate various future server architectures without requiring specification changes. As an
example, if the BIOS version is at <code>/rest/v1/Systems/1</code>, and a client assumed it is always
there, the client would then break when the interface is implemented on a Moonshot with 180
compute nodes, each with its own BIOS version. Defining pointers to specific features in the
specification makes the RESTful API too rigid. For this reason, only a select few URIs are published
and guaranteed to be stable starting points. Client code must not assume anything about the URIs
that you see in the data model. You must treat them as opaque strings or your client will not
interoperate with other implementations of the RESTful API.

Do not hardcode URI parsing templates in your client. Instead, you should start at /rest/v1 or one
of the fixed entry point URIs below and crawl the data model using the defined relationship types
and find instances of types that interest you.

_**Redfish:** Redfish uses the @odata.id property to indicate a link to another resource. These links may be in a “Links” section (for related resources) or in the root object itself (for child resources.) Note that Redfish uses a “Links” (capital L) vs. “links” for the compatibility RESTful API. iLO will render either Links or links based upon the presence or absence of the OData-Version HTTP header in the request._

#### Fixed Entry Point URIs in the Data Model
The following URIs are fixed in the data model and client software may start with any of these as
it accesses the RESTful API.
* <code>/rest/v1</code>
  The root resource.
* <code>/rest/v1/Systems</code>
  The collection of compute nodes.
* <code>/rest/v1/Chassis</code>
  The collection of chassis.
* <code>/rest/v1/Managers</code>
  The collection of management processors (iLO).
* <code>/rest/v1/Sessions</code>    
The Session management API.
* <code>/rest/v1/Registries</code>
  The collection of Registries.
*<code>/rest/v1/Schemas</code>
 The collection of Schema.
Let’s look at some of the links:

### Systems
This is a link to the system node collection. Systems are compute nodes (the terminology came from
DMTF) with, for example, CPUs, memory, expansion slots, power management, and BIOS version.
A DL or BL server has a single compute node in the Systems collection while Moonshot might have
up to 180 items in the collection.
You should think of the System link as your portal into the logical view of the server or servers. The
collection of Systems is documented to be <code>/rest/v1/Systems</code>.

#### Chassis
This is the physical view. A <code>Chassis</code> should be thought of as a physical container. The Chassis
relationship type is a link to the collection of <code>Chassis</code>. On a ProLiant DL/ML/BL server, this will
be a collection of one chassis. A Moonshot <code>Chassis</code> collection might include the cartridges, as
well as the enclosure (as cartridges are a type of chassis.)
Perform your first REST API operation 13
<code>Chassis</code> are containers that often have power supplies, temperature sensors, and have a physical
location. <code>Chassis</code> contain logical computer nodes (systems) but can also contain another chassis
(consider: a Moonshot chassis contains cartridges that are another kind of chassis, each containing
nodes). Also, there is no 1:1 relationship between chassis and systems to accommodate multi-node
systems and systems that spread across more than one chassis.
The collection of Chassis is documented to be <code>/rest/v1/Chassis</code>.

#### Managers
This is a link into the iLO 4 or Moonshot iLO Chassis Management Module itself for iLO management
tasks traditionally done with RIBCL. For example, network settings, license administration, and iLO
firmware management.
The collection of Chassis is documented to be <code>/rest/v1/Managers</code>.

## Basic Authentication
The following shows the error displayed on <code>GET /rest/v1/Systems</code> when no authentication
is attempted:

### A Look at ExtendedError/ExtendedInfo Responses

[[images/Look at ExtendedError.PNG]]

[[images/Redfish 4.PNG]]

To add Basic Authentication in Postman:

1. Click the **Basic Auth** tab.
2. Enter the **Username** and **Password**.
3. Click **Refresh** headers.
**Result:** This generates the Basic Authentication Base64 hash.
4. Click **Send**.


[[images/HTTP Response Headers.PNG]]


To add Basic Authentication to a CURL command line, add the following parameter:
<code>-u username:password</code> 
For example:

[[images/Basic AuthenticationExample.PNG]]

## Session Management
If you perform a GET on any other resource other than the root <code>/rest/v1</code> resource, you receive
an HTTP 401 (Forbidden) error indicating that you don’t have the authentication needed to access
the resource.
The RESTful API allows you to use HTTP Basic Authentication if you wish for one-time operations.
This is one reason the Postman plugin or CURL is so useful. These tools can easily insert the correct
base64 encoding for basic authentication credentials into your requests.

### Logging In and Out
For more complex multi-resource operations, you should log in and establish a session. To log in,
iLO has a session manager object at the documented URI <code>/rest/v1/Sessions</code>. To create a
session we need to POST a JSON object to the Session manager:

<code>POST /rest/v1/Sessions</code> with the required HTTP headers and a body containing
{
"UserName": "username",
"Password": "password"
}
**IMPORTANT:** You must include the HTTP header <code>Content-Type</code>: application/json for
all RESTful API operations that include a request body in JSON format.

If the session is created successfully, you receive an HTTP 201 (Created) response from iLO. There
will also be two additional HTTP headers.

[[images/Navigating data model table.PNG]]

## Navigating the Data Model

Once you can log in, you may now traverse the entire data model. Because the model is linked
together by href links, it is easy to create a client that can crawl the entire model by simply iterating
on each object (with recursion for sub-objects and arrays) looking for hrefs within links objects.

Note that even though you start at a well-known URI, the data model is not, strictly speaking, a
tree because there can be cross references throughout the data model (for example, from chassis
to system and vice versa), so you will need to build a dictionary of visited URIs as you crawl the
model to avoid infinite traversal. As you <code>GET</code> a URI, add it to this dictionary, and then if you see
that URI again, do not perform another <code>GET</code>. As additional advice, you should keep the visited
dictionary URI keys as lowercase, for example, <code>tolower()</code>. URIs in the data model should use
consistent lowercase and uppercase conventions, but bugs happen, and if there is inconsistency
in casing, keeping the dictionary keyed as lowercase URI strings protects the traversal algorithm.
As you crawl the data model, you will notice a large number of objects are of type <code>Collection</code>.

## Collections

### Example collection

[[images/Example Collection.png]]

[[images/Redfish 5.PNG]]

Collections are a frequently used type of object in the RESTful API. Collections always have a
generic type of Collection (which means they all conform to the same schema and share the same
property names). Collections are very versatile and are distinguished by a property called
<code>MemberType</code> that indicates the type of the members it collects. The <code>MemberType</code> only specifies
down to the type name and major version, allowing mixing of minor versions of the same type in
the same collection.

Collections are very flexible in implementation and can present members in several different ways.
The two basic data structures in a collection: the links to the members of the collection
<code>(/links/Member array)</code> and the <code>Items</code> array. Depending on how the collection is implemented, you might see either the <code>Members</code> or <code>Items</code> array omitted from a collection:


[[images/Collections Flexible.PNG]]

A description of each form follows:
* **Form 1**: is a fully modifiable collection that requires you to iterate by using the <code>GET</code> command
for each href in the Member array. This is the most flexible and generic form, but is less efficient
because it requires more HTTP operations to fully iterate. Collections of this form might allow
POST to create items, and the child resources might allow <code>DELETE</code> to remove items. The
children might allow <code>PATCH</code> to modify items. This form of a collection is used with Sessions
and Accounts for which creation and deletion of members are supported and iteration of the
collection is less important.
* **Form 2**: is a variant of Form 1 and includes an <code>Items</code> array that contains either a subset or
the full item representation in the collection object itself, as well as a link to the child resource.
If the subset of the member is well chosen by the implementer, you might peek at collection
members by looking at the top-level information in the <code>Items</code> array, and decide to do a
separate <code>GET</code> for items of interest (drill down). This increases scalability by enabling the client
to better determine which children to GET. The Items array representation does not need to
be fully compliant with the <code>MemberType</code> schema because it might omit items to save space.
The <code>Items</code> array does not replace the child resource, but provides a peek at the key
differentiating data.
* **Form 3**: is for read-only collections (for example, PCI Devices or Slots) where item creation,
deletion, or modification is not needed. There are no child resources and there might not be
a links section. The <code>Items</code> array carries entire schema-compliant members. The advantages
are size efficiency, no links section, and no need to iterate using separate GET operations.
This is ideal for things that are best represented as read-only arrays.
To iterate collection in the RESTful API see <code>collection()</code> in the Python example code—this
is a Python generator function that returns each collection member using the yield keyword.

## Computer System
ComputerSystems represent compute nodes in the data model. A ProLiant DL rack server may have
a single compute node while a fully loaded Moonshot chassis may contain 180 compute nodes.
For an example of how to iterate all the ComputerSystem resources in the data mode:

[[images/Python Examples2.PNG]]

[[images/Computer System.PNG]]

## Chassis
Chassis represent physical or virtual containers for compute resources. For instance, a ProLiant DL
rack server has a single chassis representing the metal container of the server. Chassis resources
describe the physical aspects of the server. For an example of how to iterate all the Chassis resources
in the data mode:
**NOTE: **Python: <code>See ex29_get_PowerMetrics_Average()</code> in the Python example code.

After you <code>GET</code> a chassis object, you can see the attributes, including <code>ChassisType</code>, shared properties from the system (for example, <code>AssetTag</code>), and dimension information.
The <code>ChassisType</code> is overloaded to a variety of things, so <code>Chassis</code> can be within another
Chassis. For example, a blade chassis is within a blade enclosure chassis, which is within a
rack—also considered a chassis. The <code>contains</code> and <code><contained/code> by relationships are in the
links section of the chassis object.

#### Manager
The Manager resource represents iLO 4 itself. For an example of how to iterate all the Manager
resources in the data mode:
Python: See <code>ex7_find_iLO_MAC_address()</code> in the Python example code.

**NOTE: **The top level loop using the collection iteration function with <code>/rest/v1/Managers</code>.
After you <code>GET</code> the iLO object, including Manager, you can see the attributes, including Model
and Firmware information and links to various iLO services. Services include the license service,
network service, and iLO NIC information and configuration resources.

#### Schemas
Each resource type has a schema file that defines the form of the object, allowed properties,
required properties, types, and other information. The data model uses the draft 4 JSON Schema
standard to do this. For more information, see: http://json-schema.org. To download a package
for Python schema validation see: https://github.com/Julian/jsonschema. Packages are available
for other languages to validate resources against the corresponding schema. This is part of the
strategy to leverage industry-standard tool chains.
Schema defines the class of resource and each instance of the class might implement a subset of
the available properties. A client must be aware that not every property in the schema is implemented
in every instance. Omissions might be the result of one or more of the following:
* The property might not apply to a specific HPE server model.

**NOTE: **Each property is identified as <code>readonly = true or readonly = false</code>. This indicates
that a PATCH operation can be performed on the property, but only if the resource has an <code>Allow
</code> header that allows <code>PATCH</code>. Two resources might share the same Type but have different Allow
headers, that allow or disallow a <code>PATCH</code> operation, even for properties that are <code>readonly = false</code> .

#### Finding Message Registries and Schema
There are two methods, online and offline, for finding the schema defines the data in the RESTful
API. Online, means the schema information is available by performing a GET operation to iLO.
Offline means the schema files are available on the HPE ProLiant Support Pack DVD.

#### Offline .zip File in HPE Service Pack for ProLiant
The HPE Service Pack for ProLiant (SPP) contains a folder called <code>hp_restful_api</code> which contains
several ZIP files consisting of the schema and registries of the RESTful API.
Within this .zip file is a structure identical to the structure found in the RESTful interface on iLO
except that you begin the search by reading either <code>/Schemas/index.json</code> or
<code>/Registries/index.json</code>. The format of these two <code>index.json</code> files matches the
SchemaFile.0.9.5 format of the iLO resources referenced by <code>/rest/v1.Schemas/href</code>.
In addition, the SPP contains a .zip file of the published schemas and registries for the UEFI BIOS
of each supported ProLiant server. Those .zip files are named as <code>hp-rest-classes-bios-P89-1.00_07_11_2014.zip</code>, where the P89 is the ROM family name (for each ProLiant system), and the <code>1.00-07_011_2014</code> is the ROM version and date.
To download the offline schema and registry .zip files, see: www.hpe.com.

#### Handling Schema Version: Forward and Backward Compatibility
Resources in the RESTful API are typed by name and version (e.g.<code>“ServiceRoot.1.0.0"</code>).
This provides enough information to identify not only the correct schema but also the precise version.
There are cases where the precise schema version may not be available either online or offline
(for example a BIOS update may use a newer schema than iLO presents in its schema repository.)
For this reason it is necessary for client code to perform some form of best match when searching
schemas. For instance, a resource may be of type <code><“HpBaseConfigs.1.1.0”/code> and the only
schema available is <code>“HpBaseConfigs.1.0.3”</code> or vice versa.

In order to facilitate best match, the following guidance is offered:
1. A schema file (offline in a folder) is typically named for the schema with a .json extension,
but this is not the official name of the schema. The official name base name of the schema is
included in the <code>title</code> property of the schema object. Additionally, because of some type
renames in Redfish, sometimes an old name of the schema is available in an <code>oldtitle</code> property. 

[[images/For exampl under num 1.PNG]]

2. The major version of a schema, along with the name, defines a compatible family of schema.
For example, <code>EthernetInterface.2.x.y</code> is not necessarily compatible with
<code>EthernetInterface.1.x.y</code>. The exception is version 1 should be considered forward
compatible with version 0 schema because the version 0 to 1 transition is a maturing of the
initial versions of the schema.

3. Higher minor and errata version numbers indicate forward compatible differences. For example,
<code>EthernetInterface1.1.1</code>  is a superset of <code>EthernetInterface.1.0.0</code>, so if a client
is only using 1.0.0 property definitions, the client may use the 1.1.1 schema as easily as the
1.0.0 schema. However, if the client needs to use properties new to 1.1.1, the new data is
not present in a resource of type 1.0.0.

One possible _best-match _schema algorithm might attempt to calculate the mathematical difference
between the version of a resource and all candidate schema, and choose the schema with the
smallest difference.

# Examples using the RESTful API for iLO
This section contains examples to complete a specific task using the REST API for iLO.

## Accessing the RESTful API for iLO Using Python
Python is a popular language for REST API development and includes powerful tools for rest queries.
The following is a simple example of a python query to the ServiceRoot resource:

[[images/Accessing the RESTful API for iLO using Python.PNG]]

This is a simple request example that shows the basic libraries involved and how to properly form
the request. There are many additional parameters that can be used to tighten or loosen the security
around SSL and the certificate verification process. The httplib documentation provides a more
robust picture of the libraries capabilities.
Beyond the built-in libraries like httplib, there are many other popular libraries available for Python
to perform REST operations. The requests library is one of the most popular HTTP python libraries
available today, and is also well suited for REST API development.
To see a more complete set of how to use Python with the RESTful API, review the set of examples
at https://github.com/HewlettPackard/python-proliant-sdk .

## BIOS
The examples in this section are not applicable to Moonshot servers running iLO Chassis Manager.

[[images/Python Examples3.PNG]]

**NOTE:** The RESTful API for iLO can be used to change BIOS settings on HPE ProLiant Gen9
servers or later.

## About BIOS
To GET the current BIOS configuration:
The RESTful API for iLO enables a UEFI BIOS configuration. BIOS is a system-level entity on
current architectures. The link to the BIOS configuration is from the computer system node object.
<code>SystemCollection = GET /rest/v1/Systems</code>
<code>For each item in SystemCollection.links.Member # this is a collection</code>
  <code>System = GET item.href</code>  
  <code>BIOS = GET System.Oem.Hp.links.BIOS.href</code>

[[images/About BIOS.PNG]]

The result of the GET BIOS operation is in a flat object. You cannot use PATCH to update a property
value. You can only perform GET operations on this resource.

#### Changing Settings and Understanding SettingsResults
The current configuration object for BIOS is read only. This object contains a link to a Settings
resource that you can perform a <code>PATCH</code> operation on, which is the pending settings. If you <code><GET/code> the <code><Settings/code> resource, you will see that it allows <code>PATCH</code> commands. You can change properties and then <code>PATCH</code> them back to the Settings URI. Changes to settings do not take effect until the server is reset. Before the server is reset, the current and pending settings are independently
available. After the server is reset, the pending settings are applied and you can view any errors
in the <code>SettingsResults</code>  property on the main object.
Using two separate resources offers the following benefits:
* Enables offline components (for example, BIOS) to process changes to settings in a deferred
manner.
* Allows current and pending values to remain available for review until the offline component
processes the pending settings.
* Avoids the need for complex job queues.

## Reading BIOS Defaults
The BIOS current configuration object contains a link to a separate read-only object, the
BaseConfigs, which list the BIOS default settings. 

You can GET the BIOS BaseConfigs resource:
<code>SystemCollection = GET /rest/v1/Systems</code>
<code>For each item in SystemCollection.links.Member # this is a collection</code>
  <code>System = GET item.href</code>  
  <code>BaseConfig = GET BIOS.links.BaseConfigs.href</code>
  <code>BIOS = GET System.Oem.Hp.links.BIOS.href</code>

[[images/Reading BIOS Defaults.PNG]]

Notice that BaseConfigs contains an array of default sets (or base configuration sets). Each
base config set contains a list of BIOS properties and their default values. The default base config
set contains the BIOS manufacturing defaults. It is possible for BaseConfigs to contain other sets,
like <code>default.user</code> for user custom defaults.

#### Attribute Registry
The BIOS resources are formatted differently than most other resources. BIOS resources do conform
to a schema type as all objects do. However, BIOS settings vary widely across server types and
BIOS revisions, so it is extremely difficult to publish a standard schema defining all the possible
BIOS setting properties. Furthermore, it is not possible to communicate some of the advanced
settings such as inter-setting dependencies, and menu structure in json-schema. Therefore, BIOS
uses an _Attribute Registry_.

When you GET the BIOS configuration object, observe that it still has the basic structure including
a Type. However, it also has a property called AttributeRegistry. This property points to a
registry file. This file contains a set of data for each BIOS setting (for example, PowerProfile)
including menu structure information, any dependencies with other settings, and other information.

To find the BIOS Attribute registry resource:

<code>SystemCollection = GET /rest/v1/Systems</code>
<code>For each item in SystemCollection.links.Member # this is a collection</code>
  <code>System = GET item.href</code>  
  <code>BIOS = GET System.Oem.Hp.links.BIOS.href</code>
<code>AttributeRegistryName = the value of the "AttributeRegistry" property in BIOS object</code>
<code>RegistryCollection = GET /rest/v1/Registries</code>  
<code>For each item in RegistryCollection.links.Member # this is a collection</code>
<code>Registry = GET item.href</code>
<code>If Registry.Schema beginswith AttributeRegistryName</code>
<code>For each language in Registry.Location</code>
<code>If language.Language == "en" # or choose another</code>
<code>AttributeRegistry = GET language.Uri.extref</code>

Due to their size, BIOS Attribute Registries are compressed JSON resources (gzip), so the returned
HTTP headers indicate a content-encoding of gzip. The REST client will need to decompress the
resource. This is done automatically when using a web client (like the Postman plugin).
  
[[images/Attribute registry.PNG]]


* **Attributes**: List of BIOS attributes (settings) and their meta-data, including:
**Type of each BIOS attribute (enum, string, numeric, or Boolean).
 * Possible values for enum type attributes.
 * Display strings (localized to the registry language) for the attributes and their possible
values.
 * Help text and warning text (localized).
 *Location and display order information, including menu hierarchy for an attribute.
 *Value limits, including maximum, minimum, and step values for numeric attributes, and
minimum and maximum character lengths, as well as regular expressions for string
attributes.
 *And other meta-data.

The BIOS Attribute Registries contains three top-level arrays:
* **Menus**: Array containing the BIOS attributes menus and their hierarchy. This can be used (for
instance) to build a user interface that resembles the local BIOS Setup, or to group properties
that are related such as <code>ProcessorOptions and UsbOptions</code>.
* **Dependencies**: Array containing a list of dependencies of BIOS attributes on this server. This
includes inter-setting dependencies that might cause one BIOS setting to change its value or
its <code>ReadOnly</code> property based on the value of another BIOS setting.
* **BaseConfigs**: Array containing a list of default manufacturing settings of BIOS attributes. This
is equivalent to reading the BaseConfigs resource and parsing the object named default.
Update the BIOS passwords example
To change the Administrator and Power On passwords, you must change two properties for each
password:
* **Administrator password**: Set <code>AdminPassword</code> to the new password and <code>OldAdminPassword</code>
to the old password.
* **Power On password**: Set <code>PowerOnPassword</code> to the new password and
<code>OldPowerOnPassword</code> with the old password.
If you the old password is not set, you must use a blank string ("") for the old password property.

### Updating the Administrator BIOS Password Example
1. Iterate through <code>/rest/v1/Systems</code>  and choose a member ComputerSystem.
<code>Result = {ilo-ip-address}/rest/v1/Systems/1/BIOS</code>
2. Find a link in the <code>Oem/Hp/links</code> called Bios and note the <code>BiosURI</code>.
3. <code>GET BiosObj</code> from <code>BiosURI</code> and note that it only allows <code>GET</code> (this is the current settings).
4. Find a link in <code>BiosObj</code> called <code>Settings</code> and note this URI.
5. Create a new JSON object with the <code>AdminPassword</code> and <code>OldAdminPassword</code> property changed
to <code>{"AdminPassword":"@Pa$$w0rd", "OldAdminPassword":""}</code>.
6. Update the BIOS settings. You only need to send the updated AdminName property in the request body.
<code>PATCH {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings</code>
When the server is reset, the BIOS settings are validated and adopted.

### Update the BIOS settings example
#### Prerequisites
* Minimum required session ID privileges: Configure

**Updating the BIOS Settings Example**

1. Iterate through <code>/rest/v1/Systems</code> and choose a member ComputerSystem.
<code>Result = {ilo-ip-address}/rest/v1/Systems/1/BIOS
</code>
2. Find a link in the <code>Oem/Hp/links </code>called <code>Bios</code> and note the <code>BiosURI</code>.
3. <code>GET BiosObj</code> from BiosURI and note that it only allows <code>GET</code> (this is the current settings).
4. Find a link in <code>BiosObj</code> called Settings and note this URI.
5. Obtain the BIOS settings using the URI from step 4.
<code>GET {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings</code>
6. Create a new JSON object with the <code>AdminName</code> property changed to <code>{"AdminName":"Joe Smith"}</code>. 
7. Update the BIOS settings. You only need to send the updated AdminName property in the request body.
<code>PATCH {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings</code>
8. Obtain the BIOS settings to verify you made the change to the AdminName property.
<code>GET {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings</code>
When the server is reset, the BIOS settings are validated and adopted.

[[images/Python Examples4.PNG]]

### Enable BIOS UEFI Secure Boot Example
#### Prerequisites
* Minimum required session ID privileges: Configure
**Enabling BIOS UEFI Secure Boot example**
1. Iterate through <code>/rest/v1/Systems </code> and choose a member <code>ComputerSystem</code>. Find a child resource of type <code>HpSecureBoot</code> that allows <code>PATCH</code> operations (there might be more than one but for this exercise, just choose the first one).
<code>{ilo-ip-address}/rest/v1/Systems/1/SecureBoot</code> 
2. Obtain the secure boot settings.
<code>GET {ilo-ip-address}/rest/v1/Systems/1/SecureBoot</code>
3. Create a new JSON object with the SecureBootEnable property changed to <code>{"SecureBootEnable":true}</code>. 
4. Update the secure boot settings. You only need to send the updated <code>SecureBootEnable</code> property in the request body.
<code>PATCH {ilo-ip-address}/rest/v1/Systems/1/SecureBoot</code>
When the sever is reset, the boot settings are validated and adopted.

## Revert BIOS UEFI Settings to Default Example
The BIOS Settings resource supports a special feature that allows you to revert BIOS settings to
default for the selected resource. This is accomplished by performing the PATCH or PUT operation
on a special property in the BIOS settings object: <code>{"BaseConfig": "default"}</code>. This can be
combined with other property sets to first set default values and then set specific settings all in one
operation.

**NOTE: The <code>BaseConfig</code> property might not already exist in the BIOS or BIOS Settings resources.**
To determine if the BIOS resource supports reverting the settings to default, GET the BIOS
BaseConfigs resource, and view the <code>Capabilities</code> property.

### Prerequisites
• Minimum required session ID privileges: Configure
**Revert BIOS UEFI settings to default example**
1. Iterate through <code>/rest/v1/Systems </code> and choose a member <code>ComputerSystem</code>. Find a child resource of type <code>HpBios</code> that allows PUT operations (there might be more than one but for this exercise, just choose the first one).
<code>{ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings</code> 
2. Obtain the BIOS UEFI settings.
GET {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings
3. Change or add the <code>BaseConfig</code> property to <code>{"BaseConfig":"default"}</code>  in the response body.
4. Update the BIOS UEFI settings.
<code>PUT {ilo-ip-address}/rest/v1/Systems/1/BIOS/Settings</code>
When the sever is reset, the BIOS UEFI settings are reverted to default.
**NOTE**:
* You might also view the default values for BIOS settings by finding the resource type <code>HpBaseConfigs</code>.
<code>{ilo-ip-address}/rest/v1/Systems/1/BIOS/BaseConfigs</code> 
* <code>BaseConfig</code> can be combined with other property values to first reset everything to default and then apply some specific settings in one operation.

## Configure the iSCSI Software Initiator Example

The iSCSI Software Initiator allows you to configure an iSCSI target device to be used as a boot<br>source. The BIOS current configuration object contains a link to a separate resource of type <code>HpiSCSISoftwareInitiator</code>. The BIOS current configuration resource and the iSCSI Software Initiator current configuration resources are read-only. To change iSCSI settings, you need to follow<br>another link to the <code>Settings</code> resource, which allows <code>PUT</code> and <code>PATCH</code> operations.

The iSCSI target configurations are represented in an <code>iSCSIBootSources</code> property, that is an array of objects, each containing the settings for a single target. The size of the array represents the total number of iSCSI boot sources that can be configured at the same time. Many mutable properties exist, including <code>iSCSIBootAttemptInstance</code>, which can be set to a unique integer in the range [1, <i>N</i>], where <i>N </i>is the boot sources array size. By default, this <i>instance number </i>is 0<br>for all objects, indicating that the object should be ignored when configuring iSCSI.

Each object also contains two read-only properties--<code>StructuredBootString</code> and <code>UEFIDevicePath</code>, which are only populated after the target has been successfully configured as a boot source. More information about each property is available in the corresponding schema.

The iSCSI initiator name is represented by the <code>iSCSIInitiatorName</code> property.
An additional read-only property, <code>iSCSINicSources</code>, is only shown in the iSCSI current configuration resource. This property is an array of strings representing the possible NIC instances that can be used as targets for iSCSI boot configuration. To confirm which NIC device each string corresponds to, it is recommended to cross-reference two other resources:
* A resource of type HpBiosMapping can be found through a Mappings link in the BIOS<br>current configurations resource. Within its BiosPciSettingsMappings property is an<br>array of mappings between BIOS-specific device strings (such as the NIC source string) and<br>a CorrelatableID string that can be used to refer to the same device in non-BIOS contexts.
<br>
* A collection of <code>HpServerPciDevices</code> may be found through a PCIDevices link in the <code>ComputerSystem</code> resource. The specific PCI device corresponding to the NIC instance can be found by searching for the <code>CorrelatableID</code> that will usually match a <code>UEFIDevicePath</code>. Once the <code>HpServerPciDevice</code> resource is found, you have access to all the human-readable properties useful for describing a NIC source.

Changing the <code>iSCSIBootSources</code> and <code>iSCSIInitiatorName</code> settings can be done through <code>PATCH</code> operations, very similar to how <code>HpBios</code> settings are changed. However, whereas all BIOS settings are located in a single flat object, iSCSI settings are nested into arrays and sub-objects. When doing a <code>PATCH</code> operation, use empty objects ({}) in place of those boot source objects that<br>you do not want to alter.

**Example 1 Configuring the iSCSI Software Initiator example**
This example covers a situation where you have configured two iSCSI boot sources, and you would like to edit some existing settings, and add a third source.

1. Iterate through <code>/rest/v1/Systems</code> and choose a member <code>ComputerSystem</code>. Find a child<br>resource of type <code>HpiSCSISoftwareInitiator</code> that allows <code>PATCH</code> operations.
<code>{ilo-address}/rest/v1/Systems/1/BIOS/iSCSI/Settings</code>
2. Inspect the existing <code>iSCSIBootSources</code> array. You need to inspect the <code>iSCSIBootAttemptInstance</code>  property of each object to find the boot sources you are prefer to change. 
Existing example resource:
{<br> &quot;iSCSIBootSources&quot;: [<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 1,<br> ...<br> },<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 2,<br> ...<br> },<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 0,<br> ...<br> },<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 0,<br> ...<br> }<br> ],<br> ...<br> }<br>
3. Create a new JSON object with the <code>iSCSIBootSources</code> property.<br>
{<br> &quot;iSCSIBootSources&quot;: [<br> {},<br> {<br> &quot;iSCSIConnectRetry&quot;: 2<br> },<br> {<br> &quot;iSCSIBootAttemptInstance&quot;: 3,<br> &quot;iSCSIBootAttemptName&quot;: &quot;Name&quot;,<br> &quot;iSCSINicSource&quot;: &quot;NicBootX&quot;,<br> ...<br> },<br> {}<br> ]<br> }<br>

Use an empty object in the position of instance 1 to indicate that it should not be modified. Use an object in the position of instance 2 containing the properties that should be modified--all omitted properties will remain unmodified.

To add a new boot source, find any position of instance 0 and replace it with an object containing all the new settings, and most importantly, a new unique value of <code>iSCSIBootAttemptInstance</code>.

4. Change the iSCSI software initiator settings.
<code>PATCH {ilo-address}/rest/v1/Systems/1/BIOS/iSCSI/Settings</code>

## Boot Settings
### UEFI boot structured name string
This UEFI boot structured name string is unique and represents each UEFI boot option in the system.<br>Software can identify and manipulate devices using the string's fixed format as defined in this<br>specification. Software can assume that the string unique for each boot device in the UEFI BootOrder.<br>
The UEFI boot structured name string is divided into sections separated by `.' characters, using the<br>following format:
<code><i>&lt;DeviceType&gt;</i>.<i>&lt;Location&gt;</i>.<i>&lt;Instance&gt;</i>.<i>&lt;Sub-instance&gt;</i>.<i>&lt;Qualifier&gt;</i></code> 
*** DeviceType**: The first section describes the device type (For example, HD, CD, NIC, and PCI.).<br>
* **Location**: The second and the third section together describes the location of the device (For<br>example, Slot.7 or Emb.4).<br>
* **Instance**: The third section is used with the <code><i>Location </i></code> section to describe the device location (for example, the slot number or embedded instance number).
* **Sub-instance**: The fourth section is optional, and is used as a sub-instance number in case of multiple boot options using the same instance. For example, this can be the port number for<br>a multi-port NIC.
* **Qualifier**: The fifth section is optional, and describes the logical protocol (for example, IPv4,<br>IPv6, and iSCSI).
The Structured Boot String information is part of the <code>BootSources[]property</code> in the <code>HpServerBootSettings</code> object and the <code>StructuredName</code> property in the <code>HpServerPciDevice</code> object.


[[images/Sample 1_Table_Boot Settings.PNG]]

[[images/Table 2_Boot Settings 1.PNG]]

### Change UEFI Boot Order Example
The BIOS current configuration object contains a link to a separate read-only resource of type <code>HpServerBootSettings</code> that lists the UEFI Boot Order current configuration. This is the system<br>boot order when the system is configured in the UEFI Boot Mode. The UEFI Boot Order current<br>configuration resource contains a <code>BootSources</code> property, which is an array of UEFI boot sources. Each object in that array has a unique <code>StructuredBootString</code>, among other properties that identify that boot source.

The UEFI boot order list itself is represented in a separate <code>PersistentBootConfigOrder</code>property that is an ordered array of boot sources, each referenced by its <code>StructuredBootString</code>. In addition, a <code>DesiredBootDevices</code> property lists a separate ordered list of desired boot sources that might not be listed in the BootSources property. This is useful for configuring boot from a specific SCSI or FC LUN or iSCSI target that might have not<br>been configured (and discovered by BIOS) yet.

As with the BIOS current configuration resource, the UEFI Boot Order current configuration resource
is read only (as evident by the allow header, which do not list <code>PATCH</code> as an allowed operation).
To change the UEFI Boot Order, you need to follow the link to a separate Settings resource that
you can perform a <code>PATCH</code> operation on that contains the pending UEFI Boot Order settings, and
Examples using the RESTful API for iLO update that PersistentBootConfigOrder and/or the DesiredBootDevices properties in that <code>Settings</code> resource. The settings remain pending until next reboot, and the results are reflected back in the <code>SettingsResults</code> property in the UEFI Boot Order current configuration resource. Update that <code>PersistentBootConfigOrder</code> and/or the <code>DesiredBootDevices</code> properties in that <code>Settings</code> resource. The settings remain pending until next reboot, and the results are reflected back in the <code>SettingsResults</code> property in the UEFI Boot Order current configuration resource.

#### Prerequisites
* Minimum required session ID privileges: Configure
**Changing UEFI boot order example**

1. Iterate through <code>/rest/v1/Systems</code> and choose a member <code>ComputerSystem</code>. Find a child resource of type<br> HpServerBootSettings that allows PATCH operations (there might be more than one but for this exercise, just<br>choose the first one).
<code><i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS/Boot/Settings</code> 
2. Obtain the UEFI boot order.
<code>GET <i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS/Boot/Settings</code>
3. Create a new JSON object with the <code>PersistentBootConfigOrder</code> property and change the boot order.
4. Change the UEFI boot order. You only need to send the updated <code>PersistentBootConfigOrder</code> property in the request body.
<code>PATCH <i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS/Boot/Settings</code>

When the sever is reset, the new boot order is validated and used.

### BIOS Administrator Password Considerations
If you have enabled a BIOS administrator password, you must supply extra information upon a<br>BIOS Settings <code>PATCH or PUT</code> operation. The <code>PATCH or PUT</code> operation must include an extra HTTP header:

[[images/BIOS Adm.PNG]]

### Reset all BIOS and boot order settings to factory defaults
**Reseting all BIOS and boot order settings to factory defaults**
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem. Find a child resource of type<br>
HpBios that allows PATCH operations (there might be more than one but for this exercise, just choose the first one).
<i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS/Settings
2. Obtain the BIOS and boot order settings.
GET <i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS<br>
3. Create a new JSON object with the RestoreManufacturingDefaults property and change the value to yes.
4. Reset the BIOS and boot order settings. You only need to send the updated RestoreManufacturingDefaults<br>
property in the request body.
PATCH <i>{ilo-ip-address}</i>/rest/v1/Systems/1/BIOS

## Power
### Reset a server example

[[images/Python Example5.PNG]]

Server power control is a system-node-level entity, not a chassis-level control. For example, you<br>can turn on one node in a multi-node chassis. You control power by performing an HTTP operation<br>on a computer system node object. For more information about computer system node objects see [Computer System](https://github.com/HewlettPackard/python-proliant-sdk/wiki/Getting-Started#computer-system).

Some operations in the interface are not truly RESTful GET, PUT, POST, DELETE, or PATCH. They are called custom actions and are performed with an HTTP POST containing a specific request<br>payload. Typically, actions are defined when the action you want to perform is not adequately<br>represented by the properties available in the type. For example, a power button is not readable,so you cannot GET the status of the power button. In this case, pressing the power button is an action.
Actions are POST operations with an Action property that names the action to perform and zero or more parameter properties.

### Prerequisites

* Minimum required session ID privileges: Configure
Resetting a server example
1. Iterate through /rest/v1/Systems and choose a member ComputerSystem that allows POST operations.
<i>{ilo-ip-address}</i>/rest/v1/Systems/1
2. Construct an Action object to submit to iLO.
{&quot;Action&quot;:&quot;Reset&quot;,&quot;ResetType&quot;:&quot;ForceRestart&quot;}
3. Change the Action and ResetType properties to {&quot;Action&quot;:&quot;Reset&quot;,&quot;ResetType&quot;:&quot;ForceRestart&quot;}.
4. Reset the server.
POST <i>{ilo-ip-address}</i>/rest/v1/Systems/1
The server resets and reboots.<br>

# Error messages and registries in the RESTful API for iLO

Error messages appear in several places in the RESTful API for iLO.
* An immediate response to an HTTP operation.
* A SettingsResult in the data model where other providers, such as BIOS, processed the<br>settings at some point and want to communicate status in the model.

All error cases use a basic error JSON structure called ExtendedError (ExtendedInfo in<br>Redfish), which has a Type of ExtendedError.0.9.5. The most important property in<br>ExtendedError is MessageID, a string containing a lookup key into a message registry.

MessageID helps to keep the iLO service small by keeping much of the explanatory text for an<br>error out of the code. Instead, iLO supplies an ExtendedError response, where the MessageID<br>provides enough information so that you can look up more details from another file.
For example, if you POST to the iLO license service to install an iLO license, but you supply an<br>incorrect key string, iLO responds with an error similar to the following:
HTTP response 400<br>{<br> &quot;Type&quot;: &quot;ExtendedError.0.9.5&quot;,<br> &quot;MessageID&quot;: &quot;iLO.1.0.InvalidLicenseKey&quot;}

HTTP response 400 is the standard RESTful API response to an error. In the example above, the error is easy to understand, but some errors are not easy to understand. To display a more<br>meaningful error message, parse the string iLO.0.9.InvalidLicenseKey into the following components:
* iLO.0.9--This is the base name of the message registry to consult. Look for a matching registry file.
* InvalidLicenseKey--This is the lookup key into the message registry.<br>

The search returns a result similar to the following:
&quot;InvalidLicenseKey&quot;:{<br> &quot;Description&quot;: &quot;The supplied license key is not valid.&quot;,<br> &quot;Message&quot;: &quot;The supplied license key is not valid.&quot;,<br> &quot;Severity&quot;: &quot;Warning&quot;,<br> &quot;NumberofArgs&quot;: 0,<br> &quot;ParamTypes&quot;: [],<br> &quot;Resolution&quot;: &quot;Provide a valid license key.&quot;<br>}<br>

Many error messages can also return parameters. These parameters might be plugged into the<br>strings in the registry to form detailed messages tailored to the instance of the error message

[[images/Redfish6.PNG]]

# Creating clients and avoiding incorrect assumptions

When developing a client for the RESTful API, be sure to not code based upon assumptions that are not guaranteed. The reason avoiding these assumptions is so important is that implementations may vary across systems and firmware versions, and we want your code to work consistently.

## API Architecture
The RESTful API is a hypermedia API by design. This is to avoid building in restrictive assumptions to the data model that will make it difficult to adapt to future hardware implementations. A hypermedia API avoids these assumptions by making the data model discoverable via links between resources.

The client should not interact with a URI as if it will remain static. Only specific top-level URIs (any URI in this sample code) can be assumed as static.

All URIs, with the exception of known top-level URIs, must be discovered dynamically by following<br>the href links in the data model. Clients should not make assumptions about the URIs for the resource<br>members of a collection. For instance, the URI of a collection member will NOT always be /rest/v1/.../collection/1, or 2. On Moonshot a System collection member might be<br>/rest/v1/Systems/C1N1. 

## Traversing the data model to find URIs
Although the resources in the data model are linked together, because of cross link references<br>between resources, a client may not assume the resource model is a tree. It is a graph instead, so<br>any crawl of the data model should keep track of visited resources to avoid an infinite traversal<br>loop.<br>
A reference to another resource is any property called href (@odata.id in Redfish) no matter<br>whereit occurs in a resource.
An external reference to a resource outside the data model is referred to by a property called<br>&quot;extref&quot;. Any resource referred to by extref should not be assumed to follow the conventions of the<br>API.<br>

Type Names and Versions<br>Each resource has a Type property with a value of the format Typename.x.y.z where:<br>·<br>
* x = major version - incrementing this is a breaking change to the schema.<br>
* y = minor version - incrementing this is a non-breaking additive change to the schema.<br>
* z = errata - non-breaking change. . For example alternate description text, spelling fixes, and<br>so forth.<br>

## On HTTP POST to Create new Resources
When POSTing to create a resource (e.g. create an account or session), a successful response<br>includes a Location HTTP header indicating the resource URI of the newly created resource. The<br>POST may also include a representation of the newly created object in a JSON response body<br>but may not. Do not assume the response body, but test it. It may also be an ExtendedError<br>object.

## HTTP Redirect
All clients must correctly handle HTTP redirect (e.g. 308, 301, and so on.) iLO 4 will use redirection<br>as a way to alias portions of the data model and to migrate the data model to the Redfish specified<br>URIs (for example, /redfish/...).

## FUTURE: Asynchronous tasks
In the future some operations may start asynchronous tasks. In this case, the client should recognized<br>and handle HTTP 202 if needed and the Location header will point to a resource with task<br>information and status.

## Schema vs. Implementation
The json-schema available at /rest/v1/Schemas governs the content of the resources, but keep<br>in mind:
* not every property in the schema is implemented in every implementation.<br>
* some properties are schemed to allow both null and another type like string or integer.<br>
Robust client code should check both the existence and type of interesting properties and fail<br>gracefully if expectations are not met.

## Additional client information
Clients should always be prepared for:
* Unimplemented properties (for example, a property doesn't apply in a particular case)<
* Null values in some cases if the value of a property is not currently known due to system<br>conditions<br>
* HTTP status codes other than 200 OK. Can your code handle an HTTP 500 Internal Server<br>Error with no other info
* URIs are case insensitive<br>
* HTTP header names are case insensitive<br>
* JSON Properties and Enum values are case sensitive<br>
* A client should be tolerant of any set of HTTP headers the service returns<br>

# RESTful Events and the Event Service<br>

Starting with iLO 4 2.30, iLO now features a new event subscription service that enables you to<br>subscribe to receive notifications when the REST data changes or when certain alerts occur. These<br>notifications are in the form of HTTPS POST operations to a URI of your choice.<br>
The event service is located in the data model at /rest/v1/EventService. This resource includes a<br>link to a collection of subscriptions (called EventSubscriptions located at<br>/rest/v1/EventService/EventSubscriptions).<br>

## Subscribing for Events<br>
In order to receive events, you must provide an HTTPS server accessible to iLO's network with a<br>URI you designate as the target for iLO-initiated HTTPS POST operations.<br>
Construct a JSON object conforming to the type ListenerDestination (see example) and<br>POST this to the collection indicated by the EventSubscriptions link at<br>/rest/v1/EventService/EventSubscriptions. If you receive an HTTP 201 Created<br>response, a new subscription has been added. Note that iLO does not test the destination URI<br>during this phase, so if the indicated URI is not valid, this will not be flagged until events are emitted<br>and the connection to the destination fails.<br>

[[images/Exampl2 POST.PNG]]

Much of the above content depends entirely upon your needs and setup:
* Destination </b>must be an HTTPS URI accessible to iLO's network.<br>
* EventTypes </b>in the example is everything but you could remove types from the array.<br>
* HttpHeaders </b>gives you an opportunity to specify any arbitrary HTTP headers you need for<br>the event POST operation. Note that the subscription is readable via GET to an authorized<br>iLO user.<br>
* Context may be any string.<br>

Consult the ListenerDestination schema for more details on each property. The subscription<br>will automatically expire after the TTL information specified and must be renewed.

# Troubleshooting
## Resetting the RESTful API
HPE ProLiant Gen9 servers could possibly experience a RESTful API error during system boot that<br>results in inability to configure the BIOS settings using the RESTful API and you can use this<br>workaround to resolve it. In addition, the following persistent error message might display during<br>system boot (POST) and is logged to the Integrated Management Log:
335 RESTful API Error- RESTful API PUT request failed (HTTP: Status
Code = 404)

With iLO firmware v2.20 or later, you can reset the REST API. You do this through the <br>RESTful API using any 3rd party REST web client, the HPE RESTful interface tool, or from the HPE<br>Embedded UEFI shell restclient command.<br>

**Procedure 1 Resolution 1: resetting the RESTful API using a 3rd party REST web client:**
1.Execute a POST operation to the resource at URI &lt;ilo-ip&gt;/rest/v1/managers/1 with<br>the following JSON in the request body.<br>

[[images/CopyStart.PNG]]

2.Restart the server.
For more information on how to use a 3rd party REST web client, see <i>Managing HPE Servers Using<br>the RESTful API </i>at <A href="http://www.hpe.com/info/restfulapi">http://www.hpe.com/info/restfulapi</a>.<br>

1. Download and install the HPE RESTful Interface Tool. For more information on using this tool,refer to <A href="http://www.hpe.com/info/resttool">http://www.hpe.com/info/resttool.
2. Copy and paste the following JSON into a text file and save it as hprest_tool_clear_api.json.

[[images/CopyStart1.PNG]]

3. Start the hprest tool.
hprest<br>
4. Log in to iLO.
hprest&gt; login &lt;ilo-ip&gt;<br>
5. Run the following command, pointing to the hprest_tool_clear_api.json file.
hprest&gt; rawpost hprest_tool_clear_api.json
6. Restart the server.

**Procedure 3 Resolution 3: resetting the RESTful API using the HPE Embedded UEFI Shell<br>restclient command**
1. Enter the Embedded UEFI Shell. For more information, refer to the <i>HPE UEFI Shell User Guide<br></i>at <A href="http://www.hpe.com/servers/proliant/uefi">http://www.hpe.com/servers/proliant/uefi.</a><br>

2. Copy and paste the following JSON into an ASCII text file save it as clear_api.json on<br>FAT formatted USB media.<br>

[[images/CopyStart2.PNG]]

3. Attach the USB media to the server.
4. Turn on the server and boot to the HPE Embedded UEFI Shell.<br>
5. At the UEFI shell prompt, use the partitions command to find the file system that corresponds<br>to the USB media. For example, FS0, FS1, and so on.<br>
6. To switch to the file system, type the file system name (for example, shell&gt;FS0: ).<br>
7. Execute the following command:<br>
Fs0:&gt; restclient ­m POST ­uri "/rest/v1/managers/1" ­i clear_api.json<br>
8. Restart the server.<br>

**Procedure 4 Resolution 4: Resetting the RESTful API using the iLO SSH CLI**
1. Open an SSH connection with iLO, log in using an account with administrator privileges. For<br>more information, see the <i>HPE iLO 4 Scripting and Command Line Guide </i>at <A href="http://www.hpe.com/info/iLO">http://www.hpe.com/info/iLO</a>.<br>
2. At the CLI prompt, execute the command oemhp_clearRESTAPIstate. Note that this<br>command might take a few seconds to complete.<br>
3. Restart the server.<br>

# RESTful API functionality for Gen9 servers<br>
The following table lists the additional REST API functionality available for Gen9 servers running<br>iLO 4 2.30 as compared to Gen8 servers running iLO 4 2.30.<br>

[[images/UEFI Table.png]]

# Support and other resources<br>
## Accessing Hewlett Packard Enterprise Support<br>
* For live assistance, go to the Contact Hewlett Packard Enterprise Worldwide website:<br>
<A href="http://www.hpe.com/assistance">http://www.hpe.com/assistance</a><br>

* To access documentation and support services, go to the Hewlett Packard Enterprise Support
Center website:<br>
<A href="http://www.hpe.com/support/hpesc">http://www.hpe.com/support/hpesc</a><br>

### Information to collect<br>
* Technical support registration number (if applicable)<br>
* Product name, model or version, and serial number<br>
* Operating system name and version<br>
* Firmware version<br>
* Error messages<br>
* Product-specific reports and logs<br>
* Add-on products or components<br>
* Third-party products or components<br>

## Accessing updates<br>
* Some software products provide a mechanism for accessing software updates through the
product interface. Review your product documentation to identify the recommended software
update method.<br><br>
To download product updates, go to either of the following:<br>
* Hewlett Packard Enterprise Support Center Get connected with updates page:<br>
<A href="http://www.hpe.com/support/e-updates">http://www.hpe.com/support/e-updates</a><br>
Software Depot website:<br>
<A href="http://www.hpe.com/support/softwaredepot">http://www.hpe.com/support/softwaredepot</a><br><br>
* To view and update your entitlements, and to link your contracts and warranties with your
profile, go to the Hewlett Packard Enterprise Support Center <b>More Information on Access
to Support Materials</b> page: <A href="http://www.hpe.com/support/AccessToSupportMaterials">http://www.hpe.com/support/AccessToSupportMaterials</a><br>
* <B>IMPORTANT</B>: Access to some updates might require product entitlement when accessed
through the Hewlett Packard Enterprise Support Center. You must have an HP Passport
set up with relevant entitlements. <br>

### Websites<br>
* HPE ProLiant Gen9 Server Management: <A href="http://www.hpe.com/servers/proliantgen9/docs">http://www.hpe.com/servers/proliantgen9/docs</a><br>
* HPE UEFI: <A href="http://www.hpe.com/info/ProLiant/servers/docs">http://www.hpe.com/info/ProLiant/servers/docs</a><br>
* HPE Service Pack for ProLiant: <A href="http://www.hpe.com/servers/spp/documentation">http://www.hpe.com/servers/spp/documentation</a><br>
* HPE iLO 4: <A href="http://www.hpe.com/info/ilo/docs">http://www.hpe.com/info/ilo/docs</a><br>
* HPE iLO University videos: <A href="http://www.hpe.com/info/ilo/videos">http://www.hpe.com/info/ilo/videos</a><br>
* HPE Systems Insight Manager: <A href="http://www.hpe.com/info/hpsim">http://www.hpe.com/info/hpsim</a><br>
* HPE Onboard Administrator: <A href="http://www.hpe.com/info/oa">http://www.hpe.com/info/oa</a><br>
* HPE VMware Vibs Depot: <A href="http://vibsdepot.hpe.com/">http://vibsdepot.hpe.com/</a><br>
* Hewlett Packard Enterprise Information Library: <A href="http://www.hpe.com/info/enterprise/docs">http://www.hpe.com/info/enterprise/docs</a><br>
* Hewlett Packard Enterprise Support Center: <A href="http://www.hpe.com/support/hpesc">http://www.hpe.com/support/hpesc</a><br>
* Contact Hewlett Packard Enterprise Worldwide: <A href="http://www.hpe.com/assistance">http://www.hpe.com/assistance</a><br>
* Subscription Service/Support Alerts: <A href="http://www.hpe.com/support/e-updates">http://www.hpe.com/support/e-updates</a><br>
* Software Depot: <A href="http://www.hpe.com/support/softwaredepot">http://www.hpe.com/support/softwaredepot</a><br>
* Customer Self Repair: <A href="http://www.hpe.com/support/selfrepair">http://www.hpe.com/support/selfrepair</a><br>
* Insight Remote Support: <A href="http://www.hpe.com/info/insightremotesupport/docs">http://www.hpe.com/info/insightremotesupport/docs</a><br>
* Serviceguard Solutions for HP-UX: <A href="http://www.hpe.com/info/hpux-serviceguard-docs">http://www.hpe.com/info/hpux-serviceguard-docs</a><br>
* Single Point of Connectivity Knowledge (SPOCK) Storage compatibility matrix: <A href="http://www.hpe.com/storage/spock">http://www.hpe.com/storage/spock</a><br>
* Storage white papers and analyst reports: <A href="http://www.hpe.com/storage/whitepapers">http://www.hpe.com/storage/whitepapers</a><br>







## Documents <br>
<I>RESTful API Data Model Reference</I><br>
<I>HPE iLO 4 Scripting and Command Line Guide</I><br>
<I>HPE iLO 4 Release Notes</I><br>
<I>HPE UEFI System Utilities User Guide</I><br>
<I>HPE ProLiant Gen9 Troubleshooting Guide, Volume I: Troubleshooting</I><br>
<I>HPE iLO Federation User Guide</I><br>
<I>HPE Service Pack for ProLiant Quick Start Guide</I><br>

## Customer self repair <br>
Hewlett Packard Enterprise customer self repair (CSR) programs allow you to repair your product.
If a CSR part needs to be replaced, it will be shipped directly to you so that you can install it at
your convenience. Some parts do not qualify for CSR. Your Hewlett Packard Enterprise authorized
service provider will determine whether a repair can be accomplished by CSR.<br>
For more information about CSR, contact your local service provider or go to the CSR website: <A href="http://www.hpe.com/support/selfrepair">http://www.hpe.com/support/selfrepair</a><br>

## Remote support <br>
Remote support is available with supported devices as part of your warranty or contractual support
agreement. It provides intelligent event diagnosis, and automatic, secure submission of hardware
event notifications to Hewlett Packard Enterprise, which will initiate a fast and accurate resolution
based on your product’s service level. Hewlett Packard Enterprise strongly recommends that
you register your device for remote support.<br>
For more information and device support details, go to the following website: <A href="www.hpe.com/info/insightremotesupport/docs">www.hpe.com/info/insightremotesupport/docs</a><br>




# Documentation feedback<br>
Hewlett Packard Enterprise is committed to providing documentation that meets your needs. To
help us improve the documentation, send any errors, suggestions, or comments to Documentation
Feedback (<A href="mailto:docsfeedback@hpe.com">docsfeedback@hpe.com</a>). When submitting your feedback, include the document title, part number, edition, and publication date located on the front cover of the document. For
online help content, include the product name, product version, help edition, and publication date
located on the legal notices page.<br>

