## working
This ESP-P1-METER consists of an ESP module and a 6-core wire with an RJ11 jacket. The ESP module is via its serial port connected to the P1-meter. T

The ESP_ECU is capable of communicating with the meter to obtain data. This data is transmitted in the form of a text document, called a 'telegram'. 
This telegram is processed and the extracted values are displayed in a webinterface and are broadcasted via Mosquitto. Therefore the device should be connected to your home network (wifi).

## polling
The program polls data a frequency of 5 minutes. It starts pulling the Rx of the meter high which trigger the data transmission by the meter. Then the data is read line by line to extract the values we are interested in. This data is displayed on the webpage and transmitted via mosquitto an http.
## LED signals 
You can connect an external led to the ESP, this has the same behaviour as the blue on-board LED.
When the LED:<br>
- is continuously on: An accespoint has been opened.<br>
- flashes 3 times at boot: Wifi connected.<br>
- flashes once: Polling is done<br>
- flashes serveral times: zigbee is initializing<br>
- goes on when pushing the button: reboot when button released.<br>
- goes on and off when pusshing the button: Drop wifi and start AP<br> 

 ## external button / led
You can connect an external tactile switch to the ESP, this has the same behaviour as the on-board flash button.<br>
An eventual external led does the same as the blue onboard led.

### functions of the button / led
The led flashes 3 times at boot, meaning that a connection to wifi is made. When it lights up continuously, the accesspoint is opened.
<br> When the coordinator is started, the led flashes at every send command, and at a poll once.<br>
- Reboot: Keep the button pressed, the LED goes on after a few moments.
If you release it now, the ESP-ECU will reboot.<br>

- Reset WIFI: Keep the button pressed. The LED goes on and after a few seconds off again. If you release the button now, the ESP-ECU will drop the wifi credentials and reboots into the accesspoint.<br>