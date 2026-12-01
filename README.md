# Advanced Light Intensity Indicator (ALII)

An analog and discrete-digital hardware module designed to monitor, filter, stabilize, and average ambient light levels for smart energy conservation and automated municipal lighting.

> **Full Documentation:** For detailed circuit design, mathematical derivations, simulation results, and PCB layout notes, refer to [`Documents/Documentation.pdf`](Documents/Documentation.pdf).

---

## Overview

The ALII module captures ambient light data using a Light Dependent Resistor (LDR) and displays both real-time stabilized light levels and rolling average intensity values using seven-segment displays. The architecture is designed without microcontrollers or specialized black-box ICs, relying strictly on analog signal conditioning, discrete logic gates, and flip-flops.

---

## Demo Video

https://github.com/user-attachments/assets/a49d198c-e45f-49ac-a13e-e385755ea6db

---

## Progress

- [x] Design of the filter (Sallen-Key 2nd order low pass filter at cut-off at 2Hz)
- [x] Simulation of the filter in LTSpice to get the bode plot
- [x] Simulation of subcircuits in Falstad 
  - Low-pass filter
  - Priority encoder
  - Flash ADC (including the encoder) 
  - Multiplexer
  - Change detector
    - Clocks 
  - Counters
  - Latch system (3-bit Flip-Flop)
    - 8-bit FIFO Flip-Flop train
  - Adder tree (24-bit moving average)
    - 7 segment indicators (with decoders)
- [x] Simulation of the current value indicator 
- [x] Design the schematic of the whole circuit
- [x] Test and simulate the complete circuit
- [x] Build the circuit with ICs
- [x] Simulate the circuit with ICs
- [x] Build and test in breadboards
- [x] Design PCB layout
- [x] Order PCB
- [x] Solder PCB
- [x] Test for faults
- [x] Finish up

---

## Build Workflow

Although actual execution adjusted along the way, the intended three-phase workflow to build the hardware-only ALII is:

### 1. Simulation
1. Conduct deep-dive research into the project specifications and constraints.
2. Design and build the filter first in LTspice to check Bode plots and verify response, then place it into the Proteus schematic.
3. Build both timers in Proteus and simulate to find suitable component values.
4. Build the change detector and determine suitable component values in Proteus simulation.
5. Assemble the full schematic in Proteus and simulate to verify overall operation.

### 2. Breadboard Tests
1. Order/Buy components based on the simulation results.
2. Build the analog frontend on a breadboard and capture the FFT of the raw LDR output on an oscilloscope.
3. Compare FFTs before and after the filter and also try giving a 50Hz/100Hz signals to the filter to verify attenuation/filtering behavior.
4. Build both timers on the breadboard and verify component values, adjusting as needed.
5. Build the change detector on the breadboard to verify its behavior.

### 3. PCB
1. Design the PCB to meet project constraints using the Proteus schematic.
2. Order the PCB from the manufacturer.
3. Solder the finalized components from the verified breadboard tests.
4. Test the assembled board for faults and repair any issues where possible.
5. Finalize the hardware build.
## Technical Specifications & Constraints

| Parameter | Specification |
| :--- | :--- |
| **Sensor Type** | Light Dependent Resistor (LDR) |
| **Interference Rejection** | 50 Hz / 100 Hz powerline hum attenuation |
| **Output Displays** | 2× Seven-Segment Displays (Current Level, Rolling Average) |
| **Intensity Range** | Levels 0 (Lowest) to 7 (Highest) |
| **Stabilization Time Window** | 30 s – 300 s (potentiometer controlled, toggled by switch) |
| **Averaging Window** | 300 s – 900 s (potentiometer controlled, reset by push button) |
| **Design Rules** | **No microcontrollers/programmable ICs**; logic gates and flip-flops only (for ease, timers and counters are allowed) |
