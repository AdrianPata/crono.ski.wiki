The main unit is literally a box which contains the processing chips for the various functions.
* [Box enclosure](#box-enclosure)
* [Main processing unit](#main-processing-unit)
* External memory
* [RFID Reader](#rfid-reader)
* [RFID Cards](#rfid-cards)
* Bluetooth module
* [I2C Bus](#i2c-bus)
* [I2C Gateways](#i2c-gateways)

### Box Enclosure
![RP1245 HAMMOND ABS][2]
* Distributor [www.soselectronic.com][1] 
* RP1245 HAMMOND ABS
* Size: 165x125x75mm
 
### Main processing unit
![PIC18F46K22][4]
* Distributor [www.tme.eu][3]
* PIC18F46K22-I/P (Microchip)
	* EEPROM memory capacity	1024B
	* SRAM memory capacity	3896B
	* Max. frequency	64MHz
	* Operating voltage	1.8...5.5V
	* Case	DIP40
	* Program memory	64kB

### RFID Reader
![SL015M-3][6]
* Distributor [www.soselectronic.com][5]
* SL015M-3 STRONGLINK
	* Interface USART
	* Frequency 13,56MHz
	* Standard I.CODE/ISO15693

### RFID Cards
* Distributor [www.rfidshop.com][7]
* i-Code SLi genuine NXP
* Operating distance up to 10 cm
* Unique 64 bit serial number
* Memory: 1024 Bit, EEPROM Read/Write

### I2C Bus



### I2C Gateways

Because there are a couple of modules that use UART for communication and all of them must be connected to the [main processing unit](#main-processing-unit), the solution was to design a [I2C bus][8] which allows multiple devices on the same line. A custom chip with two ports acts as a proxy between the UART device and the I2C bus.

* Distributor [www.adelaida.ro][9]
* PIC12F1840
	* Program Memory Size: 7KB
	* RAM Memory Size: 256Byte 
	* CPU Speed: 32MHz
	* Embedded Interface Type: EUSART, I2C, SPI

[Go to I2C Gateway page](I2C Gateway)



[1]:http://www.soselectronic.com/?str=371&artnum=73609&name=hammond-rp1245
[2]:https://www.dropbox.com/s/x5vivo848e2ce9l/Cutie%20Hammond%20RP1245.jpg?raw=1
[3]:http://www.tme.eu/gb/details/pic18f46k22-i_p/8-bit-microchip-microcontrollers/microchip-technology/
[4]:https://www.dropbox.com/s/juiwzajj2ge11rl/DIP40.jpg?raw=1
[5]:http://www.soselectronic.ro/?str=371&artnum=142653&name=stronglink-sl015m-3
[6]:https://www.dropbox.com/s/0vgio47edj6rn0w/SL015M-3.jpg?raw=1
[7]:http://www.rfidshop.com/iso-card-i-code-sli-2730-p.asp
[8]:https://www.dropbox.com/s/lidxrvpcsbhui4j/I2C%20Bus.png?dl=0
[9]:http://www.adelaida.ro/pic12f1840.html


