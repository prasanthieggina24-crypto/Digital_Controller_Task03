# Digital_Controller_Task03
Verilog HDL testbench simulation and verification of a Digital Controller as part of the SWYNEX Technologies VLSI Design Internship – Task 03.

# SWYNEX VLSI Internship – Task 03
Project Title Digital Controller – Testbench Simulation and Verification

Objective The objective of this task is to simulate testbench cases and compare expected outputs with observed outputs using Verilog HDL.

Tools Used Verilog HDL

EDA Playground

Icarus Verilog

GTKWave

GitHub

Design Description The digital controller uses four inputs:

Reset

Enable

Input A

Input B

It produces one output called output_y.

Boolean Expression output_y = (~reset) & enable & input_a & input_b

Testbench Description The testbench checks:

All 16 binary input combinations.

Missing input condition.

Invalid reset condition.

Simulation Procedure Write the Verilog design.

Develop the testbench.

Apply different input combinations.

Compare expected and observed outputs.

Check PASS and FAIL results.

Analyze simulation waveforms.

Assumptions Reset is active-high.

Inputs are single-bit signals.

The design uses combinational logic.

X represents an unknown input in simulation.

Limitations No clock signal is specified.

No sequential state machine is defined.

The logic is inferred from the supplied practice data.

Conclusion The digital controller was designed using Verilog HDL. The testbench is intended to verify the controller using normal, missing-input and invalid-reset test cases. Actual simulation results should be added before submission.
