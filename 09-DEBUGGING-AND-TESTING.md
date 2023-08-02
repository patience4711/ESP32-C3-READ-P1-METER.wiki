This system has a lot of debug capabilities. There is an infopage with a variables dump that can indicate where values are wrong.
We can use the console to start and monitor some of the key processes.<br>
The console commands are always preceded with '10;'.<br>
When we open the console, the output of a poll shows up in the screen. Some commands:
* 10;files // shows which files are in the SPIFFS
* 10;delete=filename  // deletes a file from SPIFFS

<br>Click help to see more commands.

## 10;DIAG
At console open, this value = true. It means that all debuginfo is shown in the console. You can follow the bootup process from the moment the wifi is set. If you issue **10;diag** the value is toggled. The answer = 'set diagNose to 0/1'. You should set this to 0 when you leave the console but if you forgot, it is set to 0 at a successfull healthcheck.

## test serial port ##
If you want to be sure that the serial port on your ESP board is working, you can connect Rx and Tx with a dupont wire. Now type '10;telegram'. A test telegram will be sent.


In this case the data sent (AABBCC) was returned, so the serial communication is correct.<br>
When there is no text after 'answer', there is no answer.
## polling
We can poll manually to see the issued command and the extracted inverter data.
If we want to poll inverter 0 we issue **10;poll=0**.
## tricks
We can open multiple pages on the ESP_ECU webinterface. For instance if we open the console in one page and start the pairing process in another page, we can see what is happening in the console.