# RV Day 1 – Introduction to RISC-V ISA and GNU Compiler Toolchain

Day 1 starts from the basics. It covers what an ISA is and why it is called the *language of the computer*, how an application actually reaches the hardware, and what the rest of the course builds on: RISC-V → RTL → netlist → layout. Then it moves to the number side: how a 64-bit RISC-V machine represents unsigned and signed integers. After the theory I repeated the labs myself in a GitHub Codespace, using the RISC-V GNU toolchain and the Spike ISA simulator.

| Sub-module | Videos |
|---|---|
| **RV-D1SK1** – Introduction to RISC-V basic keywords | RV_D1SK1_L1_Introduction · RV_D1SK1_L2_From Apps To Hardware · RV_D1SK1_L3_Detailed Description Of Course Content |
| **RV-D1SK2** – Labwork for RISC-V software toolchain | RV_D1SK2_L1_C Program To Compute Sum From 1 to N · RV_D1SK2_L2_RISCV GCC compile And Disassemble · RV_D1SK2_L3_Spike Simulation And Debug |
| **RV-D1SK3** – Integer number representation | RV_D1SK3_L1_64-bit Number System For Unsigned Numbers · RV_D1SK3_L2_64-bit Number System For Signed Numbers · RV_D1SK3_L3_Lab For Signed And Unsigned Numbers |

**Contents:** [Part A – Theory](#part-a--theory) · [Part B – Labs](#part-b--labs) · [Key takeaways](#key-takeaways) · [Folder layout](#folder-layout)

---

# Part A – Theory

## 1. RV_D1SK1_L1_Introduction

We got an introduction to the **ISA (Instruction Set Architecture)** and why it is called the **language of computers**. We also had a short recap on **HDL**: it has to sit between the RISC-V architecture (the specification) and the hardware layout, because something has to turn the specification into real logic.

The intro slide lays out the whole journey this course follows:

```text
RISC-V Architecture (ISA / assembly)  →  Implementation in RTL (picorv32 CPU core)  →  Synthesized netlist  →  Layout / Hardware*
```

- **RISC-V architecture:** a C program (`swap.c`) compiled and disassembled into RISC-V instructions (`addi`, `sd`, `ld`, `slli`, `add`, …).
- **RTL:** those instructions are implemented in hardware by a CPU core written in Verilog (here **PicoRV32**, which decodes `instr_lui`, `instr_auipc`, `instr_jal`, … from the opcode bits).
- **Netlist / layout:** the RTL is synthesized into a netlist of standard cells and taken to a layout (qflow in the slide).

<p align="center">
  <img src="images/theory/01_riscv_architecture_to_layout.jpg" width="750" alt="RISC-V architecture to picorv32 implementation to qflow layout"/>
</p>

## 2. RV_D1SK1_L2_From Apps To Hardware

This video covers how **application software** (a browser, Office apps, VirtualBox) ends up running on a **hardware core** such as the one in a laptop. The flowchart goes:

```text
Application Software  →  System Software [ OS  →  Compiler  →  Assembler ]  →  Binary (machine language)  →  Hardware
```

<p align="center">
  <img src="images/theory/02_apps_to_hardware_flow.jpg" width="750" alt="From apps to hardware: OS, compiler, assembler, binary"/>
</p>

What matters here is the **interface between each pair of levels**:

| Between | Interface | What passes across |
|---|---|---|
| OS ↔ Compiler | High-level language | Programs written in **C, C++, VB, Java** |
| Compiler ↔ Assembler | **Instructions** (hardware-specific) | `Instr1, Instr2, …` for the target architecture |
| Assembler ↔ Hardware | **Binary / machine language** | `0100011010…`, packed into the **`.exe`** file |

So the **instructions** are the **abstract interface** between a language like C and the hardware. The compiler targets them, and the hardware is built to execute them.

> **ISA (generic definition):** the Instruction Set Architecture is the abstract interface between the hardware and the lowest-level software. It defines which instructions exist, their encoding, the registers and how memory is accessed. In effect it is the *architecture of the computer* as software sees it. Any implementation that follows the ISA can run the same binaries.

The point of calling it *abstract* is that the ISA hides how the hardware is built. Day 2 picks this up again with the **ABI**, which is the same idea seen from the application's side.

## 3. RV_D1SK1_L3_Detailed Description Of Course Content

Sir laid out the flow from **RISC-V instructions → RTL → netlist (the synthesized design) → hardware**, and split the course into three parts:

| Part | Content |
|---|---|
| **Part 1** | RISC-V ISA |
| **Part 2** | RTL and synthesis of a RISC-V based CPU core: **PicoRV32** |
| **Part 3** | Physical design of **PicoRV32** |

He then went through what **Part 1** covers, using compiled programs (integer and floating-point add, mul/div) as the examples:

<p align="center">
  <img src="images/theory/03_part1_course_content.jpg" width="750" alt="Part 1 content: pseudo, RV64I, RV64M, RV64F/D, ABI, memory allocation and stack pointer"/>
</p>

| Instruction group | Examples | What it is |
|---|---|---|
| **Pseudo instructions** | `li` (load immediate), `mv` (move) | Assembler shorthand that expands into one or more real instructions |
| **Base integer instructions – RV64I** | `lui`, `addi` | The mandatory integer core every RV64 machine implements |
| **Multiply extension – RV64M** | `mulw`, `divw` | Integer multiply/divide |
| **Single & double precision floating point – RV64F & RV64D** | `fadd.s`, `fcvt.d.s` | Floating-point arithmetic and conversion (single to double) |
| **Application Binary Interface (ABI)** | register names like `a0`, `sp`, `ra` | How programs reach the registers and the system (covered in Day 2) |
| **Memory allocation and stack pointer** | `addi sp,sp,-16`, `sd ra,8(sp)` | How a function reserves memory on the stack |

> **Memory allocation and stack pointer (what I learned):** the **stack pointer `sp` (x2)** holds the address of the top of the stack. When a function starts it **allocates** its stack frame by moving `sp` down (`addi sp,sp,-16`) and saves what it must preserve, e.g. `sd ra,8(sp)`. Before returning it restores them (`ld ra,8(sp)`) and frees the frame (`addi sp,sp,16`). My own `sum1ton` lab compiled to exactly this pattern (see [Lab 1](#lab-1--session-1-rv-d1sk2--labwork-for-risc-v-software-toolchain)).

## 4. RV_D1SK3_L1_64-bit Number System For Unsigned Numbers

Humans think in **decimal** and the computer works in **binary**, so we need a reliable way to convert between the two in both directions.

The units of data:

```text
8 bits   → byte          (2^8  = 256 patterns)
4 bytes  → word          (32 bits, 2^32 patterns)
8 bytes  → doubleword    (64 bits, 2^64 patterns)
```

**RV64** works with 64-bit doublewords, so a register can hold **2^64** different bit patterns. Read as **unsigned**, that gives:

```text
Range (unsigned 64-bit) : 0  to  2^64 − 1
2^64 − 1                = 18,446,744,073,709,551,615   (≈ 18.4 quintillion)
```

This is the "gazillion" number from the video, and it is exactly what my unsigned lab printed.

**Unsigned overflow:** if you add 1 to the maximum value, the result needs 65 bits. Only 64 are kept, so it **wraps around to 0**. The hardware gives no warning; the program has to account for it.

The video ended on a hook: *what about the sign?*

## 5. RV_D1SK3_L2_64-bit Number System For Signed Numbers

To store negative numbers the **MSB becomes the sign bit**: MSB `0` means positive, MSB `1` means negative. Negative numbers are stored in **2's complement**:

```text
To get −N :  write N in binary  →  invert every bit  →  add 1
Example (8-bit view, −5):
   5   = 0000 0101
  ~5   = 1111 1010
  +1   = 1111 1011   ← this is −5
Back to magnitude: invert again (0000 0100) and add 1 → 0000 0101 = 5
```

With one bit spent on the sign, the 64-bit signed range is:

```text
Range (signed 64-bit) : −2^63  to  +(2^63 − 1)
                      = −9,223,372,036,854,775,808  to  9,223,372,036,854,775,807
```

<p align="center">
  <img src="images/theory/04_number_system_summary.jpg" width="750" alt="Byte/word/doubleword, unsigned and signed ranges"/>
</p>

The video closed with the point that all of these operations on integers belong to the **RV64I** base integer instructions.

---

# Part B – Labs

**Environment:** GitHub Codespace built from the `vsd-riscv2` workspace (`/workspaces/vsd-riscv2/samples`), RISC-V GNU toolchain (`riscv64-unknown-elf-gcc`, *SiFive GCC 8.3.0-2019.08.0* per the `.ident` line in the generated assembly), **Spike** ISA simulator with the **proxy kernel (`pk`)**.

The lab screenshots below are cropped to the terminal so they are readable. The unedited full-window captures are in [`evidence/`](./evidence/).

## Lab 1 – Session 1: RV-D1SK2 – Labwork for RISC-V software toolchain

### RV_D1SK2_L1_C Program To Compute Sum From 1 to N

Wrote [`src/sum1ton.c`](./src/sum1ton.c) in `vi`. It is a plain loop adding 1 to `n = 100`:

<p align="center">
  <img src="images/lab/01_sum1ton_c_source.png" width="650" alt="sum1ton.c in vi"/>
</p>

### RV_D1SK2_L2_RISCV GCC compile And Disassemble

First I ran it natively to get the reference answer, then compiled it for RISC-V and generated the assembly at `-O1`:

```bash
cd samples/
vi sum1ton.c
./a.out                                                        # native reference → Sum from 1 to 100 is 5050
riscv64-unknown-elf-gcc -o sum1ton sum1ton.c                   # RISC-V build
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -S -o sum1ton.s sum1ton.c
cat sum1ton.s
```

| Flag | Meaning |
|---|---|
| `-O1` / `-Ofast` | optimisation level |
| `-mabi=lp64` | ABI: `long` and pointers are 64-bit |
| `-march=rv64i` | target only the RV64I base integer ISA |
| `-S` | stop after compiling and emit assembly (`.s`) |

<p align="center">
  <img src="images/lab/02_native_run_and_O1_assembly.png" width="750" alt="Native run, RISC-V compile and -O1 assembly"/>
</p>

Then I ran the RISC-V binary on Spike and regenerated the assembly at **`-Ofast`** to compare:

```bash
spike pk sum1ton                                               # → bbl loader / Sum from 1 to 100 is 5050
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -S -o sum1ton.s sum1ton.c
cat sum1ton.s
```

<p align="center">
  <img src="images/lab/03_spike_run_and_Ofast_compile.png" width="750" alt="Spike run of sum1ton and -Ofast compile"/>
</p>
<p align="center">
  <img src="images/lab/04_Ofast_main_assembly.png" width="750" alt="-Ofast main assembly"/>
</p>

**What I observed in `main` (taken from the two listings):**

| | `-O1` | `-Ofast` |
|---|---|---|
| Instructions in `main` | **15** | **12** |
| Loop | a leftover count-down loop: `li a5,100` → `.L2: addiw a5,a5,-1 / bne a5,zero,.L2` | **no loop at all** |
| How 5050 is produced | `li a2,4096` + `addi a2,a2,954` | same: `li a2,4096` + `addi a2,a2,954` |
| Section | `.text` | `.text.startup` |

- The compiler worked out the sum at **compile time**. 4096 + 954 = **5050**, so the processor never actually adds 1…100. At `-O1` an empty count-down loop is still left behind; `-Ofast` removes it.
- 5050 is built in two steps because an I-type immediate is only **12 bits signed (−2048 … 2047)**. The constant is too big for one `addi`, so it is split.
- `li`, `call` and `jr` here are **pseudo instructions** (from the Part 1 table) that the assembler expands into real RV64I instructions.
- Both listings open with `addi sp,sp,-16 / sd ra,8(sp)` and end with `ld ra,8(sp) / addi sp,sp,16`. That is the **stack-frame allocation** from Part A §3 in a real program.

### RV_D1SK2_L3_Spike Simulation And Debug

Compiled to an object and ran it again, then used Spike's **debug mode** to run up to a chosen program counter and inspect registers:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
spike pk sum1ton.o
spike -d pk sum1ton.o
(spike) until pc 0 100b8      # run core 0 until PC = 0x100b8
(spike)                       # Enter = single-step
(spike) reg 0 sp              # read the stack pointer of core 0
(spike) q
```

<p align="center">
  <img src="images/lab/05_spike_debug_stack_pointer.png" width="750" alt="Spike debug: until pc, single step, reg 0 sp"/>
</p>

Observed in the session:

```text
core   0: 0x00000000000100b8 (0xff010113) addi    sp, sp, -16
core   0: 0x00000000000100bc (0x3ba60613) addi    a2, a2, 954
(spike) reg 0 sp
0x000000007f7e9b50
```

- At `0x100b8` the next instruction is `addi sp, sp, -16`, the stack-frame allocation. The `sp` value read there (`0x7f7e9b50`) is the stack pointer **before** the frame is allocated. Executing that instruction moves it down by 16 bytes (0x10).
- Each instruction shows its **32-bit encoding** in brackets (`0xff010113`). This is the binary the assembler actually produced.
- Single-stepping landed on `addi a2, a2, 954`, the second half of building 5050 that I had already seen in the assembly listing.

## Lab 2 – Session 2: RV_D1SK3_L3_Lab For Signed And Unsigned Numbers

Wrote two programs that print the largest and smallest values of 64-bit types, compiled them for RV64I and ran them on Spike.

<p align="center">
  <img src="images/lab/06_unsignedHighest_c.png" width="700" alt="unsignedHighest.c"/>
</p>
<p align="center">
  <img src="images/lab/07_signedHighest_c.png" width="700" alt="signedHighest.c"/>
</p>

```bash
vi unsignedHighest.c
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
spike pk unsignedHighest.o

vi signedHighest.c
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c
spike pk signedHighest.o
ls
```

<p align="center">
  <img src="images/lab/08_signed_unsigned_outputs.png" width="750" alt="Spike outputs for unsigned and signed programs"/>
</p>

**Observed output:**

```text
highest number represented by unsigned long long int is 18446744073709551615
highest number represented by long long int is 2147483647
lowest number represented by long long int is -2147483648
```

**Analysis:**

- **Unsigned:** `18446744073709551615` = **2^64 − 1**, exactly the theoretical maximum from Part A §4.
- **Signed:** the printed values are **2^31 − 1** and **−2^31**, the **32-bit** limits, not the 64-bit range of ±2^63. The cause is the `(int)` cast in the program as given in the lecture: `pow(2,63)` is converted to a 32-bit `int` **before** it is stored in the `long long`. On this toolchain the conversion saturates at the 32-bit limits, so only the 32-bit range comes through. I kept the code exactly as it was taught. Removing the cast (or using `long long` / `LLONG_MAX`) should print the true signed range, −9,223,372,036,854,775,808 to 9,223,372,036,854,775,807. I have **not** run that modified version, so it is not claimed as a result here.

---

## Key takeaways

- The ISA is the contract between software and hardware. Everything above it (C, compiler) and below it (RTL, netlist, layout) is built to meet that contract.
- The compiler is much more than a translator. At `-Ofast` it removed the whole loop and turned the program into a constant.
- Spike let me check the program **at instruction level**: PC, encoding and register values, not just the final printed line.
- The number ranges are not just theory. The unsigned lab printed exactly 2^64 − 1, and the signed lab showed how one type cast silently shrinks the range.

## Folder layout

```text
Day_1_RISC-V_ISA_and_GNU_Toolchain/
├── README.md
├── src/                 # programs used in the labs (transcribed from my terminal screenshots)
│   ├── sum1ton.c
│   ├── unsignedHighest.c
│   └── signedHighest.c
├── images/
│   ├── theory/          # lecture slides referenced in Part A
│   └── lab/             # terminal crops used in Part B
└── evidence/            # unedited full-window lab screenshots (timestamped)
```

[← Back to repository overview](../README.md) · [Day 2 →](../Day_2_ABI_and_Basic_Verification_Flow/README.md)
