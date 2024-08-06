VGM is the file format that Micro Joy Home Video Computer uses to play music. This format contains instructions for talking to audio chips. It is an almost universal format.

These files are only a fraction of the size of, for example, an .mp3 audio file.

Beware that the VGM file compatible does not comply with a standard version, as concessions have been made to reduce the size of these as much as possible, in particular with the commands that call the Konami SCC sound chip.

The command for Konami SCC has the following format:  
`0xD2 pp aa dd : SCC1 port pp, write value dd to register aa`

This command occupies 4 bytes in total, but we can make it occupy only 3 bytes by removing the port parameter.

The port parameter can have 6 possible values, which correspond to a function of the Konami SCC sound chip.
|Value|Function|
|-|-|
|0x00|waveform|
|0x01|frequency|
|0x02|volume|
|0x03|mixer|
|0x04|waveform (0x00 used to do SCC access, 0x04 SCC+)|
|0x05|test register|

Knowing this, we can map the ports to the corresponding memory address by offsetting.

Another optimization that can be done is to remove all commands 0x94 (`0x94 ss : DAC Stream Control Write: Stop Stream`)  
I really have no idea why Furnace exports these commands. It's just garbage that does nothing and ends up making the files heavier.

We can also remove the GD3 tag. This contains information about the name, author, album, system and the software used to export the file. This can be left out, it doesn't affect anything if we remove it.

Another important change that I see necessary is to replace the mixer commands by volume commands, since the only thing they do is to complicate everything more.

⚠️ _NOTE: When exporting a VGM file from Furnace, please use version 1.61 or lower, because from version 1.70 onwards, an extra header is introduced in the format, which makes the final file heavier._

expect soon to find a tool in this repository that optimizes VGM files to be compatible with this system.