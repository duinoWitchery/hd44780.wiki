# hd44780_pinIO
The hd44780_I2Cexp ioClass is used to control LCDs using direct Arduino Pin connections

It is API compatible with the IDE bundled LiquidCrystal library.

## Initialization
The hd44780_pinIO i/o class cannot auto self configure. Therefore the sketch must initialize the library using a constructor to tell the library how the LCD is wired to the Arduino. (which Arduino pins are used)
While the header file includes used are different and the name of the lcd object constructor is different, the actual constructor pin parameters are fully compatible with the IDE bundled LiquidCrystal library.

However, the hd44780_pinIO i/o class also includes support for 2 additional parameters to allow controlling an optional backlight control circuit. Note that the backlight on most LCDs uses more current than an Arduino pin can provide so an Arduino pin cannot be used to directly drive the LCD backlight.

See the included **HelloWorld** sketch for a minimal example of how to declare the lcd constructor and initialize the LCD.

## Examples
Using the Arduino IDE, hd44780_pinIO examples can be found here: `[File]->Examples->hd44780->ioClass->hd44780_pinIO`

## Technical Information
Arduino IDE LiquidCrystal page: 
[https://www.arduino.cc/en/Reference/LiquidCrystal](https://www.arduino.cc/en/Reference/LiquidCrystal)

While not all hd44780 display modules use the same pinout, here is the one that most used:
pin 1 is the pin closest to the edge of the PCB
1. - LCD gnd
1. - VCC (5v)
1. - Vo Contrast Voltage
1. - RS Register Select (rs)
1. - Read/Write
1. - Enable (en)
1. - Data 0 (db0) --------- Not used in 4 bit mode
1. - Data 1 (db1) --------- Not used in 4 bit mode
1. - Data 2 (db2) --------- Not used in 4 bit mode
1. - Data 3 (db3) --------- Not used in 4 bit mode
1. - Data 4 (db4)
1. - Data 5 (db5)
1. - Data 6 (db6)
1. - Data 7 (db7)
1. - Backlight Anode (+5v)
1. - Backlight Cathode (Gnd)

hd44780 Datasheet can be found here: [https://www.sparkfun.com/datasheets/LCD/HD44780.pdf](https://www.sparkfun.com/datasheets/LCD/HD44780.pdf)
