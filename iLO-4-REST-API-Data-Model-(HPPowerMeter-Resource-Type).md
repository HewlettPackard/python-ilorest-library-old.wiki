<h2 class="ResourceTypeName" id="HPPowerMeter">
"HPPowerMeter" Resource Type
</h2>
<h4>
Resource Instances
</h4>

[/rest/v1/Chassis/{item}/Power/FastPowerMeter ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Chassis/{item}/Power/FastPowerMeter)

[/rest/v1/Chassis/{item}/Power/PowerMeter ](http://h22208.www2.hp.com/eginfolib/servers/docs/HPRestfultool/iLo4/data_model_reference.html#/rest/v1/Chassis/{item}/Power/PowerMeter)


See [Resource Map](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model#resource-map) for more details.

<div id="HPPowerMeter" class="ExternalDoc">
<!-- tag1 -->
</div>
<p>
"HPPowerMeter" defines the following properties:
</p>
<h3 class="PropertyName">
"Average"
</h3>
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)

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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)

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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
"dyn"
"min"
"max"
"osc"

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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
This property is a member of [HPPowerMeter](https://github.com/HewlettPackard/python-proliant-sdk/wiki/iLO-4-REST-API-Data-Model-(HPPowerMeter-Resource-Type)#hppowermeter-resource-type)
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
