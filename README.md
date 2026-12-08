# Single-Port RAM (8 x 16 x 16-bit) using Verilog HDL

Single-port synchronous RAM (8 rows x 16 columns x 16-bit, 128 words) in Verilog HDL with row/column addressing, enable and read/write control, verified by write-then-read waveform simulation in Xilinx Vivado.

## Overview
This project implements a single-port synchronous memory in Verilog HDL (module name `dram_8x16`, meaning 8 rows x 16 columns). The memory is organized as a 2D array and is accessed with a row address and a column address. One port is shared for reading and writing, so only one operation can happen in a clock cycle.

## Specifications
| Parameter | Value |
|---|---|
| Organization | 8 rows x 16 columns |
| Data width | 16 bits |
| Total locations | 128 words (2048 bits) |
| Row address | 3 bits (`row_addr[2:0]`) |
| Column address | 4 bits (`colum_addr[3:0]`) |
| Write | Synchronous (on the clock edge) |
| Read | Synchronous, registered output (data appears one clock after the address) |
| Reset | Active-high synchronous reset, clears `dout` |

## Ports
| Port | Direction | Description |
|---|---|---|
| `clk` | input | Clock |
| `rst` | input | Reset, clears the output register |
| `en` | input | Memory enable |
| `write` | input | Write enable |
| `read` | input | Read enable |
| `din[15:0]` | input | Data to write |
| `row_addr[2:0]` | input | Row address |
| `colum_addr[3:0]` | input | Column address |
| `dout[15:0]` | output | Data read from memory |

## How It Works
| `en` | `write` | `read` | Operation |
|---|---|---|---|
| 0 | x | x | No operation |
| 1 | 1 | 0 | Write `din` to location (`row_addr`, `colum_addr`) |
| 1 | 0 | 1 | Read the location (`row_addr`, `colum_addr`) into `dout` |
| 1 | 1 | 1 | No operation (write and read together are not allowed) |
| 1 | 0 | 0 | No operation |

Because read and write share one port, the design is a single-port RAM.

## Repository Structure
```
DRAM-RTL-DESIGN/
├── RTL_DESIGN/            # RAM design
├── TEST_BENCH/            # Testbench
├── DRAM_WAVE FORM.png     # Simulation waveform
└── README.md
```

## Verification
The testbench applies reset, then writes 9 values to different row/column locations, for example `aaaa` at (0,0), `aabb` at (2,2), `ccaa` at (3,3), `abcd` at (5,5), `afef` at (6,6) and `ffff` at (0,14). It then switches to read mode and reads the same locations back.

**Result:** During reading, `dout` returns `aaaa, aaaa, aabb, ccaa, abaf, abcd, 11aa, afef, ffff`, matching the data that was written to each address. The output appears one clock after the address, confirming the registered (synchronous) read.

![Single-Port RAM Waveform](DRAM_WAVE%20FORM.png)

## Tools
- Verilog HDL
- Xilinx Vivado (simulation)

## Future Improvements
- Add a self-checking testbench that compares each read with the written data
- Test the write-and-read-together case and the enable-low case
- Parameterize the data width and depth
- Convert to a flat address and map it to FPGA Block RAM

## Author
**Doradla Venkata Kedaar Kumar**
B.Tech in Electronics and Communication Engineering
RTL Design and Verification
[LinkedIn](https://www.linkedin.com/in/doradla-venkata-kedaar-kumar)
