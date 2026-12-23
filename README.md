# Task 03 - Simulate Testbench (VLSI Design Internship)
All data is synthetic (fictional practice case). No credentials or personal data.

## Files
- practice-data.csv, data-dictionary.csv - original inputs (unchanged)
- working-copy.csv - separate working copy of the input
- logic_module.v - design under test, carried over from Task 02
- testbench.v - DELIVERABLE: self-checking testbench; applies all 16 practice cases and prints expected vs observed with PASS/FAIL
- validate_model.py - Python reference model used to cross-check and produce the result files
- comparison_results.csv - per-case expected vs observed for the 16 practice cases
- validation_results.csv - 3 validation cases (V01 normal, V02 missing input, V03 constraint violation)
- test_log.txt - log from validate_model.py
- simulation-evidence.jpg - screenshot of the simulator log (EDA Playground, Icarus Verilog)
- waveform_evidence.pdf - EPWave waveform of the simulation

## Workflow (original -> output)
practice-data.csv -> working-copy.csv -> testbench.v + logic_module.v (simulation) -> simulator log and waveform
practice-data.csv
