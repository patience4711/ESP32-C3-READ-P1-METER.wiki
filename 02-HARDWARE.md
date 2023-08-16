The hardware is very simple. just a nodeMcu and a 6-core wire with an RJ-11 jacket. The wiring is explained in the picture below.
The capacity is there to prevent the VCC to drop too much when the ESP becomes active. It seems that this is not neccesary on the more recent meters.
In most hardware setups, the resistor is connected to vcc, some say 5v, others say that it works with 3.3v as well. So i figured that we can pull up the rx port with a pin of the ESP. Will update if i know that it works.

This wiring is suitable for a meter with a so called open collector output. With other meters this software works likely but a signal inverter is necessary.

![p1WIRING](https://github.com/patience4711/ESP-READ-P1-METER/assets/12282915/105c0368-3a84-4506-aaa0-0b2130011240)<br>
![RJ_11](https://github.com/patience4711/ESP-READ-P1-METER/assets/12282915/2ee56d53-de5a-4f27-a8f4-3a69c9bcbf04)

After soldering on a little piece of stripboard. The capacity seems not needed on the newest meters.<br>
![p1wire4](https://github.com/patience4711/ESP-READ-P1-METER/assets/12282915/20bbb215-2582-4a5a-b9e9-81ad1840090b)



