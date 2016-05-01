The PIC18F46K22 is handling all the peripherals and does the necessary processing to send the data  to CronoHub.

The firmware is divided into modules which have some general functions:
* Config function which is called at power up.
* DoWork function which is called as often as possible (in a main loop). This function must use as little time as possible.
* Hardware interrupts for peripherals. An interrupt will suspend the program flow (usually the main loop) and will execute a piece of specific code. As with the DoWork function, this will have to take as little time as possible.

The reason for the fast executing functions above is that each of them will have the chance to execute almost in real time.

### Software Modules
* [Console](MPU Console)
* [Bluetooth](MPU Bluetooth)



