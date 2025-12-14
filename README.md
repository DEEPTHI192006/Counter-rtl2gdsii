# Counter – RTL to GDSII Flow

## Overview
This project implements a digital Counter through a complete RTL to GDSII flow.
The design includes RTL modeling, functional verification, logic synthesis, and
backend preparation using cadencesoftware.

## Design Details
- Type      : Synchronous Counter
- Bit-width : Configurable
- Reset     : Active-low asynchronous reset

## Project Structure
- rtl/        : Verilog RTL design
- tb/         : Testbench for verification
- synthesis/  : Genus synthesis scripts and LEC setup
- netlist/    : Synthesized gate-level netlist
- reports/    : Area and timing reports

## Tools Used
- Verilog HDL(incisive)
- Cadence Genus
- Cadence LEC(conformal)
- Cadence Innovus

## Author
Deepthi D
