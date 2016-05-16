The gateway must have two hardware ports (UART and I2C) and a pin used for interrupt request. 

![Pinout][1]

### I2C address

Is kept in **EEPROM** at **0x00**.
As binary, the address allways starts with a 1 (this is a convention made so the address doesn't conflict with Proteus). 
The last bit (R/W) is allways 0.
So the device identification is made only with the remaining middle 6 bits.
The ID will be specific for the served UART device. (ToDo: a list with the id's for different devices, bluettoth, gsm, rfid etc...)

Ex. 0b10000010

### I2CGateway commands

I2C protocol will allow the master to write or to read data from a slave. Before reading data from the slave it must know what to send back to master, so the master must write a command as a first step. After the command was written to the slave, the master sends a "Repeated START" and starts all over again with the read. 

#### Available commands

* [Get Rx buffer size [0x01]](#command1) 
* [Get data from Rx buffer [0x02]](#command2) 
* [Get free space in Tx buffer [0x03]](#command3) 
* [Put data to Tx buffer [0x04]](#command4) 
* [Get UART error byte [0x05]](#command5) 
* [Set UART baud rate [0x06]](#command6) 

### Buffers

There are two [buffers](Data Buffer) which will hold the data in transit. Both are 100 bytes in size.
* One buffer will hold data that came from UART port until the master will ask for it through I2C.
* The second buffer will hold the data received from the master by I2C until it will be sent to UART port.

### EEPROM Configuration

Non volatile parameters. For actual I2C Gateway configuration, see each module page.

| Address |   Name  | Length |             Details             |
|:-------:|:-------:|:------:|:-------------------------------:|
|   0x00  | I2C Adr |    1   | Slave address stored in SSP1ADD |
|   0x01  |   BRGH  |    1   |           UART config           |
|   0x02  |  BRG16  |    1   |           UART config           |
|   0x03  |  SPBRG  |    2   |           UART config           |

### UART baud rate

The chip works at 8Mhz. and the baud rate is calculated after the formula bellow (available in the datasheet).

![UART Baud][3]

The parameters are saved in EEPROM and can be changed using command 0x06.
* BRGH at 0x01
* BRG16 at 0x02
* SPBRGH at 0x03
* SPBRG at 0x04

SPBRG can be calculated using this [application][4]. It will take as parameters FOSC and desired BAUD and will output SPBRG for all combinations of BRGH and BRG16.

Examples for FOSC=8Mhz. (SPBRG values are in decimal)


**BRGH=0, BRG16=0**

|  Baud | Actual | Error % | SPBRG |
|:-----:|:------:|:-------:|:-----:|
|  1200 |  1202  |   0.16  |  103  |
|  2400 |  2404  |   0.16  |   51  |
|  9600 |  9615  |   0.16  |   12  |
| 10417 |  10417 |    0    |   11  |

**BRGH=1, BRG16=0**

|  Baud | Actual | Error % | SPBRG |
|:-----:|:------:|:-------:|:-----:|
|  2400 |  2404  |   0.16  |  207  |
|  9600 |  9615  |   0.16  |   51  |
| 10417 |  10417 |    0    |   47  |
| 19.2k |  19231 |   0.16  |   25  |
| 57.6k |  55556 |  -3.55  |   8   |

**BRGH=0, BRG16=1**

|  Baud | Actual | Error % | SPBRG |
|:-----:|:------:|:-------:|:-----:|
|  300  |  299.9 |  -0.02  |  1666 |
|  1200 |  1199  |  -0.08  |  416  |
|  2400 |  2404  |   0.16  |  207  |
|  9600 |  9615  |   0.16  |   51  |
| 10417 |  10417 |    0    |   47  |
| 19.2k | 19.23k |   0.16  |   25  |
| 57.6k |  55556 |  -3.55  |   8   |

**BRGH=1, BRG16=1**

|  Baud  | Actual | Error % | SPBRG |
|:------:|:------:|:-------:|:-----:|
|   300  |   300  |    0    |  6666 |
|  1200  |  1200  |  -0.02  |  1666 |
|  2400  |  2401  |   0.04  |  832  |
|  9600  |  9615  |   0.16  |  207  |
|  10417 |  10417 |    0    |  191  |
|  19.2k | 19.23k |   0.16  |  103  |
|  57.6k | 57.14k |  -0.79  |   34  |
| 115.2k | 117.6k |   2.12  |   16  |


<a name="command1"></a>
##### Get Rx buffer size [0x01]

How many bytes received from the UART device are in the Rx buffer? If the UART device sends some data, the bytes get into the Rx buffer. Of course if the buffer is full the received bytes will be ignored (but a error bit will be set so the master will know that some data was lost by requesting the error byte).

Master: Start<br>
Master: 0b1000001**0** (slave address + 0[write to slave])<br>
Slave: ACK<br>
Master: **0x01** (the command)<br>
Slave: ACK<br>
Master: RepeatedStart<br>
Master: 0b1000001**1** (slave address + 1[read from slave])<br>
Slave: ACK<br>
Slave: **0x02** (slave responds with the number of bytes available to be read - 2 in this example)<br>
Master: ACK<br>
Master: Stop<br>

<a name="command2"></a>
##### Get data from Rx buffer [0x02]

Get data from the Rx buffer. The available bytes in the buffer will be sent to master one by one as long as the master requests for data ([ACK][2]). If there are no more data in the buffer, the slave will send 0x00 bytes.

Master: Start<br>
Master: 0b1000001**0** (slave address + 0[write to slave])<br>
Slave: ACK<br>
Master: **0x02** (the command)<br>
Slave: ACK<br>
Master: RepeatedStart<br>
Master: 0b1000001**1** (slave address + 1[read from slave])<br>
Slave: ACK<br>
Slave: **0x61** (slave responds with the first available byte in the buffer)<br>
Master: ACK<br>
Slave: **0x62** (slave responds with the next available byte in the buffer)<br>
Master: ACK<br>
Slave: **0x00** (there are now more bytes in the buffer so the slave sends 0x00)<br>
Master: NACK (master stops data transfer)<br>
Master: Stop<br>

<a name="command3"></a>
##### Get free space in Tx buffer [0x03]

Before putting data into Tx buffer the master has to ask if the buffer has enough space available.

Master: Start<br>
Master: 0b1000001**0** (slave address + 0[write to slave])<br>
Slave: ACK<br>
Master: **0x03** (the command)<br>
Slave: ACK<br>
Master: RepeatedStart<br>
Master: 0b1000001**1** (slave address + 1[read from slave])<br>
Slave: ACK<br>
Slave: **0x64** (slave responds with the nuber of free bytes in the buffer 0x64=100 bytes)<br>
Master: ACK<br>
Master: Stop<br>


<a name="command4"></a>
##### Put data in Tx buffer [0x04]

The content of Tx buffer will be sent to UART port as soon as possible. 

Master: Start<br>
Master: 0b1000001**0** (slave address + 0[write to slave])<br>
Slave: ACK<br>
Master: **0x03** (the command)<br>
Slave: ACK<br>
Master: **0x61** (first byte)<br>
Slave: ACK<br>
Master: **0x62** (second byte)<br>
Slave: ACK<br>
Master: **0x63** (third byte)<br>
Slave: ACK<br>
Master: Stop<br>

<a name="command5"></a>
##### Get UART error byte [0x05]

Whenever an error occurs in UART functionality, a bit will be set in the UART error byte. If the byte is read by the master, all the bits are reseted to 0.
* bit 7: Receive buffer overrun (No more space in Rx buffer to receive data from UART)
* bit 6: Receive Framing Error
* bit 5: FIFO Receive Overrun Error
* bit 4: Send buffer overrun (Tx buffer is full but master wants to push data)

Master: Start<br>
Master: 0b1000001**0** (slave address + 0[write to slave])<br>
Slave: ACK<br>
Master: **0x05** (the command)<br>
Slave: ACK<br>
Master: RepeatedStart<br>
Master: 0b1000001**1** (slave address + 1[read from slave])<br>
Slave: ACK<br>
Slave: **0x00** (slave responds with the error byte)<br>
Master: ACK<br>
Master: Stop<br>


[1]:http://crono.ski/github_img/I2CGateway%20Pinout.png
[2]:https://en.wikipedia.org/wiki/I%C2%B2C#Reference_design
[3]:http://crono.ski/github_img/I2CGateway%20UART%20baud%20calc.png
[4]:https://github.com/AdrianPata/MicrochipBaudCalculator
