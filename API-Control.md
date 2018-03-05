**API Control**

Everything that can be controlled by UI buttons on the enclosure tab can be controlled by a simple html API.

You need to enable API under octoprint settings, it should be under features for the main octoprint settings.

Copy the api key, I'll reference it by **{APIKEY}** from now on.

You need configure the output from the enclosure setting to be able to use it from the API.

* Regular GPIO

<pre><code>http://**{URL}**/plugin/enclosure/setIO?status=**{STATUS}**&index_id=**{OUTPUT_ID}**&apikey=**{APIKEY}**</code></pre>

**OUTPUT_ID **is the automatic generated number id from octoprint-enclosure setting

**STATUS** is can be true to turn it on and false to turn the output off

You can request all current gpio status with

<pre><code>http://**{URL}**/plugin/enclosure/getOutputStatus?apikey=**{APIKEY}**</code></pre>

* Temperature control

<pre><code>http://**{URL}**/plugin/enclosure/setEnclosureTempHum?set_temperature=**{SET_TEMP}**&index_id=**{OUTPUT_ID}**&apikey=**{APIKEY}**</code></pre>

**SET_TEMP** is the set temperature for that temperature control item

* GCODE

<pre><code>http://**{URL}**/plugin/enclosure/sendGcodeCommand?index_id=**{OUTPUT_ID}**&apikey=**{APIKEY}**</code></pre>

* PWM

<pre><code>http://**{URL}**/plugin/enclosure/setPWM?new_duty_cycle=**{PWM_VALUE}**&index_id=**{OUTPUT_ID}**&apikey=**{APIKEY}**</code></pre>

**PWM_VALUE** should be between 0 and 100

* Neopixel

<pre><code>http://**{URL}**/plugin/enclosure/setNeopixel?red=**{RED_VALUE}**&green=**{GREEN_VALUE}**&blue=**{BLUE_VALUE}**&index_id=**{OUTPUT_ID}**&apikey=**{APIKEY}**</code></pre>

**RED_VALUE**, **GREEN_VALUE **and **BLUE_VALUE **should be a value between 0 and 255



