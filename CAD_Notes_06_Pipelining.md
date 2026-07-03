# Chapter 6: Pipelining
[what is pipelining?](pipelining)

## 6.1 Parallel Processing and Flynn's Classification

### Parallel Processing

**Definition**: Performing multiple operations simultaneously to increase throughput

**Goals**:
- Increase processing speed
- Improve performance/cost ratio
- Handle larger data sets

### Multiple Functional Units

**Concept**: Using separate hardware units for different operations

**Example**:
```
Traditional (Sequential):
Input → [ALU] → [Multiplier] → Output
Time: T1 + T2 = 2T

Parallel (Multiple Units):
Input → [ALU] ─┐
               ├─→ Results
Input → [MUL] ─┘
Time: MAX(T1, T2) ≈ T (if balanced)
```

**Functional Unit Examples**:
- Integer ALU
- Floating-point unit
- Load/Store unit
- Branch unit

---

## 6.2 Pipelining: Concept, Speedup, and Examples

### Pipelining Concept

**Definition**: Dividing instruction execution into stages and overlapping execution of multiple instructions

**Analogy**: Assembly line manufacturing
```
Traditional:
Instruction 1: [Fetch] → [Decode] → [Execute] → [Write]
                   ↓        ↓         ↓         ↓
               Inst 1 starts and completes before Inst 2 starts

Pipelined:
Cycle: 1   2   3   4   5
       │   │   │   │   │
Inst1: │F  │D  │E  │W  │
       │   │   │   │   │
Inst2: │   │F  │D  │E  │W│
       │   │   │   │   │
Inst3: │   │   │F  │D  │E│W
       │   │   │   │   │
Multiple instructions processed simultaneously
```

### Pipeline Stages

**Typical 4-Stage Pipeline**:

1. **FETCH (F)**: Fetch instruction from memory
   - AR ← PC
   - Read memory
   - Update PC

2. **DECODE (D)**: Decode instruction and fetch operands
   - Extract operation code
   - Fetch source operands
   - Setup for execution

3. **EXECUTE (E)**: Perform operation
   - ALU operations
   - Address calculations
   - Memory access

4. **WRITE-BACK (W)**: Write results
   - Store to registers
   - Write to memory
   - Update status flags

### Speedup Equation

**Without Pipeline**:
- Time for n instructions = n × k × τ
- k = number of stages
- τ = delay per stage

**With Pipeline** (ideal conditions):
- Time for n instructions ≈ (n + k - 1) × τ

**Speedup Factor**:
```
Speedup = (n × k × τ) / ((n + k - 1) × τ)
        = (n × k) / (n + k - 1)

For large n: Speedup ≈ k (number of stages)
```

**Example**:
```
Without pipeline (k=4 stages, n=10 instructions):
Time = 10 × 4 = 40 units

With pipeline:
Time = (10 + 4 - 1) = 13 units

Speedup = 40/13 ≈ 3.08 ≈ k=4
```

### Floating Point Addition with Pipeline

**Operation**: A + B where both are 32-bit floating point numbers

**Steps**:
1. **Exponent Subtraction**: Compare exponents, align mantissas
2. **Mantissa Addition**: Add aligned mantissas
3. **Normalization**: Adjust result to proper form
4. **Rounding**: Round result to 32 bits

**Pipelined Execution**:
```
Stage 1: Exponent subtraction & alignment
         └─→ [Pipeline Register 1]

Stage 2: Mantissa addition
         └─→ [Pipeline Register 2]

Stage 3: Normalization
         └─→ [Pipeline Register 3]

Stage 4: Rounding
         └─→ Final Result

Multiple FP additions processed in parallel stages
```

---

## 6.3 Instruction Level Pipelining

### Three-Stage Instruction Pipeline

**Stages**:
1. **S1 - Fetch**: Read instruction from memory
2. **S2 - Decode/Operand Fetch**: Decode and get operands
3. **S3 - Execute/Write**: Execute and write result

**Execution Timeline**:
```
Time:   1   2   3   4   5   6
        │   │   │   │   │   │
Inst1: │S1 │S2 │S3 │   │   │
       │   │   │   │   │   │
Inst2: │   │S1 │S2 │S3 │   │
       │   │   │   │   │   │
Inst3: │   │   │S1 │S2 │S3 │
       │   │   │   │   │   │
Inst4: │   │   │   │S1 │S2 │S3│
```

**Throughput**: 1 instruction per cycle (after pipeline fills)

### Four-Stage Instruction Pipeline

**Stages**:
1. **S1 - Fetch (IF)**: Instruction Fetch
   - Read instruction from memory
   - Update PC

2. **S2 - Decode (ID)**: Instruction Decode/Register fetch
   - Parse operation code
   - Fetch source registers

3. **S3 - Execute (EX)**: Execute
   - ALU operation
   - Address calculation
   - Branch resolution

4. **S4 - Memory/Write (MEM/WB)**: Memory access or Write result
   - Load/Store from/to memory
   - Write to destination register

**Execution Timeline**:
```
Time:   1   2   3   4   5   6   7
        │   │   │   │   │   │   │
Inst1: │IF │ID │EX │MEM│   │   │
       │   │   │   │   │   │   │
Inst2: │   │IF │ID │EX │MEM│   │
       │   │   │   │   │   │   │
Inst3: │   │   │IF │ID │EX │MEM│
       │   │   │   │   │   │   │
Inst4: │   │   │   │IF │ID │EX │MEM│
```

**Pipeline Registers**:
- **IF/ID**: Instruction and PC
- **ID/EX**: Operands and control signals
- **EX/MEM**: ALU result and data
- **MEM/WB**: Memory data and results

### Data Dependency

**Definition**: When one instruction depends on results of previous instruction

**Types**:

#### 1. **Read After Write (RAW)** - True Dependency
```
Instruction 1: ADD R1, R2, R3    (R1 ← R2 + R3)
Instruction 2: SUB R4, R1, R5    (R4 ← R1 - R5)  ← Depends on R1
              └─→ Must wait for R1 to be written
```

#### 2. **Write After Read (WAR)** - Antidependency
```
Instruction 1: ADD R1, R2, R3    (Reads R2, R3)
Instruction 2: ADD R2, R4, R5    (Writes R2)
              └─→ Must wait to preserve R2 value
```

#### 3. **Write After Write (WAW)** - Output Dependency
```
Instruction 1: ADD R1, R2, R3    (Writes R1)
Instruction 2: ADD R1, R4, R5    (Writes R1)
              └─→ Result order must be preserved
```

### Pipeline Conflicts and Solutions

#### **Conflict 1: Structural Hazards**
Problem: Resource conflict (same hardware needed)

**Example**:
```
Instruction trying to access memory while previous instruction
also accessing memory (only one memory port)
```

**Solution**:
- Duplicate resources (add extra ALU, memory ports)
- Stall pipeline until resource available

#### **Conflict 2: Data Hazards**
Problem: Data dependency between instructions

**Example**:
```
ADD R1, R2, R3      (Write R1 at cycle 4)
SUB R4, R1, R5      (Read R1 at cycle 2) ← Needs R1 before ready
```

**Solutions**:

**a) Stalling**:
```
Pipeline stalls 2 cycles to wait for data
Time cost: 2 cycles per conflict
```

**b) Forwarding (Bypassing)**:
```
Forward data from EX or MEM stage directly to next instruction
Time cost: 0 cycles
Example:
    Inst1 EX output → Bypass → Inst2 input
```

**c) Register Renaming**:
```
Use different register name to avoid dependency
Original: ADD R1, R2, R3; SUB R4, R1, R5
Renamed:  ADD R1, R2, R3; SUB R4, R6, R5  (R6 = R1 copy)
```

#### **Conflict 3: Control Hazards**
Problem: Pipeline doesn't know which instruction to fetch next

**Example**:
```
Instruction: BNZ (Branch if Not Zero)
└─→ May branch or fall through, unknown until execute stage
```

**Solutions**:

**a) Branch Prediction**:
```
Predict branch taken or not taken
If correct: No delay
If wrong: Flush pipeline, fetch from correct address
```

**b) Delayed Branch**:
```
Execute instructions after branch before branch takes effect
Branch Instruction
Delay Slot 1 (Always executed)
Delay Slot 2 (Always executed)
Target/Next instruction
```

**c) Branch Lookahead**:
```
Compute branch result early in pipeline
Fetch next instruction sooner
```

---

## 6.4 Vector Processing

### Definition
Vector processing: Performing same operation on multiple data elements simultaneously

**Vector**: Collection of data elements (e.g., array)

### Vector Operations

**Scalar Operation**:
```
For i = 1 to N:
    C(i) = A(i) + B(i)    ← N iterations
Time: N cycles
```

**Vector Operation**:
```
C = A + B  ← Single instruction for entire vectors
Time: 1 cycle
```

### Vector Processor Architecture

```
┌───────────────────────────────┐
│  Vector Processor             │
├───────────────────────────────┤
│                               │
│  ┌──────────────────────────┐ │
│  │ Vector Registers         │ │
│  │ (64-256 elements each)   │ │
│  └──────────────────────────┘ │
│          ↕                    │
│  ┌──────────────────────────┐ │
│  │ Vector ALU (Pipeline)    │ │
│  │ Process multiple elems   │ │
│  └──────────────────────────┘ │
│          ↕                    │
│  ┌──────────────────────────┐ │
│  │ Memory Subsystem         │ │
│  │ High bandwidth           │ │
│  └──────────────────────────┘ │
│                               │
└───────────────────────────────┘
```

### Applications

1. **Scientific Computing**: Matrix operations, differential equations
2. **Image Processing**: Pixel manipulation, filters
3. **Signal Processing**: FFT, convolution
4. **Database**: Batch operations
5. **Graphics**: Vertex transformation, rendering

### Matrix Multiplication

**Scalar Approach**:
```
for i = 1 to m
    for j = 1 to n
        for k = 1 to p
            C(i,j) += A(i,k) * B(k,j)
Time: m×n×p multiplications + additions
```

**Vector Approach**:
```
C = A × B  (using vector operations)
Can process multiple rows/columns in parallel
Time: Significantly reduced with pipelined vector ALU
```

**Example Result**:
```
Matrix A (4×4) × Matrix B (4×4) → Result (4×4)

Vector processing can compute multiple dot products
simultaneously using vector ALU.
```

---

## Key Questions & Answers

### Q1: Explain pipelining with example
**Ans**: Pipelining divides instruction execution into stages and overlaps multiple instructions. For a 4-stage pipeline with n instructions, speedup is approximately 4 (number of stages). Traditional execution: n×4 time units; Pipelined: (n+3) time units.

### Q2: What are pipeline hazards?
**Ans**: Three types: Structural (resource conflicts), Data (dependencies), and Control (branch decisions). Solutions include stalling, forwarding, branch prediction, and delayed branches.

### Q3: Differentiate 3-stage and 4-stage pipelines
**Ans**: 3-stage: Fetch → Decode → Execute/Write. 4-stage: Fetch → Decode → Execute → Memory/Write. 4-stage allows better parallelism with separate execute and memory stages.

### Q4: What is vector processing?
**Ans**: Performing the same operation on multiple data elements simultaneously. Uses vector registers and pipelined ALUs, particularly effective for matrix operations and scientific computing.

---

## Summary
- Pipelining increases throughput by overlapping instruction execution
- Flynn's classification: SISD, SIMD, MISD, MIMD
- Speedup factor ≈ number of pipeline stages (ideal case)
- Data hazards: RAW, WAR, WAW dependencies
- Hazard solutions: Stalling, forwarding, branch prediction
- Vector processing performs operations on multiple elements simultaneously
- Used extensively in scientific computing, graphics, and signal processing
