# TCPU-16 — Tiny Tapeout GF180

A compact 16-bit accumulator-based CPU implemented in Verilog and prepared
for the Tiny Tapeout platform using the GF180MCU-D process.

## Project

- **Top module:** `tt_um_nehalsoni06_tcpu16`
- **Architecture:** 16-bit accumulator CPU
- **ISA:** LOAD, ADD, SUB, SHL, XOR, JMP, JZ, HALT
- **Program memory:** 8 entries
- **Instruction width:** 8 bits
- **Accumulator:** 16 bits
- **PDK:** GF180MCU-D
- **Standard-cell library:** `gf180mcu_fd_sc_mcu7t5v0`
- **Target platform:** Tiny Tapeout

## Project Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/README.md) | CPU architecture and theory |
| [Project Status](docs/PROJECT_STATUS.md) | Consolidated implementation and results |
| [Errors and Fixes](docs/ERRORS_AND_FIXES.md) | Toolchain issues and troubleshooting |
| [Reproducibility](docs/REPRODUCIBILITY.md) | Commands, files and reproduction guide |
| [RTL Testbench](docs/tb_toy_cpu16.md) | RTL simulation |
| [Gate-Level Simulation](signoff/gls/README.md) | GLS setup and results |
| [STA Report](signoff/sta/STA_summary.md) | Static timing analysis |
| [Routed Checkpoint](signoff/routed_snapshot/README.md) | Preserved physical-design checkpoint |

## Verification Status

- RTL testbench: PASS
- Gate-level simulation: PASS
- Synthesized mapped netlist: generated
- Static timing analysis: performed
- Physical-design routing: checkpoint preserved
- Final GDS export: incomplete
- Final physical signoff: incomplete

## Repository Structure

- `src/` — CPU RTL and configuration
- `test/` — RTL testbench and verification documentation
- `docs/` — architecture and project documentation
- `signoff/` — synthesis, simulation, timing and physical artifacts
- `signoff/routed_snapshot/` — preserved routed ODB and DEF
- `tt/` — Tiny Tapeout support files
- `.github/workflows/` — project automation workflows

## Verification Result

The RTL and gate-level testbenches independently verify the accumulator
result of `16'h0120` for the documented test program.

The lower output byte is `8'h20` and the upper output byte is `8'h01`.

## Current Status

The project has passed RTL and gate-level functional verification and has
produced a GF180-mapped netlist and preserved physical-design checkpoint.

Final Magic GDS streamout and full physical signoff remain incomplete.
See [Project Status](docs/PROJECT_STATUS.md) for details.
