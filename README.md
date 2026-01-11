# 16-bit CPU Design

A complete 16-bit CPU implementation in Logisim, featuring a custom instruction set architecture.

## Overview

This project implements a functional 16-bit processor from the ground up using Logisim. The CPU includes a custom instruction set, control unit, ALU, register file, and memory interface.

## Architecture

- **Word Size**: 16-bit data path
- **Instruction Set**: Custom RISC-style architecture
- **Components**:
  - Arithmetic Logic Unit (ALU)
  - Register file
  - Control unit
  - Program counter
  - Memory interface

## Supported Operations

The CPU supports a variety of instructions including:
- Arithmetic operations (ADD, SUB)
- Logical operations (AND, OR, XOR)
- Data movement (LI, MOV, LD, ST)
- Control flow (J, JR, JAL, BEQ, BNE, BLT, BGE)
- I/O operations (PUT for output)

## Test Programs

The `test-programs/` directory contains ROM files that validate CPU functionality:
- Basic instruction tests (halt, load immediate, register operations)
- ALU operations (arithmetic and immediate mode)
- Memory operations (load/store)
- Jump and branch instructions
- Function calls (JAL/JR)
- Comparison operations
- Complex programs (prime numbers, summation)

## Running the CPU

1. Open `thn44_proj2.circ` in Logisim
2. Load a test program ROM file into the instruction memory
3. Enable clock ticks to step through execution
4. Observe register changes and output

## Course Information

Created as part of CS 447 - Computer Organization and Assembly Language at the University of Pittsburgh.
