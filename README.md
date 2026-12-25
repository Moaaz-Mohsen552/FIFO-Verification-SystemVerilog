# FIFO Verification – SystemVerilog

Synchronous FIFO (16-bit wide, depth 8) verified with a class-based SystemVerilog environment.

## Structure
- `FIFO.sv` – design under test
- `FIFO_interface.sv` – interface
- `FIFO_transaction_pkg.sv` – randomized transaction class
- `FIFO_scoreboard_pkg.sv` – reference model / scoreboard
- `FIFO_coverage_pkg.sv` – functional coverage
- `FIFO_monitor.sv`, `FIFO_tb.sv`, `FIFO_top.sv` – monitor, testbench and top

## Running (QuestaSim)
```
vsim -do run.do
```


## Documentation
- [`docs/FIFO_Verification_Project_Overview.pdf`](docs/FIFO_Verification_Project_Overview.pdf) – project overview: specification, block diagram and file guide
