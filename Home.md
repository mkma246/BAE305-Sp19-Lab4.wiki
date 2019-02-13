## Lab 4 - Op Amps
***
### By Julia Parker, Mollye Malone & Nick Henry
### February 7, 2019
***
## Summary
To better understand the different types of op-amps, we set out to collect data from each different type. This involved constructing the circuits around the 8-pin op-amp provided, the use resistors of different values in different configurations, and tests which demonstrated the function of op-amps. In parts 1-3 of this lab, we collected data in an attempt to find the saturation point. In part 4 we played with various voltage inputs to discover when the input and output voltages were equal and used the function generator to experiment with AC current as well. By the conclusion of this lab, we successfully discovered the saturation point for parts 1-3 and formed a better understanding of the role of op-amps in the distribution of DC and AC voltage and frequency. 

## Materials
* DC Power Supply
* Breadboard
* Various wires
* Resistors of the following values: 86 kOhm (x2), 330 kOhm, 8.2 kOhm, 150 kOhm, 270 kOhm, 1 kOhm, 1.5 Mohm
* 10 kOhm potentiometer
* 1 kOhm potentiometer
* 1 op-amp

## Assembly Procedures
### Part 1
Using the 8-pin op-amp, two 68 kOhm resistors, a voltage source, the 10 kOhm potentiometer, and various connections create a circuit similar to the one pictured below. 
![](https://i.imgur.com/4crb83W.jpg)

### Part 2
Using the 8-pin op-amp, 320 kOhm, 8.2 kOhm, and 150 kOhm resistors, a voltage source, the 10 kOhm potentiometer, and various connections create a circuit similar to the one pictured below. 
![](https://i.imgur.com/Hmzf7qd.jpg)

### Part 3
Using the 8-pin op-amp, 270 kOhm, 1 kOhm, and 1.5 MOhm resistors, the 1 kOhm potentiometer, a voltage source, and various connections create a circuit similar to the one pictured below.
![](https://i.imgur.com/Jqvl0oZ.jpg)

### Part 4
Construct a voltage follower by using only the voltage source and various connections. Your assembly should look something like the image below. 
![](https://i.imgur.com/UVIubkA.jpg)

## Test Equiptment
* Fluke Digital Multimeter (x2)

## Test Procedures
### For Parts 1-3:
Using two Fluke DMMs, attach the leads surrounding "Vo" and "Vi" so the value of each can be observed. Take at least 8 data points of the Vo and Vi values as you adjust the potentiometer. You should eventually reach the saturation point where Vo stagnates at a particular value (for our group the saturation point occurs around 12 V). 

### Part 4
Using the two frequency adjustment dials on the function generator, turn up the frequency gradually and adjust the window to continually observe the wave functions. Continue this until there is a difference between the wave functions of the input and output is observable - this is the "frequency limit". 

## Test Results
### Part 1
![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-08%20at%209.16.05%20AM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-08%20at%209.16.15%20AM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-13%20at%2011.18.38%20AM.png?raw=true)

### Part 2
![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-08%20at%209.16.36%20AM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-08%20at%209.16.41%20AM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-13%20at%2011.18.47%20AM.png?raw=true)

### Part 3
![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-08%20at%209.17.35%20AM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-08%20at%209.17.41%20AM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-13%20at%2011.26.50%20AM.png?raw=true)

### Part 4
When the frequency increased to about 41.25 kHz the output voltage sine wave began to appear more like a triangle wave. As we continued to increase the frequency, the amplitude began to decrease. 

## Discussion Questions
**1. Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain**

1. The performance gain was determined by taking the slope of the regression curves generated after plotting our experimental points (see **Test Results** above). The table below compares each part of our experimental gain to the expected theoretical gain we anticipated and the standard deviation between the two values. In parts 1 and 2 we gained results very similar to those anticipated, while in part 3 our standard deviation was much larger. This is likely attributed to the scale we were working with, as our values changed only incrementally by a few mV, and was thus harder to record accurately. 

![](https://github.com/mkma246/BAE305-Sp19-Lab4/blob/master/Screen%20Shot%202019-02-13%20at%2011.28.43%20AM.png?raw=true)

**2. Comment on the limits of op-amp circuits with respect to maximum constructible closed loop gain**

2. Op-amp circuits are limited by reality -- ideally, closed-loop gains would be infinite, but this is unattainable. 

**3. Are the LM741 op-amps symmetric i.e. does the positive voltage performance equal the negative voltage performance**

3. In all examples of LM741 demonstrated above, the voltage is symmetric in the positive and negative up until the frequency limit is reached. Once the frequency limit is reached, the input no longer changes as the voltage output increases. 

**4. Did the integrating and differentiating circuits perform the mathematical operations expected? Explain**

4. Yes. The differentiating op-amp took the sine wave produced from the output channel and converted it to a more triangular shape when the frequency was turned up. The integrating op-amp did the opposite, for it took a triangle wave and turned it into a sine wave. 