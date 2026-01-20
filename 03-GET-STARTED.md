## preparations
You should have the hardware ready with software installed.
Now you can power up the ESP. If your ESP already has wificredentials from a previous project you should wipe them first using the relative menu option or keep pressing the button until the led goes on and out again.

## connect to wifi network
If your device is powered the first time, the led lights up continuously. This means that it is not connected to a network and an accesspoint is opened. Open the network settings on a pc/laptop/smartphone and connect to a network 'ESP32C3-12345678'. When prompted for a passwd this is 123456789. When connected, open a webbrowser and go to '192.168.4.1 Now you'l get a form where you can fill-up your wifi credentials.
admin password: This password is needed to access the webinterface of the ESP32C3-p1METER. (default 0000).
security level: This value is used to set the security level. 7 will work in most cases. ([See here](https://github.com/patience4711/read-APSystems-YC600-QS1-DS3/wiki/08-MISCELLANEOUS#security))
Follow the on-line instructions, when done your ESP32C3 is connected and you'l know its ip. The led flashes 3 times at reboot, this means that there is a wifi connection. Now the esp is starting the zigbee coordinator which is accompanied by short flashes of the led. Now connect your pc/laptop/smartphone back to your wifi. You can browse to the address of the ESP32C3-p1METER.

## basic settings
In the 'time config' page you should set your location long and lat and the gmt offset to get the correct system time.
In the settings page you can start to fill in some things, please set poll frequency to 0 to be able to do the initial tests.
If you have a sagemcom xs210_D ESMR5, you should uncheck baud 9600, uncheck 3phase meter and check rx invert. With other meters this must be investigated or asked to chatGpt. 


