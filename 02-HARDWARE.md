The hardware is very simple. just a nodeMcu and a 6-core wire with an RJ-11 jacket. The wiring is explained in the picture below.
In most hardware setups, the resistor is connected to vcc, some say 5v, others say that it works with 3.3v as well. So i figured that we can pull up the rx port with a pin of the ESP. And that works oke, maybe it helps to prevent the contineous serial transmission of the meter (costs energy).

Since my meter is too far away from my router (no wifi connection) i had to use a 15m long 4 core telephone cable to position the ESP closer to the router. This works oke.

This wiring is suitable for a meter with a so called open collector output. With other meters this software works likely but a signal inverter may be necessary.

![p1WIRING](https://github.com/patience4711/ESP-READ-P1-METER/blob/main/p1WIRING.jpg)<br>
another suggestion using a long cable between.<br>
![p1WIRING](https://github.com/patience4711/ESP-READ-P1-METER/blob/main/p1wiring_tel.jpg)<br>

After soldering on a little piece of stripboard. The capacity seems not needed on the newest meters.<br>
![p1wire4](https://github.com/patience4711/ESP-READ-P1-METER/assets/12282915/bdae3122-d2ec-4ab3-b3fd-ff18c4623abe)




