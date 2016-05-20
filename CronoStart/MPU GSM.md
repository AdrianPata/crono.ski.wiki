GSM module uses two buffers for receive and send. 

GSM module is based on state machines using the following rules.

* Each has a unique ID.
* Each state has

* There is a current state machine ID.
* A state machine has some code code associated with it.
* There is a state machine execution flag that permits execution of state machine only once. 
* On state machine ID modification, the associated code will be executed and the flag above will be set.
