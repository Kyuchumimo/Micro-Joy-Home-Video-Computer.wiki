🧩🔊 _This is a general-purpose audio-related function._

`music.load_vgm(filename)`

## Parameters
* **filename**: The VGM song to load. This VGM file must be converted before it can be played by the library.

## Description
Load a VGM song.

The loaded song does not play automatically. In order to play the song the user must call "tick()" every 1/60s.