# sv-fifo-verification-tb

Constrained-random SystemVerilog testbench verifying a parameterized synchronous FIFO.
Class-based driver/monitor/scoreboard environment, functional coverage, and SVA assertions.

## Status
Scaffolding in progress. DUT, testbench, and docs to follow.

## Planned structure
- rtl/    synchronous FIFO DUT (parameterized depth/width)
- tb/     class-based testbench: transaction, driver, monitor, scoreboard, environment, coverage, assertions
- sim/    simulation logs / coverage reports

## Tools
- Icarus Verilog (iverilog + vvp) for simulation
