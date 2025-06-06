The hardware is very simple. just an esp32c3 super mini, a 6-core wire with an RJ-11 jacket an a 4k7 resistor. If you want to make it nice you can use a piece of stripboard and a 4 core screw terminal. The wiring is explained in the picture below.
We can pull up the rx port with a pin of the ESP. This triggers the output of a telegram by the meter. This works oke, maybe it helps to prevent the contineous serial transmission of the meter (costs energy).

Since my meter is too far away from my router (no wifi connection) i had to use a 15m long 4 core telephone cable to position the ESP closer to the router. This works oke.

This wiring is suitable for a meter with a so called open collector output. With other meters this software works likely but a signal inverter may be necessary.

![p1WIRING](https://github.com/patience4711/ESP32-C3-READ-P1-METER/blob/main/p1WIRING.jpg)<br>
another suggestion using a long cable between.<br>
![p1WIRING](https://github.com/patience4711/ESP32-C3-READ-P1-METER/blob/main/p1wiring_tel.jpg)<br>

After soldering on a little piece of stripboard.<br>
![](https://github.com/patience4711/ESP32-C3-READ-P1-METER/blob/main/theEsp32c3.jpg)




