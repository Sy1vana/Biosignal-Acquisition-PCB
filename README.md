# ECG Biosignal Acquisition PCB

## Project Overview

An ECG analog front-end and PCB independently designed as part of
BME 505L at Duke University. The system is designed to acquire,
amplify, and filter low-amplitude electrocardiogram signals.

The project covers analog circuit design, component selection,
circuit simulation, schematic capture, PCB layout, and design
verification.

## My Contributions

- Designed a multi-stage analog signal acquisition circuit.
- Selected active and passive components based on circuit
  performance, power consumption, and cost.
- Calculated and simulated amplifier gain, filter bandwidth,
  common-mode rejection, input impedance, noise, and harmonic
  distortion.
- Developed the circuit schematic and PCB layout in Altium Designer.
- Reviewed PCB design rules and manufacturing outputs.
- Prepared the bill of materials and estimated manufacturing cost.

## System Architecture

The analog front-end consists of:

- Radio-frequency interference (RFI) filter
- INA2126 instrumentation amplifier
- High-pass filter for DC offset removal
- Two non-inverting amplification stages
- Second-order Sallen-Key low-pass filter
- Reference voltage generation
- Electrostatic discharge (ESD) protection circuitry

## Design and Simulation Results

| Parameter | Design | Simulation |
|---|---:|---:|
| Voltage Gain | 1020.1 V/V | 1018 V/V |
| High-Pass Cutoff | 0.04823 Hz | 0.04804 Hz |
| Low-Pass Cutoff | 200.96 Hz | 201.47 Hz |
| CMRR | 94 dB | 83.49 dB |
| Total Harmonic Distortion | 0.0001% | 0.003% |
| Power Consumption | 6.705 mW | 7.242 mW |

Estimated component and PCB cost: $23.03.

The results above represent theoretical calculations and circuit
simulations rather than measured hardware performance.

## PCB Design

The PCB was developed using Altium Designer, including component
placement, signal routing, schematic-to-PCB integration, design
rule review, and manufacturing file preparation.

## Project Files

- [Circuit Schematic](Schematic.PDF)
- [PCB Layout](PCB1.PcbDoc)
- [Altium Project](bme505_project_Cao.PrjPcb)
- [Bill of Materials](bme505_project_bom.xlsx)
- [Design Presentation](bme505_dr2_Zhengxuan%20Cao.pptx)

### 2D PCB Layout

![2D PCB Layout](PCB_2D.png)

### 3D PCB Rendering

![3D PCB Rendering](PCB_3D.png)
