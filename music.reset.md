_🧩🔊 This is a general-purpose audio-related function._

`music.reset()`

## Description
This function is used to reset the [music.tick](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/wiki/music.tick) function, i.e. it clears the VGM data and restarts the pointer, additionally it turns off all audio channels of the AY-3-8910 and Konami SCC.

If you use this function, you will no longer be able to use [music.tick](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/wiki/music.tick), unless you reload a VGM file with the [music.load_vgm](https://github.com/Kyuchumimo/Micro-Joy-Home-Video-Computer/wiki/music.load_vgm) function.