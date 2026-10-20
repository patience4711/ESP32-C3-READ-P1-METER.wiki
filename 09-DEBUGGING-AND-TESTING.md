This system has a lot of debug capabilities. There is an infopage with a variables dump that can indicate where values are wrong.
We can use the console to start and monitor some of the key processes.<br>

When we open the console, the output of a poll shows up in the screen. Some commands:
PRINTOUT-SPIFFS // shows which files are in the SPIFFS
DELETE-FILE=filename  // deletes a file from SPIFFS
<br>Click 'help' to see all commands.

## SERIAL DEBUGGING
In addition there is info on the serial port that can be watched with the serial communicator or arduino serial monitor. If you type LIST-COMMANDS in the serial monitor, you get a list of things you can do.

## 10;DIAG
If this value = true it means that all debuginfo is shown in the console. You can follow the bootup process from the moment the wifi is set. If you issue **10;diag** the value is toggled. The answer = 'set diagNose to 0/1'. You should set this to 0 when you leave the console. In the menu "settings you can also set this bool.

## polling
We can poll the p1 meter manually to see the issued command and the extracted inverter data.
If we want to poll the meter we issue **10;poll**.
## tricks
We can open multiple pages on the ESP_ECU webinterface. For instance if we open the console in one page and browse the webinterface in another page, we can see what is happening in the console.

## stress test
In the 'settings page' put the pollFrequency on 'demand 3' and save<br> 
Open a terminal in linux, and run: START_TIME=$(date +"%H:%M:%S"); while true; do curl -s -o /dev/null http://192.168.0.xxx/api/v1/data; echo -ne "Started at: $START_TIME | Last poll: $(date +%H:%M:%S)\r"; sleep 3; done<br>
Now the ESP is asked for data every 3 seconds, just like a battery or other real-time info demanding client would do.
in the frontpage we can see the polling frequency and check that the system keeps up with this load.<br>
If not, choose another 'on-demand' option in the settingspage, if needed continue until the esp keeps up.

TIP: if your terminal closed during this test you can open a new terminal and type 'pkill -f curl' to kill the test and check with 'ps aux | grep curl'


