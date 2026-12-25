# Keyboard-pico

A keyboard design Noaman Khalil built and published for free.

- **Platform:** Keyboard hardware (Raspberry Pi Pico)
- **Status:** Public on GitHub since February 2026
- **License:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International
- **Repository:** [NoamanKhalil/Keyboard-pico](https://github.com/NoamanKhalil/Keyboard-pico)

## Core

This repository holds the hardware design files:

- KiCad PCB and schematic: `PicoKeyBoard.kicad_pcb`, `PicoKeyBoard.kicad_sch`
- Bill of materials: `PicoKeyBoard_BOM.csv`, `PicoKeyBoard.csv`, `production/bom.csv`
- STEP, STL, and 3D model files: `PicoKeyBoard.step`, `PicoKeyBoard.stl`, `PicoKeyBoard.wrl`, `ImageToStl.com_PicoKeyBoard/PicoKeyBoard.obj`
- Design backups: `PicoKeyBoard-backups/`, `production/backups/`

## Platform and tech

- The board uses a Raspberry Pi Pico module (`RaspberryPi_Pico` in the bill of materials).
- The KiCad Pico footprint is the common Pico and Pico W footprint and also supports Raspberry Pi Pico 2.
- The Pico symbol description names an RP2040 processor and support for Raspberry Pi Pico 2. The symbol keywords include RP2350A.
- The README states compatibility with standard Pico boards, including wireless variants.
