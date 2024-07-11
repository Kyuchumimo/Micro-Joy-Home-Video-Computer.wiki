This part is a microcontroller, but can be reprogrammed to function as a sound chip thanks to the [AVR-AY](https://www.avray.ru/) project.

AVR-AY has 4 diferent versions and 3 configuration files.  

Firmware:  
* 2 channel with AY-3-8910 volume table  
* 2 channel with YM2149F volume table  
* 3 channel with AY-3-8910 volume table  
* 3 channel with YM2149F volume table  

Configuration files:
* standard -> parallel + serial
* parallel -> for using in real hardware (e.g. ZX-Spectrum)
* serial   -> UART RX pin @ 57600 baud rate

The latest version of AVR-AY supports the following crystal clock frequencies:
* 20 MHz (recommended)
* 24 MHz
* 25 MHz
* 27 MHz
* 28 MHz
* 28.332 MHz
* 30 MHz
* 32 MHz
* 40 MHz

_Note: The latest version does not work on stock Arduino UNO or Arduino Nano development boards due to clock requirements. However, there are older versions that do support 8 Mhz internal RC and 16 MHz XTAL. If you wish to go this route, consider that the sound experience and mode of operation may not be optimal._

To flash the microcontroller, you need to have a USBasp USB programmer for Atmel AVR controllers.

You will also need to download [Khazama AVR Programmer](http://www.khazama.com/project/programmer/)

![2](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/assets/74131798/a7ef3f2f-f09f-4e7b-a0ab-7fa64ca2ebf2)

In order for the PC to recognize your USBasp, a driver installation is required.  
Go to https://zadig.akeo.ie/ and download the latest version of Zadig. Zadig does not require installation to run.  
![zadig](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/assets/74131798/8d493039-4291-4d42-a6de-f202e088197b)

I recommend that you install libusbK (v3.1.0.0) as driver for your USBasp. If it does not work, try another driver  

...