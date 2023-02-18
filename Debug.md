Microchip not have implementation for OpenOCD via ICSP, otherwise I will integrate it<br>
Actually, the ICSP is like SWD interface<br>
_( MIPS JTAG requires a lot of wiring )_

If anyone cares, here is an implementation of the [PicKit4 protocol](https://github.com/Wiz-IO/XC32/blob/main/builder/frameworks/uploader/GEN4.py)

So, use **printf()**

for Arduino:
* -DDBG enable printf() for UART1 ( without Serial )
* or Serial.debug( true ) redirect printf for this Serial
* or Serial.print()