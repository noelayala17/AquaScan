# AquaScan: Analog Water Conductivity Meter

A standalone, fully analog water conductivity meter. It shows whether a water sample has low, medium or high conductivity with three LEDs, and an Arduino reads the same signal for numeric measurements.

University project for *Electronics II*, CEUTEC (Tegucigalpa, Honduras), 2026. 



## My contribution

I planned the initial concept of how the circuit works, and I routed the PCB together with two teammates.

## How it works

1. An **NE555** timer generates a square wave, used as an AC excitation signal so the electrodes are not polarized by direct current.
2. The signal passes through the water via two **screw electrodes**.
3. The resulting signal is conditioned and compared in an **LM339** quad comparator against adjustable thresholds. Two potentiometers set the limits between low, medium and high conductivity.
4. The output lights a **red, yellow or green LED**.
5. An **Arduino** reads the filtered signal from the measurement node and reports the value.

The board was fabricated on copper-clad phenolic (bakelite) board.


<img width="2160" height="3840" alt="4" src="https://github.com/user-attachments/assets/d5b00533-8855-4ffd-9884-eca8ad323847" />

## Calibration

The electrodes have no known cell constant (K), so the meter cannot be used with a formula. Instead, it was calibrated against a reference conductivity meter to build a calibration curve, and the LED thresholds were adjusted using that curve.
The curve turned out to be non-linear, so a polynomial fit was used instead of a linear equation.

<img width="900" height="1600" alt="3" src="https://github.com/user-attachments/assets/2e5d620a-dd56-4f0e-afee-e912a0ce46b2" />


<img width="900" height="1600" alt="2" src="https://github.com/user-attachments/assets/1d56a49b-6525-4a37-ad66-eb3bd113dfbc" />


## Known limitations

- Electrode material and cell constant are unknown, so accuracy depends on the empirical calibration
- Conductivity changes with temperature, and this version does not compensate for it
- The calibration curve turned out to be non-linear, so conductivity cannot be calculated with a single linear equation.
- It measures conductivity only. It is a screening tool, not a potability test

## Planned for V2 (not implemented yet)

The goal is to move from a conductivity meter to a more complete water-quality indicator:
- Temperature sensor (DS18B20) for real-time temperature compensation of the conductivity reading
- ESP32 with a 16-bit ADS1115 ADC for more precise measurements
- pH probe to give the reading more fidelity. Together with conductivity it can indicate whether the water is free of certain problems, but it still does not determine whether it is safe to drink
- 316 stainless steel rod electrodes with different spacings, to compare and determine the cell constant (K)


## Tools

NE555 · LM339 · Arduino · phenolic board

## Team

Andrés Emilio Mejía Raudales, Maicon Padilla, Noel David Ayala García
