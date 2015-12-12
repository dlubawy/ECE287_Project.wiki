# ECE287 Final Project Wiki
## Intro
We came into this project looking to design a synthesizer on a DE2-115 Altera FPGA. The main problem we faced was not knowing exactly how to produce sound. We didn't have any previous knowledge on working with a DAC/ADC or an audio controller. This would be our biggest problem to overcome.
***
## Design
The code works by having a table representing a sine wave. The switches of the FPGA will determine where in the table to begin and this will send a value representative to a location on a sine wave to the DAC. At every positive edge of the clock this value will advance to the next in the table. This repeats until the end of the table where it gets reset to the beginning point set by the switches. This allows for numerous combinations of the switches to produce varying tones. To not diminish the amount of tones we could create, we decided to use only three keys for saving our switch locations. KEY[3:1] are dedicated to saving the switch states and KEY[0] resets them. KEY[0] can also be used to just play tones according to how the switches are currently oriented.
***
