This module allows receiving commands form user on UART interface. This module uses port EUSART1 of PIC18F46K22.

It is configured to work at 9600bps.

It uses two buffers:
* UART receive buffer
* UART transmit buffer

All the received bytes on UART port are stored in the RX buffer and represent the user input. 0x0D is considered the end of the line (submit command) and all the characters up to 0x0D represent the user command. The user input is echoed back in the console.

#### Commands
* **uerr** will display the UART error byte.
* **bt:...** will send the charachters after "bt:" to the [bluetooth](Bluetooth module) device.
* **systime** display the time since system start
