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

#### Electrical issue

The logical output level on TX output pin is 1.4V, insufficient for the logical 1 for I2C Gateway (PIC12F1840). A [logical level shift will][3] be applied.

![Level Shift][4]

#### UART settings

* Baud rate: 19200 bps
* Data bit: 8
* Parity: none
* Stop bit: 1

#### I2C Gateway

| Address |   Name  | Length |       Value       |
|:-------:|:-------:|:------:|:-----------------:|
|   0x00  | I2C Adr |    1   | 0b10000010 - 0x82 |
|   0x01  |   BRGH  |    1   |        0x00       |
|   0x02  |  BRG16  |    1   |        0x01       |
|   0x03  |  SPBRG  |    2   |       0x0019      |



[1]:http://crono.ski/github_img/btm-182-pinout.png
[2]:http://crono.ski/github_img/btm-182-final.jpg
[3]:http://www.incrediblediy.com/2013/02/simple-33v5v-level-shifter.html
[4]:http://crono.ski/github_img/level_shift_3v3_5v.jpg