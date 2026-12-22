# AquaScan: Water Conductivity Meter

A low-cost water conductivity meter built around a **fully analog core**. Three LEDs show whether a water sample has very low, normal or high conductivity, with no microcontroller needed. An optional **Arduino Mega** reads the same signal to add a numeric readout (µS/cm), an on-board TFT display and remote access through a Bluetooth mobile app.

University project for *Electronics II* (1327), CEUTEC (Tegucigalpa, Honduras), June 2026.

<img width="940" height="1254" alt="image" src="https://github.com/user-attachments/assets/4647bc5c-275b-45f9-a102-d2ae0713b115" />


## Features

- **Fully analog operation**: the NE555 + LM339 board works on its own and lights a yellow, green or red LED. It does not need the Arduino.
- **Arduino add-on** for the features an analog circuit cannot give:
  - numeric voltage and conductivity readings (µS/cm)
  - a 1.54" color TFT display with the status of the sample
  - remote access over Bluetooth Low Energy
  - a mobile app with live values and a graph over time
- AC excitation of the electrodes to avoid polarization and electrolysis
- Adjustable thresholds with two potentiometers
- Calibrated empirically against a reference conductivity meter
- Hand-made PCB on copper-clad phenolic (bakelite) board

## How it works

Everything in this section is the analog part, and it works without the Arduino.

1. **Oscillator.** An **NE555** in astable mode generates a square wave of about 1 kHz. It acts as an AC excitation signal, so the electrodes are not polarized by direct current.

   `f = 1.44 / ((R1 + 2·R2) · C) = 1.44 / ((1 kΩ + 2·6.8 kΩ) · 100 nF) ≈ 986 Hz`

2. **Voltage divider.** The water acts as a variable resistor. Two **screw electrodes** are placed in series with a 10 kΩ resistor, so the voltage at the measurement node changes with the conductivity of the water. More conductive water means lower resistance and a lower node voltage.
3. **Rectifier and filter.** A **1N5817 Schottky diode** and an RC filter (10 kΩ × 1 µF, cutoff ≈ 15.9 Hz) turn the 1 kHz signal into a stable DC voltage. A 1 MΩ pull-down resistor in parallel with the capacitor discharges it (τ = 1 s), so the reading follows changes in the water.
4. **Comparators.** An **LM339** quad comparator (two of its four comparators are used) compares the DC voltage against two reference voltages set with 10 kΩ potentiometers.
5. **LED indicators.**
   - **Yellow**: very pure water (very low conductivity)
   - **Red**: high concentration of minerals or contaminants (high conductivity)
   - **Green**: normal range. The LM339 has only two active outputs, so the green LED is driven by a small AND gate made with two **2N2222A** transistors: green turns on when both the red and yellow LEDs are off.

### Optional digital part (Arduino)

An **Arduino Mega 2560** reads the filtered signal from the measurement node, converts it to voltage and conductivity, shows it on the TFT and sends it over Bluetooth (JDY-23 BLE module) to the mobile app. The analog board is not modified by this: it keeps working the same with or without the Arduino connected.

### Thresholds

The first thresholds were estimated from the geometry of the electrodes and typical resistivities of each type of water. They were only starting points to know where to set the potentiometers, and the final thresholds were adjusted with the calibration curve (see [Calibration](#calibration)).

| Water type | Approx. resistance seen by the circuit | Node voltage | LED |
|---|---|---|---|
| Distilled water | > ~490 kΩ | ~4.3 – 4.2 V | Yellow |
| Bottled water | ~99 kΩ | ~4.2 – 3.9 V | Green |
| Tap water | ~25 kΩ | ~3.9 – 3.1 V | Green |
| Sea water / high minerals | < ~2.5 kΩ | < ~3.1 V | Red |

Reference voltages used as a starting point: about **4.1 V** for the yellow/green limit and about **2.8 – 3.06 V** for the green/red limit.

## Hardware

### Schematic

<!-- Replace with your exported images -->
![Schematic](<img width="940" height="560" alt="image" src="https://github.com/user-attachments/assets/25059b1e-f767-403d-9810-dbcb11846301" />
)

The schematic was designed in **KiCad**. Simulations were done in **Multisim** (each stage on its own) and **Falstad** (idealized version using a 741 instead of the LM339).

### PCB

![PCB layout](<img width="940" height="631" alt="image" src="https://github.com/user-attachments/assets/0c0bd5d4-868d-4f61-bf75-d0be5db127a1" />
)
![Assembled board, copper side](<img width="632" height="1123" alt="image" src="https://github.com/user-attachments/assets/5ea5304d-7baa-4751-88bd-fb1f04640927" />
)
![Assembled board, component side](<img width="783" height="1392" alt="image" src="https://github.com/user-attachments/assets/e9cb9652-c30e-403a-9b5b-994ac399f01c" />
)

The PCB was designed in KiCad, transferred to copper-clad phenolic board with the toner transfer (ironing) method, and the traces were touched up with a marker.

### Design changes during assembly

| Change | Why |
|---|---|
| 1N4148 replaced by a **1N5817 Schottky** diode | Lower voltage drop, which raises the output voltage and improves the red LED threshold |
| Pull-down resistor 100 kΩ → **1 MΩ**, capacitor 10 µF → **1 µF** | The 100 kΩ resistor was consuming about 9% of the output voltage |
| Green LED driven by an **AND gate with two 2N2222A** transistors (10 kΩ on the LM339 outputs) | Only two comparators are used, and two LEDs were turning on at the same time |

Measured effect of these changes on the output voltage:

| Step | Output voltage |
|---|---|
| Original circuit | 2.32 V |
| 1 µF + 1 MΩ | 2.889 V |
| + Schottky diode | 3.162 V |
| + electrodes connected | ≈ 4.3 V |

### Bill of materials

| Component | Value | Notes |
|---|---|---|
| NE555 timer | – | 1 unit, oscillator |
| LM339N comparator | – | 1 unit, only two comparators used |
| Schottky diode | 1N5817 | Rectifier |
| NPN transistors | 2N2222A | 2 units, AND gate for the green LED |
| Resistors | 1 kΩ, 6.8 kΩ | Timing network of the NE555 |
| Resistors | 10 kΩ | Divider, filter and transistor bases |
| Resistor | 1 MΩ | Pull-down |
| Resistors | 330 Ω | LED current limiting |
| Capacitor | 100 nF | NE555 timing |
| Capacitor | 1 µF | Output filter |
| Potentiometers | 10 kΩ (×2) | Threshold references |
| LEDs | red, yellow, green | 1 of each |
| Electrodes | Screw electrodes (×2) | Material unknown |

Optional digital part: Arduino Mega 2560, 1.54" ST7789 TFT (240×240, SPI) and a JDY-23 BLE module.

### Known issues (errata)

- The **LM339N pinout is reversed in the KiCad schematic**. To make it work without changes, the chip was mounted on the copper side of the board.
- There was no room to route the ground of reference potentiometer 2, so it is connected to the ground of potentiometer 1 with an **external jumper wire**.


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
