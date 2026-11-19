The hardware is very simple. Only an esp32c3 super mini, a 6-core wire with an RJ-12 jacket and a 4k7 resistor. ( i have 2 10K in parallel) If you want to make it nice you can use a piece of stripboard and a 4 core screw terminal. The wiring is explained in the picture below. Keep in mind that when the antenna of the esp is not above the stripboard, it improves the wifi experience.
The system  pulles-up the rx (D3) port with the D5 pin of the ESP. This triggers the output of a telegram by the meter. This works oke, maybe it helps to prevent the contineous serial transmission of the meter (costs energy).

Since my meter is too far away from my router (no wifi connection) i had to use a 15m long 4 core telephone cable to position the ESP closer to the router. This works oke.

the pinout of a male rj12 plug:<br>
<img width="300" height="231" alt="rj12_male" src="https://github.com/user-attachments/assets/182baeda-85f4-4355-9b58-285ad554450b" />


This wiring is suitable for a meter with a so called open collector output. With other meters this software works likely but a signal inverter may be necessary.

![p1WIRING_c3](https://github.com/user-attachments/assets/5909a665-b6b5-4db0-9147-0f19ad789097)
<br>
another suggestion using a long cable between.<br>
![p1wiring_tel](https://github.com/user-attachments/assets/baab6375-aa9b-4fa1-91e6-0f82ff1d1bd2)
<br>

After soldering on a little piece of stripboard. This is not so nice because i made the classic mistake to use the rx and tx pins. I had to correct that later.<br>
![soldered](https://github.com/patience4711/ESP32-C3-READ-P1-METER/blob/main/hardware_2.jpg)




