Can support all MZ chips ... for now only [EFMxxx](https://www.microchip.com/en-us/product/PIC32MZ2048EFM144) series<br>
_( I don't have any other chips and it takes time )_

It should work like a normal Arduino. There are two differences
* some functions ( as itoa ) are Microchip "standard"
* The platform is called "Arduino" _( capitalized )_ <br> 
when using libraries from the web, Check and Edit<br>
**library.properties** ... architectures=**Arduino** _( capitalized )_

## Additions

# Soft Timers

# FreeRTOS mode