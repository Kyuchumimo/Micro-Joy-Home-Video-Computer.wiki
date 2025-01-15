🧩🕹️ _This is a general-purpose input-related function._  

`kb_sm.get() -> scancode`

## Description
This function is different from others. It is used to return scancodes from an PC-AT / PS/2 keyboard. When called, it will interrupt everything until a key is pressed. Because of this, this function is only suitable for action-reaction games.

You can use interrupts, a new thread or a Programmable I/O to perform another task while this function is busy waiting for a key press or key release.

## Example
```py
while True:
    # kb_sm.get() waits for a value in the rx queue and returns it
    # The shift and and discard the start, parity and stop bits and align the scan code to the right
    key = (kb_sm.get() >> 22) & 0xFF
    print ('Key = {:02X}'.format(key))
```