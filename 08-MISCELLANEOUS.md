## REPORTING
The system saves the meterdata to a file at the end of a month. In the report these files are used to get a list of the monthly usage. We can edit these files if there is a need to do that, f.i. we have corrupted spiffs. Via serial we can issue a command like <br>**WRITE-MONTH={"month":1,"CON_LT":2286.80,"CON_HT":1705.56,"RET_LT":413.07,"RET_HT":723.77,"GAS":1604.95}**  <br>
Now the data is written to the file "/mvalues1.str in spiffs.

## SECURITY:
Since this software is public, it would be easy to hack. This is why we have the option to configure a security. This means that the access to configuration pages is prevented from outside our home network. Therefor the IP of the client is compared with that of the router. When there is a match (e.g. both have "192.168." (8 characters), the client is from inside. <br>

The securitylevel variable ( configurable via the wifi config portal) is used to configure the length of the first part that should match.<br> 
**example 1:** With a router IP starting with "172.30.1" and a client with "172.30.0.25" we can set the security level 7. Only "172.30." (the first 7 characters) match.<br> 
**Example 2:** With a router IP starting with "192.168.0" and a client with "192.168.0.234 you can set the security level to 9.<br>

This way you can figure out what number you should use, the higher the better. 
Now we can put it open to the world with more peace of mind. But use a strong password if you do. <br>
**note** the default value is 0, which means no security.

## SOFTWARE UPDATE:
The software on the ESP32C3 can be renewed 'over the air' (OTA). This works as follows: Be sure you downloaded the firmwarefile on a known location on your pc/laptop. Click <span class='kleur'>'settings'</span> and <span class='kleur'>'software update'</span>. At this page you can point to the firmware file and click 'update'.<br>

## request data via http:
**http://ip_of_esp/api/v1/power** returnes the power (usage and return).<br>
**http://ip_of_esp/API/telegram** returnes the last valid complete telegram that was received.<br>
**http://ip_of_esp/api/v1/data**, provides the signifficant data in a json format: {"smr_version":"50","meter_model":1,"wifi_ssid":"WiFi.SSID()","wifi_strength":-35,"total_power_import_t1_kwh":1754.531,"total_power_import_t2_kwh":2331.301,"total_power_export_t1_kwh":723.904,"total_power_export_t2_kwh":413.349,"active_power_w":215,"active_power_l1_w":0}<br>
**http://ip_of_esp/get.Data** also a json:  {"timestamp":"22/01 18:46","CON_HT":1754.549,"CON_LT":2331.301,"RET_HT":723.904,"RET_LT":413.349,"POWER_CON":212,"POWER_RET":0,"enR":1137.253,"enC":4085.85,"aPo":212,"gAs":1690.715,"threePhase":false,"rm":0}

The numeric values are float.<br> 
 - CON_HT     = Energy consumed High tariff<br> 
 - CON_LT     = Energy consumed Low tariff <br>
 - RET_HT     = Energy returned High tariff<br> 
 - RET_LT     = Energy returned Low tariff <br>
 - POWER_CON = actual power consumed<br>
 - POWER_RET = actual power returned<br>
 - gAs        = gas consumed<br>


