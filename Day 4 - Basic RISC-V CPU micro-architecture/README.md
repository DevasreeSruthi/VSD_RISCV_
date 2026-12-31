
---

## 1. Introduction

A processor core repeatedly performs a basic instruction-processing sequence:
1. Fetches an instruction from instruction memory.
2. Decodes the instruction.
3. Reads operands from registers.
4. Performs an operation.
5. Accesses data memory when required.
6. Writes a result back to the register file.

Control-flow instructions such as branches and jumps can change the next program-counter value.

The workshop builds these functions incrementally. It begins with the program counter and instruction fetch, adds instruction decoding and register-file access, implements arithmetic and branches, and then introduces pipelining. Because pipelining causes instructions to overlap in time, the workshop adds validity tracking, register-file bypassing, branch handling, load handling, and jump support.

---

## 2. Main Objectives

* Understand the RISC-V instruction-set architecture and RV32I instruction formats.
* Construct the basic datapath blocks: PC, instruction memory, decoder, register file, ALU, and data memory.
* Implement instruction execution and register write-back.
* Support branch and jump control flow.
* Understand pipeline stages, timing alignment, and instruction throughput.
* Identify and handle data and control hazards.
* Verify the processor using a program that sums the integers `1` through `9` and additional load/store tests.

---

## 3. Important Architecture Terms

| Term | Meaning |
| :--- | :--- |
| **ISA** | Instruction Set Architecture; the software-visible instruction rules a processor implements. |
| **RV32I** | RISC-V 32-bit base integer instruction set. |
| **PC** | Program Counter; holds the address of the instruction being fetched. |
| **IMem** | Instruction memory; stores encoded instructions. |
| **DMem** | Data memory; stores data accessed by load/store instructions. |
| **Decoder** | Interprets instruction fields and produces control signals. |
| **RF** | Register File; stores general-purpose processor registers. |
| **ALU** | Arithmetic Logic Unit; performs arithmetic, logic, shift, and comparison operations. |
| **Immediate** | Constant encoded within an instruction. |
| **Pipeline** | Execution organization in which different instructions occupy different stages concurrently. |
| **Hazard** | A condition that prevents an instruction from proceeding normally in a pipeline. |
| **Bypass / Forwarding** | Routes a recent result directly to a dependent instruction rather than waiting for register-file write-back. |
| **Valid** | Indicates whether a pipeline position contains an instruction allowed to cause architectural side effects. |
| **IPC** | Instructions Per Cycle; a measure of processor throughput. |

---


### Phase 1: Simple RISC-V Subset (Slides 1–25)

####  Building a RISC-V Core

The central objective is practical processor construction—progressing from a small instruction subset to a pipelined design and then toward an almost complete RV32I base-integer implementation.
* **RISC-V:** An open instruction-set architecture (ISA) defining the instructions software can use and the architectural behaviour a compatible processor must provide.
* **Core:** The hardware engine that fetches, decodes, and executes instructions.
* **RV32I:** The 32-bit base integer instruction set of RISC-V.


####  Example RISC-V Block Diagram
Introduces the major hardware blocks and connecting data paths:
* **PC (Program Counter):** Holds the address of the instruction to fetch.
* **`+1` / Increment logic:** Advances the byte-addressed PC by 4 bytes (one 32-bit instruction) for sequential execution.
* **IMem (Instruction Memory):** Supplies the instruction stored at the PC address.
* **Dec (Decoder):** Interprets instruction fields and generates control signals (instruction type, source/destination registers, operation).
* **RF (Register File):** Stores general-purpose registers, supplying operands and receiving results.
* **ALU (Arithmetic Logic Unit):** Performs arithmetic, logical, and comparison operations.
* **DMem (Data Memory):** Used by load and store instructions.
* **Branch-target adder & selection logic:** Calculate and select a new PC when control flow changes.
* **Write-back path:** Selects a value (e.g., ALU result or loaded data) to write to the destination register.

<img width="435" height="257" alt="image" src="https://github.com/user-attachments/assets/5e5a9884-d04f-4d3d-82a4-d0e1df683e0d" />

####  Implementation Plan
Numbers the major tasks and places them in three TL-Verilog/Makerchip timing regions marked **`@0`**, **`@1`**, and **`@2`**.
* **Construction sequence:** Establish PC behaviour $\rightarrow$ connect instruction memory $\rightarrow$ decode fetched instruction $\rightarrow$ read register operands $\rightarrow$ perform ALU operation $\rightarrow$ write result back $\rightarrow$ add branch-target handling (with data memory added later).
* **Engineering principle:** Build incrementally, defining clear inputs/outputs for each block and verifying behaviour before moving on.

<img width="451" height="270" alt="image" src="https://github.com/user-attachments/assets/a64eeeb3-a878-4739-98f9-09f6e699db51" />

#### Lab: RISC-V Shell Code
Directs learners to open the **RISC-V lab starting-point code** in the MYTH Workshop repository, which includes:
* A simple RISC-V assembler (`m4_asm` macros).
* Instruction memory preloaded with a test program summing integers `1` through `9` (expected result: `45` in register `x10`).
* Commented starter code for the register file and memory.
* CPU visualization utilities.

Introduces **Test-Driven Development (TDD)**: define expected signal values and architectural outcomes first, then implement RTL to pass the test.

#### Lab: Next PC
Implements the **next Program Counter** (`$pc[31:0]`):
* Resets `$pc` to `0` when the previous cycle was a reset (`>>1$reset`).
* Increments `$pc` by `4` bytes (one 32-bit instruction) each cycle after reset.
* Postpones branch redirection until a later lab.
* **Verification checkpoint:** Inspect `$pc` in simulation to confirm the sequence `0, 4, 8, 12, ...`.

<img width="541" height="265" alt="image" src="https://github.com/user-attachments/assets/06c2e33c-3d18-4630-9c00-d0ecb94f0ea5" />

####  Lab: Fetch (Part 1)
Adds instruction memory and visualization macros by uncommenting `//m4+imem(@1)` and `//m4+cpu_viz(@4)`, compiling, and inspecting log errors. Instantiating these modules exposes missing interface signals, mismatched names, or timing scope issues that must be wired up next.

#### Lab: Fetch (Part 2)
Connects the instruction-memory interface:
* **Inputs:** `$imem_rd_en` (enabled every cycle after reset) and `$imem_rd_addr` (`$pc[M4_IMEM_INDEX_CNT+1:2]`).
* **Output:** `$imem_rd_data[31:0]`, connected to `$instr[31:0]`.
<img width="191" height="222" alt="image" src="https://github.com/user-attachments/assets/c5934803-7150-49e1-8973-fdf85b2058b6" />



### Decode
* Transition slide highlighting the decoder block.
* Interprets the fetched 32-bit instruction's bit fields (`opcode`, `rd`, `rs1`, `rs2`, `funct3`, `funct7`, and `imm`) to generate control signals for downstream blocks.

<img width="467" height="212" alt="image" src="https://github.com/user-attachments/assets/384e6759-359b-4d37-bad1-c0ac4a13d7bc" />

###  Lab: Instruction Types Decode
* Uses bits `instr[6:2]` to classify the six RV32I instruction formats:
  * **R-type:** Register-to-register operations.
  * **I-type:** Immediate arithmetic, loads, and `JALR`.
  * **S-type:** Store instructions.
  * **B-type:** Conditional branches.
  * **U-type:** Upper-immediate instructions (`LUI`, `AUIPC`).
  * **J-type:** Unconditional jump (`JAL`).
* Uses wildcard comparison (`==?`) and logical OR to generate format flags like `$is_i_instr`.

<img width="540" height="232" alt="image" src="https://github.com/user-attachments/assets/72a1464f-926e-41c2-9459-d010a807de6c" />

###  Lab: Instruction Immediate Decode
* Reconstructs the 32-bit sign-extended immediate `$imm[31:0]` based on instruction format:
  * **I-immediate:** Sign-extends `instr[31]` across upper bits and appends `instr[30:20]`.
  * **S-immediate:** Combines split store-offset fields and sign-extends.
  * **B-immediate:** Reassembles split branch-offset bits with an implicit `0` LSB for alignment and sign-extends.
  * **U-immediate:** Places upper immediate bits in `[31:12]` with lower zeros.
  * **J-immediate:** Reassembles split jump-offset bits with an implicit `0` LSB and sign-extends.

<img width="516" height="240" alt="image" src="https://github.com/user-attachments/assets/2a6ae2be-8523-4fac-8306-3152ed623c8e" />

### Lab: Instruction Decode
* Extracts the remaining instruction fields:
  * `$funct7` (`instr[31:25]`) and `$funct3` (`instr[14:12]`): Operation qualifiers.
  * `$rs1` (`instr[19:15]`) and `$rs2` (`instr[24:20]`): 5-bit source register indices.
  * `$rd` (`instr[11:7]`): 5-bit destination register index.
  * `$opcode` (`instr[6:0]`): Primary operation category.

<img width="542" height="227" alt="image" src="https://github.com/user-attachments/assets/86733703-4dea-4c38-8804-a1164da69b74" />

### Lab: RISC-V Instruction Field Decode
* Introduces conditional assignment using TL-Verilog when conditions (`?$rs2_valid`).
* Example: `$rs2_valid` is asserted only for R-, S-, and B-type instructions so that immediate bits in other formats are not misinterpreted as a source-register index.
* Similar validity flags are created for `rs1`, `rd`, and `imm`.

### Lab: Instruction Decode — RV32I Operations
* Combines `{$funct7[5], $funct3, $opcode}` into `$dec_bits[10:0]` to decode individual RV32I operations (excluding `FENCE`, `ECALL`, and `EBREAK`).
* **Initial focus:** branches, `ADD`, and `ADDI`.
* Uses `BOGUS_USE(...)` to suppress unused-signal compiler warnings for declared flags not yet wired into the ALU.

<img width="542" height="270" alt="image" src="https://github.com/user-attachments/assets/53ab904c-853c-4f0d-b9be-8372c79546d0" />

### Register File Read
* Highlights the register-file read stage, which uses decoded source register indices (`$rs1`, `$rs2`) to fetch two 32-bit operands for the ALU.

### Lab: Register File Read
* Instantiates the register file via `m4+rf(@1, @1)` and wires the two read ports:
  * Read enables driven by `$rs1_valid` and `$rs2_valid`.
  * Read indices driven by `$rs1` and `$rs2`.
* **Simulation note:** After reset, the workshop RF model initializes each register `xN` to its own index `N` (`x5 = 5`, etc.) as a visual debugging aid.

###  Lab: Register File Read (Part 2)
* Connects the register-file read outputs to `$src1_value[31:0]` and `$src2_value[31:0]`, supplying actual operand values to the ALU.

### Lab: ALU
* Implements initial arithmetic operations in the ALU:
  * **ADD:** `$src1_value + $src2_value`
  * **ADDI:** `$src1_value + $imm`
<img width="472" height="250" alt="image" src="https://github.com/user-attachments/assets/85b3135f-ec2a-4c55-8269-09b5435d0fc9" />


###  Register File Write
* Highlights the register-file write-back stage, requiring a write enable, destination index (`$rd`), and write data (`$result`).

###  Lab: Register File Write
* Enables writing `$result` to `$rd` when `$rd_valid` is asserted for a valid instruction.
* **Architectural `x0` rule:** Register `x0` is hardwired to zero in RISC-V; write enable must be gated off whenever `$rd == 5'b0`.
* **Workflow note:** Save work locally outside Makerchip.
<img width="527" height="267" alt="image" src="https://github.com/user-attachments/assets/1b2f58ab-1f65-420a-b74b-9290cebc05bb" />


### Arrays — What's Inside?
* Explains the internal structure of a 1-read/1-write storage array: indexed storage entries, write-address comparators with write enables, and read-address selection muxes.
* *Note: The generic slide diagram uses 6-bit indices, whereas RV32I uses 5-bit register indices.*

  <img width="472" height="282" alt="image" src="https://github.com/user-attachments/assets/540ba61b-63ba-44a5-bf97-c794005f7f84" />


### Register File — Detailed
* Expands the CPU register file block to show its two read ports, one write port, and `>>1$value` timing boundary alignment in TL-Verilog.

<img width="511" height="235" alt="image" src="https://github.com/user-attachments/assets/f4fcce15-cbdc-4114-b17e-1181e1904070" />

###  Lab: Branches — Determine Whether Taken
* Computes the 1-bit `$taken_br` flag for all six RV32I conditional branch instructions:
  * **BEQ / BNE:** Equal / not equal (`==`, `!=`).
  * **BLT / BGE:** Signed less-than / greater-than-or-equal (accounting for sign bits).
  * **BLTU / BGEU:** Unsigned less-than / greater-than-or-equal (`<`, `>=`).

### Lab: Branches — Branch Target and PC Redirect
* Completes basic branch execution:
  * Computes `$br_tgt_pc = $pc + $imm`.
  * Updates the PC mux to select `>>1$br_tgt_pc` when `>>1$taken_br` is asserted.
  * **Milestone:** The sum `1..9` loop program now executes completely and computes `45`.

### Lab: Testbench
* Adds an architectural pass condition checking whether `cpu/xreg[10] == 45` (`1 + 2 + ... + 9`), triggering Makerchip's simulation pass message.

---

## Pipelined RISC-V Subset 

###  Pipelining Your RISC-V
* Introduces dividing execution into overlapping stages (PC, Fetch/Decode, Register Read, ALU Execute, Write-back) and using `>>1` alignment operators to keep signals synchronized with their instructions.

###  Waterfall Logic Diagram
* Visualizes two overlapping views of the pipeline across timing regions `@0`, `@1`, and `@2`, demonstrating how signals travel through stages over clock cycles.

<img width="555" height="255" alt="image" src="https://github.com/user-attachments/assets/c10f57f2-bebd-40c0-a7f3-4fec5569264a" />

### Pipelining Your RISC-V — Stage Alignment
* Emphasizes temporal alignment: control signals and destination register indices (`$rd`) must be delayed by the exact number of cycles as their corresponding data so results are written to the right destination.

### Pipelining Your RISC-V — Five Timing Positions
* Expands the pipeline view across five timing positions (`@0` through `@4`), illustrating multiple instructions in flight simultaneously and setting the stage for hazard analysis.

### Waterfall Logic Diagram — Overlapping Instructions
* Uses `!` hazard markers to highlight conflicts where an instruction reads a register before an earlier in-flight instruction has written its result.
###  Pipelining Your RISC-V — Hazard Markers
Identifies two critical hazard points with red exclamation marks:
1. Data hazards: ALU results not yet committed to the register file when a subsequent instruction reads operands.
2. Control hazards: Sequential instructions fetched after a taken branch that must be invalidated.

### RISC-V Waterfall Diagram & Hazards — Basic Loop
Maps a 3-instruction loop (`add a4,a3,a4`, `addi a3,a3,1`, `blt a3,a2,loop`) across stages P (PC), D (Decode), R (Reg Read), E (Execute), and W (Write-back), highlighting register dependencies on `a3` and `a4`.

### RISC-V Waterfall Diagram & Hazards — Dependency Timing
Details the timing conflicts in the loop:
* Data dependency: `blt` requires the updated `a3` produced by `addi`.
* Control dependency: A taken `blt` redirects the PC to `loop`, requiring wrong-path instructions in the pipeline shadow to be invalidated.

### Waterfall Logic Diagram — Three-Cycle Pipeline View
Illustrates a 3-cycle pipeline spacing (`>>3` delays) and introduces the need for an explicit `$valid` flag to prevent empty or flushed slots from modifying architectural state.

### Lab: 3-Cycle `$valid`
Defines `$start` (one-cycle pulse immediately following reset deassertion) and `$valid` (asserted on `$start` and repeating every three cycles via `>>3$valid` during initial pipeline bring-up).

###  Lab: 3-Cycle RISC-V — Validity and Branch Control
Gates architectural side effects with `$valid`:
1. Disable register-file writes when `!$valid`.
2. Disable PC redirects for invalid branches.
3. Define `$valid_taken_br = $valid && $taken_br` for the PC mux.
4. Update inter-instruction alignments to `>>3`.

### Lab: 3-Cycle RISC-V — Partitioning Stages
Partitions RTL logic into explicit stage scopes (`@0`–`@4`), updates register-file instantiation to `m4+rf(@2, @3)`, and aligns cross-stage signals.

### ~1 Instruction Per Cycle (~1 IPC)
Illustrates the throughput goal of executing roughly 1 IPC once the pipeline is filled, while noting that unresolved data and control hazards still require bypassing and branch squashing.

### Register File Bypass
Introduces data forwarding (bypassing): routing an ALU `$result` directly to a dependent consumer instruction's `$src1_value` or `$src2_value` mux before register write-back completes.

### Lab: Register File Bypass
Implements bypass muxes on `$src1_value` and `$src2_value`:
* Checks if the previous instruction (`>>1`) wrote a valid non-zero destination register (`>>1$rf_wr_en && (>>1$rf_wr_index == $rsX)`).
* Selects `>>1$result` on a match; otherwise falls back to the register-file read output.

### Branches — Pipeline Illustration
Shows that when a branch resolves as taken, two younger instructions have already entered the pipeline along the sequential path and must be squashed.

### Branches — Validity After a Branch
Transitions to full 1-IPC instruction fetching:
1. Increments PC every cycle instead of every 3 cycles.
2. Defines `@3$valid` so an instruction is valid only if neither of the two preceding instructions was a valid taken branch (`!(>>1$valid_taken_br || >>2$valid_taken_br)`).
3. Retains the `>>3$br_tgt_pc` redirect.


### Lab: Complete Instruction Decode
Expands `$dec_bits` comparisons to decode the remaining RV32I base instructions (except loads, grouped under a single opcode-based `$is_load` flag). Retains `BOGUS_USE` for flags awaiting ALU implementation.

### Lab: Complete Instruction Decode — Continued
Continuation slide reinforcing the complete RV32I decode table and opcode-only `$is_load` classification before implementing full ALU execution.

### Lab: Complete ALU
Implements full RV32I ALU operations:
* Arithmetic: ADD, SUB, ADDI.
* Bitwise Logic: AND, OR, XOR, ANDI, ORI, XORI.
* Shifts: Logical (SLL, SRL, SLLI, SRLI) and arithmetic (SRA, SRAI), using 5-bit shift amounts.
* Comparisons: Signed (SLT, SLTI) and unsigned (SLTU, SLTIU).
* Upper Immediates & Links: LUI, AUIPC, JAL, and JALR link-address computation.

###  Loads/Stores
Introduces data memory operations:
* Loads (LW, LH, LB, LHU, LBU): Read memory at `rs1 + imm` and write to `rd`.
* Stores (SW, SH, SB): Write `rs2` data to memory at `rs1 + imm`.
* <img width="526" height="262" alt="image" src="https://github.com/user-attachments/assets/18dcbc6b-a8c8-4ada-b137-5549890ca707" />


### Loads — Timing and Load-Use Dependency
Shows that load data arrives from DMem later than an ALU result, creating a load-use hazard if a dependent instruction immediately follows the load.

### Loads — Pipeline Diagram
Illustrates DMem placement in the pipeline and distinguishes the effective address (`rs1 + imm`) from the returned memory read data (`$ld_data`).

###  Lab: Redirect Loads
Handles load-use hazards using the workshop's replay/redirect mechanism:
1. Invalidates the two instructions in the load's shadow (`$valid_load = $valid && $is_load`).
2. Redirects the PC to `>>3$inc_pc` to refetch the invalidated instructions once load data is ready.

### Lab: Load Data
Wires load/store address generation and delayed load write-back:
1. Computes effective address `rs1 + imm` in the ALU for `$is_load || $is_s_instr`.
2. Muxes `>>2$ld_data` into the register-file write-data port and `>>2$rd` into the write-index port two cycles after a valid load.

###  Lab: Load Data — Data Memory Interface
Instantiates the 16-entry × 32-bit workshop data memory (`m4+dmem(@4)`) and connects:
* `$dmem_addr[3:0] = $result[5:2]` (word-aligned index).
* `$dmem_wr_en = $valid && $is_s_instr` and `$dmem_wr_data = $src2_value`.
* `$dmem_rd_en = $is_load` and output `$dmem_rd_data` to `$ld_data`.

### Lab: Load/Store in Program
Extends the sum 1..9 assembly test program to store the result (`x10`) to byte address 16 and load it into `x17`:
* `m4_asm(SW, r0, r10, 10000)`
* `m4_asm(LW, r17, r0, 10000)`
* Updates the testbench pass check to verify `cpu/xreg[17] == 45`.

### Jumps
Introduces unconditional control-flow instructions:
* JAL (Jump and Link): Jumps to `PC + IMM` (`$br_tgt_pc`) and writes the return address to `rd`.
* JALR (Jump and Link Register): Jumps to `SRC1 + IMM` and writes the return address to `rd`.
  <img width="515" height="257" alt="image" src="https://github.com/user-attachments/assets/3a7f15b6-db5d-40e5-a69d-2cde60d256c3" />


### Lab: Jumps
Implements jump control and target selection:
1. Defines `$is_jump = $is_jal || $is_jalr` and squashes instructions in the jump's shadow just like taken branches.
2. Computes `$jalr_tgt_pc = $src1_value + $imm`.
3. Updates the PC mux to select `>>3$br_tgt_pc` for JAL and `>>3$jalr_tgt_pc` for JALR

<img width="1917" height="856" alt="image" src="https://github.com/user-attachments/assets/91be5e0f-0a8f-4107-abae-b1c44b72d027" />
