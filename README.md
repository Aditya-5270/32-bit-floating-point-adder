# High-Performance Pipelined IEEE 754 Floating-Point Adder in Verilog

## Overview

This repository contains the Verilog implementation of a **high-performance, 4-stage pipelined, 32-bit single-precision floating-point adder** compliant with the IEEE 754 standard.

The design supports both floating-point addition and subtraction and is optimized for FPGA implementation, targeting high clock frequencies and improved data throughput.

The project was initially developed based on the architecture presented in the research paper:

**"Design of High Performance IEEE-754 Single Precision (32 bit) Floating Point Adder Using Verilog" (IJERT, 2013).**

The initial combinational implementation was subsequently redesigned into a 4-stage pipelined architecture to overcome long combinational path delays and improve overall performance. Additional improvements were made to special-case handling, subnormal number processing, and IEEE 754 rounding.

This project demonstrates the application of computer arithmetic, digital design, pipelining, and Verilog-based hardware implementation.

## Key Features

- **IEEE 754 Compliance:** Supports 32-bit single-precision floating-point representation.
- **4-Stage Pipelined Architecture:** Divides the arithmetic operation into four stages to improve operating frequency and throughput.
- **Addition and Subtraction:** Supports both floating-point addition and subtraction.
- **Special Case Handling:**
  - Infinity (+Inf and -Inf)
  - Not a Number (NaN)
  - Positive and negative zero
  - Subnormal numbers
- **IEEE 754 Rounding:** Implements Round to Nearest, Ties to Even using Guard, Round, and Sticky (GRS) bits.
- **Efficient Normalization:** Uses a Leading Zero Counter (LZC) and barrel shifters for efficient normalization and alignment.
- **Synthesizable RTL:** Written in synthesizable Verilog.
- **Verification:** Includes a testbench covering normal operations and special floating-point cases.

## Architectural Evolution

The final design is the result of an iterative development and optimization process.

### Initial Version: Combinational Floating-Point Adder

The initial implementation followed the architecture proposed in the reference research paper. It used a large combinational logic block to perform all floating-point arithmetic operations within a single cycle.

## Architecture diagram
![Project Image]([https://github.com/Aditya-5270/32-bit-floating-point-adder/blob/main/Pipelined%20IEEE%20754%20Adder%20Architecture.png)


**Advantages:**
- Simple architectural structure.
- Easy to understand and follow the original research paper.

**Limitations:**
- Long combinational critical path.
- Limited maximum operating frequency.
- Reduced performance for high-speed applications.

### Final Version: 4-Stage Pipelined Floating-Point Adder

To overcome the limitations of the combinational architecture, the design was restructured into four pipeline stages.

Each stage performs a specific part of the floating-point addition or subtraction operation. This reduces the amount of combinational logic between pipeline registers and enables higher operating frequencies.

The final implementation also incorporates improved handling of subnormal numbers, special floating-point values, and rounding operations.

## Pipeline Architecture

The final implementation (`fp_adder_pipelined.v`) consists of the following four stages:

### Stage 1: Unpacking and Special Case Detection

- Extracts the sign, exponent, and mantissa fields from both 32-bit floating-point inputs.
- Identifies special values such as NaN, Infinity, Zero, and Subnormal numbers.
- Detects special cases that determine the final output.
- Prepares subnormal inputs for subsequent arithmetic operations.

### Stage 2: Pre-alignment

- Compares the exponents of both floating-point operands.
- Identifies the operand with the larger exponent.
- Right-shifts the mantissa of the operand with the smaller exponent.
- Calculates Guard, Round, and Sticky (GRS) bits to support accurate rounding.

### Stage 3: Addition and Subtraction

- Performs mantissa addition or subtraction based on the effective operation.
- Determines the correct sign of the resulting value.
- Handles the arithmetic result for further normalization.

### Stage 4: Normalization and Rounding

- Uses a Leading Zero Counter (LZC) to determine the required normalization shift.
- Normalizes the arithmetic result using shifting logic.
- Adjusts the exponent based on normalization.
- Performs IEEE 754 rounding using GRS bits.
- Packs the final sign, exponent, and mantissa into a 32-bit floating-point result.

## Repository Structure

```text
IEEE754-Floating-Point-Adder/
│
├── fp_adder_pipelined.v
│   └── Main RTL implementation of the
│       4-stage pipelined floating-point adder.
│
├── fp_adder_pipelined_tb.v
│   └── Testbench for functional verification
│       of the floating-point adder.
│
├── images/
│   ├── architecture.png
│   └── simulation_waveform.png
│
└── README.md
```

## Verification and Testing

A dedicated Verilog testbench (`fp_adder_pipelined_tb.v`) is provided to verify the functionality of the pipelined floating-point adder.

The testbench applies different floating-point input combinations and checks the corresponding output after accounting for the pipeline latency.

**Test scenarios include:**

- Floating-point addition.
- Floating-point subtraction.
- Positive and negative operands.
- Zero and subnormal number operations.
- Infinity handling.
- NaN handling.
- Rounding behavior.
- Different exponent combinations.
  
## Waveform
![Project Image](https://github.com/Aditya-5270/32-bit-floating-point-adder/blob/main/Screenshot%202025-09-23%20000659.png)

## Tools and Technologies

| Category | Tools / Technologies |
|---|---|
| Hardware Description Language | Verilog |
| Simulation | Xilinx Vivado Simulator |
| Design Standard | IEEE 754 |
| Architecture | 4-Stage Pipeline |
| Target Platform | FPGA |

## How to Run the Project

### Prerequisites

Install any compatible Verilog simulator, such as:

- Xilinx Vivado Simulator
- ModelSim / QuestaSim
- Verilator
- EDA Playground

### Simulation Using Vivado

1. Clone or download this repository.
2. Open Xilinx Vivado.
3. Create a new RTL project.
4. Add `fp_adder_pipelined.v` as a design source.
5. Add `fp_adder_pipelined_tb.v` as a simulation source.
6. Run behavioral simulation.
7. Observe the output and verify the simulation results in the waveform window.

## Future Improvements

- FPGA synthesis and resource utilization analysis.
- Maximum operating frequency and critical path analysis.
- Power and timing optimization.
- Extended randomized verification.
- Formal verification of IEEE 754 arithmetic corner cases.

## Reference

**Research Paper:**

"Design of High Performance IEEE-754 Single Precision (32 bit) Floating Point Adder Using Verilog."

International Journal of Engineering Research & Technology (IJERT), 2013.

## Author

**Aditya Samaj**

Electronics and Communication Engineering | VLSI Design and Verification

---

*This project explores the design and optimization of IEEE 754 floating-point arithmetic hardware using Verilog and pipelined digital architecture.*
