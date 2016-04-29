All the firmware modules use a type of [circular buffer][1] for keeping data to be transferred (or received). The size of the buffer may vary depending on chip memory size and functional needs. 

These buffers are used because the software has to follow multiple tasks which can not wait for the transmitting peripheral to become available. For example if the EUSART has to transmit 400 bytes at 9600bps it would take about 0.37 seconds. During that time other unbuffered data may need processing and there is chance to lost that data since the processor is busy with the EUSART transfer.

Let's take as an example a buffer with the capacity of 10 bytes.

There are two cursors to control the buffer.
* Last cursor is the place where the next byte will be put.
* Read cursor is the place of the byte to be read.
* If any cursor passes the end of the buffer, it goes back to the first position.
* The Read cursor can not outrun the Last cursor. If Read==Last the buffer is empty.
* If Last catches Read from behind, it cannot be incremented to be equal with Read. If Last is one step behind Read the buffer is full and no byte can be inserted until one byte is read and Read cursor is incremented.

Considering the behaviour above in a n byte buffer we can insert only n-1 bytes.

![Buffer][2]

[1]:https://en.wikipedia.org/wiki/Circular_buffer
[2]:http://crono.ski/github_img/Data%20Buffer.png