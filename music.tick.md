🧩🔊 _This is a general-purpose audio-related function._

`music.tick()`

## Description
Play the loaded VGM song.

Must be called at 1/60s frequency.

## Example

```py
import time
...
music.load_vgm('my_song.vgm')

while True:
    delta = time.ticks_us()

    # main loop
    # do something
    music.tick()

    time.sleep_us(16666-time.ticks_diff(time.ticks_us(), delta))
...
```