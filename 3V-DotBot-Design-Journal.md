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


## New Low-voltage, High-current  Motor driver

[DRV8411A](https://www.ti.com/lit/ds/symlink/drv8411a.pdf) Dual H-Bridge Motor Driver with Current Regulation.

### Compatibility
- Dual Full H-Bridge
- Pin compatible with the previous Motor Driver DRV8833.
- Also has current sense and current regulation.
- nSLEEP is LOW/SLEEP polarity
    - Can be connected to general ENABLE pin of the DotBot.
- V supply from 1.65 to 11v
- VIH/VIL compatible with 1.8v logic.  
- Usable, and communicable, throughout the entire voltae range.
- Roughly same price as DRV8833
    - QFN 2.26$/u  (0.78$ @ 5ku).
    - TSSOP 1.33$/u (0.84$ @ 3ku) 

### TO-DO
- Check how this is different from DRV8411, I see no difference.
- Connect nSLEEP to general ENABLE pin. Because now the Motor driver is directly connected to the battery.
- Current regulation is a mix of VREF and RIROPI, check how to calculate it for 500mA per channel (x2.5 to current limit).
- Current sense must also be a weird calculation of VREF and RIROPI.
- Check to see if VREF can be == VM, or if it needs to be connected to a stable 3.3v line.
- Change footprint to the QFN? It's cheaper than the TSSOP at volume.
    