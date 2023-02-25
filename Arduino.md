Can support all MZ chips ... for now only [EFMxxx](https://www.microchip.com/en-us/product/PIC32MZ2048EFM144) series<br>
_( I don't have any other chips and it takes time )_

It should work like a normal Arduino. There are two differences
* some functions ( as itoa ) are Microchip "standard"
* The platform is called "Arduino" _( capitalized )_ <br> 
when using libraries from the web, Check and Edit<br>
**library.properties** ... architectures=**Arduino** _( capitalized )_

# Additions

## Soft Timers
[Miliseconds software timers](https://github.com/Wiz-IO/framework-XC32/tree/main/src/SYS_Timers), executed with [loop()](https://github.com/Wiz-IO/framework-XC32/blob/main/arduino/cores/EFM/arduino.cpp#L29)
```c

void timer_cb(struct swTimer_t *timer){
    digitalToggle( LED );
}

swTimer_t  T = swTimer(1000 ms, ONESHOT or PERIODIC, timer_cb);
swTimerStart( T );

```

## FreeRTOS mode
```ini
custom_module = $MODULES/common/md-freertos.py
```
setup() & loop() is executed in OS [main task](https://github.com/Wiz-IO/framework-XC32/blob/main/arduino/cores/EFM/arduino.cpp#L50)<br>
Default ARDUINO_STACK_SIZE = ( 10 * 1024 ) or pre-define it<br>