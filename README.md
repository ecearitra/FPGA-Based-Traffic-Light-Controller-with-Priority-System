# Traffic Light Controller (Verilog / Digital Design)

A sensor-driven traffic light controller written in **Verilog HDL** for a 2-road intersection (Main road + Side road). The design uses a simple **finite state machine (FSM)** with timed transitions and switches right-of-way when a vehicle is detected on the side road.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [How it works](#how-it-works)
- [Signal encoding](#signal-encoding)
- [Project structure](#project-structure)
- [Simulation](#simulation)
- [Synthesis outputs](#synthesis-outputs)
- [Getting started](#getting-started)
- [Applications](#applications)
- [Future improvements](#future-improvements)
- [License](#license)

## Overview

- **Default**: Main road stays **GREEN**.
- **Trigger**: When **Sensor = 1** (vehicle detected on the side road), the controller transitions the lights to safely grant the side road a GREEN phase.
- **Return**: After the side-road phase completes, control returns to the main road.

## Features

- Sensor-based traffic detection
- Automatic signal switching using an FSM
- Timed transitions between states (GREEN → YELLOW → RED)
- Standard R/Y/G traffic light sequencing
- Simulation waveform included
- RTL + synthesized schematics included

## How it works

When a vehicle is detected on the side road:

- **Main road**: GREEN → YELLOW → RED
- **Side road**: RED → GREEN → YELLOW

Then the system transitions back to the default (main road GREEN).

> Tip: If you add/modify timing parameters in the Verilog, update the simulation table below to match.

## Signal encoding

Lights are encoded in **RYG** format:

| Binary | Meaning |
| ------ | ------- |
| 001    | Green   |
| 010    | Yellow  |
| 100    | Red     |

## Project structure

```
FPGA-Based-Traffic-Light-Controller-with-Priority-System/
│
├── src/
│   └── traffic_light_controller.v
│
├── simulation/
│   └── waveform.png
│
├── synthesis/
│   ├── rtl_schematic.png
│   └── synthesized_design.png
│
├── output/
│   └── results_table.txt
│
└── README.md
```

## Simulation

### Waveform

![Simulation waveform](simulation/waveform.png)

### Sample results

| Time (ns) | Sensor | MAIN (RYG) | SIDE (RYG) |
| --------- | ------ | ---------- | ---------- |
| 0         | 0      | 001        | 100        |
| 100000    | 1      | 001        | 100        |
| 135000    | 1      | 010        | 100        |
| 175000    | 1      | 100        | 001        |
| 200000    | 0      | 100        | 001        |
| 235000    | 0      | 100        | 010        |
| 275000    | 0      | 001        | 100        |
| 320000    | 1      | 001        | 100        |
| 335000    | 1      | 010        | 100        |
| 375000    | 1      | 100        | 001        |
| 435000    | 1      | 100        | 010        |
| 470000    | 0      | 100        | 010        |
| 475000    | 0      | 001        | 100        |

## Synthesis outputs

### RTL schematic

![RTL schematic](synthesis/rtl_schematic.png)

### Synthesized design

![Synthesized design](synthesis/synthesized_design.png)

## Getting started

### 1) Clone the repository

```bash
git clone https://github.com/Arighna2003/FPGA-Based-Traffic-Light-Controller-with-Priority-System.git
cd FPGA-Based-Traffic-Light-Controller-with-Priority-System
```

### 2) Run simulation (ModelSim / Vivado)

1. Open the project in ModelSim or Vivado.
2. Compile the Verilog sources from `src/`.
3. Run the simulation (ModelSim example):

```tcl
run -all
```

## Applications

- Smart traffic control systems
- Embedded/digital system design practice
- FPGA-based automation
- IoT-based traffic monitoring (with extensions)

## Future improvements

- Adaptive timing (traffic-aware)
- Multi-lane / multi-approach intersections
- Emergency vehicle priority system
- Real-time IoT integration

## License

This project is licensed under the **GNU License**.

If you like this project, give it a ⭐ on GitHub!