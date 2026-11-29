# Simple Computer — Digital Logic in Logisim

**Logisim · Digital Logic · Computer Architecture**

A simple computer designed at the digital-circuit level. The project connects arithmetic and logic operations with registers, memory, and control circuitry to explore how an instruction-driven computer operates.

## Highlights
- ALU and supporting arithmetic/logic circuits.
- Registers, memory, and control-related modules.
- Instruction-execution and input/output pathways.
- Ten supplied machine-code programs covering arithmetic, shifts, GCD, and subroutine behavior.

## Repository structure
- `src/simple_computer.circ` — the Logisim circuit design.
- `tests/` — input programs stored in Logisim-compatible `v2.0 raw` memory format.

## Exploring the design
1. Open `src/simple_computer.circ` in Logisim 2.7.1 (the version recorded in the circuit file), or a compatible version.
2. Inspect the main computer and individual circuit modules.
3. Load a program from `tests/` into the appropriate memory component and step through its execution.

Built as a computer-architecture course project to connect digital-logic design with instruction execution.
