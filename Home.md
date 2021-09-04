# Welcome to the IoT-Project wiki!

In car competitions, expecially in the Formula 1, there is a system of flags that is useful to signal important information to the drivers through a visual form. The flags could be used in the case of off-tracks or crashes.

In most of the cases, the track is divided into sectors.

The idea is to have sensors deployed along the track: each sensor is assigned to a sector, based on its location.
The sensors should communicate with the cloud application to signal off-tracks.

An off-track could implies that:
- a car briefly went off the track and took advantage of it.
- an accident occurred.

In each sector, several flags are deployed to indicate the status of the sector to the drivers.

The flag can assume the following values:
- green: the sector is free, the driver can drive to the max.
- yellow: in the sector something happened, the driver must reduce speed.
- red: the session is suspended, the driver must reduce speed and go in the pit lane.

The user, typically a track judge, using the cloud application can monitor the status of the track and decide whether to change the flag of a sector.

![monza-track-example](https://github.com/thorongil05/IoT-Project/blob/master/resources/monza-track.png)
