The timer is a 16bit internal counter designed to measure time using the internal oscilator. 

The timer is configured to be incremented on instruction cycle (FOSC/4) base on a 1:8 prescaller.

Given a FOSC of 16Mhz, the timer will overflow 16.000.000/4/8/65536=~7.63 times/sec. 

A startup counter (**timer_alive**) is defined on a 32bit number to measure the time since the processor has started.  **systime** in console will return it's value.

**Timer counter**

Is a concept that allows different modules to measure aproximative time. It is defined by a constant counter identifier and a counter variable. The variable is initially set at zero. If the value is greater than zero, it will be decreased on every timer overflow. Depending on the value, it takes a specific time to decrease to zero. After setting the value to a number greater than zero, the module will check when it reaches zero, and that is the moment when the desired time expired.