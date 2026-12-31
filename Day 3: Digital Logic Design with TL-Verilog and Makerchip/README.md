# Day 3: Digital Logic Design with TL-Verilog and Makerchip
### RISC-V Based MYTH Workshop

---

## Table of Contents
1. [Executive Summary & Learning Objectives](#executive-summary--learning-objectives)
2. [Section 1: Combinational Logic in TL-Verilog Using Makerchip](#section-1-combinational-logic-in-tl-verilog-using-makerchip)
   - [1.1 Introduction to Logic Gates & Adders (Images 1–5)](#11-introduction-to-logic-gates--adders-images-15)
   - [1.2 Multiplexers & Priority Logic (Images 6–7)](#12-multiplexers--priority-logic-images-67)
   - [1.3 Combinational Logic & Calculator Labs (Images 8–11)](#13-combinational-logic--calculator-labs-images-811)
3. [Section 2: Sequential Logic & State Machines](#section-2-sequential-logic--state-machines)
   - [2.1 Clocking, D-Flip-Flops & Feedback Loops (Images 12–16)](#21-clocking-d-flip-flops--feedback-loops-images-1216)
   - [2.2 Sequential Calculator Lab (Images 17–18)](#22-sequential-calculator-lab-images-1718)
4. [Section 3: Pipelined Logic & Timing Abstraction](#section-3-pipelined-logic--timing-abstraction)
   - [3.1 Pipelining Fundamentals & Retiming (Images 19–24)](#31-pipelining-fundamentals--retiming-images-1924)
   - [3.2 Pipeline Syntax & 2-Cycle Calculator Labs (Images 25–29)](#32-pipeline-syntax--2-cycle-calculator-labs-images-2529)
5. [Section 4: Validity & Low-Power Clock Gating](#section-4-validity--low-power-clock-gating)
   - [4.1 Transaction Validity & Dynamic Power Optimization (Images 30–31)](#41-transaction-validity--dynamic-power-optimization-images-3031)
   - [4.2 Validity & Single-Value Memory Labs (Images 32–34)](#42-validity--single-value-memory-labs-images-3234)
6. [Summary Comparison Table](#summary-comparison-table)

---

## Executive Summary & Learning Objectives

Modern microprocessor design relies on **Register-Transfer Level (RTL)** and **Transaction-Level (TL-Verilog)** methodologies to translate high-level behavioral specifications into physical silicon gates and flip-flops. This repository documents the complete progression from foundational boolean algebra to a pipelined, clock-gated arithmetic datapath in the **Makerchip IDE**:

* **Combinational Synthesis:** Translating boolean equations, ripple-carry adders, and multiplexers into zero-latency logic networks.
* **Sequential State Retention:** Using synchronous D-flip-flops, deterministic reset initialization, and TL-Verilog's relative cycle operators (`>>1`, `>>2`) to construct finite state machines.
* **Timing-Abstract Pipelining:** Partitioning long combinational critical paths across clock boundaries (`@1`, `@2`, `@3`) to maximize clock frequency ($f_{\max}$) while eliminating manual RTL staging boilerplate.
* **Transaction Validity (`?$valid`):** Leveraging explicit validity scopes for visual waveform debugging, formal error checking, and automated fine-grained clock gating.

---

## Section 1: Combinational Logic in TL-Verilog Using Makerchip

### 1.1 Introduction to Logic Gates & Adders 


---

#### Fundamental Logic Gates & Truth Tables
- Logic Gates and Truth Tables
* **Digital Hardware Foundations:** Every digital integrated circuit is constructed from CMOS transistor networks implementing seven fundamental boolean primitives, shown here alongside their ANSI/IEEE schematic symbols and exhaustive binary truth tables:
  * **NOT (Inverter):** A single-input gate ($X = \overline{A}$) that outputs the logical complement of its input ($0 \rightarrow 1$, $1 \rightarrow 0$).
  * **AND:** Outputs `1` if and only if **all** inputs are `1` ($X = A \cdot B$). Used hardware-wide for bit-masking and enable control.
  * **OR:** Outputs `1` if **at least one** input is `1` ($X = A + B$). Used for combining flags and merging control signals.
  * **XOR (Exclusive-OR):** Outputs `1` when inputs are **unequal** ($X = A \oplus B$). Functions as a 1-bit modulo-2 adder and forms the basis of binary arithmetic and parity generation.
  * **NAND:** Inverted AND ($X = \overline{A \cdot B}$). Because CMOS logic naturally inverts signals, NAND gates require fewer transistors than AND gates and are functionally complete (universal).
  * **NOR:** Inverted OR ($X = \overline{A + B}$). Also a universal gate; outputs `1` only when all inputs are `0` (commonly used as an all-zeros detector).
  * **XNOR (Exclusive-NOR):** Inverted XOR ($X = \overline{A \oplus B}$). Outputs `1` when inputs are **identical**, making it the core primitive for hardware equality comparators (`==`).
<img width="940" height="315" alt="image" src="https://github.com/user-attachments/assets/050af850-4351-4a47-8d5c-e8e0616c1b98" />


---

Combinational Circuit — 1-Bit Full Adder
- Full Adder Combinational Circuit
* **Circuit Purpose:** A Half Adder only sums two bits ($A + B$), making it unsuitable for multi-bit addition where a carry arrives from a lower bit position. A **1-Bit Full Adder** solves this by adding three single-bit binary inputs ($A$, $B$, and Carry-In $C_{in}$) to generate a 1-bit Sum ($S$) and a 1-bit Carry-Out ($C_{out}$).
* **Gate-Level Signal Analysis:**
  * **Sum Path ($S$):** Two cascaded `XOR` gates compute the odd-parity function of all three inputs. The first `XOR` computes $P = A \oplus B$ (the *carry propagate* term), and the second `XOR` combines $P$ with $C_{in}$:
    $$S = (A \oplus B) \oplus C_{in}$$
  * **Carry Path ($C_{out}$):** A carry-out is asserted (`1`) whenever at least two of the three inputs are `1`. The bottom `AND` gate computes $G = A \cdot B$ (the *carry generate* term, producing a carry regardless of $C_{in}$). The top `AND` gate computes $P \cdot C_{in} = (A \oplus B) \cdot C_{in}$ (forwarding an incoming carry when $A \neq B$). The final `OR` gate combines both terms:
    $$C_{out} = (A \cdot B) + ((A \oplus B) \cdot C_{in})$$
    <img width="940" height="585" alt="image" src="https://github.com/user-attachments/assets/961bf09a-236f-4828-8ff0-273274dc69d9" />


---

#### Multi-Bit Ripple-Carry Adder ($S = A + B$)
- Multi-Bit Ripple-Carry Adder
* **Cascaded Architecture:** Demonstrates how $N$ 1-bit Full Adders are connected in series to perform $N$-bit unsigned or two's-complement binary addition.
* **Carry Propagation & Critical Path:**
  * For bit 0 (LSB), $C_{in}$ is tied to logic `0`, producing $S_0$ and $C_{out,0}$.
  * Each subsequent bit $i$ receives $C_{out, i-1}$ as its $C_{in, i}$.
  * **Timing Trade-off:** Because bit $N-1$ cannot finalize its sum until the carry ripples sequentially through all $N-1$ preceding stages, worst-case combinational propagation delay grows linearly with bit width ($t_{\text{total}} \approx N \cdot t_{\text{carry}}$). In high-speed processors, this critical path motivates pipelining or Carry-Lookahead Adders.
<img width="940" height="528" alt="image" src="https://github.com/user-attachments/assets/76e390f7-1c06-44b6-87fa-21ca819958ac" />

---

#### Boolean Operators Across Notations
- Boolean Operators Table
* **Bridging Theory and HDL Syntax:** Maps abstract mathematical notation (Boolean arithmetic and Boolean calculus) to hardware description operators in Verilog and TL-Verilog:
  * **Bitwise Operators (`~`, `&`, `|`, `^`):** Operate independently bit-by-bit across multi-bit vectors (e.g., `4'b1010 & 4'b1100` evaluates to `4'b1000`).
  * **Logical Operators (`!`, `&&`, `||`):** Treat operands as boolean truth values (zero vs. non-zero) and always return a single 1-bit result (`1'b0` or `1'b1`).
  * **Negated Compound Operators:** NAND, NOR, and XNOR are synthesized by applying bitwise (`~`) or logical (`!`) negation to standard AND, OR, and XOR expressions.
<img width="940" height="719" alt="image" src="https://github.com/user-attachments/assets/7ebc3aed-a024-4603-a543-76a9c873122c" />

---

### 1.2 Multiplexers & Priority Logic 

#### 2-to-1 Multiplexer (MUX)
- 2-to-1 Multiplexer
* **Hardware Role:** A **Multiplexer (MUX)** is the fundamental data-routing primitive in digital hardware, acting as a digitally controlled selector switch that steers one of multiple input signals onto a single output bus.
* **Gate-Level vs. Behavioral Synthesis:**
  * **Gate-Level Structure:** Select line `s` directly enables the upper `AND` gate ($s \cdot X1$), while an inverter feeds $\overline{s}$ to the lower `AND` gate ($\overline{s} \cdot X2$). Because `s` and $\overline{s}$ are mutually exclusive, the `OR` gate cleanly passes whichever input is selected:
    $$f = (s \cdot X1) + (\overline{s} \cdot X2)$$
  * **TL-Verilog / Verilog Ternary Operator:** Rather than instantiating gates manually, designers use the conditional ternary operator (`condition ? true_expr : false_expr`), which synthesis tools recognize and map directly to dedicated MUX cells:

        $f = $s ? $X1 : $X2;
<img width="940" height="550" alt="image" src="https://github.com/user-attachments/assets/2792a8f6-0ab9-4d4c-b0b3-4f9817d503cf" />

---

#### Chaining Ternary Operators (Priority MUX)
- Chaining Ternary Operators
* **Decoded (One-Hot) Selection:** Shows how nesting ternary operators builds a 4-input multiplexer controlled by individual select bits `sel[3:0]`.
* **Hardware Topology & Priority Encoding:**
  * Unlike a binary-encoded MUX (which uses a 2-bit address `00`–`11`), chained ternary expressions synthesize into a **cascaded chain of 2-to-1 multiplexers** (lower-left schematic).
  * **Deterministic Priority:** Evaluation proceeds strictly from top to bottom. If `sel[0]` is `1`, input `a` is selected regardless of `sel[1]` or `sel[2]`. If `sel[0]` is `0`, `sel[1]` is checked next, and so on—making chained ternary operators ideal for implementing **priority encoders** and **CPU hazard/forwarding control**.
<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/44dc3585-3afd-4be2-9445-1005028acc18" />

---
### 1.3 Combinational Logic & Calculator Labs 

#### Lab — Combinational Logic & Makerchip Basics
* **Makerchip IDE Workflow:** Introduces core TL-Verilog language rules through hands-on inverter (`$out = ! $in1;`) and 2-input logic gate exercises:
  * **Prefix Convention (`$`):** All pipe/wire signals begin with `$` (e.g., `$in1`, `$out`). Unlike traditional Verilog, explicit `wire` or `logic` declarations are unnecessary—the SandPiper compiler infers signal existence and width automatically.
  * **Indentation-Based Hierarchy:** TL-Verilog uses strict 3-space indentation (never tabs) to define structural scope (pipelines, stages, and validity blocks), eliminating `begin`/`end` clutter.
  * **Automated Random Stimulus:** Any input signal referenced without an assignment (like `$in1`) is automatically driven by a pseudo-random toggle generator in Makerchip's simulation harness, allowing immediate verification in the **WAVEFORM** and **DIAGRAM** tabs.
<img width="940" height="577" alt="image" src="https://github.com/user-attachments/assets/1fa60134-0019-473e-a872-a9b9e0004f7a" />

---

#### Vector Arithmetic in TL-Verilog
* **Multi-Bit Bus Representation:** Appending a bit range `[MSB:LSB]` (such as `$out[4:0]`) defines a multi-bit vector. Arithmetic operators (`+`, `-`, `*`, `/`) interpret vectors as unsigned binary integers and automatically synthesize full ripple-carry or carry-lookahead adder/multiplier hardware.
* **Preventing Arithmetic Overflow:** Adding two 4-bit unsigned numbers (`$in1[3:0]` and `$in2[3:0]`, each ranging from `0` to `15`) yields a maximum sum of $15 + 15 = 30$. Declaring `$out[4:0]` (5 bits, range `0` to `31`) ensures the carry-out bit is preserved without truncation:

```tlv
\$out[4:0] = \(in1[3:0] +\)in2[3:0];
```
<img width="940" height="430" alt="image" src="https://github.com/user-attachments/assets/937f96c4-ca50-42d0-85cb-3a84b8c7e5c8" />

---

#### Lab — Vector Multiplexer
* **Bit-Sliced Parallel Hardware:** Demonstrates that `$out[7:0] = $sel ? $in1[7:0] : $in2[7:0];` synthesizes 8 parallel 2-to-1 multiplexers controlled by a shared 1-bit `$sel` line.
* **Width Inference Rule:** While TL-Verilog automatically propagates bit widths from right-hand expressions to left-hand targets, undriven input vectors (like `$in1[7:0]` and `$in2[7:0]`) have no upstream driver and must therefore declare explicit bit bounds.

---

#### Lab — Combinational Calculator
* **ALU Datapath Architecture:** Implements a 32-bit combinational Arithmetic Logic Unit (ALU) capable of performing four parallel operations on `$val1[31:0]` and `$val2[31:0]`:

```tlv
\(val1[31:0] =\)rand1[3:0];
\(val2[31:0] =\)rand2[3:0];

\$sum[31:0]  = val1 + val2;
\$diff[31:0] = val1 - val2;
\$prod[31:0] = val1 * val2;
\$quot[31:0] = val1 / val2;

\$out[31:0] = (\(op[1:0] == 2'b00) ?\)sum  :
             (\(op[1:0] == 2'b01) ?\)diff :
             (\$op[1:0] == 2'b10) ? \(prod :\)quot;
```
<img width="940" height="595" alt="image" src="https://github.com/user-attachments/assets/358d9813-28c6-4b18-b17d-e6b731581b63" />

* **Encoded Output Multiplexer:** A 2-bit opcode `$op[1:0]` controls a 4-to-1 MUX to route the chosen operation (`+`, `-`, `*`, `/`) to `$out[31:0]`. Inputs are driven by 4-bit random vectors (`$rand1[3:0]`, `$rand2[3:0]`) zero-extended to 32 bits so arithmetic results remain easy to verify manually on the waveform.
## Section 2: Sequential Logic & State Machines

### 2.1 Clocking, D-Flip-Flops & Feedback Loops 

#### Sequential Logic, Clocking & D-Flip-Flops
* **Synchronous Timing:** Combinational circuits have no memory—their outputs fluctuate continuously as inputs propagate. Sequential circuits introduce memory elements synchronized to a global square-wave clock (`clk`).
* **Edge-Triggered D-Flip-Flop:** At the exact instant of a rising clock edge ($0 \rightarrow 1$), the D-flip-flop samples its input (`next state`) and copies it to its output (`state`). Throughout the remainder of the clock period, `state` remains immune to input glitches, guaranteeing deterministic timing across large chips.
* **Deterministic Reset:** Power-up states in physical silicon are unpredictable. Asserting `reset` forces all state flip-flops into a known starting configuration before normal computation begins.
<img width="940" height="545" alt="image" src="https://github.com/user-attachments/assets/4130d4cc-9c20-478d-aade-8e7abe73c5f8" />
<img width="940" height="422" alt="image" src="https://github.com/user-attachments/assets/477d70d5-6ecc-4d1c-bc08-2d0c2e1c5e1b" />

---

#### Finite State Machine (FSM) Abstraction
* **Unified Sequential Model:** Every synchronous digital design—from a simple counter to a full RISC-V microprocessor—can be modeled as a Finite State Machine:
  1. **State Register:** D-flip-flops hold the current state vector (`state`).
  2. **Next-State Logic:** A cloud of combinational logic (`Combo. Logic`) processes `state` and external inputs to compute `next state`.
  3. **Synchronous Update:** On the next rising edge of `clk`, `next state` overwrites `state`, advancing the machine by one step.

---

#### Sequential Logic — Fibonacci Series Generator
* **Multi-Cycle State History:** Demonstrates how cascading D-flip-flops preserves past values across multiple clock cycles to compute the Fibonacci recurrence ($F_n = F_{n-1} + F_{n-2}$: $1, 1, 2, 3, 5, 8, 13, \dots$).
* **Cycle-by-Cycle Execution:** In the illustrated snapshot (`$num = 5`), the first flip-flop holds $F_{n-1} = 3$ and the second flip-flop holds $F_{n-2} = 2$. Their outputs loop back into an adder ($3 + 2 = 5$). On the upcoming rising clock edge, `5` shifts into the first register and `3` shifts into the second register, advancing the waveform output sequence (`01 -> 02 -> 03 -> 05 -> 08`).
<img width="940" height="645" alt="image" src="https://github.com/user-attachments/assets/3eeda800-bd33-4234-891f-262142f8c34d" />

---

#### Fibonacci Series with Reset & TL-Verilog `>>` Operator
* **Relative Cycle Operators (`>>1`, `>>2`):** In standard Verilog, designers must manually declare flip-flop registers and write `always_ff @(posedge clk)` blocks to delay signals. TL-Verilog abstracts this completely with the ahead/behind operator (`>>N`):
  * `>>1$num` evaluates to the value of `$num` from 1 cycle earlier (1 flip-flop).
  * `>>2$num` evaluates to the value of `$num` from 2 cycles earlier (2 flip-flops).
* **Complete Resettable Circuit:**

```tlv
\(num[31:0] =\)reset ? 1 : (>>1num + >>2num);
```

When `$reset` is high, the MUX outputs `1` for two consecutive cycles, seeding the sequence with `1, 1` so recursive addition begins cleanly once `$reset` drops to `0`.

---
<img width="940" height="638" alt="image" src="https://github.com/user-attachments/assets/193177ae-92a6-4209-9496-2b8784d815b2" />

#### Lab — Free-Running Counter
* **Counter Architecture:** Uses a 1-cycle feedback loop (`>>1$cnt`) and a reset multiplexer to build a 32-bit binary counter:

```tlv
\$cnt[31:0] = reset ? 0 : (>>1cnt + 1);
```

* **Operation:** While `$reset == 1`, `$cnt` is held at `0`. Once `$reset == 0`, each rising clock edge latches `>>1$cnt + 1`, producing a monotonic cycle count (`0, 1, 2, 3, ...`) used later to generate timing strobes and valid flags.

---
<img width="940" height="599" alt="image" src="https://github.com/user-attachments/assets/4a83b64a-bf28-47fb-9e2d-b85e6bd7bcaf" />

### 2.2 Sequential Calculator Lab 

#### Number Literals & 2-State Simulation in Verilog
* **Literal Formatting (`<width>'<base><value>`):**
  * `16'hF0`: A 16-bit hexadecimal constant (`0x00F0`).
  * `16'd5`: A 16-bit decimal constant (`5`).
  * `'0` / `'1`: Unsized fill literals that replicate `0` or `1` to match the target vector's exact width.
  * `1`: Unsized integer defaults to a 32-bit signed value.
  * <img width="940" height="556" alt="image" src="https://github.com/user-attachments/assets/335ee514-0bef-45ba-a773-8a4f4b026090" />

* **Makerchip Simulation Semantics:**
  * **Implicit Width Adjustment:** Mismatched assignment widths are automatically zero-extended (if narrower) or truncated (if wider) without failing compilation.
  * **2-State Simulation:** All signals resolve strictly to `0` or `1` (no `X` unknown or `Z` high-impedance states), accelerating Verilator simulation and simplifying waveform inspection.

---

#### Lab — Sequential Calculator
* **Accumulator Feedback Loop:** Upgrades the combinational calculator into a stateful sequential calculator that remembers its previous result (`>>1$out`) and uses it as the first operand (`$val1[31:0]`) for the next calculation:

```tlv
\(val1[31:0] = >>1\)out[31:0];
\(val2[31:0] =\)rand2[3:0];

\$sum[31:0]  = val1 + val2;
\$diff[31:0] = val1 - val2;
\$prod[31:0] = val1 * val2;
\$quot[31:0] = val1 / val2;

\(out[31:0] =\)reset ? 32'b0 :
             (\(op[1:0] == 2'b00) ?\)sum :
             (\(op[1:0] == 2'b01) ?\)diff :
             (\$op[1:0] == 2'b10) ? \(prod :\)quot;
```
<img width="940" height="576" alt="image" src="https://github.com/user-attachments/assets/13df4c37-feba-49f1-82ed-699d0316dad3" />

* **Reset Gating:** A 2-to-1 reset multiplexer placed at the output forces `$out[31:0]` to `32'b0` whenever `$reset` is high, preventing unknown feedback loops on cycle 0.
## Section 3: Pipelined Logic & Timing Abstraction

### 3.1 Pipelining Fundamentals & Retiming 

#### A Simple Pipeline — Pythagoras's Theorem
* **The Critical Path Bottleneck:** Computing $c = \sqrt{a^2 + b^2}$ in a single clock cycle forces signals to pass sequentially through a squaring multiplier, an adder, and a complex square-root circuit within one clock period ($T_{\text{clk}} \geq t_{\text{mult}} + t_{\text{add}} + t_{\text{sqrt}}$).
* **Pipelining Solution:** By inserting flip-flop registers between the three functional blocks, the computation is split across 3 pipeline stages:
  1. **Cycle 1:** Compute $a^2$ and $b^2$ in parallel.
  2. **Cycle 2:** Add $a^2 + b^2$.
  3. **Cycle 3:** Compute $\sqrt{a^2 + b^2}$.
* **Throughput vs. Latency:** While any single input pair now takes 3 clock cycles to exit (`latency = 3 cycles`), the clock period can be shortened by ~3x, and a new result still emerges every single clock cycle (`throughput = 1 result/cycle`).

---
<img width="940" height="578" alt="image" src="https://github.com/user-attachments/assets/ca6710cd-8743-4f74-8bd3-e366b55c61c0" />


#### RTL vs. Timing-Abstract Modeling
* **Traditional RTL (Top):** In traditional RTL, the designer must explicitly instantiate every pipeline register, name intermediate signals per stage, and maintain clock/reset connections across every boundary.
* **Timing-Abstract TL-Verilog (Bottom):** Computation is organized inside a named pipeline (`|calc`) divided into logical time stages (`@1`, `@2`, `@3`). Whenever a signal assigned in `@1` is read in `@2`, the TL-Verilog compiler automatically infers and inserts the required flip-flops at the stage boundary.
<img width="940" height="496" alt="image" src="https://github.com/user-attachments/assets/b027f590-0f42-4dc9-9c78-bb08e1fc1a27" />

---

#### Pythagoras Pipeline in TL-Verilog
* **Concise Pipeline Specification:** Shows the complete 3-stage Pythagoras pipeline in 7 lines of TL-Verilog without a single explicit flip-flop declaration:

```tlv
|calc
   @1
      \$aa_sq[31:0] = aa * aa;
      \$bb_sq[31:0] = bb * bb;
   @2
      \$cc_sq[31:0] = aa_sq + bb_sq;
   @3
      \$cc[31:0] = sqrt(cc_sq);
```
<img width="940" height="527" alt="image" src="https://github.com/user-attachments/assets/67701274-9da5-42c0-89c5-5ba536e077e6" />

---

#### SystemVerilog vs. TL-Verilog Code Comparison
* **~3.5x Code Reduction:** Directly compares the 7-line TL-Verilog source against its synthesized SystemVerilog equivalent. In SystemVerilog, the engineer must manually declare 8 separate stage-suffixed signals (`a_sq_C1`, `a_sq_C2`, `b_sq_C1`, `b_sq_C2`, `c_sq_C2`, `c_sq_C3`) and write three `always_ff @(posedge clk)` blocks—increasing code size by 3.5x and creating opportunities for wiring bugs.
<img width="940" height="532" alt="image" src="https://github.com/user-attachments/assets/379c371f-48eb-4946-b125-96d52ab5539c" />

---

#### Easy and Safe Retiming in TL-Verilog
* **What is Retiming?** Retiming is the physical optimization of moving combinational logic forward or backward across flip-flop boundaries to balance stage delays and close timing during physical synthesis.
* **Zero-Bug Retiming:** Moving `$aa_sq` from `@1` to `@0` and `$cc` from `@3` to `@4` requires changing only two stage annotations (`@0` and `@4`). Because staging is purely a physical attribute in TL-Verilog, the compiler automatically adjusts the flip-flop chains while mathematically guaranteeing identical logical behavior (`==`).

---
<img width="940" height="524" alt="image" src="https://github.com/user-attachments/assets/9d890804-9a7e-4131-82ac-5dde3f583e9b" />

#### Retiming in SystemVerilog (Bug-Prone)
* **Manual RTL Burden:** Highlights the numerous edits required to perform the same retiming in SystemVerilog—adding `a_sq_C0` and `c_sq_C4` declarations, inserting a new `always_ff` flip-flop stage (`c_sq_C4 <= c_sq_C3`), and updating stage assignments. Any mismatch in stage suffixes introduces silent functional bugs.

---
<img width="940" height="617" alt="image" src="https://github.com/user-attachments/assets/0d2f70f5-4116-4a45-8e1e-9c0f9fec3c63" />


### 3.2 Pipeline Syntax & 2-Cycle Calculator Labs 

#### Makerchip Pythagoras Pipeline Simulation
* **Waveform Trace Analysis:** Shows the compiled 3-stage Pythagoras pipeline running in Makerchip. Tracing signals diagonally across consecutive rising clock edges confirms the 3-cycle pipeline latency: inputs `@1$aa` (`2`) and `@1$bb` (`9`) produce `@1$aa_sq` (`4`) and `@1$bb_sq` (`51` hex / `81` dec) in cycle 1, `@2$cc_sq` (`55` hex / `85` dec) in cycle 2, and `@3$cc` (`9`) in cycle 3.

---
<img width="940" height="359" alt="image" src="https://github.com/user-attachments/assets/8705fa6c-f983-498a-b063-f6b73d084e56" />


#### TL-Verilog Identifiers and Naming Rules
* **Strict Lexical Grammar:** TL-Verilog uses identifier prefixes and casing styles to enforce self-documenting code:
  * **Prefixes:** `|` denotes a pipeline (`|calc`), `@` denotes a pipeline stage (`@1`), `$` denotes a pipe signal (`$aa_sq`), `?` denotes a validity condition (`?$valid`), and `*` denotes a raw SystemVerilog signal (`*reset`, `*cyc_cnt`).
  * **Casing Rules:** `$lower_case` identifies standard pipe signals, `$CamelCase` identifies state signals, and `$UPPER_CASE` identifies keyword signals.
  * **Numeric Suffixes:** Digits are permitted at the end of an alphabetic token (`$base64_value` is valid), whereas standalone numeric tokens (`$bad_name_5`) are rejected by the parser.

---
<img width="940" height="601" alt="image" src="https://github.com/user-attachments/assets/2bd81b5b-c92d-48f0-8880-b6bc58e6be1d" />


#### Fibonacci Series in a Pipeline
* **Pipelined Recurrence (`|fib`):** Places the Fibonacci generator inside stage `@1` of pipeline `|fib`:

```tlv
|fib
   @1
      \$num[31:0] = *reset ? 1 : (>>1num + >>2num);
```

Inside a pipeline, `>>1$num` and `>>2$num` still refer to values 1 and 2 cycles earlier relative to `@1`, demonstrating how cyclic state machines seamlessly coexist with pipeline notation.

---
<img width="940" height="633" alt="image" src="https://github.com/user-attachments/assets/d57f23c4-bf31-475f-bb11-f4cdd2ea1c37" />


#### Lab — Counter and Calculator in a Pipeline
* **Baseline Pipeline Integration:** Encapsulates both the sequential calculator and the free-running counter inside stage `@1` of `|calc`. Placing all logic into `@1` establishes a clean pipeline container before splitting operations across multiple stages.

---
<img width="940" height="561" alt="image" src="https://github.com/user-attachments/assets/8fad3d7d-cd22-462e-8049-998abd5c38f9" />


#### Lab — 2-Cycle Calculator Pipeline
<img width="940" height="575" alt="image" src="https://github.com/user-attachments/assets/82adf5a3-02cf-4ddd-a0ec-382f20100f1a" />

* **2-Stage Timing Optimization:** At high clock frequencies, running arithmetic (`+`, `-`, `*`, `/`) and the 4-to-1 output MUX in a single cycle creates a timing bottleneck. This lab retimes the output MUX into stage `@2` while keeping the arithmetic units in `@1`.
* **Three Critical Architectural Updates:**
  1. **2-Cycle Feedback (`>>2$out`):** Because an operation entering `@1` does not produce `$out` until `@2` (one cycle later), `$val1` must read `>>2$out` so each valid calculation uses the previous valid result.
  2. **1-Bit Alternating `$valid`:** The counter is reduced to a 1-bit toggling signal (`$valid = $reset ? 1'b0 : >>1$valid + 1'b1;`) that alternates `0, 1, 0, 1...` to initiate a new calculation every second cycle.
  3. **Invalid Cycle Gating:** An inverted OR-gate (`$reset || ! $valid`) forces `$out` to `32'b0` on invalid cycles so stale intermediate data is cleared.
## Section 4: Validity & Low-Power Clock Gating

### 4.1 Transaction Validity & Dynamic Power Optimization 

#### Introduction to Validity (`?\$valid`)
* **When-Conditions (`?\(valid`):** In real processors and pipelines, valid data does not arrive on every single clock cycle (e.g., due to cache misses, branch flushes, or multi-cycle operations). TL-Verilog introduces the when-condition (`?\)valid`), which scopes a block of pipeline stages to execute only when `\(valid` is true. * **Four Engineering Benefits:** 1. **Easier Debug:** Makerchip's waveform viewer (bottom right) automatically dims/greys out signals during cycles when `\)valid` is low (`xxx...`), making it effortless to visually track valid transactions diagonally through pipeline stages.
  2. **Cleaner Design:** Eliminates manual reset/valid multiplexers on every intermediate pipeline signal.
  3. **Stronger Error Checking:** SandPiper flags warnings/errors if an invalid signal is consumed outside its valid scope.
  4. **Automated Clock Gating:** Unlocks automatic silicon power reduction.

---
<img width="940" height="596" alt="image" src="https://github.com/user-attachments/assets/e551c0a2-06a8-4755-9261-1eb5548b99c1" />


#### Power Savings via Automated Clock Gating
* **The Dynamic Power Problem:** In synchronous VLSI designs, the clock network switches twice per cycle ($0 \rightarrow 1$ and $1 \rightarrow 0$) and connects to every flip-flop on the die. Even when a pipeline stage is idle, clocking flip-flops wastes substantial dynamic power ($P_{\text{dyn}} = \alpha C V^2 f$).
* **Fine-Grained Clock Gating:** Because `?\(valid` explicitly informs the compiler which cycles carry meaningful data, SandPiper automatically synthesizes clock-gating enable logic (depicted by the blue gated clock switches) for every staging flip-flop inside the `?\)valid` scope. Flip-flops freeze during idle cycles, slashing power consumption with zero manual RTL effort.

---
<img width="940" height="552" alt="image" src="https://github.com/user-attachments/assets/a36e477d-a63d-4ae5-abd0-0506541bf557" />


### 4.2 Validity & Single-Value Memory Labs 

#### Lab — Compute Total Distance with Validity
* **Architecture & Signal Flow:** Combines the 3-stage Pythagoras pipeline with random validity stimulus (`m4_rand(\(valid, 0, 0)`) in `@0` and a 64-bit distance accumulator `\)tot_dist[63:0]` in stage `@4`:

```tlv
\m4_TLV_version 1d: tl-x.org
\SV
   `include "sqrt32.v";
   m4_makerchip_module
\TLV

   |calc
      @0
         \$reset = *reset;
         m4_rand(\$valid, 0, 0)
         ?\$valid
            m4_rand(\$aa, 3, 0)
            m4_rand(\$bb, 3, 0)

      ?\$valid
         @1
            \(aa_sq[7:0] =\)aa[3:0] ** 2;
            \(bb_sq[7:0] =\)bb[3:0] ** 2;
         @2
            \$cc_sq[8:0] = \(aa_sq +\)bb_sq;
         @3
            \(cc[4:0] = sqrt(\)cc_sq);

      @4
         \(tot_dist[63:0] =\)reset ? 64'b0 :
              \(valid ? >>1\)tot_dist + {59'b0, \(cc} : >>1\)tot_dist;

   *passed = *cyc_cnt > 40;
\SV
endmodule
```

* **Waveform Verification:** Notice in the waveform that `@1$aa_sq`, `@1$bb_sq`, `@2$cc_sq`, and `@3$cc` show `*` (clock-gated don't-care) on invalid cycles, while `@4$tot_dist` updates only on valid cycles (`0 -> e -> 22 -> 29 -> 47 -> 6f -> 77 -> 84 -> 93`) and holds its sum steady during invalid cycles.

---
<img width="940" height="415" alt="image" src="https://github.com/user-attachments/assets/dbbf31ca-0237-4265-bb58-e40381bbf4d3" />


#### Lab — 2-Cycle Calculator with Validity
* **Architecture & Signal Flow:** Refactors the 2-cycle calculator using `$valid_or_reset = $valid || $reset;` so that both reset initialization and valid calculation cycles are handled cleanly inside a single `?$valid_or_reset` scope:

```tlv
\m4_TLV_version 1d: tl-x.org
\SV
   m4_makerchip_module
\TLV

   |calc
      @0
         \$reset = *reset;

      @1
         \(val1[31:0] = >>2\)out[31:0];
         \(val2[31:0] =\)rand2[3:0];

         \$valid = \(reset ? 1'b0 : >>1\)valid + 1'b1;
         \$valid_or_reset = \(valid \vert{}\vert{}\)reset;

      ?\$valid_or_reset
         @1
            \$sum[31:0]  = \(val1 +\)val2;
            \$diff[31:0] = \(val1 -\)val2;
            \$prod[31:0] = \(val1 * \)val2;
            \$quot[31:0] = \(val1 / \)val2;

         @2
            \(out[31:0] =\)reset ? 32'b0 :
                         (\(op[1:0] == 2'b00) ?\)sum :
                         (\(op[1:0] == 2'b01) ?\)diff :
                         (\$op[1:0] == 2'b10) ? \(prod :\)quot;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

* **Waveform Verification:** `@1$valid` toggles `0 -> 1 -> 0 -> 1` after reset deasserts. On odd cycles (`$valid_or_reset == 0`), `$sum`, `$diff`, `$prod`, `$quot`, and `$out` display `*` (gated), while on even cycles (`$valid_or_reset == 1`), `$val1 = >>2$out` seamlessly retrieves the previous valid result.

---
<img width="940" height="420" alt="image" src="https://github.com/user-attachments/assets/ce60a686-41fe-486e-82aa-c9b1623a6d39" />


#### Lab — Calculator with Single-Value Memory
* **Architecture & Signal Flow:** Expands the calculator opcode to 3 bits (`$op[2:0]`) and adds a 32-bit internal memory register (`$mem[31:0]`) in stage `@2` inside `?$valid_or_reset`, mimicking a calculator's `M+` (Memory Store) and `MR` (Memory Recall) keys:

```tlv
\m4_TLV_version 1d: tl-x.org
\SV
   m4_makerchip_module
\TLV

   |calc
      @0
         \$reset = *reset;

      @1
         \(val1[31:0] = >>2\)out[31:0];
         \(val2[31:0] =\)rand2[3:0];

         \$valid = \(reset ? 1'b0 : >>1\)valid + 1'b1;
         \$valid_or_reset = \(valid \vert{}\vert{}\)reset;

      ?\$valid_or_reset
         @1
            \$sum[31:0]  = \(val1 +\)val2;
            \$diff[31:0] = \(val1 -\)val2;
            \$prod[31:0] = \(val1 * \)val2;
            \$quot[31:0] = \(val1 / \)val2;

         @2
            // Memory update: store previous valid output when op == 5 (3'b101)
            \(mem[31:0] =\)reset ? 32'b0 :
                         (\$op[2:0] == 3'b101) ? >>2\(out : >>2\)mem;

            // Output selection (3-bit opcode)
            \(out[31:0] =\)reset ? 32'b0 :
                         (\(op[2:0] == 3'b000) ?\)sum :
                         (\(op[2:0] == 3'b001) ?\)diff :
                         (\(op[2:0] == 3'b010) ?\)prod :
                         (\(op[2:0] == 3'b011) ?\)quot :
                         (\$op[2:0] == 3'b100) ? >>2\(mem : >>2\)out;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
endmodule
```

* **Opcode & Waveform Behavior:**
  * `3'b000`–`3'b011`: Executes `+`, `-`, `*`, `/` as before.
  * `3'b100` (**Recall**): Loads `>>2$mem` onto `$out[31:0]`.
  * `3'b101` (**Store**): Captures `>>2$out` into `$mem[31:0]` while holding `$out` steady at `>>2$out`.
  * In the waveform, `@2$mem` initializes to `0` during reset, captures `8` when `@2$op` executes a store (`5`), and holds `8` across subsequent valid cycles (`>>2$mem`) until overwritten.

---
<img width="940" height="438" alt="image" src="https://github.com/user-attachments/assets/4e5419fd-401a-4a91-9f17-7d93de5e78f0" />


### Summary Comparison Table

| Design Paradigm | Key TL-Verilog Construct | State / Latency | Primary Engineering Benefit |
| :--- | :--- | :--- | :--- |
| **Combinational** | `$out = $sel ? $a : $b;` | Stateless (0 cycles) | Zero-latency boolean & arithmetic evaluation |
| **Sequential** | `>>1$out`, `$reset ? 0 : ...` | Stateful (1+ cycles) | Feedback memory, counters & finite state machines |
| **Pipelined** | `\|pipe`, `@1`, `@2`, `@3` | Multi-stage ($N$ cycles) | Higher clock frequency via automatic flop insertion & safe retiming |
| **Valid-Gated** | `?$valid`, `?$valid_or_reset` | Transaction-scoped | Visual waveform debugging, bug prevention & automated clock gating |
