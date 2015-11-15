### Timer of ATmega328

```
OCRn =  [ (clock_speed / Prescaler_value) * Desired_time_in_Seconds ] - 1
```

Clock --> Pre-scaler --> TCNTn +1 --> (Overflow of TCNTn) --> Sets TOVn bit of TIFR register


#### Prescaling

Can be `No prescaling`, `clock/8`, `clock/64`, `clock/256`, `clock/1024` or from external.


### Reference

