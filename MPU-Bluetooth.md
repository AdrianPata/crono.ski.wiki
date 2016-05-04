The bluetooth is used as an alternative gateway to the CronoStart device if the GSM is not working.

It uses two buffers:
* Bluetooth receive buffer
* Bluetooth transmit buffer

The received bytes are printed in the console.

#### Module configuration

**ATN=CronoStart** set the device name
**ATE0** character received from UART are not echoed back
**ATP=12345678** set the pin.
**ATQ0** Display result codes: OK, CONNECT, DISCONNECT, ERROR

#### UART settings

* Baud rate: 19200 bps
* Data bit: 8
* Parity: none
* Stop bit: 1

#### UART specifications

When the module is not connected, it is in command mode. When entering command, they must end with 0x0D(CR). Every answer from the module ends with 0x0D 0x0A (CR LF). 

#### UART events

**Master connect**

CONNECT  '001B-DC-0686D7'

**0d 0a** 43 4f 4e 4e 45 43   54 **20 20** 27 30 30 31 42   2d 44 43 2d 30 36 38 36   44 37 27 **0d 0a**

**Master disconnect**

DISCONNECT  '001B-DC-0686D7'

**0d 0a** 44 49 53 43 4f 4e   4e 45 43 54 **20 20** 27 30   30 31 42 2d 44 43 2d 30   36 38 36 44 37 27 **0d 0a**