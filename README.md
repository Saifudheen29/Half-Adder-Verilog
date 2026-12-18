# Half Adder Design Using Verilog HDL

## Project Overview
This project implements a Half Adder circuit using Verilog HDL. A Half Adder performs binary addition of two 1-bit inputs and generates Sum and Carry outputs.

## Logic Equations
- **Sum = A XOR B**
- **Carry = A AND B**

## Truth Table

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 | 0   | 0     |
| 0 | 1 | 1   | 0     |
| 1 | 0 | 1   | 0     |
| 1 | 1 | 0   | 1     |

## Tools Used
- Verilog HDL
- Icarus Verilog
- GTKWave
- Visual Studio Code

## Files
- `half_adder.v` — Half Adder design.
- `half_adder_tb.v` — Testbench for verification.

## Simulation
The design was compiled and simulated using Icarus Verilog. The output waveforms were inspected using GTKWave.

## Learning Outcome
Practised RTL design, testbench creation, functional simulation and waveform analysis.
## Simulation Waveform

![Half Adder Simulation Waveform](half_adder_waveform.png)

