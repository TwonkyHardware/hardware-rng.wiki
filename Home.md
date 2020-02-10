Welcome to the hardware-rng wiki!

# Introduction
The purpose of this project is to create a hardware random number generator (RNG).  Generating random numbers by software alone isn't possible, since the execution of code by a CPU is fully deterministic and non-random.  Most programming languages have methods or functions for producing random numbers, but these are typically only *pseudo-random* -- random in distribution, but predictable if you know the seed conditions under which the numbers were generated.

By contrast, a hardware random number generator can use the randomness inherent in certain physical processes to create *true random* numbers -- numbers that are completely unpredictable, regardless of your level of knowledge of the system that creates them.  In particular, we'll use the thermal noise from a reverse-biased diode to generate random numbers to a file.  We'll then analyze the output to see how random the results really are.

# Background
Diodes are electronic components that, in broad terms, allow current to flow across them in one direction, but not the other.  A diode for which the voltage across it causes current to flow in the normal direction is said to be **forward-biased**.  If the voltage across the diode is reversed such that it would tend to cause current to flow in the "blocked" direction, then the diode is said to be **reverse-biased**.

Diodes are not perfect, however.  If a diode is reverse-biased with a strong enough voltage, it can be forced to conduct current in the "blocked" direction.  This voltage is called the **breakdown voltage**.  

So what happens if you reverse-bias a diode at *exactly* its breakdown voltage?  It turns out that we discover a fundamental limitation of physics: noise.  It isn't possible to maintain an *exact* voltage in any circuit; at any temperature above absolute zero, there will always be thermal noise that causes properties like resistances and voltages to fluctuate just slightly.  If we try to maintain a reverse-biased diode at precisely its breakdown voltage, we find that thermal noise will cause the voltage to sometimes drift above the breakdown voltage, in which case it conducts current in the reverse direction, and to sometimes drift below the breakdown voltage, in which case it does not conduct current.  The result is that the current across the reverse-biased diode constantly "jumps" randomly from zero to one in accord with the thermal noise in the circuit.  

In other words, we've found a way to amplify thermal noise to measurable levels!  Since this noise is completely unpredictable, even if you know precise details about the circuit and the diode in question, it serves as an excellent source of randomness for software applications.

First we'll need to do a little work to get it there, though.


# Setup
## Interface
The physical circuit that we create as our hardware RNG will need to interface with a computer for control and output, else the circuit will generate entropy for no real purpose.  The best way to do this is to use one of many commercially available microcontrollers like an Arduino.  I got an [Arduino Uno](https://store.arduino.cc/arduino-uno-rev3) for Christmas, so, hey, let's use that.

The Arduino Uno has a USB port to allow us to connect to a standard desktop or laptop computer, as well as web-based or installable software for interacting with the Arduino through it, so that's one set of problems solved quickly.

Before we start designing the RNG circuit, we should consider what constraints the Arduino introduces.

## Power
The first and biggest is the power source that will allow our RNG circuit to operate. 

There are several examples of this type of reverse-biased diode RNG on the internet.  For reference, here are a few I found via a web search and their voltage specs:

* Giorgio Vazzana's [Avalanche noise](http://holdenc.altervista.org/avalanche/) RNG, which operates at 13V

* Aaron Logue's [hardware RNG](http://www.cryogenius.com/hardware/rng/), which operates at 12V

* Charles Platt's ["Really, Really Random" RNG](https://makezine.com/projects/really-really-random-number-generator/), an improved version of Logue's that operates at 18V

* Maxim Integrated's [low-cost white noise generator](https://www.maximintegrated.com/en/design/technical-documents/app-notes/3/3469.html), which operates at 14V

The Arduino Uno features a dedicated DC power connector that can be used to plug the Arduino into a standard power outlet using an AC adapter.  This power connection can safely operate anywhere in the 7-12V range, giving us a maximum of 12V operating voltage using this method.  If we follow the guides above, Logue's may work for us, but we'll have to figure out how to adapt the others (or if we even can) to work at a lower voltage.

The Uno also features a USB port, however, which is capable of providing power at 5V.  This is more limiting, but it might be nice to not have to track down a 12V AC adapter (they're not that uncommon, but still) or to have an extra cord floating around.  Drawing current via USB means more drain on the computer we have the RNG plugged into, so we may prefer a separate 12V power source if we plan to run the RNG on a laptop.  I plan to leave my RNG plugged into my desktop computer, so I don't need to worry about battery drain, and I like the idea of having a self-contained, pure-USB random number generator, so I'm going to see if a 5V circuit is feasible.

My guess is that it isn't, at least not without difficulty, and that there's a reason the examples listed above are designed for 12+V.  The fun will be in figuring out why, though.

## Maximum current
Given a set voltage, we'll want to make sure we don't draw too much current, which might damage the computer, Arduino, or RNG circuit.  

According to [Wikipedia](https://en.wikipedia.org/wiki/USB#Power), the USB spec limits low-power USB devices to one "load unit" of current, with a load unit defined as 100mA for USB 1.0 and 2.0, and 150mA for USB 3.0.  Our RNG ought to be a low-power device, but I don't actually know if the USB port it will be used with will be 2.0 or 3.0.  We'll err on the side of caution and say that 100mA is our limit for USB draw.

The Arduino [documentation](https://store.arduino.cc/arduino-uno-rev3) (under "Warnings") also states the maximum safe draw through the board via USB is 500mA, which is possible when a USB device is used as a "high-power" device.  So, we have the option for higher USB power if we need it, but for now let's try to stick to 100mA.

A quick application of Ohm's law (V=IR) for V=5V and I=100mA tells us that our circuit needs to have an equivalent resistance of about `5V/100mA = 50 Ohm` to limit us to 100mA or below.  For safety, then, we'll build a 50 Ohm resistor into the design; once the circuit is more complete we can revisit that value and see if it warrants changing.

As a first pass, we can see if this is going to work for a typical Zener diode.  Zener diodes have a well-defined breakdown voltage and are designed to operate in the breakdown region without permanent damage (as long as the current doesn't get too high), so they're a good choice for this application.

The value of a diode's breakdown voltage is constrained by the physics of the [p-n junction](https://en.wikipedia.org/wiki/P%E2%80%93n_junction) (there are other types of diodes, but we'll only consider junction diodes here), so you can't create a diode with an arbitrarily small breakdown voltage.  A quick review of some commercial supply sites shows that Zener diodes with breakdown voltages (called the Zener voltage, or `V_z`, for these) of 2.4 V, 3.0 V, and 3.3 V are the lowest-Vz models commonly available.  From browsing electronics forums, I've heard rumors of 1V Zener diodes, but I didn't find any of these for sale.  

For simplicity, then, let's assume a diode with a 3V breakdown voltage.  Placed in series with a 50 Ohm resistor, that leaves a voltage drop of 2V over the resistor, for which Ohm's law gives us an expected current draw of 40mA through our simple circuit.  On the back of the envelope, at least, it looks like this might be able to work.   

For a more detailed understanding of how the diode circuit will behave, we'll need to do some work with the [Shockley diode equation](https://en.wikipedia.org/wiki/Shockley_diode_equation) and take some measurements using a real diode.  That's next!

# References

https://electronics.stackexchange.com/questions/162071/randomising-diode

https://en.wikipedia.org/wiki/Diode_modelling

https://en.wikipedia.org/wiki/Diode#Shockley_diode_equation

https://en.wikipedia.org/wiki/Shockley_diode_equation

https://electronics.stackexchange.com/questions/480311/basic-diode-question