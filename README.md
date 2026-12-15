# EE 13 Multi-Purpose Probe

![Made with Altium Designer](https://img.shields.io/badge/made%20with-Altium%20Designer-0072B1)

Multi-purpose voltage and frequency probe designed for Caltech EE 13.

![Assembled multi-purpose probe](img/assembled-probe.jpg)

## PCB views

![PCB front](img/pcb-front.png)

![PCB back](img/pcb-back.png)

## Description

This project is a 5 V electronic probe built for [Caltech EE 13: Electronic System Prototyping](https://www.ee.caltech.edu/academics/courses/ee-13). The board measures probe voltage, supports frequency-related measurement modes, and presents results on a three-digit seven-segment display with LED and buzzer feedback.

I drew the schematic and routed the two-layer PCB in Altium Designer, assembled the board, and validated it with a multimeter, oscilloscope, and course test equipment.

## Design

The circuit uses an AT90S4414 microcontroller with PAL16V8 programmable logic, an LM339 comparator front end, a ULN2003A display driver, a 4 MHz clock, mode and reset controls, and adjustable high/low voltage thresholds.

## Repository contents

- [`design/`](design/) — Altium project, schematic, PCB document, and custom libraries
- [`gerber/`](gerber/) — two-layer Gerber and NC drill fabrication outputs
- [`docs/schematic.pdf`](docs/schematic.pdf) — complete circuit schematic
- [`docs/pcb-layout.pdf`](docs/pcb-layout.pdf) — PCB layout print
- [`img/`](img/) — assembled-board photo and matched front/back PCB views
- [`docs/EXPORTING-PCB-IMAGES.md`](docs/EXPORTING-PCB-IMAGES.md) — how to export polished front/back images from Altium

## Author

- [Alya Kurt](https://github.com/alyakurt)

## Acknowledgments

- Caltech EE 13 course staff for the probe circuit, fabrication support, and testing framework.

## Links

- [EE 13 course project website](http://wolverine.caltech.edu/ee13/)
- [Caltech EE 13 course description](https://www.ee.caltech.edu/academics/courses/ee-13)
