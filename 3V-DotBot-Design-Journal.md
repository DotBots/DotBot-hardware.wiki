Here we document the calculations and progress of the redesign of the DotBot to work with 3v motors.

## 6v Step Up --> 5v Step up

The motors will now be connected directly to the batteries, there is no need to have a high power 6v step-up.
A 5v step up is still necessary to power the RGB Led and other 5v sensors.
We will repurpose the 3.8v step up for this purpose.

### Changes
- Remove LM5158 and all support circuitry.
- Change MAX1723 (3.8v step-up, adjustable) for a MAX1724EZK50+T (5v step-up, fixed).
- Re-route all 6v traces to the new 5v regulator.

### Requirements
- nRF GPIO Voltage: 1.8V ~ 3.2V  must be able to shut down the regulator
- Regulator must power all 3.3v and 5v digital sensor and LEDs on the board, about 50mA.
- Input voltage varies between 3.2V and 1.8V as the battery depletes, Regulator must work throughout this range.

### MAX1724 Calculations
[datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX1722-MAX1724.pdf).
- :white_check_mark: VIL / VIH for the Shutdown pin: 70mV / 800mV
- :white_check_mark: Min Input voltage: 0.8V 
- :white_check_mark: Min Start-up Voltage: 0.8v 
- ✅ Max Ouput Current: 150mA