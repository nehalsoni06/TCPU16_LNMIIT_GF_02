# TCPU-16 Reproducibility Guide

## Repository

Project repository:

https://github.com/nehalsoni06/TCPU16_LNMIIT_GF_02

Top module:

`tt_um_nehalsoni06_tcpu16`

Target PDK:

GF180MCU-D

## 1. RTL Simulation

The RTL verification infrastructure is under:

- `test/`
- `signoff/tb_toycpu16.log`

The preserved test log reports:

- Program loaded successfully.
- ACC = `0x0120`
- Lower byte = `0x20`
- Upper byte = `0x01`
- All tests passed.

The project test infrastructure and requirements are documented
in `test/README.md`.

## 2. Gate-Level Simulation

Preserved artifacts:

- `signoff/gls/tb_gls.v`
- `signoff/gls/compile.log`
- `signoff/gls/simulation.log`
- `signoff/gls/gls_sim`
- `signoff/gls/tcpu16_gls.vcd`

The gate-level test uses the mapped netlist:

`signoff/standalone_synth/out/tt_um_nehalsoni06_tcpu16_mapped.v`

The saved simulation log reports:

`GLS PASS: ALL CHECKS PASSED`

Expected accumulator result:

`16'h0120`

## 3. Standalone Synthesis

Preserved synthesis files:

- `signoff/standalone_synth/scripts/synth.ys`
- `signoff/standalone_synth/env.sh`
- `signoff/standalone_synth/logs/synth.log`
- `signoff/standalone_synth/logs/netlist_check.log`
- `signoff/standalone_synth/out/tt_um_nehalsoni06_tcpu16_mapped.v`
- `signoff/standalone_synth/out/tt_um_nehalsoni06_tcpu16_mapped.json`

Use the preserved logs to identify the actual tool version
associated with the archived netlist.

## 4. Static Timing Analysis

Preserved files:

- `signoff/sta/constraints.sdc`
- `signoff/sta/scripts/run_sta.tcl`
- `signoff/sta/reports/setup_paths.txt`
- `signoff/sta/reports/hold_paths.txt`
- `signoff/sta/reports/max_check.txt`
- `signoff/sta/reports/min_check.txt`
- `signoff/sta/STA_summary.md`

The saved summary reports provisional pre-layout timing
and a setup violation.

Do not interpret it as post-route timing signoff.

## 5. Physical-design Checkpoint

Preserved files:

- `signoff/routed_snapshot/tt_um_nehalsoni06_tcpu16.odb`
- `signoff/routed_snapshot/tt_um_nehalsoni06_tcpu16.def`
- `signoff/routed_snapshot/reports/physical_reports.tar.gz`

The checkpoint is preserved for further physical-design
investigation.

It is not a final GDS.

## 6. Configuration

Relevant project configuration:

- `info.yaml`
- `src/config.json`
- `src/config_merged.json`
- `src/user_config.json`

The saved `src/config.json` contains a 20 ns clock period
for the configured LibreLane flow.

The standalone STA summary separately documents a 10 ns
clock assumption.

These are distinct analysis/configuration contexts and
should not be conflated.

## 7. Current Limitations

The preserved work does not establish final:

- GDS streamout
- LVS
- DRC
- extracted post-route STA
- tapeout readiness

Refer to `PROJECT_STATUS.md` and `ERRORS_AND_FIXES.md`
before attempting to resume the flow.
