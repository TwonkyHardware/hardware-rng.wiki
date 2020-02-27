I have all of the elements needed to get started: an Arduino Uno, breadboard, and electronics components (resistors and a Zener diode).  I also have a basic digital multimeter for testing the circuit.  

# Basic equipment checks
Since this is my first time using an Arduino, and since I haven't used a breadboard in a long time, I'll do a quick circuit of two resistors in series (R1 = 61.6 Ohm and R2 = 51.2 Ohm) for an equivalent resistance of 112.8 Ohm.

The Arduino has both 3.3V and 5V and pins.  According to Ohm's Law, I should measure the following currents with those pins:

|          |  3.3 V    |   5.0 V   |
|----------|-----------|-----------|
| Current: | 29.3 mA   | 44.3 mA   |

Both of these are well below our max current of 100mA.  It's easier to measure voltage drop with a multimeter than to measure current directly, so I'll measure voltage drops across R1 (call it DV-1), R2 (call it DV-2), and both together (call it DV-12) and then calculate the currents (I-1, I-2, and I-12, respectively) using Ohm's Law.  Let's see what we get:

|          |  3.3 V    |   5.0 V   |
|----------|-----------|-----------|
| Voltage drops:                   |
| DV-1     |  1.72 V   |  2.54 V   |
| DV-2     |  1.41 V   |  2.08 V   |
| DV-12    |  3.10 V   |  4.66 V   |
| Calculated current:              |
| I-1      |  27.9 mA  | 41.2 mA   |
| I-2      |  27.6 mA  | 40.6 mA   |
| I-12     |  27.5 mA  | 41.3 mA   |

We're definitely in the right ballpark!  The basic functionality check is successful: I know how everything is supposed to work, and it does work that way within reasonable tolerance.  We can quickly note, too, that in both source voltage cases we measured total voltages less than the nominal 3.3V and 5.0V (3.1V and 4.7V, respectively).  That's not too unusual.

# Zener diode testing
