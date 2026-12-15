# RISC-V ISA and C Program Execution Flow

## 1. Introduction to RISC-V ISA

**RISC-V ISA (Instruction Set Architecture)** is the language of a computer. It defines the instructions through which software communicates with computer hardware.

- Language of a computer.
- The way we talk to a computer.
- If we want a C program to run on hardware, it must be converted into instructions that the processor understands.

## 2. Program Execution Flow

When we write a C program and want to execute it on hardware, it passes through different stages.

### Execution Steps

1. C is first compiled into an assembly language program, which uses RISC-V instructions.
2. The assembly instructions are then converted into a machine language program (binary instructions).
3. Finally, the bits are executed by the hardware to obtain the required output.
4. HDL (Hardware Description Language) acts as the interface for describing the hardware implementation between the RISC-V architecture and the physical chip design.

## 3. RISC-V to Layout Flow

The basic flow is:

```text
RISC-V  --->  PicoRV  --->  Layout
```

- **RISC-V**: Instruction Set Architecture.
- **PicoRV**: RISC-V processor implementation.
- **Layout**: Physical representation of the chip.

## 4. Practical Implementation – C Program

### Objective
To write a C program to calculate the sum of natural numbers from 1 to 5.

### Software Used
- **Leafpad**: Text editor used to write the C program.
- **GCC**: GNU Compiler Collection used to compile the C program.
- **Linux Terminal**: Used to execute the program.

### Source Code
Create a file named `sum1ton.c`.

```c
#include <stdio.h>

int main()
{
    int i, sum = 0, n = 5;

    for(i = 1; i <= n; ++i)
    {
        sum += i;
    }

    printf("Sum of numbers from 1 to %d is %d", n, sum);

    return 0;
}
```

## 5. Compilation and Execution

### Step 1: Open Leafpad Editor

```bash
leafpad sum1ton.c
```

Write the C program and save the file.

### Step 2: Compile the Program

```bash
gcc sum1ton.c
```

This generates an executable file named `a.out` by default.

### Step 3: Execute the Program

```bash
./a.out
```
<img width="1872" height="961" alt="Screenshot 2026-12-13 134924" src="https://github.com/user-attachments/assets/e56f4b7b-972e-45f5-a949-740c49c63677" />


<img width="1771" height="897" alt="Screenshot 2026-12-13 135150" src="https://github.com/user-attachments/assets/0d805f4b-e51d-45b7-ab80-86216b912994" />

# System Architecture Layers and Application Binary Interface (ABI)

## 1. Computing System Layers

- **Application Software or Apps:** User-facing programs (such as web browsers, document/presentation/spreadsheet apps, or virtualization tools) that run on top of the system layer.
- **System Software:** Includes operating systems (such as macOS, Windows, and Linux) and translation tools that manage core resources—handling I/O operations, allocating memory, and performing low-level system functions.
- **Compilation & Assembly:** Code written in high-level languages (like C, C++, VB, or Java) is translated by a compiler into lower-level instructions/executables, and then converted by an assembler into binary machine code (`1`s and `0`s) that the processor can execute.
- **Hardware:** The physical silicon/chip layout (shown with standard cells, decoupling capacitors like `DECAP1`/`DECAP2`, clock and data pins) that executes the binary instructions and exchanges signals (`Dout1`–`Dout4`, `Clk Out`, etc.).

## 2. Application Binary Interface (ABI)

An **Application Binary Interface (ABI)** is the low-level contract that governs how compiled binary programs interact with the operating system, shared libraries, and hardware at the machine-code level.

### ISA vs. ABI

- **Instruction Set Architecture (ISA):** Defines the instructions a CPU understands.
- **Application Binary Interface (ABI):** Specifies the practical rules a compiler must follow so those instructions work together seamlessly, including:
  - **Function calling conventions:** Which CPU registers or stack locations hold arguments and return values.
  - **Data type sizes and memory alignment:** How data is structured and stored in memory.
  - **System call mechanisms:** How applications request OS services.
  - **Executable file formats:** Binary structures such as `.exe` on Windows or `ELF` on Linux.

> **Key Takeaway:** Because the ABI ties binary code to both a specific processor architecture and an operating system, two OSes running on the exact same CPU still cannot natively run each other's compiled binaries without compatibility layers.

<img width="1842" height="1057" alt="Screenshot 2026-12-13 115002" src="https://github.com/user-attachments/assets/293f36c8-51c0-4eb0-922a-94b7ce823978" />
# RISC-V Assembly Instructions and ABI Conventions

## 1. Memory Allocation & Stack Pointer (`sp`)

Functions manage local stack frames using the stack pointer (`sp`):

- **Prologue (Entry):** Reserve stack space by subtracting from `sp` (e.g., `addi sp, sp, -32` or `addi sp, sp, -48`) and save registers onto the stack (`sd`, `fsd`).
- **Epilogue (Exit):** Restore saved registers from the stack (`ld`, `fld`), deallocate stack space by adding back to `sp` (`addi sp, sp, 32` or `addi sp, sp, 48`), and return (`ret`).

## 2. Integer & Multiply Extensions (`RV64I`, `RV64M`)

- **Base Integer Operations (`RV64I`):** Standard arithmetic, immediate loading, memory access, and control flow instructions such as `addi`, `lui`, `auipc`, `lw`, `ld`, and `jalr`.
- **Integer Multiplication & Division (`RV64M`):** Word-width arithmetic operations including `addw`, `mulw`, and `divw`.

## 3. Floating-Point Operations (`RV64F`, `RV64D`)

- **Loads & Stores:** Single- and double-precision memory transfers (`flw`, `fsd`, `fld`).
- **Arithmetic:** Single-precision floating-point math (`fadd.s`, `fmul.s`, `fdiv.s`).
- **Conversions & Moves:** Precision conversion and bit-level transfers between floating-point and integer registers (`fcvt.d.s`, `fmv.x.d`).

## 4. Pseudo-Instructions & ABI Conventions

- **Pseudo-Instructions:** Assembler shorthand instructions that expand into base hardware instructions, such as `mv`, `li`, and `ret`.
- **Standard ABI Register Roles:**
  - `ra`: Return address
  - `sp`: Stack pointer
  - `s0`: Frame pointer / saved register
  - `a0`–`a1`: Integer function arguments and return values
  - `fa0`–`fa5`: Floating-point function arguments and return values

<img width="1856" height="1078" alt="Screenshot 2026-12-13 115358" src="https://github.com/user-attachments/assets/15e4a94e-556e-4059-8879-97227fee7a32" />

# Standard Data Size Terminology (64-Bit Architecture / RV64)

In a typical 64-bit processor architecture (such as **RISC-V / RV64**), data sizes are defined using the following standard terminology:

- **Byte:** A group of **8 bits**.
- **Word:** A group of **4 bytes** (**32 bits**).
- **Doubleword:** A group of **2 words** or **8 bytes** (**64 bits**).

- <img width="1492" height="291" alt="Screenshot 2026-12-13 122521" src="https://github.com/user-attachments/assets/c2c1b697-a403-4d04-a42b-7c3ee644e9e2" />

# Bit Patterns and Data Representation in RV64

## 1. Standard Data Size Terminology (RV64)

- **Byte:** `8 bits`
- **Word:** `4 bytes` (`32 bits`)
- **Doubleword:** `2 words` or `8 bytes` (`64 bits`)

## 2. Binary Representation in 64-Bit Architecture

A 64-bit binary number consists of 64 individual bits (`0`s and `1`s) representing a single doubleword value:

- **Decimal Example:** `(17,446,744,073,708,551,615)_dec`
- **64-Bit Binary Equivalent:** `(1111001000011111010010100110001011000100011001011111011011111111)_bin`

## 3. Total Number of Bit Patterns ($2^n$)

For any $n$-bit system, the total number of unique binary patterns is $2^n$, covering unsigned integer values from `0` to $2^n - 1$:

| Bit Width ($n$) | Total Patterns ($2^n$) | Unsigned Range (`0` to $2^n - 1$) | Binary Pattern Examples |
| :--- | :--- | :--- | :--- |
| **2-bit** | $2^2 = 4$ | `0` to `3` | `00`, `01`, `10`, `11` |
| **3-bit** | $2^3 = 8$ | `0` to `7` | `000`, `001`, ..., `111` |
| **4-bit** | $2^4 = 16$ | `0` to `15` | `0000`, `0001`, ..., `1111` |
| **64-bit (RV64)** | $2^{64}$ | `0` to $2^{64} - 1$ (`18,446,744,073,709,551,615`) | 64-bit binary sequences |

> **Key Takeaway:** An **RV64** processor can represent $2^{64}$ unique bit patterns, allowing unsigned 64-bit integers (`unsigned long long int`) to span from `0` up to $2^{64} - 1$.


<img width="1771" height="852" alt="Screenshot 2026-12-13 122443" src="https://github.com/user-attachments/assets/1e66b572-7475-46b7-8c24-d18d24dc948f" />

# Finding the Maximum Value of `unsigned long long int` in RISC-V

## 1. Objective

To write, cross-compile, and execute a C program (`unsignedhighest.c`) on the **Spike RISC-V ISA Simulator** to determine the maximum value that can be represented by an `unsigned long long int` (64-bit unsigned integer, 2⁶⁴ - 1).

## 2. Source Code (`unsignedhighest.c`)

Create the file `/workspaces/vsd-riscv2/samples/unsignedhighest.c` with the following code:

```c
#include<stdio.h>
#include<math.h>
int main()
{
unsigned long long int max=(unsigned long long int)(powf(2,64)-1);
printf("Highest number represented by unsigned long long int is %llu\n",max);
return 0;
}
```

### Key Code Details
- **`<math.h>` & `powf(2, 64)`:** Computes 2⁶⁴ using the single-precision floating-point power function `powf()`.
- **Type Casting `(unsigned long long int)`:** Converts the floating-point result into a 64-bit unsigned integer.
- **Format Specifier `%llu`:** Required by `printf()` to properly display `unsigned long long int` values.

## 3. Common Compilation Error & Fix

Using a non-standard function name like `power(2, 64)` instead of `powf(2, 64)` results in an implicit declaration warning and a linker error:

```text
unsignedhighest.c:5:53: warning: implicit declaration of function 'power'; did you mean 'powf'? [-Wimplicit-function-declaration]
unsignedhighest.c:(.text+0xe): undefined reference to `power'
collect2: error: ld returned 1 exit status
```

**Resolution:** Replace `power(2, 64)` with `powf(2, 64)` (or `pow(2, 64)`).

## 4. RISC-V Compilation & Execution

### Step 1: Cross-Compile for RISC-V

```bash
riscv64-unknown-elf-gcc -o unsignedhighest.o unsignedhighest.c
```

### Step 2: Simulate on Spike using Proxy Kernel (`pk`)

```bash
spike pk unsignedhighest.o
```

### Output

```text
bbl loader
Highest number represented by unsigned long long int is 18446744073709551615
```

> **Note:** `18446744073709551615` equals $2^{64} - 1$, which is the maximum value an 8-byte (64-bit) `unsigned long long int` can hold.

<img width="1760" height="807" alt="Screenshot 2026-12-13 135919" src="https://github.com/user-attachments/assets/bf38f56d-0bea-4256-8db8-26bc5e8f5b2a" />


<img width="1762" height="877" alt="Screenshot 2026-12-13 135840" src="https://github.com/user-attachments/assets/4b7faf6c-77bc-4683-b222-908cf657be2b" />

# Conclusion

- **Theoretical vs. Practical Validation:** A 64-bit doubleword provides $2^{64}$ unique bit patterns, allowing unsigned integers to span from `0` to $2^{64} - 1$ (`18,446,744,073,709,551,615`).
- **Compiler & ABI Alignment:** Cross-compiling with `riscv64-unknown-elf-gcc` demonstrated how C data types map directly to RV64 hardware register widths and standard `<math.h>` library functions (`powf`).






