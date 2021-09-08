The track limit node has a sensor that signals the exit of a vehicle from the track.

## Off-Track Simulation

The sensor behavior is simulated through a function: when the value is before a pre-established threshold, a vehicle is out of the track.

```cpp
bool isCrossed() {
    int p = 1 + rand()%100;
    return p <= threshold;
}
```
This function is called when the a timer is expired. The actual value of the timer is 10s.
Since this resource is observable, a notification is sent every time the function returns true.

## Interface

It is possible to make GET calls to obtain the current status of the track limits:

- 0: track limit not crossed
- 1: track limit crossed

The resource can answer to the request using the following formats:

- XML
- JSON
- Plaintext