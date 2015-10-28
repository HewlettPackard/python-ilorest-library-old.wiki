# HP RESTful API Data Model Reference for iLO 4—Redfish 1.0 Conformance (Cont)

<h2 class="ResourceTypeName" id="HpiLOActiveHealthSystem">
          "HpiLOActiveHealthSystem" Resource Type
        </h2>
<h4>
          Resource Instances
        </h4>

[/rest/v1/Managers/{item}/ActiveHealthSystem ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Managers/{item}/ActiveHealthSystem)


See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="HpiLOActiveHealthSystem" class="ExternalDoc">
  <!-- tag1 -->
</div>
<p>
          "HpiLOActiveHealthSystem" defines the following properties:
        </p>
<h3 class="PropertyName">
            "AHSEnabled"
            </h3>
<div>
  <p>
              This property is a member of [HpiLOActiveHealthSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------)  

<div class="PropertyDescription">Determines whether HP Active Health System logging is enabled or disabled.</div>
</div>
<div id="HpiLOActiveHealthSystem:AHSEnabled" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="HpiLOActiveHealthSystem:AHSEnabled">
        <p>
            <em>When this property is enabled by PATCHing the value to true, iLO 4 will respond with "ResetRequired" and iLO 4 must be reset for the setting to take effect.  PATCHing the value to false does not require an iLO 4 reset.</em>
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
    <tr>
      <td class="HTTPOperation">PATCH</td>
      <td class="HTTPSupport">
                    This property may be PATCHed if the resource instance of this type supports PATCH in the HTTP Allow headers.
                  </td>
    </tr>
  </table>
  <h4>PATCH Example</h4>
  <p>HTTP PATCH to resource with request JSON:</p>
  <div class="Code">{"AHSEnabled": true}</div>
  <p>
                The property "AHSEnabled" on resource type <a href="#HpiLOActiveHealthSystem">HpiLOActiveHealthSystem</a> may
                not support PATCH of all values and may result in an HTTP 400 error with response of Type <a href="#ExtendedError">ExtendedError</a>.
                Multiple properties may be included in a single HTTP PATCH operation as long as the request is properly formatted JSON.  To address an array entry other than the first, insert nulls as placeholders
                on skipped array entries.
              </p>
</div>
<h3 class="PropertyName">
            "LocationParameters/case_no"
            </h3>
<div>
  <p>
              This property is a member of <a href="#HpiLOActiveHealthSystem">HpiLOActiveHealthSystem</a></p>
  <div class="PropertyDescription">This query parameter may be added to the AHS location URI to insert the case number into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&amp;&amp;case_no=abc123.</div>
</div>
<div id="HpiLOActiveHealthSystem:LocationParameters/case_no" class="ExternalDoc">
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
            "LocationParameters/co_name"
            </h3>

              This property is a member of [HpiLOActiveHealthSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------)

  <div class="PropertyDescription">This query parameter may be added to the AHS location URI to insert the company name into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&amp;&amp;co_name=myCompany.</div>
</div>
<div id="HpiLOActiveHealthSystem:LocationParameters/co_name" class="ExternalDoc">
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
            "LocationParameters/contact_name"
            </h3>
              This property is a member of [HpiLOActiveHealthSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------)
  <div class="PropertyDescription">This query parameter may be added to the AHS location URI to insert the contact name into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&amp;&amp;contact_name=JohnDoe.</div>
</div>
<div id="HpiLOActiveHealthSystem:LocationParameters/contact_name" class="ExternalDoc">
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
            "LocationParameters/downloadAll"
            </h3>
              This property is a member of [HpiLOActiveHealthSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------)  <div class="PropertyDescription">This query parameter should be used to download entire AHS log. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1.</div>
</div>
<div id="HpiLOActiveHealthSystem:LocationParameters/downloadAll" class="ExternalDoc">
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
            "LocationParameters/email"
            </h3>
This property is a member of [HpiLOActiveHealthSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------)
  <div class="PropertyDescription">This query parameter may be added to the AHS location URI to insert the contacts email address into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&amp;&amp;email=abc@xyz.com.</div>
</div>
<div id="HpiLOActiveHealthSystem:LocationParameters/email" class="ExternalDoc">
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
            "LocationParameters/from"
            </h3>
This property is a member of [HpiLOActiveHealthSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------)
  <div class="PropertyDescription">This query parameter may be added with the 'to' query parameter to the AHS location URI to limit the range of data returned. The default range is the last seven days of the log and the format is (yyyy-mm-dd). 'downloadAll' parameter should not be used with this query parameter. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?from=2014-03-01&amp;&amp;to=2014-03-30.</div>
</div>
<div id="HpiLOActiveHealthSystem:LocationParameters/from" class="ExternalDoc">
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
            "LocationParameters/phone"
            </h3>
This property is a member of [HpiLOActiveHealthSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------)
  <div class="PropertyDescription">This query parameter may be added to the AHS location URI to insert the contacts phone number into the AHS log header. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?downloadAll=1&amp;&amp;contact_name=JohnDoe&amp;&amp;phone=555-555-5555.</div>
</div>
<div id="HpiLOActiveHealthSystem:LocationParameters/phone" class="ExternalDoc">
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
            "LocationParameters/to"
            </h3>
This property is a member of [HpiLOActiveHealthSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------)
  <div class="PropertyDescription">This query parameter may be added with the 'from' query parameter to the AHS location URI to limit the range of data returned. The default range is the last seven days of the log and the format is (yyyy-mm-dd). 'downloadAll' parameter should not be used with this query parameter. For example, http://iloname.example.net/ahsdata/HP_xxxxxxxxxx_20140821.ahs?from=2014-03-01&amp;&amp;to=2014-03-30.</div>
</div>
<div id="HpiLOActiveHealthSystem:LocationParameters/to" class="ExternalDoc">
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
            "links/AHSLocation/extref"
            </h3>
This property is a member of [HpiLOActiveHealthSystem](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HpiLOActiveHealthSystem-Resource-Type)#----------hpiloactivehealthsystem-resource-type--------)
  <div class="PropertyDescription">The URI of an external resource.</div>
</div>
<div id="HpiLOActiveHealthSystem:links/AHSLocation/extref" class="ExternalDoc">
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
<h3 id="HpiLOActiveHealthSystem:ClearLog" class="PropertyName">
            POST Action "ClearLog"
          </h3>
<div class="PropertyDescription"/>
<div id="HpiLOActiveHealthSystem:ClearLog" class="ExternalDoc"><!-- tag3 --><div class="Annotation" id="HpiLOActiveHealthSystem:ClearLog">
        <p class="style1">
            Clears the Active Health System Log.
            <em>When this action is invoked, iLO 4 will respond with "ResetRequired" and iLO 4 must be reset for the setting to take effect.</em>
    
<h4>Example</h4>
<p>HTTP POST to resource with request JSON:</p>
<div class="Code">
            {
                  "Action": "ClearLog"}
          </div>
