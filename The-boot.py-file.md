When the computer is turned on, this is the first thing that runs. Think of it as the BIOS of a PC.

![micro_joy_hvc_boot png](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/assets/74131798/e6b74815-7f4c-4401-8be5-87d569ab5f4e)

This file imports libraries, creates constants (like some pin descriptions (not all pin descriptions are found in boot.py, some pin descriptions are found in the libraries themselves)), functions and initializes the hardware.

Its purpose is to reduce the final size of the programs by providing the developer with general purpose functions.

Additionally it also checks if an external EEPROM memory exists, if so, it executes its content. Think of it as if it were a media or cartridge.

Due to the modular architecture of the computer and the fact that it communicates with the hardware using communications protocols that do not perform acknowledgment for its operation, the computer does not know if a particular component is present or missing (except for the external EEPROM memory). This has the advantage that the computer can function even if one or more components are missing.

This file **must be present in the root of the internal memory** of the microcontroller.