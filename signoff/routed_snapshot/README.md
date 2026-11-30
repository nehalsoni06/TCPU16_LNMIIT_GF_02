# TCPU16 GF180 Routed Checkpoint

Design: tt_um_nehalsoni06_tcpu16
PDK: GF180MCU-D
Flow: LibreLane 3.0.14

## Preserved artifacts
- tt_um_nehalsoni06_tcpu16.odb
- tt_um_nehalsoni06_tcpu16.def

Source: LibreLane stage 54 (ODB Cell Frequency Tables), following detailed routing and fill insertion.

## Status
- RTL verification: previously passed local test suite.
- Physical flow: placement, CTS, routing, fill insertion and post-PnR stages reached.
- Routed ODB and DEF preserved.
- GDS stream-out: NOT completed.
- Final physical signoff: NOT completed.

## Current blocker
Magic stream-out failed. System-installed Magic reports parsing errors in the GF180 Ciel technology file. LibreLane's installed ODB Python launcher was also modified as a workaround for the CLI-only OpenROAD build. These workarounds may affect metric generation and must be reviewed before claiming signoff.

This checkpoint is not a final tapeout-ready GDS.
