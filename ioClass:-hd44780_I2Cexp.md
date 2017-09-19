# hd44780_I2Cexp
The hd44780_I2Cexp ioClass is used to control LCDs which use i2c i/o expander chips (PCF8574 or MCP23008) on backpacks
## Overview
The goal of the hd44780_I2Cexp i/o class was to create as close to a plug and play experience for LCD backpacks as possible.
With other i2c LCD libraries you must specify the I2C address. Most libraries, including the IDE library manager [LiquidCrystal_I2C](https://github.com/marcoschwartz/LiquidCrystal_I2C) library are also hard coded to work with backpacks that use a specific pin mapping between the PCF8574 and the hd44780 LCD display and if your backpack doesn't use that pin mapping, it won't work.
A few libraries, like fm's [NewLiquidCrystal](https://bitbucket.org/fmalpartida/new-liquidcrystal/wiki/Home) library allow the sketch to configure the PCF8574 pin mappings and backlight control.
If the pin mappings are not specified correctly, it will not work.
The hd44780 library can auto detect everything, the i2c address, the pin mappings, and the backlight control.
## Initialization
For nearly all the PCF8574 based backpacks and the [AdaFruit #292 backkpack](https://www.adafruit.com/product/292) in i2c mode, the library should be able to auto self configure and "just work".

See the included **HelloWorld** sketch for a minimal example of how to declare the lcd constructor and initialize the LCD.

## Examples
Using the Arduino IDE, hd44780_I2cexp examples can be found here: `[File]->Examples->hd44780->ioClass->hd44780_I2Cexp`

## Diagnostics
The hd44780_I2Cexp i/o class includes a diagnostic sketch **I2CexpDiag** which will test the i2c signals and internal RAM of the LCD module to verify that the the library is properly communicating with the LCD module.
It is highly recommended to run this sketch to verify that the library is properly talking to your backpack and LCD module.
Read the instructions in the sketch for how to run it and what to expect on the serial monitor.

### Note
A relatively small number of vendors have created PCF8574 based backpacks that have a backlight circuit design (they use FETs or incorrectly hooked up their transistor) which does not allow the backlight active level control to be automatically correctly determined by the library. In these cases the lcd backlight will operate backwards.
i.e. backlight() will turn the backlight off and noBacklight() will turn the backlight on.
The lcd will have to be manually configured to operate correctly.

The diagnostic sketch is useful for determining if this is the case for the backpack and for the the necessary manual configuration parameters.

## Technical Information
PCF8574 datasheet:  
* [https://www.aurel32.net/elec/pcf8574.pdf  ](https://www.aurel32.net/elec/pcf8574.pdf)  
* [http://www.ti.com/lit/ds/symlink/pcf8574.pdf](http://www.ti.com/lit/ds/symlink/pcf8574.pdf) 
 
MCP23008 datasheet:
* [http://ww1.microchip.com/downloads/en/DeviceDoc/21919e.pdf](http://ww1.microchip.com/downloads/en/DeviceDoc/21919e.pdf)

Arduino Board pinouts:
* [https://github.com/Bouni/Arduino-Pinout](https://github.com/Bouni/Arduino-Pinout)