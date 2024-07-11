This part is a microcontroller, but can be reprogrammed to function as a sound chip thanks to the [SoundCortexLPC](https://github.com/toyoshim/SoundCortexLPC) project by Takashi Toyoshima.

SoundCortexLPC has 4 different versions.

* SoundCortex_PSG.hex               -> For LPC810 MCU. PSG only via I2C protocol  
* SoundCortex_PSG_SCC.hex           -> For LPC810 MCU. PSG + SCC via I2C protocol  
* SoundCortex_SPI_PSG_SCC.hex       -> For LPC810 MCU. PSG + SCC via SPI protocol  
* SoundCortex_812_IOEXT_PSG_SCC.hex -> For LPC812 MCU. PSG + SCC via IOEXT protocol  
(for I2C/SPI protocol you need to build it yourself with the source code using MCUXpresso IDE)

_Note: To use the I2C protocol, it requires that you place 1K ohm pull-up resistors on the SDA and SCK lines.  
Also, I2C is a protocol that uses acknowledge polling, so if you don't have this part, the library software will fail._  

To flash the microcontroller, you need to have a USB to TTL/UART/Serial adapter.  
Below is a list of the most popular parts:
* CH340G
* FT232RL
* PL2303
* CP2102

You will also need to download [Flash Magic](https://www.flashmagictool.com/)

![fmscreenshot](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/assets/74131798/a8e610f5-c653-489d-93ea-a936158ff0c3)

Go to the download tab, get the latest version and install it.  
The installation process is straightforward. Accept the terms and conditions, Next, Next, Next, Next, Install, Finish.

_Note: To use the LPC812 microcontroller on a breadboard requires a SOP20 to DIP20 adapter or equivalent._  

_Note: Both the LPC810 and LPC812 only tolerate power supply and voltage levels of 3.3v. Check that the USB to TTL adapter has a 3.3v output. Some of them need to open them and change the power output connection. If your adapter does not have a 3.3v output, you will need to use a 3.3v voltage regulator._   
_Below is a list of the most popular parts:_  
* _AMS1117-3.3_
* _MCP1700-3302E/TO_
* _L78L33ACZ_  

_In addition, these voltage regulators require 0.1uF bypass capacitors on VIN and VOUT._

![pl2303_3v3](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/assets/74131798/05f2b942-c5d4-4fdb-b923-12db2b1fa6e9)

The connections to flash the LPC810 microcontroller are as follows:  
![microcontrollers_LPC810_ISP_637w](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/assets/74131798/2f34cfa6-0cdf-43de-a3bb-68d865c54337)

The connections to flash the LPC812 microcontroller are as follows:  
![microcontrollers_LPC812_ISP_637w](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/assets/74131798/075fcd5a-75ac-4231-8a03-fca88b7fd785)

1. In the Flash Magic software select your device (for LPC810 select LPC810M021FN8 (LPC800), for LPC812 select LPC812M101JD20 (LPC800) or equivalent).
2. Then select the COM port that your PC has assigned to the USB to TTL adapter (you can check in the device manager in the Ports (COM and LPT) category).
3. Finally in baurate select 115200.

_Note: To check that your microcontroller is alive and responding to communications, go to ISP > Read signature..., if all goes well, you should get a window showing your microcontroller signature, bootloader version and serial number, otherwise you will get an error window. In that case check the error message to find the problem, check that the COM port is correct and that the circuit connections are well done._

4. Upload the .hex file that suits your requirements
5. Press Start and you are done.