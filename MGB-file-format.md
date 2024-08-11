MGB is the file format that Magellan exports containing binary data.

* **0x00: BIN_HEADER_MAG**  
MG
* **0x02: BIN_HEADER_VER**  
02
* **0x04: chunkFlags**  
Used to indicate what type of content the binary contains.
BIN_CHUNK_COLORS = 1 << 1
BIN_CHUNK_CHARS = 1 << 2
BIN_CHUNK_SPRITES = 1 << 3
* **0x05: mapCount**  
* **0x06: BIN_CHUNK_COLORS (256 bytes)**  
If the option "Include Color Sets" in the export settings is checked, this chunk will appear here.
This chunk contains the TMS9918 graphics color table (32 bytes).
* **0x106: charCount**  
* **0x107: BIN_CHUNK_CHARS (2048 bytes)**  
If the option "Include Character Data" in the export settings is checked, this chunk will appear here.
This chunk contains the TMS9918 graphics pattern table.
* **0x907: spriteCount**  
This byte indicates the number of sprites available from the BIN_CHUNK_SPRITES chunk. You can choose a range of sprites to export in the export settings. The selection you have made affects this byte
* **0x908: BIN_CHUNK_SPRITES (2048 bytes)**  
If the option "Include Sprite Data" in the export settings is checked, this chunk will appear here.
This chunk contains the TMS9918 graphics sprite patterns.
* **0x1108: BIN_MAP_HEADER_RESERVED1**
* **0x1109: BIN_MAP_HEADER_RESERVED2**
* **0x110A: BIN_MAP_HEADER_RESERVED3**
* **0x110B: BIN_MAP_HEADER_RESERVED4**
* **0x110C: mapSizeChunk**  
Map area
* **0x1114: mapCols**  
Map width
* **0x1116: mapRows**  
Map height
* **0x1118: mapScreenColor**  
* **0x1119: mapToSave**  
If the option "Current Map Only" in the export settings is checked, this chunk will appear here.
This chunk contains the TMS9918 graphics name table.

⚠️ _Before exporting the binary, verify that your map is 32x24 in size and that Expanded Character Set and Graphics 1 Color Mode are checked in the options tab._  
_In the export settings check all boxes and cover the full range of characters and sprites._