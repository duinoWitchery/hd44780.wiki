# hd44780_pinIO
The hd44780_I2Cexp ioClass is used to control LCDs using direct Arduino Pin connections

It is API compatible with the IDE bundled LiquidCrystal library.

## Initialization
The hd44780_pinIO i/o class cannot auto self configure. Therefore the sketch must initialize the library using a constructor to tell the library how the LCD is wired to the Arduino.
While the header file includes are different and the name of the lcd object constructor is different, the actual constructor pin parameters are fully compatible with the IDE bundled LiquidCrystal library.

However, the hd44780_pinIO i/o class also includes support for 2 additional parameters for optional backlight control.

See the included **HelloWorld** sketch for a minimal example of how to declare the lcd constructor and initialize the LCD.

## Examples
hd44780_pinIO examples can be found here: [File]->Examples->hd44780->ioClass->hd44780_pinIO
