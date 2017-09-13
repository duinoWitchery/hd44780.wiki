# Overview
The hd44780 arduino library is more than a simple library to run a specific h/w. It is actually an expandable library package that can communicate with many different types of LCD hardware and interfaces.

The library is designed to allow communication and interfacing with hd44780 LCDs over a variety of h/w interfaces.

A major design and functional goal is to not only make the library API compatible with the IDE bundled LiquidCrystal library across all h/w interfaces, but also make the library Plug-n-Play as much as possible without affecting any other Arduino libraries.
This is accomplished by supporting the IDE library manager for installation and auto self configuration whenever possible. Self configuration is accomplished by either using auto detection through h/w probing or by sane defaults. Manual configuration is supported but not always required.

Each h/w communication interface has its own C++ i/o class.
The examples for each i/o class are grouped together in a directory by the name of the i/o class and can be found here: [File]->Examples->hd44780->ioClass

While all the examples are always available regardless of which h/w you actually have, using an example for an i/o class that is for different h/w will not work.
It will compile but obviously will not work.


The hd44780 library contains additional capabilities not available in other libraries like
- return status to tell if API functions are not working correctly (usually do to i2c communication issues)
- ability to enable automatic line wrapping
- ability to read the display RAM or LCD status
- ability to configure lcd timing to allow using LCDs that are slower (or faster) than the reference timing.
- faster than other libraries as Arduino can run in parallel with LCD commands/instructions
