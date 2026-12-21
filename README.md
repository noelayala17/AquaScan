# AquaScan: Analog Water Conductivity Meter

A standalone, fully analog water conductivity meter. It shows whether a water sample has low, medium or high conductivity with three LEDs, and an Arduino reads the same signal for numeric measurements.

University project for *Electronics II*, CEUTEC (Tegucigalpa, Honduras), 2026. **First place at the university project fair.**

<!-- Add a photo of the prototype: ![AquaScan prototype](images/prototype.jpg) -->

## My contribution

I planned the initial concept of how the circuit works, and I routed the PCB together with two teammates.

## How it works

1. An **NE555** timer generates a square wave, used as an AC excitation signal so the electrodes are not polarized by direct current.
2. The signal passes through the water via two **screw electrodes**.
3. The resulting signal is conditioned and compared in an **LM339** quad comparator against adjustable thresholds. Two potentiometers set the limits between low, medium and high conductivity.
4. The output lights a **red, yellow or green LED**.
5. An **Arduino** reads the filtered signal from the measurement node and reports the value.

The board was fabricated on copper-clad phenolic (bakelite) board.

<!-- Add the schematic and the PCB layout images -->

## Calibration

The electrodes have no known cell constant (K), so the meter cannot be used with a formula. Instead, it was calibrated against **a reference conductivity meter** to build a calibration curve, and the LED thresholds were adjusted using that curve.

## Known limitations

- Electrode material and cell constant are unknown, so accuracy depends on the empirical calibration
- Conductivity changes with temperature, and this version does not compensate for it

## Ideas for a next version (not implemented)

- Electrodes with a known cell constant
- Temperature measurement and compensation
- Numeric display instead of relying on the serial readout

## Tools

NE555 · LM339 · Arduino · phenolic board

## Team

<!-- Add teammates' names (with their permission) -->
Noel David Ayala García
