# Analog Computer

An analog computing platform developed for the EN 2091 Laboratory Practice and Projects module at the University of Moratuwa. It processes continuous voltage signals to perform addition, subtraction, multiplication, integration, and differentiation, targeting input frequencies from 1 Hz to 10 kHz.
<p align="center">
  <img src="./FinalProduct.jpeg" width="500" alt="Assembled analog computer PCB">
</p>

## Design

- NE5532 op-amps implement arithmetic and signal-conditioning stages.
- A discrete six-transistor BC550C Gilbert cell provides multiplication.
- Switched capacitor networks select integration and differentiation ranges.
- A regulated dual +/-15 V supply powers the circuit.

The design was simulated, prototyped on breadboards, and implemented on a two-layer PCB with a 3D-printed enclosure. Calibration and measurements across the full operating range remain areas for further work.

## Repository

- `Simulations/` - circuit simulation files
- `PCB/` - Altium PCB project files
- `Enclosure/` - Enclosure CAD and export files
- `Documentation/` - Project documentation and images
- `Analog_Computer_Report.pdf` - Final project report



Please refer to the `Analog_Computer_Report.pdf` folder for detailed schematics, PCB layouts, and assembly instructions.

## Team Members

This project was collaboratively developed by:

- **Prasannah** – [GitHub Profile](https://github.com/PrasannahRam)
- **Sathursan** – [GitHub Profile](https://github.com/Sathursan4)
- **Naagul** – [GitHub Profile](https://github.com/Naagul-eng)
- **Sathjaharan** – [GitHub Profile](https://github.com/Sathjaharan)
  

