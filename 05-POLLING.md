## polling the meter
This means that the meter is asked for data and the ESP reads and analyses this. This can be done automatically or on demand.
 
### polling frequency
In the settings we can choose a polling frequency. If we choose 30, 60, or 300 seconds, the meter will be polled with these invervals.
if we choose an "on demand" option, the meter is polled when a data request (api/v1/data or /api/v1/power) is received.<br>
The on 'demand 3' means that the meter is only polled when the previous poll is older than 3 seconds. 
<strong>Please note:</strong> At these high frequencies the mosquitto transmission is disabled to prevent crashes of the cpu.  

### values
The data from the meter is received as a telegram. The values that are extracted are:
- CON_LT     the consumed el. energy low tariff  kWh
- CON_HT     the consumed el. energy high tariff kWh
- RET_LT     the returned el. energy low tariff  kWh
- RET_H      the returned el. energy high tariff kWh
- POWER_CON  the actual power consuming  W
- POWER_RET  the actual power returning  W
- mGAS        the consumed gas (m2)

This data is processed and displayed on the webinterface in different ways:
- on the frontpage in the form of the current meter readings.
- in a submenu in the form of a report of the monthly consumption.
- in a submenu in the form of the original received telegram.
- via a http requests like 'http//ip-of-esp/api/v1/data' (like homewizzard p1 meter)

In addition, the data is sent via mosquitto (only when polling is automatically) in the format of a json array (2 formats)

## monthly report:
This report is presented as a rolling period of 12 months. It contains monthly totals. At avery new month, the current values are saved in a file. Now we can calculate the value by subtraction 2 months from each other. In the current month we see this value as 'month todate'.

![report](https://github.com/patience4711/ESP-READ-P1-METER/assets/12282915/f4eea8d3-1fdf-45a1-a9e2-30c7cac76e5b)



