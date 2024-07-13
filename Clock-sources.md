Most sound chips need a clock signal to operate. Here is a list of common operating frequencies:
* 4 Mhz
* 3.579545 MHz
* 2 Mhz
* 1.79 Mhz

The TMS9918 can supply a frequency of 3.579545 MHz on the CPUCLK pin internally by dividing its internal clock by 3.
Now if you want to obtain a frequency of 1.79 MHz, it is possible by dividing by 2 the CPUCLK signal with the help of some flip-flops or counters like the 7490.

Now if you want to obtain a specific frequency, you will need to get a Full Can Crystal Oscillator at the desired frequency or a quartz crystal at the desired frequency plus build an oscillator circuit.  
The pierce oscillator is one of the simplest oscillator circuits you can build. Below is a diagram of it:

![4Mhz_clock_circuit](https://github.com/user-attachments/assets/6c70d139-a27b-403f-9794-7e049cf17ea5)

Another solution is to use a PWM signal from e.g. a microcontroller as clock signal, but keep in mind that the higher the desired frequency, the lower its accuracy.