# SWYNEX VLSI Internship – Task 3
## Digital Controller Testbench Simulation

### Project Overview
This task demonstrates simulation of a digital controller testbench using Verilog HDL. The testbench applies practice input cases, compares the expected output with the observed DUT output, and reports PASS/FAIL status.

### Objective
- Simulate the digital controller testbench.
- Compare expected and observed output values.
- Validate the supplied 16 practice cases.
- Demonstrate additional validation scenarios.
- Keep inputs, assumptions, setup, and evidence documented for reproducibility.

### Design Logic
The controller output is evaluated at the rising edge of the clock.

Boolean expression:

`output_y = (~reset) & enable & input_a & input_b`

- If `reset = 1`, output is set to `0`.
- If `reset = 0` and `enable`, `input_a`, and `input_b` are all `1`, output is `1`.
- Otherwise, output is `0`.

### Repository Contents
| File | Description |
|---|---|
| `digital_controller.v` | RTL design of the digital controller (baseline design from the preceding task) |
| `digital_controller_tb.v` | Verilog testbench with stimulus and output checks |
| `Task3_Practice_Data_Neat.csv` | Supplied 16-case practice input data |
| `Task3_Data_Dictionary_Neat.csv` | Field definitions and allowed values |
| `Task3_Validation_Results_Neat.csv` | Expected vs observed validation record |
| `Task3_Validation_Log.png` | Simulation console evidence (add screenshot with this name) |
| `Task3_Simulation_Waveform.png` | Waveform evidence (add screenshot with this name) |

### Test and Validation
The testbench performs:
1. **T01–T16:** All 16 combinations of reset, enable, input_a, and input_b.
2. **V01 – Normal active input:** Checks output `1` when reset is inactive and all logic inputs are active.
3. **V02 – Unknown input (X):** Checks simulator propagation of an unknown input value. This is a simulation diagnostic, not a real missing-data scenario.
4. **V03 – Reset constraint:** Checks that asserted reset produces output `0`.

The simulation screenshot shared for this task reports 19 checks and a final PASS result. Attach the actual evidence screenshots to this repository before submission.

### Tools
- Verilog HDL
- Xilinx Vivado Simulator (behavioral simulation)

### Reproduction Steps
1. Open the project in Vivado.
2. Add `digital_controller.v` as a Design Source.
3. Add `digital_controller_tb.v` as a Simulation Source.
4. Set `digital_controller_tb` as the simulation top module.
5. Run **Run Behavioral Simulation**.
6. Confirm the console shows PASS results and `FINAL RESULT: PASS`.
7. Save the waveform and simulation-log screenshots using the filenames listed above.

### Assumptions
- The DUT uses a synchronous, active-high reset as specified by the baseline RTL.
- Inputs are binary values for the supplied practice records.
- The additional unknown-input case uses `X` only to demonstrate Verilog simulation behavior.
- The practice dataset is synthetic training data supplied for this assignment.

### Limitations
- This is a simulated educational practice case, not a real client or production design.
- Validation reflects the RTL and testbench behavior in the simulator; it is not hardware verification.
- The unknown (`X`) case is simulator-specific diagnostic behavior.

### Result
The provided simulation evidence indicates that all 19 checks passed with zero reported errors. Ensure the screenshots and working source files are uploaded so reviewers can reproduce the result.

---
**SWYNEX VLSI Design Internship | Task 3 – Simulate Testbench**
