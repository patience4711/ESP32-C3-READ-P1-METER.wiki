## Automatic polling
The meter is polled automatically (or not) with an interval that can be defined in the menu 'settings'. If we put this value below 10<br>
The polling is done when a client requests for data. In that case the polling is done when the previous poll is older than the set value.<br>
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



