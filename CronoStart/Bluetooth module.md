**BTM-182**

![BTM182][1]

The module is connected using four pins: VCC, GND, TX, RX. Also there are some LEDs to control the status.

![BTM182][2]

### General Specification

Supply voltage: 3.3V
Operating temperature range: -20C +75C

Under test conditions (22.2C 53%Humidity) the power consumption is:
* 40mA when disconnected
* 10mA when connected
* 30mA when sending data

### Configuration

#### UART settings

* Baud rate: 19200 bps
* Data bit: 8
* Parity: none
* Stop bit: 1

#### Module configuration

**ATN?** display the device name.
**ATN=CronoStart** set the device name

**ATE0** character received from UART are not echoed back

**ATP=12345678** set the pin.

**ATQ1** Does not display result codes: OK, CONNECT, DISCONNECT, ERROR

[1]:http://crono.ski/github_img/btm-182-pinout.png
[2]:http://crono.ski/github_img/btm-182-final.jpg