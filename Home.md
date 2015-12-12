# ECE287 Final Project Wiki
By: Andrew Lubawy & Daniel Balch
## Intro
We came into this project looking to design a synthesizer on a DE2-115 Altera FPGA. The main problem we faced was not knowing exactly how to produce sound. We didn't have any previous knowledge on working with a DAC/ADC or an audio controller. We also wanted to be able to mix a live audio signal with function-generated sound signals, but the examples of code we found were not very helpful (sometimes too difficult to understand) for capturing sound from the DE2-115. So instead, we decided to build on the helpful examples we could find, which were geared towards simpler tasks such as emitting specific tones.
***
## Design
The code works by using a lookup table representing a sine wave. The switches of the FPGA will determine where in the table to start from, and this will send a value representative of a location on a sine wave to the DAC. The effect of changing the amount of the sine wave table to use (and having this segment play repeatedly) is to change the frequency of the output, even though the shape of the original wave is not being compressed or stretched. At every positive edge of the clock, the next value from the segment of the sine wave table being used will be send to the audio codec. Our design allows for numerous combinations of the switches to produce varying tones. To not diminish the amount of tones we could create, we decided to use only three keys for saving our switch locations. KEY[3:1] are dedicated to saving the switch states and KEY[0] resets them. KEY[0] can also be used to just play tones according to how the switches are currently oriented.

This is the wave represented by the table:
 
![](https://github.com/dlubawy/ECE287_Project/blob/master/Sine.png)
***
## Conclusion
This project helped us learn about sound and the way it works on hardware. It taught us how to approach a design problem in which we had very little background knowledge. There are things we would have liked to implement if given more time such as .wav file reading from memory and keyboard implementation for more functional usability. In addition, we did not try to implement or debug some of the code we wrote due to time constraints. Overall, this project greatly helped us expand our understanding of how Verilog is applied to a specific type of hardware, and our general knowledge of how audio controllers interface with other parts of a digital system. Furthermore, it enlightened us with a special experience of learning a complex subject on our own, without much in the way of traditional educational materials related to interfacing with an audio controller in Verilog.
***
## Demo
[Demo - Link](https://youtu.be/mp06VZpcjIc)
***
## Citation
[http://people.ece.cornell.edu/land/courses/ece5760/DE2/index.html](http://people.ece.cornell.edu/land/courses/ece5760/DE2/index.html)
***