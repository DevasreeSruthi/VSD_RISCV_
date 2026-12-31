# Two-Stage Arithmetic Pipeline in TL-Verilog

**Student ID:** `10417`  
**Platform:** [Makerchip Online IDE](https://makerchip.com)  
**Language:** TL-Verilog (Transaction-Level Verilog / SystemVerilog)  

---

## 1. Introduction to Tools & Concepts

### What is Makerchip?
[Makerchip](https://makerchip.com) is a free, browser-based Integrated Development Environment (IDE) developed by Redwood EDA for designing, compiling, simulating, and debugging digital hardware circuits. Under the hood, it uses:
* **SandPiper:** Compiles high-level TL-Verilog code into standard SystemVerilog RTL.
* **Verilator:** An open-source simulator that executes the generated SystemVerilog and produces cycle-by-cycle waveforms.

#### Makerchip Workspace Tabs

| Tab | Purpose |
| :--- | :--- |
| **EDITOR** | Write and edit TL-Verilog / SystemVerilog source code. |
| **NAV-TLV** | View expanded SystemVerilog code and trace where signals are produced and consumed. |
| **LOG** | Inspect compiler messages, syntax errors, and warnings. |
| **DIAGRAM** | View the auto-generated hardware block diagram showing stages and flip-flops. |
| **WAVEFORM** | Inspect cycle-by-cycle signal values (displayed in hexadecimal). |

---

### What is TL-Verilog (Transaction-Level Verilog)?
**TL-Verilog** is an extension of SystemVerilog designed to simplify hardware design and eliminate common RTL bugs:
* **Implicit Flip-Flops:** Instead of manually writing `always_ff @(posedge clk)` blocks, organizing logic into pipeline stages (`@1`, `@2`) automatically infers the required registers.
* **No Boilerplate Declarations:** Signals (`$signal`) do not need separate `logic` or `wire` declarations; their bit widths (`[7:0]`) are declared inline at assignment.
* **Transaction-Level Flow:** Valid conditions (`?$valid`) cleanly gate downstream logic so hardware only computes when meaningful data is present.

---

### What is Pipelining?
A **pipeline** splits a complex combinational calculation into smaller sequential stages separated by clock-driven registers (flip-flops), much like an assembly line:
* Each stage completes a small portion of the work within one clock cycle.
* Splitting logic across stages reduces the critical path delay, allowing the circuit to run at a **higher clock frequency** while accepting a new input every cycle.

---

### TL-Verilog Symbols & Code Structure

#### Key Syntax Symbols

| Symbol | Name | Example | Meaning |
| :---: | :--- | :--- | :--- |
| `$` | Pipesignal | `$product[15:0]` | A TL-Verilog signal (width specified on assignment). |
| `*` | SystemVerilog Signal | `*cyc_cnt`, `*passed` | Built-in SystemVerilog signals (`*clk`, `*reset`, `*cyc_cnt`). |
| `\|` | Pipeline | `\|arithmetic_pipeline` | Groups logic belonging to a single hardware pipeline. |
| `@N` | Pipeline Stage | `@1`, `@2` | Defines sequential clock stages; crossing `@1` → `@2` inserts a flip-flop. |
| `?$sig` | When Condition | `?$valid_out` | Gates signals underneath so they only compute when `$sig == 1`. |
| `>>N` | Ahead-of Operator | `>>1$cnt` | References a signal's value from `N` clock cycles earlier. |

#### Standard Makerchip `.tlv` Template Structure
Every Makerchip program follows a strict macro and indentation layout (using **3 spaces per indentation level**, no tabs):
1. `\m5_TLV_version 1d: tl-x.org` — Declares the TL-Verilog language version for the SandPiper preprocessor.
2. `\m5` / `use(m5-1.0)` — Loads the M5 macro library.
3. `\SV` / `m5_makerchip_module` — Opens a SystemVerilog region and instantiates the top-level module (`clk`, `reset`, `cyc_cnt`, `passed`, `failed`).
4. `\TLV` — Begins the Transaction-Level Verilog circuit description.
5. `*passed = *cyc_cnt > 40;` — Ends the simulation cleanly after 40 clock cycles.
6. `\SV` / `endmodule` — Closes the SystemVerilog module.

---

## 2. Student ID Parameter Analysis (`10417`)

| Digit Position | Symbol | Value |
| :--- | :---: | :---: |
| 1st Digit | \(d_1\) | `1` |
| 2nd Digit | \(d_2\) | `0` |
| 3rd Digit | \(d_3\) | `4` |
| 4th Digit | \(d_4\) | `1` |
| 5th Digit | \(d_5\) | `7` |

### 2.1 Arithmetic Operands

| Parameter | Assignment Rule | Calculation | Value |
| :---: | :--- | :--- | :---: |
| **A** | First two digits (\(10 \times d_1 + d_2\)) | \(10 \times 1 + 0\) | **10** |
| **B** | Middle digit (\(d_3\)) | \(4\) | **4** |
| **C** | Last two digits (\(10 \times d_4 + d_5\)) | \(10 \times 1 + 7\) | **17** |
| **D** | Sum of all five digits (\(d_1+d_2+d_3+d_4+d_5\)) | \(1 + 0 + 4 + 1 + 7\) | **13** |

---

### 2.2 Assigned Design Rules

#### A. Arithmetic Operation (Last Digit \(d_5 = 7\))

| Last Digit (\(d_5\)) | Assigned Operation |
| :---: | :--- |
| `0, 1` | \((A + B) \times C\) |
| `2, 3` | \((A - B) \times C\) |
| `4, 5` | \((A + B) \times C + D\) |
| **`6, 7`** | **\((A \times B) + C\)** |
| `8, 9` | \((A + B + C) \times D\) |

\[Y = (A \times B) + C = (10 \times 4) + 17 = 40 + 17 = \mathbf{57} \quad (\text{Hex: } \mathbf{0x39})\]

#### B. Pipeline Depth (Second-Last Digit \(d_4 = 1\))

| Second-Last Digit (\(d_4\)) | Pipeline Depth |
| :---: | :--- |
| **`0, 1`** | **Two stages (`@1`, `@2`)** |
| `2, 3, 4, 5` | Three stages |
| `6, 7, 8, 9` | Four stages |

#### C. Valid-Control Condition (First Digit \(d_1 = 1\))

| First Digit (\(d_1\)) | Valid-Control Condition |
| :---: | :--- |
| **`0, 1, 2`** | **Accept input every cycle (`$valid_in = 1'b1`)** |
| `3, 4, 5` | Accept input on alternate cycles |
| `6, 7, 8, 9` | Accept input only when `enable = 1` |

---

## 3. Two-Stage Pipeline Architecture

```text
   Stage 1 (@1)                           Clock Register                 Stage 2 (@2)
┌─────────────────────────────────┐            ┌────┐            ┌─────────────────────────────────┐
│ $a = 10, $b = 4                 │            │    │            │                                 │
│ $product = $a * $b = 40 (0x28)  ├───────────►│ FF ├───────────►│ ?$valid_out                     │
│                                 │            │    │            │   $y = $product + $c = 57 (0x39)│
│ $valid_in = 1'b1                ├───────────►│ FF ├───────────►│ $valid_out = $valid_in          │
└─────────────────────────────────┘            └────┘            └─────────────────────────────────┘
```

1. **Stage 1 (`@1` — Multiplication):**
   * Loads 8-bit constants `$a = 8'd10`, `$b = 8'd4`, and `$c = 8'd17`.
   * Sets `$valid_in = 1'b1` so new data enters every clock cycle.
   * Multiplies `$a * $b` into a 16-bit signal `$product[15:0]` (`40` decimal / `0x28` hex) to prevent overflow.
2. **Pipeline Boundary (Implicit Flip-Flops):**
   * Crossing from `@1` to `@2` automatically inserts flip-flops for `$product`, `$c`, and `$valid_in`, introducing a 1-cycle latency.
3. **Stage 2 (`@2` — Valid-Gated Addition):**
   * Propagates `$valid_out = $valid_in`.
   * Inside the `?$valid_out` when-block, adds `$product + $c` into `$y[15:0]` (`57` decimal / `0x39` hex).

---

## 4. TL-Verilog Source Code (`arithmetic_pipeline.tlv`)

```tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV
   // Student ID: 10417
   // Two-stage arithmetic pipeline
   |arithmetic_pipeline
      @1
         // Arithmetic operands
         $a[7:0] = 8'd10;
         $b[7:0] = 8'd4;
         $c[7:0] = 8'd17;
         
         // Accept input every cycle
         $valid_in = 1'b1;
         
         // Stage 1: Multiplication
         $product[15:0] = $a * $b;
      @2
         // Stage 2: Valid propagation
         $valid_out = $valid_in;
         
         // Stage 2: Addition
         ?$valid_out
            $y[15:0] = $product + $c;
            
   // Simulation control
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule

```
<img width="940" height="1033" alt="image" src="https://github.com/user-attachments/assets/5a7c7067-5e37-40ad-b1f1-8a23d1754218" />

---

## 5. Simulation & Waveform Verification

Makerchip displays all multi-bit values in **hexadecimal**:

| Signal | Stage | Width | Decimal Value | Hexadecimal (Waveform) | Role |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `$a` | `@1` | 8-bit | `10` | `a` (`0x0a`) | First operand |
| `$b` | `@1` | 8-bit | `4` | `4` (`0x04`) | Second operand |
| `$c` | `@1` | 8-bit | `17` | `11` (`0x11`) | Third operand |
| `$product` | `@1` | 16-bit | `40` | `28` (`0x28`) | Stage 1 result (`10 × 4`) |
| `$valid_in` | `@1` | 1-bit | `1` | `1` | Input valid flag |
| `$valid_out` | `@2` | 1-bit | `1` | `1` | Output valid flag (delayed 1 cycle) |
| `$y` | `@2` | 16-bit | `57` | `39` (`0x39`) | Final pipeline output (`40 + 17`) |

### Simulation Waveform
<img width="940" height="419" alt="image" src="https://github.com/user-attachments/assets/23ab6431-8184-4cd2-828a-17ebe7e9677d" />


### Logic Diagram
<img width="940" height="871" alt="image" src="https://github.com/user-attachments/assets/2a3205c2-fe65-48c6-9f17-b388bb87378e" />



---

---

## 7. How to Reproduce
1. Visit [makerchip.com](https://makerchip.com) and open the IDE.
2. Copy the code from `arithmetic_pipeline.tlv` into the **EDITOR** pane.
3. Click **Compile / Run** (or press `Ctrl+Enter`).
4. Inspect the **DIAGRAM** tab to verify the two-stage flip-flop registers and the **WAVEFORM** tab to confirm `@2$y` outputs `39` (`57` in decimal).
   <img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/ba583c25-bad8-484a-b10a-99b59ed27a9c" />

 


---


## 8. Conclusion

In this project, a two-stage arithmetic pipeline (`|arithmetic_pipeline`) was successfully designed, compiled, and verified in TL-Verilog using the Makerchip IDE. Splitting the expression $Y = (A \times B) + C$ across two pipeline stages (`@1` for multiplication and `@2` for addition) demonstrated how TL-Verilog automatically infers inter-stage flip-flop registers and propagates transaction validity (`?$valid_out`) without manual RTL state boilerplate. Simulation waveforms confirmed both the expected one-cycle pipeline latency and the exact arithmetic output of **57** (`0x39` in hexadecimal) for Student ID `10417`.

