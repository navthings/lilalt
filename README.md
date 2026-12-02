lilalt

beeping altimeter for my first rocket. attiny412 + bmp280 on a 30 x 62.5mm 2 layer board. it rides in the rocket, remembers the highest point, and after landing beeps the apogee out so i can check it against my flight sim. made for the 8-pin grant.

![](images/angle.png)

how it works

switch it on at the pad. the attiny takes a few pressure readings and uses that as ground level. in flight it reads the bmp280 about 50 times a second, turns pressure into height above the pad and keeps the max. once it's back on the ground and the height stops changing it beeps the max out one digit at a time. each digit is that many short beeps, a long beep is a 0, gap, next digit. so 193m is 1 beep, 9 beeps, 3 beeps. it repeats until you switch it off.

it only stores the max, no full flight log. that's for a bigger flight computer later. the rocket body needs a couple of vent holes next to the board so the sensor sees outside air.

the board

![](images/top.png)

U1 attiny412. 8 pins, programmed over UPDI through J2

J1 7 pin header for the adafruit bmp280 breakout (2651). i2c on PA1 (sda) and PA2 (scl), the breakout has its own pullups

BZ1 tdk PS1240P02BT passive piezo wired straight across PA3 and PA7. toggling the two pins opposite each other gives double the swing so it's loud enough off a coin cell, and no transistor needed. first version had a magnetic buzzer but a coin cell can't push ~35mA

D2 + R3 status led on PA6

BT1 CR2032 holder, SW1 slide switch for power

C1 100n and C2 10u across the supply

J2 3V3, UPDI, GND for a UPDI programmer

everything except the attiny is through hole because i'm bad at soldering.

![](images/schematic.svg)

files

hardware/ kicad project, schematic and pcb

images/ renders and schematic export

JOURNAL.md + journal/ build log with screenshots

bom.csv parts with digikey numbers, exported from kicad
