# Multi-Purpose Probe

![Assembled multi-purpose probe](assets/probe.jpg)

Final project for [Caltech EE 13: Electronic System Prototyping](https://www.ee.caltech.edu/academics/courses/ee-13). I designed the schematic and routed a two-layer PCB in Altium, assembled the board, and validated it with a multimeter, oscilloscope, and course test equipment.

## What it does

- Measures voltage through a handheld probe with adjustable high and low thresholds.
- Measures input frequency using the board's `MHz/s` and `KHz/ms` modes.
- Shows readings on a three-digit seven-segment display and provides LED and buzzer feedback.

## Design

The board combines an AT90S4414 microcontroller, PAL16V8 programmable logic, an LM339 comparator front end, a ULN2003A display driver, a 4 MHz clock, mode/reset controls, and adjustable threshold circuitry.

## Project files

- [Schematic](docs/schematic.pdf)
- [PCB layout](docs/pcb-layout.pdf)
- [`design/`](design/) — Altium schematic, PCB, project, and component libraries
- [`fabrication/gerber/`](fabrication/gerber/) — Gerber and NC drill fabrication outputs
