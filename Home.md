# Introduction

## A bit of story.
This project came from a request of my girlfriend. She needed a bathroom fan for her new house but she wanted to avoid the ones that run everytime the light is turned on.
We looked for fans with timer or humidity sensors in our local home improvements stores, but the only ones that fitted in the existing hole in the wall were the basic ones where the fan is activated when the light is turned on.
I noticed that one of fans with a diameter matching the hole in the wall had a compartment where the cover included a small window. This suggested the manufacturer of the fan might have a different model of the fan with the features we were looking for.
Unable to find other models of that fan I decided to buy the basic version and make my own controller for the fan.
[INSERT PHOTO OF THE FAN]

## Requirements

The requirements for the controller were the following.
* Fit inside the compartment provided by the fan.
* Feature a humidity sensor to activate the fan everytime the room reaches a high level of humidity.
* Adjust the humidity threshold that triggers the fan.

I spent some time thinking of ways that could be used to set the humidity threshold when the idea of using the light of the bathroom come to my mind. 
This way there wouldn't be no need to use a ladder to fiddle with the fan or the need for a remote control.
After analyzing various options, I decided to use the following scheme to configure the humidity threshold.
* The user toggles the light switch a specific number of times.
* The device enter configuration mode.
* The user toggle the switch a number of times equivalent to the desired humidity threshold. For example, five times for a 50% humidity.
* After a period without light pulses the device leaves configuration mode

# The hardware

## The microcontroller
Reasons behind the choice of microcontroller

## Block diagram

## Power supply
The power for the microcontroller and sensors is provided by a transformless power supply.
A voltage divider with a zener is used to reduce the mains voltage to aproximately 5V. This provides a relatively stable output as long as the as the output load is kept below the zener current.

The voltage divider uses a dropper capacitor and a resistor as input impedance. The dropper capacitor provides most of the input impedance and the resistor limits the inrush current. If the input impedance was purely resistive we would have considerable losses as heat, a side effect less noticeable with this arrangement.
One disadvantage is that we need to use a capacitor with high capacitance and a high voltage rating. Capacitors with these two characteristics are not small and space is not a commodity in abundance in the choose enclosure.

Rectification is performed with a single diode, meaning we get half wave rectification. This is less efficient in terms of output current but allows direct driving of the triac, making the use of a optocoupler or optotriac unnecessary.
If a full wave rectifier was used, the microcontroller and the triac would not share a common reference. With the full wave rectifier, the microcontroller's ground would be provided by 
two diodes, with one conducting to neutral in one half cycle and the other conducting to live in the other half cycle. In this situation we would only be able to drive the triac in half of the cycles.
Finally two electrolytic capacitors are used to reduce ripple and stabilize the output voltage.

The values for the capacitor and the resistor were obtained using a spreadsheet provided by Designer Circuits LLC. This spreadsheet is a companion to the excelent design note "Transformerless Power Supply Design". Microchip Application Note AN954 was used initially but the equations presented in that document were not clear and the results from simulation didn't match the calculations. 

## Triac control 
After some failed experiments with other types of triacs, I ended using the BTA204-800E. This triac is part of NXP 3Q Hi-Com Triac  family and offers the following benefits:

* 3Q technology for improved noise immunity
* Direct triggering from low power drivers and logic ICs
* High blocking voltage capability
* High commutation capability
* Planar passivated for voltage ruggedness and reliability
* Sensitive gate for easy logic level triggering
* Triggering in three quadrants only


Thanks to this caracteristics is possible to connect the triac almost directly (a resistor is still needed) to a microcontroller pin and we avoid the need for a snubber network to minimize the effects produced when driving an inductive load.
One disadvantage of this Triac is that it can only be triggered in three quadrants.
[Include figure from NXP three-quadrant_NXP Hi-Com triacs]

"Three-quadrant triacs do not trigger in the 3+ quadrant (T2-, G+), so they cannot be driven by a gate drive circuit that sources current. This does not matter for the vast majority of IC drive circuits, which are configured to sink current. This is because they
can sink more current, more easily than they can source current. This certainly holds true for microcontrollers and logic ICs."


Ideally, triacs should be triggered when the current is at its lowest value. For pure resistive loads, the current is in phase with the voltage, meaning we should trigger the triac when the mains voltage crosses zero.
In this case we are driving an inductive load, where the current will not be in phase with the voltage. In this situation the point where current crosses zero will be delayed relatively to the instant the voltage crosses zero.
This means we need to use zero current detection to drive inductive loads correctly. Unfortunately, zero current detection requires a more complex circuit than the one used for voltage zero crossing. 
One possible approach is the use of a shunt resistor and a operational amplifier to measure the current. Another approach suggested in NXP AN467 is to monitor the triac gate voltage with respect to T1. This can be achieved with a few resistors and a window comparator. 
Since the microcontroller choosen doesn't include a window comparator and PCB real estate is not abundant, I decided to go with voltage zero crossing and hope the EMI noise and power losses would be minimal.

To reduce the power needed to trigger the triac a simple trick is used. Instead of driving the gate continuously, the gate is driven with a pulse train, achieving a redunction of the power required to
driver the triac.

As mentioned in the beginning of this section, other triacs were used initally. These worked during tests performed with 20V AC and a incandescent lamp as a load, but when using mains voltage and the actual
fan I experiencied unstable behavior or a completely inability to rotate the fan. I assumed this instability was caused by noise due to the lack of a snubbler network.


## Sensors


# Software
* Zero cross detection
* Triac firing
* "User interface" 
* Sensors
* Size optimizations
