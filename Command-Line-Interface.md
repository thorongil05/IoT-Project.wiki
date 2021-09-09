A Command Line Interface is provided to track judges, to change the color of the flags and monitor the status of the track limits.

## Model

In the application, the flag and track limit entities are modeled in a taxonomy, because some properties are in common.
The class Resource is the superclass with the following properties:

- name
- path
- sector
- ip
- observable

The class Flag inherits from Resource and add the following fields:

- flagColor
- seconds

The class TrackLimit inherits from Resource.

## Status

The status of the registered and observable resources is maintained into three key-value data structure, using the name of the resource as key.

## Use cases

- when the user starts the application, the systems shows the menu and listens for registration requests
- when a registration request arrive, the system add the resource to a different map basing on the type (flag or tracklimit).

The system provides a menu, using it the user can:

- see the track limit sensors already registered
- see the flag actuators already registered
- set the sector of a resource (deployed by default with the sector set to 1)
- check the color of a specific flag
- change the color of a specific flag (if the color is yellow, the system asks to the user also the duration)
- observe the track limits

In the observing mode, the system starts to observes the track limits and prints in the console if a change has been perceived.
Using this mode, the user can receive notifications when a track limit is crossed and consequently take a decision.
When a track limit is crossed, a yellow flag is automatically triggered only in the flags in the same sector.

![automatic-yellow-flag](https://github.com/thorongil05/IoT-Project/blob/master/resources/automatic-yellow-flag.png)

In the manual changing of the flags, if the color is red, all the flags of the entire track are set automatically to red.

![Red Flag](https://github.com/thorongil05/IoT-Project/blob/master/resources/red-flag.png)