# Overview
The hd44780 arduino library is more than a simple library to run a specific h/w. It is actually an expandable library package that can communicate with many different types of LCD hardware and interfaces.

The library is designed to allow communication and interfacing with hd44780 LCDs over a variety of h/w interfaces.

A major design and functional goal is to not only make the library API compatible with the IDE bundled LiquidCrystal library across all h/w interfaces, but also make the library Plug-n-Play as much as possible without affecting any other Arduino libraries.
This is accomplished by supporting the IDE library manager for installation and auto self configuration whenever possible. Self configuration is accomplished by either using auto detection through h/w probing or by sane defaults. Manual configuration is supported but not always required.

## Examples
Each h/w communication interface has its own C++ i/o class.
The examples for each i/o class are grouped together in a directory by the name of the i/o class.  
In the Arduino IDE they can be found here: `[File]->Examples->hd44780->ioClass`  
For example, the examples for the hd44780_I2Cexp i/o class will be found here:    
`[File]->Examples->hd44780->ioClass->hd44780_I2Cexp`

hd44780 also includes a few examples that are for special purposes including examples for other LCD libraries.  
Two specific examples are **LCDiSpeed** and **LCDlibTest**.    
These are intended to allow speed comparisons between various libraries.  
These two examples are available for all hd44780 i/o classes as well as a few other 3rd library LCD libraries.  
For hd44780 they will be found under each i/o class:  
<nobr>`[File]->Examples->hd44780->ioClass->{hd44780-io-class-name}->hd44780examples->LCDispeed  `</nobr>  
<nobr>`[File]->Examples->hd44780->ioClass->{hd44780-io-class-name}->hd44780examples->LCDlibTest  `</nobr>    
For 3rd party libraries they can be found here:  
<nobr>`[File]->Examples->hd44780->ioClass->otherLibraries->{3rd-party-lib-name}->hd44780examples->LCDispeed  `</nobr>  
<nobr>`[File]->Examples->hd44780->ioClass->otherLibraries->{3rd-party-lib-name}->hd44780examples->LCDlibTest`</nobr>  

Using these examples, it is easy to compare the speed of various libraries and h/w interfaces.

**NOTE:** While all the examples are always available regardless of which h/w you actually have, using an example for an i/o class that is for different h/w will not work.
It will compile but obviously will not work.

## hd44780 expanded capabilities
The hd44780 library contains additional capabilities not available in other libraries:
- return status to tell if API functions are not working correctly (usually do to i2c communication issues)
- ability to enable automatic line wrapping
- ability to read the display RAM or LCD status
- ability to configure lcd timing to allow using LCDs that are slower (or faster) than the reference timing.
- faster than other libraries as Arduino can run in parallel with LCD commands/instructions
