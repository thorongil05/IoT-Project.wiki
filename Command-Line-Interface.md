A Command Line Interface is provided to track judges, to change the color of the flags and monitor the status of the track limits.

- when the user starts the application, the systems shows the menu and listens for registration requests
- when a registration request arrive, the system add the resource to a different map basing on the type (flag or tracklimit).

The system provides a menu, using it the user can:

- see the track limit sensors already registered
- see the flag actuators already registered
- check the color of a specific flag
- change the color of a specific flag (if the color is yellow, the system asks to the user also the duration)
- observe the track limits

In the observing mode, the system starts to observes the track limits and prints in the console if a change has been perceived.
Using this mode, the user can receive notifications when a track limit is crossed and consequently take a decision.