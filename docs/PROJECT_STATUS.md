# TCPU-16 Project Status and Technical Report

## 1. Overview

TCPU-16 is a small accumulator-based processor implemented in Verilog
for the Tiny Tapeout platform and the GF180MCU-D technology.

The project covers processor design, RTL verification, synthesis,
gate-level verification, timing analysis and physical-design exploration.

Top module: `tt_um_nehalsoni06_tcpu16`

## 2. Architecture

The processor uses a 16-bit accumulator and an 8-bit instruction format.

The implemented instruction set includes:

- LOAD
- ADD
- SUB
- SHL
- XOR
- JMP
- JZ
- HALT

The design uses an 8-entry program memory and a 3-bit program counter.

The Tiny Tapeout interface is used for program loading, execution control
and byte-selectable accumulator output.

The architecture and individual modules are documented separately
in the existing files under `docs/`.

## 3. RTL Verification

RTL simulation results from `signoff/tb_toycpu16.log`:

- Program loaded successfully.
- ACC = `0x0120`
- Lower byte = `0x20`
- Upper byte = `0x01`
- All tests passed.
- Execution cycles counted: 8.

Status: PASS.

## 4. Gate-Level Simulation

The synthesized mapped netlist was simulated using Icarus Verilog
and the GF180 standard-cell models.

Artifacts:

- `signoff/gls/tb_gls.v`
- `signoff/gls/gls_sim`
- `signoff/gls/compile.log`
- `signoff/gls/simulation.log`
- `signoff/gls/tcpu16_gls.vcd`

The testbench loads the program through the external Tiny Tapeout
interface, executes it and checks the accumulator bytes.

Test program:

| Address | Instruction | Meaning |
|---|---|---|
| 0 | `8'h12` | LOAD 18 |
| 1 | `8'h64` | SHL 4 |
| 2 | `8'h23` | ADD 3 |
| 3 | `8'h41` | SUB 1 |
| 4 | `8'h41` | SUB 1 |
| 5 | `8'h41` | SUB 1 |
| 6 | `8'hE0` | HALT |
| 7 | `8'hE0` | Filler |

Expected accumulator value: `16'h0120`.

Verified outputs:

- Lower byte: `8'h20`
- Upper byte: `8'h01`

Simulation output:

`GLS PASS: ALL CHECKS PASSED`

Cycles waited: 25.

Status: PASS.

## 5. Synthesis

A standalone synthesis flow generated a GF180 standard-cell mapped
Verilog netlist.

Artifacts:

- `signoff/standalone_synth/scripts/synth.ys`
- `signoff/standalone_synth/out/tt_um_nehalsoni06_tcpu16_mapped.v`
- `signoff/standalone_synth/out/tt_um_nehalsoni06_tcpu16_mapped.json`
- `signoff/standalone_synth/logs/synth.log`
- `signoff/standalone_synth/logs/netlist_check.log`

Technology:

- GF180MCU-D
- `gf180mcu_fd_sc_mcu7t5v0`

The archived synthesis log identifies Yosys 0.47+121.

Reported chip area:

`14317.094400`

Reported sequential-element area:

`5793.132800` (40.46% of reported chip area).

These values are synthesis-log figures and should not be interpreted as
final post-route area or tapeout signoff metrics.

The synthesis log reports 12 unique warnings.

Status: mapped netlist generated.

## 6. Static Timing Analysis

Standalone timing analysis was performed using OpenSTA.

The report is available at:

`signoff/sta/STA_summary.md`

The documented analysis used:

- GF180MCU-D
- Standard-cell library `gf180mcu_fd_sc_mcu7t5v0`
- TT corner, 25 degrees C, 3.30 V
- 10 ns assumed clock period
- 0.2 ns clock uncertainty
- 1 ns assumed input delay
- 1 ns assumed output delay

Reported timing:

| Metric | Result |
|---|---:|
| Worst setup slack | -10.6152 ns |
| Worst hold slack | +0.7330 ns |
| Setup status | Violated |
| Hold status | Met |

Critical setup path:

- Startpoint: `_749_`
- Endpoint: `_825_` (identified as accumulator bit 14)
- Data arrival: 19.9336 ns
- Data required: 9.3184 ns

Hold path:

- Startpoint: `uio_in[0]`
- Endpoint: `_827_`
- Data arrival: 1.0000 ns
- Data required: 0.2670 ns

### STA limitations

This analysis was performed on the mapped netlist and provisional
constraints. It does not represent extracted post-route timing.

No routed parasitics or final clock-tree effects were included.

The setup violation must not be represented as a timing signoff pass.

## 7. Physical Design

The LibreLane flow progressed through physical-design stages including
placement, clock-tree synthesis, routing, fill insertion and subsequent
post-PnR stages.

A routed checkpoint was preserved:

- `signoff/routed_snapshot/tt_um_nehalsoni06_tcpu16.odb`
- `signoff/routed_snapshot/tt_um_nehalsoni06_tcpu16.def`

The checkpoint originates from stage 54, ODB Cell Frequency Tables,
after detailed routing and fill insertion.

Archived reports:

`signoff/routed_snapshot/reports/physical_reports.tar.gz`

Additional detailed-routing artifacts were archived from stage 45.

This checkpoint preserves the work performed but is not a final GDS.

## 8. GDS Streamout Blocker

The Magic streamout stage was attempted.

The system Magic version encountered parsing errors in the GF180
technology file, including unsupported technology-file syntax.

The attempted streamout was associated with LibreLane stage 58.

The newer Magic binary was also explored, but a working batch
streamout was not established.

GDS export remains incomplete.

## 9. Toolchain Exploration

The toolchain work included:

- LibreLane 3.0.14 in a Python virtual environment.
- GF180MCU-D PDK installation through Ciel.
- Yosys 0.71+77 installation and exploration.
- OpenSTA 3.2.0.
- CLI-only OpenROAD build using Bazel.
- Exploration of Magic 8.3.526.
- Investigation of LibreLane compatibility with CLI-only OpenROAD.
- Investigation of the `define_corners` Tcl incompatibility.

Some installed LibreLane ODB Python launchers were modified as
workarounds for the CLI-only OpenROAD environment.

Those modifications may affect metrics and must be reviewed before
reproducible final signoff.

## 10. Final Project Status

| Stage | Status |
|---|---|
| RTL design | Implemented |
| Architecture documentation | Available |
| RTL simulation | PASS |
| Standalone synthesis | Mapped netlist generated |
| Gate-level simulation | PASS |
| Static timing analysis | Performed; setup violation |
| Physical-design exploration | Performed |
| Routed ODB checkpoint | Preserved |
| Routed DEF checkpoint | Preserved |
| Physical reports archive | Preserved |
| Magic streamout | Incomplete |
| Final GDS | Not verified |
| LVS signoff | Not verified |
| Final DRC signoff | Not verified |
| Final timing signoff | Not completed |

## 11. Conclusion

The TCPU-16 design has been functionally verified at RTL and gate level.
A standard-cell mapped netlist was generated, timing analysis was
performed, and physical-design artifacts were preserved.

The project demonstrates a complete digital-design-to-physical-design
exploration up to a preserved routed checkpoint.

Final GDS export and complete tapeout-level physical signoff remain
open tasks.
