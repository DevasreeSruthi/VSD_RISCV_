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

<img width="940" height="420" alt="image" src="https://github.com/user-attachments/assets/ae039b5f-9d9c-44be-9297-8728161fefd6" />
