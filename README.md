# Lab 9 – Image transfer over UART through an asynchronous FIFO

Chip Design & Verification course (Google Reichman Tech School) · SystemVerilog · Nexys A7-100T (Artix-7) · Vivado, SPV TraceSim
Team project: Dekel Srur, Avi Shevel, May Weiss

A 256 × 256 RGB image is stored inside the FPGA in three ROMs and is sent to the PC pixel by pixel over UART,
while the PC can read and write the control registers at the same time. The pixels are produced much faster than
the UART can send them, so they pass through a FIFO, and RTS / CTS give back pressure in both directions.
In this lab the FIFO was rebuilt as an **asynchronous FIFO** (Gray-code pointers, 2-FF synchronizers), ready for
the two clock domains of the next lab.

![Lab 9 block diagram – overview](doc/lab9_block_diagram.svg)

**Detailed block diagram** (all signals, register maps and synchronizers – click to enlarge):

[![Lab 9 detailed block diagram](doc/lab9_block_diagram_detailed.png)](doc/lab9_block_diagram_detailed.png)

## Architecture

| Path | Blocks | What it does |
|---|---|---|
| Receive | `sync` → `RX_fsm` → `parser` + `classifier` | UART RX with 16× oversampling, byte-by-byte message FSM (write / read / color commands) |
| Control | `sequencer` (`addr_xbar`, `msg_composer`) | serves register reads and writes, composes the 16-byte TX messages, raises `seq_busy` (RTS) |
| Image | `rom` → `img_reader` → `async_fifo` → `sequencer` | reads the ROM words, unpacks 4 pixels per word, pushes them into the FIFO; the sequencer pops one pixel per TX message |
| Transmit | `tx_fsm` → `uart_tx` | sends every message byte by byte, waits for CTS before each byte |
| Registers | `img_rgf`, `fifo_rgf`, `cnt_rgf`, `sys_rgf` | 13 registers of 32 bits (0x000–0x030): image status / start, FIFO thresholds and flags, packet and error counters, software reset, enable, version |

Key parameters: clk 100 MHz · UART 1 Mbps, 8N1 · FIFO 24 bit × 16 pixels · almost-full / almost-empty thresholds 8 / 2 (set by register).

## My part

- **`async_fifo`** – asynchronous FIFO, 24 bit × 16, dual-port memory; binary + Gray pointers on each side, the Gray
  pointer of each side crosses to the other side through a 2-FF synchronizer (`sync_ndff`); full / almost-full /
  almost-empty / overflow and the write level on the write side, empty / underflow and the read level on the read side;
  show-ahead read.
- **`fifo_if`** – the FIFO interface, with separate modports for the two FIFO sides, the writer, the sequencer and the register file.
- **`img_reader`** – moved the ROM reading and the pixel unpacking out of the sequencer to the write side of the FIFO,
  so the image path can run on its own clock: one ROM word of each color every 4 cycles, 4 pixels pushed one per cycle,
  pause at almost-full and resume at almost-empty (hysteresis).
- **Testbenches:** `tb_async_fifo` (new) and `tb_img_reader`; updates to `fifo_rgf` (2-FF sync of almost-empty) and `tb_rgf`.

## Verification

All testbenches are self-checking and pass in Vivado (xsim) and in SPV TraceSim.

| Testbench | Result | Covers |
|---|---|---|
| `tb_async_fifo` | ALL TESTS PASSED | 9 tests: reset, full + overflow, empty + underflow, thresholds, pointer wrap, random traffic with two independent clocks (100 / 27 MHz, swapped, same clock); a queue reference model checks every pixel |
| `tb_img_reader` | ALL TESTS PASSED | 6 tests of a full image (65,536 pixels each), FIFO model written as a class; highest FIFO level 12 with almost-full = 8 |
| `tb_chip_top` | 57 / 57 | whole chip through the UART pins: register access, image transfer (16,000 pixels checked), software reset |
| `tb_rgf` | PASSED, 0 errors | the four register files and the address decoder, with a reference model and random accesses |
| `tb_parser` | 43 / 43 | parser and classifier: valid and broken messages |
| `tb_sequencer` | no errors | register reads, full images, flow control, enable, reset |

## Repository structure

```
src/      RTL (packages, interfaces, modules); top: chip_top.sv
tb/       testbenches
mem/      ROM contents (red / green / blue .mem files)
constr/   pin and clock constraints (XDC)
scripts/  PC side: board tests and image receiver (Python, pyserial)
vivado/   project script (create_lab9_project.tcl)
doc/      block diagrams (overview SVG, detailed PNG, draw.io source)
```
