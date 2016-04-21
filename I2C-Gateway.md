The gateway must have two hardware ports (UART and I2C) and a pin used for interrupt request. 

![Pinout][1]

At this moment the I2C address is a constant in firmware (0b10000010).

### I2CGateway commands

I2C protocol will allow the master to write or to read data from a slave. Before reading data from the slave it must know what to send back to master, so the master must write a command as a first step. After the command was written to the slave, the master sends a "Repeated START" and starts all over again with the read. 

#### Available commands

* Get Rx buffer size [0x01]
* Get data from Rx buffer [0x02]
* Get free space in Tx buffer [0x03]
* [Put data to Tx buffer [0x04]](#command4) 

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

##### Get free space in Tx buffer [0x03]

Before putting data into Tx buffer the master has to ask if the buffer has enough space available.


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


[1]:http://crono.ski/github_img/I2CGateway%20Pinout.png
[2]:https://en.wikipedia.org/wiki/I%C2%B2C#Reference_design


