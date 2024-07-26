This software emulates AY-3-8910 and Konami SCC sound chips, however it does not work properly to date, so it is important to know its limitations in order to overcome them.

### AY-3-8910 emulation  
* SoundCortex does not support AY-3-8910 envelopes.  
_See: https://github.com/toyoshim/SoundCortex/issues/2_  

Envelopes are a feature of the AY-3-8910 that allows tones to change their amplitude over time, avoiding having to use software to control the amplitude, which results in lower memory consumption, although this affects all audio channels.  
My advice is not to use envelopes, since amplitude changes can be emulated by software with the help of instruments within Furnace program.

### Konami SCC emulation  
* SoundCortex only emulates a limited range of frequencies of the Konami SCC (G#--1 (G sharp, octave minus one) to F-5 (F, octave five)).  
_See: https://github.com/toyoshim/SoundCortex/issues/7_  

If you try to use notes above F-5, you will hear little or no tone. However, there is a trick to offset octaves.

Imagine that you have a waveform like the one shown below  
![sawtooth-og](https://github.com/user-attachments/assets/36fe68e6-cc02-4d98-8d04-e971ce1a0f62)

To gain one more octave upward, you should flatten your waveform as shown below. Furnace does not support this theory automatically and I don't think he will ever support it for something so niche. This process must be done manually. Remember that Konami SCC waveforms must be 32 bytes long. You should go to WaveTools and in the text box where next is the Scale X button put 16, then press the button, now the waveform is 16 bytes long, copy and paste the text that contains the waveform to duplicate it and make it 32 bytes long and you are done. You can repeat this process many times, but at the cost of losing half sample rate.  
![sawtooth-squashed](https://github.com/user-attachments/assets/8b6aa657-b4c3-48b7-8d94-a8e19f228d4c)

I believe these limitations can be overlooked considering the benefits it offers:
* Low cost best sound chip alternative (~ $0.5 USD)
* 8 audio channels (PSG + Wavetable)
* Small form factor (DIP8)
* Few external components
* Low pin count to interface
* No external clock required
* Easy to flash / program
