GSM module uses two buffers for receive and send. 

GSM module is based on state machines using the following rules.

* Each has a unique ID.
* Each state has

* There is a current state machine ID.
* A state machine has some code code associated with it.
* There is a state machine execution flag that permits execution of state machine only once. 
* On state machine ID modification, the associated code will be executed and the flag above will be set.

## AT Command syntax

AT prefix must be set at the beginning of each command line. The command terminator is <CR>.

Response format: <CR><LF>response<CR><LF>

## SIM800H initialization

Unsolicited messages:
* RDY
* +CFUN: 1
* +CREG: 0
* +CPIN: SIM PIN

Init commands:
* AT+CPIN=0000
	* OK
	* +CPIN: READY
	* +CREG: 2
	* +CREG: 1,"00AA","54BB"
	* Call Ready
	* SMS Ready
* +CMTI: "SM",1 : A fost primit un sms
* AT+CMGR=1 : Citire mesaj
	* +CMGR: "REC UNREAD","+40372061101","","16/05/20, 15:18:16+12"
	* Apeluri pierdute: mesaj mesaj
	* OK
* AT+CMGD=1 : Stergere mesaj

* AT+SAPBR=3,1,"Contype","GPRS" : Bearer settings, set parameters
* AT+SAPBR=3,1,"APN","net"
* AT+SAPBR=2,1 : Query bearer
	* +SAPBR: 1,3,"0.0.0.0"
		* 0 connecting
		* 1 connected
		* 2 closing
		* 3 closed
* AT+SAPBR=1,1 : Open bearer

* AT+CIPGSMLOC=1,1 : first query for coordinates, second is bearer
	* +CIPGSMLOC: 0,26.127277,44.452560,2016/05/21,14:35:10


* AT+CSTT="net" : Set APN
* AT+CIICR : Bring up wireless
* AT+CIFSR : Get local ip address
* AT+CDNSGIP=crono.ski : Get ip for domain
	* +CDNSGIP: 1,"crono.ski","77.81.165.88"

* AT+CSQ : Signal quality
	* +CSQ: 31,0 : second parameter is the bearer
		* 0 -115 dBm or less
		* 1 -111 dBm
		* 2..30 -110..-54 dBm
		* 21 -52dBm or greater
		* 99 not known

* AT+CREG?
* AT+CGATT? : Attach or deatach
	* +CGATT: 1
* AT+CIPSTART="TCP","188.27.196.23","3895"
	* CONNECT OK
	* STATE: TCP CLOSED
	* CONNECT FAIL
* AT+CIPSEND=3 : se trimit 3 biti
	* SEND OK
* AT+CIPCLOSE=0 : 0 slow close, 1 quick close
	* CLOSE OK
* AT+CPOWD=1
* ATD333;
	* NO CARRIER
* AT+CENG=2 : engineering mode


## SIM800H configuration

**AT&W** save current config

**AT+IPR=19200** set the baud rate to 19200. Other possible values:
* 0 (auto-bauding)
* 1200
* 2400
* 4800
* 9600
* 19200
* 38400
* 57600
* 115200


