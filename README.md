<p align="center">
  <img src="docs/images/line-follower/overview.jpg" alt="Assembled line-following robot on a custom RP2040 PCB" width="700">
</p>

# RP2040 Line Following Robot — Custom PCB

Autonomous line-following robot built on a fully custom 4-layer PCB, designed
from schematic to routed board. The chassis, sensor array, power system, and
MCU footprint are engineered as one integrated board rather than a stack of
breakout modules.

## Team

3-person project.

- **Gamunu Agalawatte** — PCB design (schematic → layout → routing), power
  system design, 3D/mechanical design
- Teammate — firmware: fuzzy-logic line-tracking and motor control

## My Role

Sole hardware designer: the full 4-layer PCB from schematic through routed
board, the power architecture, and the mechanical/3D-printed parts. Firmware
was written by a teammate.

## Board

<p align="center">
  <img src="docs/images/line-follower/pcb-dimensions.png" alt="Board outline with dimensions, 88.0 x 89.864 mm" width="480">
</p>

88.0 × 89.864 mm, 4-layer stack (dedicated VCC plane, GND plane, two signal
layers), built with bare ICs rather than pre-made breakout modules. The
chassis shape doubles as the mechanical structure, so there's no separate
baseplate.

## Hardware Highlights

- **4-layer PCB** — dedicated VCC/GND planes plus two signal layers, bare-IC design
- **RP2040** as the main MCU
- **9× TCRT5000 IR sensor array** across the front edge for line detection
- **USB Type-C power input** with automatic battery/USB-C switching via a CJ2301 P-channel MOSFET
- **ESP8266EX Wi-Fi** and **ICM-20602 IMU** on-board — added to leave the door open for real-time telemetry and motion sensing; not wired into the current firmware
- Onboard motor driver circuitry for two DC motors (Motor A / Motor B headers)
- RESET / BOOT / MODE buttons for RP2040 flashing and mode control

## PCB Renders

<p align="center">
  <img src="docs/images/line-follower/pcb-top.png" alt="Top layer component placement" width="380">
  <img src="docs/images/line-follower/pcb-bottom-sensors.png" alt="Bottom layer with 9-sensor IR array" width="380">
</p>

*Left: top-layer placement — RP2040, USB-C, motor driver headers, RESET/BOOT/MODE buttons.
Right: bottom layer — the 9× TCRT5000 sensor array (S1–S9) and supporting sensor-conditioning circuitry.*

## Tech Stack

EasyEDA · RP2040 · ESP8266EX · ICM-20602 · 4-layer PCB design · Embedded C (firmware, by teammate)

## Status

Hardware complete and assembled. Firmware was developed by a teammate and
isn't included in this repo.
