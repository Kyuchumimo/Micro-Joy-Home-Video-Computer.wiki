The following list of parts are compatible with the AY-3-8910:

- General Instruments / Microchip

|Model|Package type|Features|
|-|-|-|
|AY-3-8910/A|DIP40| |
|AY-3-8912|DIP28|* IO parallel port B not connected|
|AY-3-8913|DIP24|* IO parallel ports A and B not connected|
|AY-3-8914/A|DIP40| * control registers on the chip are shuffled around, and the 'expected input' on the A9 pin may be different. |
|AY-3-8916|DIP40| |
|AY-3-8917|DIP36| |
|AY-3-8930|DIP40|* The pulse width can be changed from square to four other duty cycles.  * There are three independent envelope generators, one for each channel.  * The amplitude control is more accurate (5 bit instead of 4 bit).  * The tone period setting is more accurate (16 bit vs 12 bit).  * The noise period setting is more accurate (8 bit vs 5 bit).  * The noise tone can be changed by applying an AND and OR mask to the output. * The function of the BC2 pin is changed (it is ignored and assumed to be 0 regardless of the pin state). |

- Yamaha

|Model|Package type|Features|
|-|-|-|
|YM2149/F|DIP40/EMBEDDED|* Double-rate volume envelope table. * Pin 26 can be used to halve the master clock when pulled low. |
|YM3439|DIP40/QFP44|* CMOS version of the YM2149/F |
|YMZ284|DIP16/SOP16|* IO parallel ports A and B removed. * All tree audio channels are mixed into a single sound output. * 4/8 MHz selection pin and !TEST pin removed |
|YMZ285|DIP28|* IO parallel ports A and B removed. * Built-in PCM. * All tree audio channels are mixed into a single sound output. PCM channel has its own audio output. |
|YMZ294|DIP18|* IO parallel ports A and B removed. * All tree audio channels are mixed into a single sound output. |

- Toshiba

|Model|Package type|Features|
|-|-|-|
|T7766A|DIP40| |

- Windbond

|Model|Package type|Features|
|-|-|-|
|T7766A|DIP40| |

- JFC

|Model|Package type|Features|
|-|-|-|
|95101|DIP40| |

- File

|Model|Package type|Features|
|-|-|-|
|KC89C72|DIP40| |

- Alternatives

|Model|Package type|Features|
|-|-|-|
|[SoundCortexLPC](https://github.com/toyoshim/SoundCortexLPC)|DIP8/SSOP20|* Konami SCC+ capabilities |
|[SoundCortexSTM](https://github.com/toyoshim/SoundCortexLPC)|QFP32|* Konami SCC+ capabilities |
|[AVR-AY](https://www.avray.ru/)|DIP28/QFP32/QFN32/QFN28| |
