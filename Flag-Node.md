The flag node consists in an actuator with 3 leds that aims to simulate the flag communication system:

- green light
- yellow light
- red light

Using a POST request, a client can change the color of the flag providing the color and the number of seconds: color allowed are "red", "green", "yellow" while the number of second is used only to establish a temporary yellow flag.


## Temporary Yellow Flag

A mechanism providing temporary yellow flag is useful because typically in the motorsport the yellow flag becomes green or red after a while, basing on the situation and on the decisions of the judges. In this case, when a timer expires, the flag automatically becomes green. When a danger situation occurs, the judges must manually set the flag to red.
If the color of the flag is changed to red during the temporary yellow flag duration, the flag does not become green at the expiration of the timer.

In this node, there are two processes:

- flag_process: takes care of the registration phase
- temporary_yellow_flag: this flag changes the yellow flag to green when a timer expires.

The second process wait for a process event "POST_EVENT", triggered when the flag changes to yellow.

'''cpp
process_post(PROCESS_BROADCAST, POST_EVENT, NULL);
'''

The standard duration is 10 seconds.