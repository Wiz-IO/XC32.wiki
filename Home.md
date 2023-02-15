# Welcome to the XC32 wiki!

The platform will / must support:
* Baremetal - no Harmony
* Arduino

# Integrated Uploader 
**PicKit4 / Snap**

Uploader use "libusb-1.0.dll" https://github.com/libusb/libusb/releases

Put DLL in PlatformIO Python folder ( .platformio/penv/Scripts )

or use Microchip IPE

# Common project INI settings ( default values )

```ini
custom_xc32    = C:/Program Files/Microchip/xc32/vX.XX ; select other XC32 compiler
custom_heap    = 65536
custom_stack   = 1024
custom_opt     = -O1
custom_mapfile = 0

custom_module  = md-module.py

monitor_port   = COM26
monitor_speed  = 115200
build_flags    = -DBEEP

```

[PlatformIO Documentation](https://docs.platformio.org/en/latest/projectconf/sections/env/options/build/build_flags.html)

[custom_module = md-module.py](https://github.com/Wiz-IO/XC32/tree/main/modules)