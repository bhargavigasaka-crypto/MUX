# 4-to-1 Multiplexer using Verilog

## Overview

A **4-to-1 Multiplexer (MUX)** is a combinational logic circuit that selects one of four input signals and forwards it to a single output based on two select lines.

## Inputs

- I0
- I1
- I2
- I3
- S1 (Select)
- S0 (Select)

## Output

- Y

## Logic Equation

Y = S1'S0'I0 + S1'S0I1 + S1S0'I2 + S1S0I3

## Truth Table

| S1 | S0 | Selected Input | Output |
|----|----|----------------|--------|
|0|0|I0|I0|
|0|1|I1|I1|
|1|0|I2|I2|
|1|1|I3|I3|

## Project Files

- `multiplexer.v` – Verilog design
- `multiplexer_tb.v` – Testbench
- `multiplexer.vcd` – Waveform file
- `simulation_result.png` – Waveform screenshot

## Simulation

### Compile

```bash
iverilog -o mux multiplexer.v multiplexer_tb.v
```

### Run

```bash
vvp mux
```

### View Waveform

```bash
gtkwave multiplexer.vcd
```

## Applications

- Data routing
- CPU and ALU design
- Communication systems
- Digital signal processing
- Bus switching

## Expected Output

| S1 | S0 | Y |
|----|----|---|
|0|0|I0|
|0|1|I1|
|1|0|I2|
|1|1|I3|

## Author

Your Name