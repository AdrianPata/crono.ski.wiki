**GSM3 SIM800H**

Allows the device to connect to CronoHub.

### General Specification

*Supply voltage: 3.3V & 5V
*Operating temperature range: -40C +85C
*GPRS transfer: 85.6 kbps
*Integrate the TCP/IP protocol.
*Support SIM card: 1.8V, 3V

### Configuration

#### UART settings

* Baud rate: autobaud (1200bps to 57600bps)
* Data bit: 8
* Parity: none
* Stop bit: 1

#### I2C Gateway

| Address |   Name  | Length |       Value       |
|:-------:|:-------:|:------:|:-----------------:|
|   0x00  | I2C Adr |    1   | 0b10000100 - 0x84 |
|   0x01  |   BRGH  |    1   |        0x01       |
|   0x02  |  BRG16  |    1   |        0x00       |
|   0x03  |  SPBRG  |    2   |       0x0019      |

UART: 19200