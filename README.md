# RISC-V Workshop

This repository documents my work in the VSD RISC-V workshop (Semester 6): the theory from each lecture, written up in my own words, and the labs I repeated myself, with terminal evidence. The course runs from the RISC-V ISA, through the RTL and synthesis of a RISC-V CPU core (**PicoRV32**), to its physical design.

It follows the same structure as my [RTL Design & Synthesis Workshop](https://github.com/Dheekshith-zER0/RTL-WORKSHOP) repository, organised **by day**.

## Course structure

| Part | Content | Status |
|---|---|---|
| **Part 1** | RISC-V ISA: instructions, number representation, ABI, toolchain, Spike | Day 1 & Day 2 documented |
| **Part 2** | RTL and synthesis of a RISC-V based CPU core: PicoRV32 | upcoming |
| **Part 3** | Physical design of PicoRV32 | upcoming |

## Days

| Day | Topics | Labs |
|---|---|---|
| [**Day 1 – Introduction to RISC-V ISA and GNU compiler toolchain**](./Day_1_RISC-V_ISA_and_GNU_Toolchain/) | ISA as the language of the computer, apps → OS → compiler → assembler → binary → hardware, course content (pseudo, RV64I, RV64M, RV64F/D, ABI, stack pointer), 64-bit unsigned and signed (2's complement) numbers | **Session 1:** sum 1→N in C, `riscv64-unknown-elf-gcc` at `-O1` vs `-Ofast`, Spike run and debug (`until pc`, `reg`) · **Session 2:** largest unsigned/signed 64-bit values on Spike |
| [**Day 2 – Introduction to ABI and basic verification flow**](./Day_2_ABI_and_Basic_Verification_Flow/) | Interfaces and the ABI (API / ABI / ISA / RTL layers), little vs big endian, doubleword addressing, `ld`/`add`/`sd`, I/R/S instruction formats, 32 registers and ABI names | **Session 3:** C calling an assembly function (`load`) on Spike → sum 1 to 9 = 45 · **Session 4:** the same program on the PicoRV32 Verilog CPU via `rv32im.sh` + iverilog → sum 1 to 2 = 3, `TRAP` |

## Lab results at a glance

| Session | Lab | Platform | Observed result |
|---|---|---|---|
| 1 | Sum 1 to 100 (`sum1ton.c`) | Spike + pk, RV64I | `Sum from 1 to 100 is 5050` |
| 1 | Spike debug at `pc = 0x100b8` | Spike `-d` | `addi sp, sp, -16`; `sp = 0x000000007f7e9b50` before the frame is allocated |
| 2 | `unsignedHighest.c` | Spike + pk, RV64I | `18446744073709551615` (= 2^64 − 1) |
| 2 | `signedHighest.c` (lecture code, with `(int)` cast) | Spike + pk, RV64I | `2147483647` / `-2147483648`: 32-bit limits caused by the cast; explained in Day 1 |
| 3 | `1to9_custom.c` + `load.s` | Spike + pk, RV64I | `Sum of number from 1 to 9 is 45` |
| 4 | `1to9_custom.c` + `load.S` (`count = 2`) | PicoRV32 (Verilog) + iverilog, RV32IM | `Sum of number from 1 to 2 is 3`, `TRAP` |

## How to read this repository

- Each day folder has one `README.md` with **Part A – Theory** (following the lecture videos in order, under their exact titles) and **Part B – Labs** (commands, screenshots, observed output and my analysis).
- `images/theory/` holds the lecture slides that each theory section refers to. `images/lab/` holds my terminal screenshots, cropped to the terminal so they are readable.
- `evidence/` in each day holds the **unedited, full-window** lab screenshots, named by capture timestamp, as proof of the runs.
- `src/` holds the programs used in the labs, transcribed from those screenshots.
- Results are quoted exactly as they appeared in the terminal. Where a result differs from the theory (for example the signed-limit lab), the README explains why instead of changing the result.

## Environment

- GitHub Codespace (`vsd-riscv2` workspace)
- RISC-V GNU toolchain: `riscv64-unknown-elf-gcc` (SiFive GCC 8.3.0), `riscv64-unknown-elf-objdump`
- Spike ISA simulator with the proxy kernel (`pk`)
- [`kunalg123/riscv_workshop_collaterals`](https://github.com/kunalg123/riscv_workshop_collaterals): PicoRV32, testbench and `rv32im.sh`
- Icarus Verilog (`iverilog` / `vvp`)
