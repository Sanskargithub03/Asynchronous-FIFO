# Asynchronous FIFO Design in SystemVerilog/Verilog

A fully functional **asynchronous FIFO** (First-In, First-Out) implementation with separate read and write clock domains. This design safely transfers data across two independent clock domains using Gray code pointers and 2-flip-flop synchronizers to prevent metastability.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [File Structure](#file-structure)
- [Module Descriptions](#module-descriptions)
- [Parameters](#parameters)
- [Port Description](#port-description)
- [How It Works](#how-it-works)
- [Full and Empty Conditions](#full-and-empty-conditions)
- [Simulation & Testbench](#simulation--testbench)
- [Waveform Output](#waveform-output)
- [Expected Output](#expected-output)

---

## Overview

In an **asynchronous FIFO**, data is written using one clock (`wclk`) and read using a different clock (`rclk`). This design is essential for **clock domain crossing (CDC)** scenarios — for example, passing data between a fast processor and a slow peripheral.

Key features of this implementation:

- Parameterized depth and data width
- Gray-coded read/write pointers to minimize metastability risk
- 2 flip-flop synchronizers for safe CDC
- Combinational full and empty flag generation
- Self-checking SystemVerilog testbench

---

## Architecture

```
          Write Domain                         Read Domain
  ┌────────────────────────┐         ┌──────────────────────────┐
  │   wptr_handler.v       │         │   rptr_handler.v         │
  │  (binary + gray wptr)  │         │  (binary + gray rptr)    │
  │  generates: full       │         │  generates: empty        │
  └────────┬───────────────┘         └──────────────────────────┘
           │ g_wptr                             ↑ g_rptr
           ▼                                    │
  ┌─────────────────┐                 ┌─────────────────┐
  │  synchronizer.v │  ─g_wptr_sync─▶ │  rptr_handler   │
  │  (wptr → rclk)  │                 └─────────────────┘
  └─────────────────┘
           ↑ g_rptr                             │ g_wptr
  ┌─────────────────┐                           ▼
  │  synchronizer.v │ ◀─g_rptr_sync─  ┌─────────────────┐
  │  (rptr → wclk)  │                 │  wptr_handler   │
  └─────────────────┘                 └─────────────────┘
                   │
           ┌───────▼────────┐
           │   fifo_mem.v   │
           │  (dual-port    │
           │   BRAM array)  │
           └────────────────┘
```

---<img width="1021" height="649" alt="Screenshot 2026-04-20 125918" src="https://github.com/user-attachments/assets/fd410d8e-0f3e-4985-88ed-9e8e18192b55" />


## File Structure

```
async_fifo/
├── design.sv           # Top-level module (asynchronous_fifo)
├── fifo_mem.v          # Dual-port memory array
├── wptr_handler.v      # Write pointer logic + full flag
├── rptr_handler.v      # Read pointer logic + empty flag
├── synchronizer.v      # 2-FF synchronizer for CDC
└── testbench.sv        # Self-checking SystemVerilog testbench
```

---

## Module Descriptions

### `design.sv` — Top-Level Module
Instantiates and wires together all sub-modules. Passes Gray-coded pointers through synchronizers across clock domains and feeds binary pointers to the FIFO memory for addressing.

### `synchronizer.v` — 2 Flip-Flop Synchronizer
A standard 2-FF synchronizer that resolves metastability when passing multi-bit Gray-coded pointers between clock domains. Because Gray code changes only 1 bit at a time, a resolved single-bit change is guaranteed to be valid.

### `wptr_handler.v` — Write Pointer Handler
- Maintains binary (`b_wptr`) and Gray-coded (`g_wptr`) write pointers
- Increments pointer on `w_en & !full`
- Computes **FIFO full** condition using the synchronized Gray-coded read pointer

### `rptr_handler.v` — Read Pointer Handler
- Maintains binary (`b_rptr`) and Gray-coded (`g_rptr`) read pointers
- Increments pointer on `r_en & !empty`
- Computes **FIFO empty** condition using the synchronized Gray-coded write pointer

### `fifo_mem.v` — FIFO Memory
- Infers a dual-port RAM of depth 8 (parameterizable)
- Write on `posedge wclk` when `w_en & !full`
- Read on `posedge rclk` when `r_en & !empty`

---

## Parameters

| Parameter    | Default | Description                       |
|--------------|---------|-----------------------------------|
| `depth`      | `8`     | Number of entries in the FIFO     |
| `data_width` | `8`     | Bit width of each data entry      |
| `ptr_width`  | auto    | Computed as `$clog2(depth)` = 3   |

---

## Port Description

| Port         | Direction | Width            | Domain | Description              |
|--------------|-----------|------------------|--------|--------------------------|
| `wclk`       | input     | 1                | Write  | Write clock              |
| `wrst_n`     | input     | 1                | Write  | Active-low write reset   |
| `w_en`       | input     | 1                | Write  | Write enable             |
| `data_in`    | input     | `data_width`     | Write  | Data to write            |
| `full`       | output    | 1                | Write  | FIFO full flag           |
| `rclk`       | input     | 1                | Read   | Read clock               |
| `rrst_n`     | input     | 1                | Read   | Active-low read reset    |
| `r_en`       | input     | 1                | Read   | Read enable              |
| `data_out`   | output    | `data_width`     | Read   | Data read out            |
| `empty`      | output    | 1                | Read   | FIFO empty flag          |

---

## How It Works

1. **Write side**: `wptr_handler` increments the binary write pointer when data is written. It converts the pointer to Gray code (`g_wptr`) before passing it to the read domain via a synchronizer.

2. **Read side**: `rptr_handler` increments the binary read pointer when data is read. It converts the pointer to Gray code (`g_rptr`) before passing it to the write domain via a synchronizer.

3. **Cross-domain synchronization**: Each synchronizer uses 2 flip-flops clocked by the *destination* domain clock to safely sample the Gray-coded pointer.

4. **Memory**: The binary write pointer addresses FIFO writes, and the binary read pointer addresses FIFO reads, both operating on a shared dual-port memory.

---

## Full and Empty Conditions

This design uses **direct Gray code comparison** (Way 2 — no binary conversion needed):

**Full** (checked in write domain):
```verilog
wfull = (g_wptr_next == {~g_rptr_sync[ptr_width:ptr_width-1], g_rptr_sync[ptr_width-2:0]});
```
The MSBs of the next write pointer are inverted compared to the synchronized read pointer — indicating a wrap-around with the write pointer one full revolution ahead of the read pointer.

**Empty** (checked in read domain):
```verilog
rempty = (g_wptr_sync == g_rptr_next);
```
The FIFO is empty when the synchronized write pointer equals the next read pointer.

---

## Simulation & Testbench

The testbench (`testbench.sv`) runs the following scenario:

- Write clock: **50 MHz** (period = 20 ns)
- Read clock: **~14.3 MHz** (period = 70 ns) — read domain is slower

The test:
1. Resets both domains independently
2. Writes random data across 2 bursts of 30 cycles, skipping every other cycle (`i%2`) to exercise the `!full` gating
3. Reads data across 2 bursts of 30 cycles at the slower read clock
4. Compares every read word against a reference queue (`wdata_q`) and reports pass/fail

**To simulate** (e.g. with ModelSim / QuestaSim):
```bash
vlog synchronizer.v wptr_handler.v rptr_handler.v fifo_mem.v design.sv testbench.sv
vsim async_fifo_TB
run -all
```

Or with **Icarus Verilog**:
```bash
iverilog -g2012 -o sim synchronizer.v wptr_handler.v rptr_handler.v fifo_mem.v design.sv testbench.sv
vvp sim
```

---

## Waveform Output

A VCD dump is generated automatically by the testbench:
```verilog
$dumpfile("dump.vcd");
$dumpvars;
```
Open `dump.vcd` in **GTKWave** or any compatible waveform viewer:
```bash
gtkwave dump.vcd
```

---

## Expected Output

All 30 comparisons (per repeat block) should pass:

```
Time = 1575: Comparison Passed: wr_data = 51 and rd_data = 51
Time = 1715: Comparison Passed: wr_data = cd and rd_data = cd
Time = 1855: Comparison Passed: wr_data = 0e and rd_data = 0e
...
Time = 5635: Comparison Passed: wr_data = a9 and rd_data = a9
```

Any `$error` message in the output indicates a data integrity failure in the CDC path.

---
<img width="1516" height="449" alt="Screenshot 2026-04-20 125944" src="https://github.com/user-attachments/assets/c75a166d-f809-4324-b8cb-56f04ec940ac" />


## References

- Clifford E. Cummings — *"Simulation and Synthesis Techniques for Asynchronous FIFO Design"*, SNUG 2002
- Sunburst Design — CDC Design Techniques
