### Welcome to the Motorola-Bag-Phone-to-GSM-Phone wiki!

The Bag Phone is a Motorola 5000x, it's missing the transceiver box but has the the handset, batteries and wiring.

Model # SLN4454A
Serial # 6629N17572
D.G. Intercommunications S/1357/4/H/500890

Components bought and being used  
* FONA 808 Shield - Mini Cellular + GPS for Ardunio
* Lithium Ploy Battery 2000mAh - this will power the shield
* Antenna 2.4GHz Duck RP-SMA 
* Interface cable RP-SMA to U.F.L
* Adafruit Passive GPS Antenna uFL 15x15 1dBi Gain ADA2461

## Wiring pin-outs on the 25 Pin D connector  
?? = Not sure. further tests/equipment needed  
Actual wiring  Handset > RJ45 > D25 D Connector > Ardunio Pin  
* Handset > Pin 7 RJ45 > Green  > D25 Pin 1 >  Ardunio Pin (Transmit Audio, Microphone Connection)
* Handset > Pin 8 RJ45 > White  > D25 Pin 6 >  Ardunio Pin (Receiver Audio to handset, (RX high) Speaker)  
* Handset > Pin 2 RJ45 > Red    > D25 Pin 8 >  Red + (Regulated 9.5V)
* Handset > Pin 3 RJ45 > Purple > D25 Pin 11 > Arduino Pin (T-Data one of the 3 wire bus lines)
* Handset > Pin 4 RJ45 > Orange > D25 Pin 12 > Ardunio Pin (C-Data one of the 3 bus lines)
* Handset > Pin 5 RJ45 > Yellow > D25 Pin 18 > Ardunio Pin (R-Data one of the 3 bus lines)
* Handset > Pin 1 RJ45 > Blue   > D25 Pin 23 > Arduino Pin (Logic GND)
* Handset > Pin 6 RJ45 > Brown  > D25 Pin 24 > Ardunio Pin (Audio GND)
---
* D25 Pin 2 > Black > GND > Mobile/Transportable Select Line (Maybe a SPI Select Chip Line??)
* D25 Pin 3 > Black > GND > (A+ Return) one of 2 black wires, Both are needed
* D25 Pin 4 > Purple > Battery +12v Fused ??
* D25 Pin 5 > Purple > Fused GND ??
* D25 Pin 15 > Purple > Fused GND (Transmit Audio)
* D25 Pin 16 > Purple > Fused Positive
* D25 Pin 17 > Black  > GND
