# Assignment IV

1. Design a pipelined floating-point adder/subtractor with 4 stages. Show the timing diagram for the operation:
2. (5.25 × 10²) + (3.75 × 10¹).
3. Explain how matrix multiplication is optimized using vector operations. Use a 2×2 matrix example with vector registers.
4. Explain Flynn’s Classification (SISD, SIMD, MISD, MIMD) with real-world examples for each.
5. Explain the three types of pipeline conflicts (structural, data, control) with examples and also give their solution.
6. Evaluate X = A*B+C*D+E*F using 3, 2, 1, and 0 address instructions.

# Computer Architecture
**Faculty of Engineering**
**Full Marks: 60 | Pass Marks: 24 | Time: 3 Hours**

> *Candidates are required to give their answers in their own words as far as practicable.*

---

## Section B — Short Answer Questions
### [4 Marks Each]

---

### Q1. Design a pipelined floating-point adder/subtractor with 4 stages. Show the timing diagram for the operation: (5.25 × 10²) + (3.75 × 10¹).

A **Pipelined Floating-Point Adder/Subtractor** divides the addition/subtraction
process into 4 pipeline stages, allowing multiple operations to overlap.

---

**4 Pipeline Stages:**

| Stage | Name                    | Operation                                              |
|-------|-------------------------|--------------------------------------------------------|
| S1    | Compare Exponents       | Find difference of exponents: ΔE = E1 − E2            |
| S2    | Align Mantissas         | Shift smaller mantissa right by ΔE positions           |
| S3    | Add/Subtract Mantissas  | Perform actual addition or subtraction of mantissas    |
| S4    | Normalize Result        | Adjust exponent and mantissa to standard form          |

---

**Worked Example: (5.25 × 10²) + (3.75 × 10¹)**

- Operand A = 5.25 × 10²
- Operand B = 3.75 × 10¹

```
S1 — Compare Exponents:
     E1 = 2,  E2 = 1
     ΔE = 2 − 1 = 1

S2 — Align Mantissas:
     Shift B's mantissa right by 1:
     3.75 × 10¹  →  0.375 × 10²

S3 — Add Mantissas:
     5.25 × 10²
  +  0.375 × 10²
  ─────────────
  =  5.625 × 10²

S4 — Normalize:
     Result = 5.625 × 10²  (already normalized)
```

**Final Result: 5.625 × 10²**

---

**Timing Diagram (for 3 consecutive operations I1, I2, I3):**

```
Clock Cycle →   1     2     3     4     5     6
               ─────────────────────────────────────
I1 (Op 1)  :   S1    S2    S3    S4
I2 (Op 2)  :         S1    S2    S3    S4
I3 (Op 3)  :               S1    S2    S3    S4
```

- Without pipeline: 3 ops × 4 cycles = **12 clock cycles**
- With pipeline: 4 + (3−1) = **6 clock cycles**
- **Speedup = 12/6 = 2×** for 3 operations

---

### Q2. Explain how matrix multiplication is optimized using vector operations. Use a 2×2 matrix example with vector registers.

**Matrix Multiplication** involves multiply-accumulate operations across rows and columns.
Traditional scalar processors handle one element at a time, while **vector processors**
process entire rows/columns in a single instruction using **vector registers**.

---

**Scalar vs Vector Approach:**

| Approach | Operations per result element | Total ops (2×2) |
|----------|-------------------------------|-----------------|
| Scalar   | 2 MUL + 1 ADD (each element)  | 12 operations   |
| Vector   | 1 VMUL + 1 VADD (per row)     | 4 operations    |

---

**Example: C = A × B where A and B are 2×2 matrices**

```
    | 1  2 |       | 5  6 |
A = |      |   B = |      |
    | 3  4 |       | 7  8 |
```

**Computing C[0][0] and C[0][1] (Row 0 of C):**

```
Scalar method:
  C[0][0] = (1×5) + (2×7) = 5 + 14 = 19
  C[0][1] = (1×6) + (2×8) = 6 + 16 = 22
  (4 multiplications + 2 additions = 6 operations)

Vector method:
  VR1 = [1, 2]         ← Load Row 0 of A into vector register
  VR2 = [5, 7]         ← Load Col 0 of B into vector register
  VR3 = [6, 8]         ← Load Col 1 of B into vector register

  VMUL VR4, VR1, VR2   → VR4 = [1×5, 2×7] = [5, 14]
  VSUM VR4             → C[0][0] = 5 + 14 = 19

  VMUL VR5, VR1, VR3   → VR5 = [1×6, 2×8] = [6, 16]
  VSUM VR5             → C[0][1] = 6 + 16 = 22
```

**Full result:**

```
    | 19  22 |
C = |        |
    | 43  50 |
```

**Key Optimizations:**
1. **VMUL** — multiplies two vectors element-wise in one instruction
2. **VSUM / Horizontal Reduce** — sums all elements of a vector register
3. **VLOAD/VSTORE** — loads an entire row/column in one memory operation
4. **Loop unrolling** — eliminates loop overhead for small matrices

> Vector operations reduce instruction count and exploit **data-level parallelism (DLP)**,
> making matrix computations significantly faster in DSPs, GPUs, and scientific processors.

---

### Q3. Explain Flynn's Classification (SISD, SIMD, MISD, MIMD) with real-world examples for each.

**Flynn's Classification (1966)** categorizes computer architectures based on the number
of concurrent **Instruction Streams (I)** and **Data Streams (D)**.

---

```
                   Single Data    |    Multiple Data
                ─────────────────────────────────────
Single Instr.  |     SISD        |       SIMD        |
Multiple Instr.|     MISD        |       MIMD        |
```

---

**1. SISD — Single Instruction, Single Data**

- One instruction operates on one data element at a time.
- Classical **Von Neumann** sequential architecture.
- **No parallelism** at instruction or data level.

```
  Instruction Stream:  I1 → I2 → I3 → ...
  Data Stream:         D1 → D2 → D3 → ...
```

> **Real-world Example:** Traditional single-core processors (Intel 8086, early Pentium).
> A single CPU executing a loop serially.

---

**2. SIMD — Single Instruction, Multiple Data**

- One instruction operates on **multiple data elements simultaneously**.
- Exploits **Data-Level Parallelism (DLP)**.

```
  Instruction:  ADD
  Data:         [D1, D2, D3, D4]  →  [D1+k, D2+k, D3+k, D4+k]
                (processed in parallel)
```

> **Real-world Examples:**
> - **GPU (NVIDIA CUDA cores)** — same shader applied to thousands of pixels
> - **Intel SSE/AVX** — vector instructions on multimedia data
> - **Array processors** used in image/signal processing

---

**3. MISD — Multiple Instruction, Single Data**

- Multiple instructions operate on the **same data stream**.
- Theoretically defined; **rarely implemented** in practice.
- Sometimes used in **fault-tolerant systems** (redundant computation for verification).

```
  Data:          D1 ─────────────────────
                     ↓       ↓       ↓
  Instructions:  I1(D1)  I2(D1)  I3(D1)
```

> **Real-world Example:**
> - **Space Shuttle flight control** — multiple processors verify same data independently
> - **Cryptanalysis pipelines** where same ciphertext is processed by different algorithms

---

**4. MIMD — Multiple Instruction, Multiple Data**

- Multiple processors execute **different instructions on different data simultaneously**.
- Most powerful and widely used parallel architecture today.
- Supports **Thread-Level Parallelism (TLP)**.

```
  Processor 1:  I1(D1)    Processor 2:  I3(D3)
  Processor 2:  I2(D2)    Processor 4:  I4(D4)
                (all execute independently)
```

> **Real-world Examples:**
> - **Multi-core CPUs** (Intel Core i9, AMD Ryzen) — each core runs different threads
> - **Distributed systems / Clusters** (Google data centers, Hadoop clusters)
> - **Shared-memory multiprocessors** (SMP systems)

---

**Summary Table:**

| Class | Instruction | Data     | Parallelism  | Example               |
|-------|-------------|----------|--------------|-----------------------|
| SISD  | Single      | Single   | None         | Single-core CPU       |
| SIMD  | Single      | Multiple | Data-level   | GPU, SSE/AVX          |
| MISD  | Multiple    | Single   | Redundant    | Fault-tolerant systems|
| MIMD  | Multiple    | Multiple | Full         | Multi-core, Clusters  |

---

### Q4. Explain the three types of pipeline conflicts (structural, data, control) with examples and also give their solutions.

**Pipeline Hazards (Conflicts)** are conditions that prevent the next instruction in the
pipeline from executing in its designated clock cycle, causing the pipeline to **stall**.

---

**1. Structural Hazard**

**Definition:** Occurs when two instructions need the **same hardware resource** at the
same time.

**Example:**
```
  Pipeline with single memory unit:
  I1: LOAD R1, [1000]   → Accesses memory in MEM stage (cycle 4)
  I2: ADD R2, R3, R4    → Also needs instruction fetch from memory (cycle 4)
                           ← CONFLICT! Both need memory simultaneously
```

**Solutions:**
- **Resource duplication** — Use separate instruction cache (I-cache) and data
  cache (D-cache)
- **Pipeline stalling (bubble insertion)** — Delay one instruction by inserting NOP
- **Multi-ported memory** — Allow simultaneous read/write operations

---

**2. Data Hazard**

**Definition:** Occurs when an instruction depends on the **result of a previous
instruction** that has not yet completed (Read After Write — RAW).

**Types:** RAW (True), WAR (Anti), WAW (Output)

**Example (RAW — most common):**
```
  I1: ADD  R1, R2, R3   ← Writes result to R1 (available after WB, cycle 5)
  I2: SUB  R4, R1, R5   ← Reads R1 in ID stage (cycle 3) — STALE VALUE!
```

```
Timing:
  Cycle:    1    2    3    4    5
  I1:       IF   ID   EX   MEM  WB
  I2:       ─    IF   ID ← reads R1 here (still old value!)
```

**Solutions:**
- **Forwarding / Data Bypassing** — Route result directly from EX/MEM output
  back to EX input without waiting for WB:
  ```
  I1 EX result → forwarded directly to I2 EX input (no stall)
  ```
- **Pipeline stalling (NOP insertion)** — Insert 2 bubble cycles between I1 and I2
- **Compiler reordering** — Place independent instructions between dependent ones

---

**3. Control Hazard (Branch Hazard)**

**Definition:** Occurs when a **branch instruction** changes the PC, but the pipeline
has already fetched subsequent (wrong path) instructions.

**Example:**
```
  I1: BEQ  R1, R2, LABEL   ← Branch decided in EX stage (cycle 3)
  I2: ADD  R3, R4, R5       ← Fetched speculatively (cycle 2) — may be WRONG
  I3: SUB  R5, R6, R7       ← Fetched speculatively (cycle 3) — may be WRONG
```

**Solutions:**

| Method                   | Description                                           |
|--------------------------|-------------------------------------------------------|
| **Branch Flushing**      | Discard wrong-path instructions; insert NOPs (bubbles)|
| **Delayed Branching**    | Execute one useful instruction after branch (branch delay slot)|
| **Branch Prediction**    | Predict taken/not-taken; flush only if wrong          |
| **Static Prediction**    | Always predict not-taken (simpler hardware)           |
| **Dynamic Prediction**   | Use Branch History Table (BHT) / 2-bit predictor     |

**Branch Prediction Timing (if prediction correct):**
```
  Cycle:    1    2    3    4    5
  BEQ:      IF   ID   EX   MEM  WB
  I_pred:   ─    IF   ID   EX   MEM   ← No stall if prediction correct!
```

---

**Summary:**

| Hazard     | Cause                        | Key Solution                 |
|------------|------------------------------|------------------------------|
| Structural | Resource conflict            | Duplication, stalling        |
| Data       | Instruction data dependency  | Forwarding, reordering       |
| Control    | Branch changes PC            | Branch prediction, flushing  |

---

### Q5. Evaluate X = A*B + C*D + E*F using 3, 2, 1, and 0 address instructions.

The expression **X = A*B + C*D + E*F** requires 5 operations:
3 multiplications and 2 additions.

---

**3-Address Instructions**
*(Format: OP  dest, src1, src2)*

Each instruction specifies two sources and one destination explicitly.

```
MUL  T1, A, B       ; T1 = A * B
MUL  T2, C, D       ; T2 = C * D
ADD  T3, T1, T2     ; T3 = T1 + T2 = A*B + C*D
MUL  T4, E, F       ; T4 = E * F
ADD  X,  T3, T4     ; X  = T3 + T4 = A*B + C*D + E*F
```
**Total Instructions: 5**

---

**2-Address Instructions**
*(Format: OP  dest/src1, src2  →  dest = dest OP src2)*

The destination also serves as one of the sources; result overwrites first operand.

```
MOV  R1, A          ; R1 = A
MUL  R1, B          ; R1 = A * B
MOV  R2, C          ; R2 = C
MUL  R2, D          ; R2 = C * D
ADD  R1, R2         ; R1 = A*B + C*D
MOV  R2, E          ; R2 = E
MUL  R2, F          ; R2 = E * F
ADD  R1, R2         ; R1 = A*B + C*D + E*F
MOV  X,  R1         ; X  = result
```
**Total Instructions: 9**

---

**1-Address Instructions**
*(Format: OP  src  →  Accumulator (AC) is implicit destination)*

All operations use the **Accumulator** (AC) as one operand and destination.

```
LOAD   A            ; AC = A
MUL    B            ; AC = A * B
STORE  T1           ; T1 = AC  (save A*B)
LOAD   C            ; AC = C
MUL    D            ; AC = C * D
ADD    T1           ; AC = A*B + C*D
STORE  T2           ; T2 = AC  (save partial sum)
LOAD   E            ; AC = E
MUL    F            ; AC = E * F
ADD    T2           ; AC = A*B + C*D + E*F
STORE  X            ; X  = AC
```
**Total Instructions: 11**

---

**0-Address Instructions**
*(Stack-based: Format: OP  →  operands popped from stack, result pushed)*

All operands are implicitly on the **stack (TOS = Top of Stack)**.

```
PUSH   A            ; Stack: [A]
PUSH   B            ; Stack: [A, B]
MUL                 ; Pop A,B → Push A*B        Stack: [A*B]
PUSH   C            ; Stack: [A*B, C]
PUSH   D            ; Stack: [A*B, C, D]
MUL                 ; Pop C,D → Push C*D        Stack: [A*B, C*D]
ADD                 ; Pop A*B, C*D → Push sum   Stack: [A*B+C*D]
PUSH   E            ; Stack: [A*B+C*D, E]
PUSH   F            ; Stack: [A*B+C*D, E, F]
MUL                 ; Pop E,F → Push E*F        Stack: [A*B+C*D, E*F]
ADD                 ; Pop both → Push final sum Stack: [A*B+C*D+E*F]
POP    X            ; X = result               Stack: []
```
**Total Instructions: 12**

---

**Comparison Summary:**

| Instruction Type | No. of Instructions | Address Bits | Example Architecture     |
|------------------|---------------------|--------------|--------------------------|
| 3-Address        | 5                   | Most bits    | RISC (MIPS, ARM)         |
| 2-Address        | 9                   | Moderate     | x86 (Intel)              |
| 1-Address        | 11                  | Few          | Early accumulators       |
| 0-Address        | 12                  | None         | Stack machines (JVM, HP) |

> **Key Insight:** As address count decreases, the number of instructions increases,
> but individual instruction length (in bits) decreases. There is a **trade-off between
> instruction count and instruction length**.

---

*— End of Section B —*
