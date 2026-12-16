# RV Day 2 – Introduction to ABI and Basic Verification Flow

Day 2 continues from Day 1. Now that we know the RV64I integer operations, the question is how a program actually *reaches* the processor's registers. That is the job of the **Application Binary Interface (ABI)**. From there the day moves into memory and endianness, the `ld` / `add` / `sd` instructions and their encoding, and the 32 registers with their ABI names. The labs then put this into practice. First I called a hand-written assembly function from C on Spike. Then I ran the same program on a real RISC-V CPU written in Verilog (**PicoRV32**), simulated with Icarus Verilog.

| Sub-module | Videos |
|---|---|
| **RV-D2SK1** – Application Binary interface (ABI) | RV_D2SK1_L1_Introduction To Application Binary Interface · RV_D2SK1_L2_Memory Allocation For Double Words · RV_D2SK1_L3_Load, Add And Store Instructions With Example · RV_D2SK1_L4_Concluding 32-registers And Their Respective ABI Names |
| **RV-D2SK2** – Lab work using ABI function calls | RV_D2SK2_L1_Study New Algorithm For Sum 1 to N Using ASM · RV_D2SK2_L2_Review ASM Function Call · RV_D2SK2_L3_Simulate New C Program With Function Call |
| **RV-D2SK3** – Basic verification flow using iverilog | RV_D2SK3_L1_Lab To Run C-Program |

**Contents:** [Part A – Theory](#part-a--theory) · [Part B – Labs](#part-b--labs) · [Key takeaways](#key-takeaways) · [Folder layout](#folder-layout)

---

# Part A – Theory

## 1. RV_D2SK1_L1_Introduction To Application Binary Interface

### What is an interface?

Sir began with a simple analogy. An **interface** is what a machine shows to its user: its **appearance and functionality**, not the details of how it is built. Someone using a laptop does not need to know whether the inside is a high-performance or a low-power implementation. They only use what the interface offers.

<p align="center">
  <img src="images/theory/01_what_is_an_interface.jpg" width="600" alt="Interface: appearance and functionality, not implementation details"/>
</p>

### Where the ABI sits

For an application to run on hardware it passes through these levels, with an interface between each pair:

```text
Application program  ──API──▶  Standard libraries  ──ABI (system call)──▶  Operating system  ──ISA──▶  Machine level (RISC-V / ARM / x86)  ──RTL──▶  Hardware
```

| Level | Examples | Interface to the next level |
|---|---|---|
| Application program | e.g. an email client | **API** (Application Programming Interface): `stdio.h` for C, `std::array` for C++, `java.text` for Java (JCL) |
| Standard libraries | C / C++ / Java libraries | **ABI**, reached through **system calls** |
| Operating system | Windows, Linux, macOS | **ISA**: user ISA + system ISA |
| Machine / instruction level | RISC-V, ARM, x86 instructions | **RTL** |
| Hardware | the core's layout | — |

<p align="center">
  <img src="images/theory/02_abi_layers_and_system_call.jpg" width="750" alt="API, ABI, ISA, RTL layers between application and hardware"/>
</p>

> **ABI (Application Binary Interface):** the interface through which an application program, already compiled to binary, reaches the hardware resources (mainly the **registers**). It does this either directly through the **user ISA**, or through the operating system using **system calls**, which is why it is also described as the **system call interface**.
> - **From the processor's view:** the ABI fixes which registers carry function arguments and return values, which must be saved across calls and how the stack is used. Any compiled binary that follows these rules will run correctly.
> - **From the user's/programmer's view:** the ABI is the set of named registers (`a0`, `sp`, `ra`, …) and the calling convention a program uses to talk to the system, without knowing how the core is built.

Sir then asked: **why do both RV64 and RV32 have 32 registers?**

> **My answer:** the register count is set by the **instruction encoding**, not by the data width. In every RV instruction format the register fields `rs1`, `rs2` and `rd` are **5 bits** wide (see §3), and 2^5 = **32**. XLEN only changes how wide each register is (32 bits in RV32, 64 bits in RV64). The number of registers that can be addressed stays the same.

## 2. RV_D2SK1_L2_Memory Allocation For Double Words

A 64-bit register (XLEN = 64 for RV64, bit `XLEN−1 … 0`) can get its data in two ways:

1. **Directly**: a value is written into the register (e.g. by an immediate or arithmetic instruction).
2. **From memory**: the doubleword is stored in memory as **8 bytes at consecutive addresses** and **loaded** into the register.

Memory is **byte-addressed**, so a 64-bit doubleword occupies 8 byte locations.

<p align="center">
  <img src="images/theory/03_little_endian_memory.jpg" width="750" alt="64-bit value split into 8 bytes in little-endian memory"/>
</p>

> **Little-endian:** the **least significant byte** is stored at the **lowest address**. **RISC-V is little-endian.**
> **Big-endian:** the reverse. The **most significant byte** is stored at the **lowest address**.

Addressing follows from this. In the slide's example the LSB byte `10111111` sits at `m[0]` and the MSB byte `01110010` at `m[7]`. Each doubleword is 8 bytes, so consecutive doublewords start at:

```text
1st doubleword → m[0]     2nd doubleword → m[8]     3rd doubleword → m[16]   …  (base + 8·n)
```

<p align="center">
  <img src="images/theory/04_doubleword_byte_addressing.jpg" width="750" alt="Byte addresses m[0]..m[8] and doubleword addressing"/>
</p>

## 3. RV_D2SK1_L3_Load, Add And Store Instructions With Example

The main point: **we have very few registers (32) and a lot of memory**, so data is constantly **loaded** from memory into registers, worked on, and **stored** back. The example works on register **x8**:

```asm
ld  x8, 16(x23)     # load doubleword:  x8 ← mem[x23 + 16]
add x8, x24, x8     # x8 ← x24 + x8
sd  x8, 8(x23)      # store doubleword: mem[x23 + 8] ← x8
```

With `x23 = 0`, this loads the doubleword at byte address **16**, adds `x24` to it, and stores the result back at address **8**.

- **`ld` (load doubleword):** `rd` = destination register (`x8`), `rs1` = base/source register (`x23`), `imm` = offset (`16`).
- **`sd` (store doubleword):** `rs2` = **data register** (`x8`, the value being stored), `rs1` = **source/base register** (`x23`), `imm` = **offset** (`8`).

<p align="center">
  <img src="images/theory/05_ld_add_sd_and_instruction_formats.jpg" width="750" alt="ld/add/sd example and I, R, S instruction formats"/>
</p>
<p align="center">
  <img src="images/theory/06_store_back_to_memory.jpg" width="750" alt="Storing x8 back to memory"/>
</p>

Every instruction is 32 bits. The **opcode** together with the **function fields** (`funct3`, `funct7`) tells the core *which* operation to perform. `rs1` / `rs2` are source register numbers and `rd` is the destination register number. The RV64I core has three primary instruction types (there are more, but these are the main ones):

| Type | Operates on | Example | Fields (bit 31 → 0) |
|---|---|---|---|
| **I-type** | **Immediate** data | `ld`, `addi` | `imm[11:0]` · `rs1` · `funct3` · `rd` · `opcode` |
| **R-type** | **Registers** only | `add` | `funct7` · `rs2` · `rs1` · `funct3` · `rd` · `opcode` |
| **S-type** | **Store** to memory | `sd` | `imm[11:5]` · `rs2` · `rs1` · `funct3` · `imm[4:0]` · `opcode` |

The S-type has no `rd` because a store writes to memory, not to a register. Its immediate is split around `rs2` so that `rs1` and `rs2` stay at the same bit positions in every format.

## 4. RV_D2SK1_L4_Concluding 32-registers And Their Respective ABI Names

The 32 registers `x0–x31` also have **ABI names**. These are the names a programmer (and the compiler's calling convention) uses:

| Register | ABI name | Usage | Saver |
|---|---|---|---|
| x0 | `zero` | Hard-wired zero | – |
| x1 | `ra` | Return address | Caller |
| x2 | `sp` | Stack pointer | Callee |
| x3 | `gp` | Global pointer | – |
| x4 | `tp` | Thread pointer | – |
| x5–x7 | `t0–t2` | Temporaries | Caller |
| x8 | `s0/fp` | Saved register / frame pointer | Callee |
| x9 | `s1` | Saved register | Callee |
| x10–x11 | `a0–a1` | Function arguments / return values | Caller |
| x12–x17 | `a2–a7` | Function arguments | Caller |
| x18–x27 | `s2–s11` | Saved registers | Callee |
| x28–x31 | `t3–t6` | Temporaries | Caller |

<p align="center">
  <img src="images/theory/07_abi_register_names.jpg" width="750" alt="ABI register names table"/>
</p>

> Note: the lecture slide marks `t3–t6` as *Callee*. The RISC-V calling convention lists all `t` registers as **caller-saved**, so I have written them as Caller in the table above.

This table is what the labs below rely on. The C caller passes arguments in `a0`, `a1`, the assembly function uses the free `a2–a4` as working registers, and the result comes back in `a0`.

---

# Part B – Labs

**Environment:** same GitHub Codespace as Day 1 (`/workspaces/vsd-riscv2`), RISC-V GNU toolchain, Spike + `pk` for Session 3. For Session 4: the `riscv_workshop_collaterals` repository (PicoRV32 Verilog CPU, testbench, linker scripts, `rv32im.sh`) and Icarus Verilog.

Lab screenshots are cropped to the terminal. The unedited full-window captures are in [`evidence/`](./evidence/).

## Lab 3 – Session 3: RV-D2SK2 – Lab work using ABI function calls

### RV_D2SK2_L1_Study New Algorithm For Sum 1 to N Using ASM

Instead of letting C do the loop, `main` calls an **assembly function** `load(x, y)` that computes the sum and returns it, following the ABI:

```text
main (C)                                   load (ASM)
  a0 ← 0x0       (start value)    ──▶      a4 = a0          sum   = 0
  a1 ← count+1   (limit = 10)              a2 = a0 + a1     limit = 10
                                           a3 = a0          i     = 0
                                     loop: a4 = a3 + a4     sum  += i
                                           a3 = a3 + 1      i++
                                           if a3 < a2 → loop
  result ← a0                     ◀──      a0 = a4  ; ret   return sum
```

### RV_D2SK2_L2_Review ASM Function Call

[`src/spike_samples/1to9_custom.c`](./src/spike_samples/1to9_custom.c) declares `extern int load(int x, int y);` and calls `load(0x0, count+1)` with `count = 9`:

<p align="center">
  <img src="images/lab/01_1to9_custom_c.png" width="700" alt="1to9_custom.c"/>
</p>

[`src/spike_samples/load.s`](./src/spike_samples/load.s) is the function. `.global load` and `.type load, @function` make it visible to the linker as a function that C can call:

<p align="center">
  <img src="images/lab/02_load_s_asm_function.png" width="700" alt="load.s assembly function"/>
</p>

| Register (ABI) | Role in `load` |
|---|---|
| `a0` | 1st argument (start = 0) → also the **return value** |
| `a1` | 2nd argument (count + 1 = 10) |
| `a2` | loop limit |
| `a3` | loop counter `i` |
| `a4` | running sum |

### RV_D2SK2_L3_Simulate New C Program With Function Call

Compiled the C file and the assembly file **together** into one RV64I executable and ran it on Spike:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.s
spike pk 1to9_custom.o
riscv64-unknown-elf-objdump -d 1to9_custom.o
```

<p align="center">
  <img src="images/lab/03_compile_and_spike_sum_1_to_9.png" width="750" alt="Compile and Spike run: Sum of number from 1 to 9 is 45"/>
</p>

**Observed output:**

```text
bbl loader
Sum of number from 1 to 9 is 45
```

45 = 1 + 2 + … + 9 ✔. The loop runs while `a3 < 10`, so `i` takes the values 0…9 and the 0 adds nothing.

The full disassembly (`objdump -d`) runs long because the executable also contains the C runtime and library routines that `printf` needs. The tail of the listing shows `libgcc` helpers such as `__moddi3`, `__divdi3` and `__clzdi2`:

<p align="center">
  <img src="images/lab/04_objdump_disassembly_tail.png" width="750" alt="objdump tail showing libgcc helper routines"/>
</p>

> **Debugging note:** my first attempt at `load.s` printed `Sum of number from 1 to 9 is 1`. That version did not set up the counter `a3` and the limit `a2` the way the lecture's algorithm does. Rewriting the function exactly as in the lecture (the version in `src/`) gave 45. It showed me how strictly the result depends on initialising registers correctly in assembly. Nothing does it for you the way C does.

## Lab 4 – Session 4: RV-D2SK3 – Basic verification flow using iverilog

### RV_D2SK3_L1_Lab To Run C-Program

Up to here the program ran on **Spike**, an ISA simulator. This lab runs the same C + ASM program on a **RISC-V CPU written in Verilog** (PicoRV32). The C program is converted to a **hex file** that is loaded into the testbench's memory. The CPU executes it, and its output is printed through the testbench.

<p align="center">
  <img src="images/theory/08_lab_c_program_on_riscv_cpu.jpg" width="550" alt="Lab to run C-program on RISC-V CPU: memory with hex file, CPU in Verilog, display"/>
</p>

```bash
cd /workspaces/vsd-riscv2
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
cd riscv_workshop_collaterals/labs
vi 1to9_custom.c          # count changed to 2 for this run
vi load.S
ls -ltr
chmod +x rv32im.sh
./rv32im.sh
ls -ltr
```

The C file and the assembly function ([`src/picorv32_labs/`](./src/picorv32_labs/)):

<p align="center">
  <img src="images/lab/05_picorv32_1to9_custom_c.png" width="700" alt="1to9_custom.c for the PicoRV32 lab, count = 2"/>
</p>
<p align="center">
  <img src="images/lab/06_load_S_commented.png" width="750" alt="load.S with comments"/>
</p>

> The comment on the second line of `load.S` ("store count of 10 in register a2") comes from the lecture's `count = 9` version. In my run `count = 2`, so `a1` = 3. The code is unchanged and the comment is kept as given.

Cloning the collaterals, checking the lab files and running the flow:

<p align="center">
  <img src="images/lab/07_clone_and_rv32im_run.png" width="750" alt="Clone collaterals, ls -ltr, chmod and ./rv32im.sh output"/>
</p>

**Observed output:**

```text
Sum of number from 1 to 2 is 3
TRAP
```

3 = 1 + 2 ✔. The **same algorithm** gave the correct result on a Verilog CPU model as it did on Spike. `TRAP` is printed by the testbench when PicoRV32 raises its trap at the end of the firmware. It marks the end of the program, not an error.

Files present after the run:

<p align="center">
  <img src="images/lab/08_generated_firmware_files.png" width="750" alt="Generated files: .o, firmware.elf, firmware.hex, firmware32.hex, testbench.vvp"/>
</p>

| Before the run (provided / written) | Generated by `rv32im.sh` |
|---|---|
| `picorv32.v`, `testbench.v`, `start.S`, `start.ld`, `riscv.ld`, `syscalls.c`, `hex8tohex32.py`, `hello.c`, `rv32im.sh`, `1to9_custom.c`, `load.S` | `1to9_custom.o`, `load.o`, `syscalls.o`, `start.elf`, `firmware.elf`, `firmware.hex`, `firmware32.hex`, `testbench.vvp` |

Going by the files it produces, `rv32im.sh` runs this flow:

```text
C + ASM + syscalls ──(RV32IM gcc)──▶ .o ──(link, riscv.ld)──▶ firmware.elf ──▶ firmware.hex ──(hex8tohex32.py)──▶ firmware32.hex
                                                                                                                │
                          testbench.v + picorv32.v ──(iverilog)──▶ testbench.vvp ──(vvp)──▶ simulation loads firmware32.hex ──▶ "Sum … is 3", TRAP
```

The target is **RV32IM** this time: PicoRV32 is a 32-bit core with the multiply extension, whereas the Spike labs used RV64I.

---

## Key takeaways

- The **ABI** connects the theory to the labs. Because `a0`/`a1` carry arguments and `a0` carries the return value, a C function and a hand-written assembly function can call each other.
- 32 registers against a large memory is why load/store (`ld`/`sd`) and the I/R/S encodings matter. The 5-bit register fields are also why both RV32 and RV64 have exactly 32 registers.
- Moving from **Spike** (an ISA-level model) to **PicoRV32 in iverilog** (an RTL model of a real CPU) is the first step toward Part 2 of the course, the RTL and synthesis of PicoRV32.

## Folder layout

```text
Day_2_ABI_and_Basic_Verification_Flow/
├── README.md
├── src/                         # programs used in the labs (transcribed from my terminal screenshots)
│   ├── spike_samples/           # Session 3 – Spike, RV64I
│   │   ├── 1to9_custom.c
│   │   └── load.s
│   └── picorv32_labs/           # Session 4 – PicoRV32 + iverilog, RV32IM
│       ├── 1to9_custom.c
│       └── load.S
├── images/
│   ├── theory/                  # lecture slides referenced in Part A
│   └── lab/                     # terminal crops used in Part B
└── evidence/                    # unedited full-window lab screenshots (timestamped)
```

[← Day 1](../Day_1_RISC-V_ISA_and_GNU_Toolchain/README.md) · [Back to repository overview](../README.md)
