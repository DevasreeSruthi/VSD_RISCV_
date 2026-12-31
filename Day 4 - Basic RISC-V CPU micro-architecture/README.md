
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
<img width="882" height="430" alt="image" src="https://github.com/user-attachments/assets/5af446cc-0ccb-4799-b771-3aefee20f3d5" />

<img width="1917" height="832" alt="image" src="https://github.com/user-attachments/assets/029f9e49-0fcb-4224-a6f0-6f0d5b64dd3f" />


### Lab: Testbench
* Adds an architectural pass condition checking whether `cpu/xreg[10] == 45` (`1 + 2 + ... + 9`), triggering Makerchip's simulation pass message.

<img width="905" height="280" alt="image" src="https://github.com/user-attachments/assets/f1481440-0618-4de2-b6f5-580bbdbf7471" />
