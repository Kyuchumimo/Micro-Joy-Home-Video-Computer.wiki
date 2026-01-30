⚠️ _Library files must be stored in /lib in the internal memory of the microcontroller._  

Libraries are important, since they allow to interact with the hardware through the use of functions, thus reducing the size and complexity of the code.  

You can save all the libraries of this repository if you wish or only take the ones you need.

The following is a list of the libraries by category, their interface and for which hardware they are intended for
* Video  
There are no libraries for video, since it is embedded in [boot.py](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/wiki/The-boot.py-file).  

* Audio  
[music76489.py](https://github.com/Kyuchumimo/micropython-sn76489/blob/main/music76489.py) -> for SN76489 + 74HC595. SPI interface  
[musicavray.py](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/blob/main/lib/musicavray.py) -> for ATmega8/48/88/168/328. UART interface  
[musicz284.py](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/blob/main/lib/musicz284.py) -> for YMZ284 + 74HC595. SPI interface  
[music810_i2c.py](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/blob/main/lib/music810_i2c.py) -> for LPC810/812. I2C interface  
[music810_spi.py](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/blob/main/lib/music810_spi.py) -> for LPC810/812. SPI interface  
[wt588d.py](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/blob/main/lib/wt588d.py) -> for WT588D. Three-wire serial port control mode or One-wire serial port control mode  

* IO  
[sr74hc595_spi.py](https://github.com/mcauser/micropython-74hc595/blob/master/src/sr74hc595_spi.py) -> for 74HC595. SPI interface  
[sr74hc595_bitbang.py](https://github.com/mcauser/micropython-74hc595/blob/master/src/sr74hc595_bitbang.py) -> for 74HC595. Bit banging interface  
[pcf8574.py](https://github.com/mcauser/micropython-pcf8574) -> for pcf8574. I2C interface  

* Memory  
[flash_spi.py](https://github.com/peterhinch/micropython_eeprom/blob/master/flash/flash_spi.py) -> for 25xxnnnn FLASH. SPI interface  
[eeprom_spi.py](https://github.com/peterhinch/micropython_eeprom/blob/master/eeprom/spi/eeprom_spi.py) -> for 25xxnnnn EEPROM. SPI interface  
[eeprom_i2c.py](https://github.com/peterhinch/micropython_eeprom/blob/master/eeprom/i2c/eeprom_i2c.py) -> for 24xxnnnn EEPROM. I2C interface  
[fram_spi.py](https://github.com/peterhinch/micropython_eeprom/blob/master/fram/fram_spi.py) -> for FRAM. SPI interface  
[fram_i2c.py](https://github.com/peterhinch/micropython_eeprom/blob/master/fram/fram_i2c.py) -> for FRAM. I2C interface  
[spiram.py](https://github.com/peterhinch/micropython_eeprom/blob/master/spiram/spiram.py) -> for 23xxnnnn SRAM. SPI interface  
[sdcard.py](https://github.com/micropython/micropython-lib/blob/master/micropython/drivers/storage/sdcard/sdcard.py) -> for SD cards. SPI interface   
[bdevice.py](https://github.com/peterhinch/micropython_eeprom/blob/master/bdevice.py) -> MicroPython drivers for memory chips. This file must be placed in the root of the internal memory of the microcontroller.