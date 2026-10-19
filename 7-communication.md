## data delivery
The program is designed to provide other devices with data to stear processes. This can be:
- a battery that needs to know when to charge or to deliver energy.
- a solar diverter thet need to know whether there is energy returned, to load that into a water cyclinder.
- solar inverters that can be throttled when there is unwanted energy return.

The program is compatible with a homewizzard dongle and delivers data on /api/v1/data and /api

## request data via http:

http://ip_of_esp/api/telegram returnes the last valid complete telegram that was received. This is handy for debug purposes.

http://ip_of_esp/api/v1/data, compatible with home-wizzard) provides data in a json format: {"smr_version":"50","meter_model":1,"wifi_ssid":"WiFi.SSID()","wifi_strength":-35,"total_power_import_t1_kwh":1754.531,"total_power_import_t2_kwh":2331.301,"total_power_export_t1_kwh":723.904,"total_power_export_t2_kwh":413.349,"active_power_w":215,"active_power_l1_w":0}

http://ip_of_esp/api is for the discovery by other devices:
{"product_type":"HWE-P1","product_name":"P1 Meter","firmware_version":"4.19"}

http://ip_of_esp/get.Data also a json that is also used to update the frontpage: <br>
{"timestamp":"22/01 18:46","CON_HT":1754.549,"CON_LT":2331.301,"RET_HT":723.904,"RET_LT":413.349,"POWER_CON":212,"POWER_RET":0,"enR":1137.253,"enC":4085.85,"aPo":212,"gAs":1690.715,"threePhase":false,"rm":0}

The numeric values are float.

CON_HT = Energy consumed High tariff
CON_LT = Energy consumed Low tariff
RET_HT = Energy returned High tariff
RET_LT = Energy returned Low tariff
POWER_CON = actual power consumed
POWER_RET = actual power returned
gAs = gas consumed