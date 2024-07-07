When the computer is turned on, this is the first thing that runs. Think of it as the BIOS of a PC.

This file imports libraries, creates constants and functions, initializes the hardware, among other things.

Its purpose is to reduce the final size of the programs by providing the developer with general purpose functions.

Additionally it also checks if an external EEPROM memory exists, if so, it executes its content. Think of it as if it were a media or cartridge.

Due to the modular architecture of the computer and the fact that it communicates with the hardware using communications protocols that do not perform acknowledgment for its operation, the computer does not know if a particular component is present or missing (except for the external EEPROM memory). This has the advantage that the computer can function even if one or more components are missing.

This file **must be present in the root of the internal memory** of the microcontroller.