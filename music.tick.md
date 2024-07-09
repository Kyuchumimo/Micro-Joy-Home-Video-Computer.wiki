🧩🔊 _This is a general-purpose audio-related function._

`music.tick()`

## Description
Play the loaded VGM song.

Must be called at 1/60s frequency.

## Example

```py
...
music.load_vgm('my_song.vgm')

while True:
    # main loop
    # do something
    music.tick()
...
```