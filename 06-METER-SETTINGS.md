In the settings menu we can set some options for the meter properties. This gives us the possibiliy to experiment with these settings to make a certain meter work.
### metertype
We can choose the model of the meter. In future this would also define the serial properties but for now this value is only used in the returned data.
### baud rate
Modern meters work with 115200 but some older types have a baudrate of 9600. In which case databits = 7, parity is E and stopbits 1. So in this case the serial connection is initialized with Serial1.begin(9600, SERIAL_7E1, 3, 2). When not checked this is SERIAL_8N1.
### rxInvert
Many meters have tx line inverted so we have to invert the rx in order to read the telegrams.  
