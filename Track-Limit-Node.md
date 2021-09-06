## Off-Track Simulation

The sensor behaviour is simulated through a function

```cpp
bool isCrossed() {
    int p = 1 + rand()%100;
    return p <= 10;
}
```

## Accident Simulation