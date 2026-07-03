# Chapter 4: Central Processing Unit

## 4.1 Major Components of CPU and CPU Organization

### Major Components:

#### 1. **Arithmetic Logic Unit (ALU)**
- **Function**: Performs arithmetic and logical operations
- **Operations**: Addition, Subtraction, AND, OR, XOR, Shifts
- **Input**: Two operands
- **Output**: Result and flags (Carry, Zero, Sign, Overflow)

#### 2. **Registers**
- **Accumulator (AC)**: Primary data register
- **Working Registers**: Temporary storage
- **Special Registers**: PC, IR, SP, etc.

#### 3. **Control Unit**
- **Function**: Directs all operations
- **Components**: Decoder, sequencer, timing circuits
- **Generates**: Control signals for each operation

#### 4. **Bus Interface**
- **Function**: Connects CPU to system bus
- **Enables**: Communication with memory and I/O

### CPU Organization (3 Main Approaches):

![[cpu-organization-in-computer-architecture-and-its-types-image1.png|379]]
#### 1. **Single Bus Organization**
```
┌──────────────────────────┐
│   Common Internal Bus    │
├──────────────────────────┤
│ AC    DR    AR    IR    PC│
│ │     │     │     │     │ │
│ └─────┴─────┴─────┴─────┘ │
│         ↓                 │
│      ┌─────────┐          │
│      │   ALU   │          │
│      └────┬────┘          │
│           │               │
│    ┌──────┴──────┐        │
└────┤             │────────┘
     └─ Memory/I/O─┘
```

**Advantages**: Simple, low cost
**Disadvantages**: Performance bottleneck

#### 2. **Dual Bus Organization**
```
┌────────────────────────────────────────┐
│  Bus A              Bus B               │
├────────────────────────────────────────┤
│ AC    DR            AR    IR    PC     │
│ │     │             │     │     │     │
│ └──┬──┴────────┬────┴─────┴─────┘     │
│    │           │                       │
│    └─ ALU ─────┘                       │
│         │                               │
│    ┌────┴────┐                         │
└────┤         │─────────────────────────┘
     └─ Memory/I/O ─┘
```

**Advantages**: Better performance, more parallelism

#### 3. **Triple Bus Organization**
```
Multiple independent buses for simultaneous transfers
Maximum performance but more complex
```

---

## 4.2 Instruction Formats, Addressing Modes, and Control

### Instruction Format Variations

#### 1. **One-Address Format**
```
┌──────────┬─────────────┐
│ Op Code  │  Address    │
│ (8 bits) │ (24 bits)   │
└──────────┴─────────────┘

Example: LOAD 1000 (Load AC with M[1000])
```

#### 2. **Two-Address Format**
```
┌──────────┬──────────┬──────────┐
│ Op Code  │ Address1 │ Address2 │
│ (6 bits) │(13 bits) │(13 bits) │
└──────────┴──────────┴──────────┘

Example: ADD A, B (A ← A + B)
```

#### 3. **Three-Address Format**
```
┌──────────┬──────────┬──────────┬──────────┐
│ Op Code  │ Address1 │ Address2 │ Address3 │
└──────────┴──────────┴──────────┴──────────┘

Example: ADD A, B, C (C ← A + B)
```

#### 4. **Zero-Address Format (Stack)**
```
┌──────────┬──────────────────┐
│ Op Code  │ Always uses TOS  │
└──────────┴──────────────────┘

Example: ADD (result = TOS1 + TOS2)
```

### Addressing Modes

| Mode                  | Notation | Example     | Effective Address | Notes                  |
| --------------------- | -------- | ----------- | ----------------- | ---------------------- |
| **Implied**           | OP       | CLA         | —                 | No address field       |
| **Immediate**         | OP # N   | ADD #5      | N                 | Operand in instruction |
| **Register**          | OP Ri    | ADD R1      | R1                | Operand in register    |
| **Direct**            | OP A     | ADD 100     | A                 | Operand at address A   |
| **Indirect**          | OP @A    | ADD @100    | M[A]              | Address at location A  |
| **Register Indirect** | OP @Ri   | ADD @R1     | M[R1]             | Address in register    |
| **Displacement**      | OP A, Ri | ADD 100, R1 | A + R1            | Index addressing       |
| **Stack**             | OP —     | ADD         | TOS               | Top of stack           |
[indirect,direct,immediate-addressing-mode](indirect,direct,immediate-addressing-mode.md)

### Data Transfer Instructions

| Instruction | Operation                 | Type              |
| ----------- | ------------------------- | ----------------- |
| LOAD (LDA)  | AC ← M[EA]                | Load accumulator  |
| STORE (STA) | M[EA] ← AC                | Store accumulator |
| MOVE        | R1 ← R2                   | Register move     |
| PUSH        | SP ← SP - 1; M[SP] ← Data | Stack push        |
| POP         | Data ← M[SP]; SP ← SP + 1 | Stack pop         |
|             |                           |                   |
[What LDA and STA does?](lda_sta.md)
### Data Manipulation Instructions

| Instruction | Operation           |
| ----------- | ------------------- |
| ADD         | AC ← AC + M[EA]     |
| SUB         | AC ← AC - M[EA]     |
| AND         | AC ← AC ∧ M[EA]     |
| OR          | AC ← AC ∨ M[EA]     |
| XOR         | $$AC ← AC ⊕ M[EA]$$ |
| SHIFT       | AC ← AC << or >>    |
| INCREMENT   | AC ← AC + 1         |

### Program Control Instructions

| Instruction | Operation | Purpose |
|-------------|-----------|---------|
| BUN (JUMP) | PC ← EA | Unconditional branch |
| BZ | if AC = 0, PC ← EA | Branch if zero |
| BNZ | if AC ≠ 0, PC ← EA | Branch if not zero |
| CALL | Save PC, PC ← EA | Subroutine call |
| RET | PC ← saved address | Return from subroutine |
| HLT | Stop execution | Halt |

### Subroutines: Call and Return

**Call Operation**:
```
CALL SUBROUTINE
├─ Save return address: M[0] ← PC
├─ PC ← SUBROUTINE_ADDRESS
└─ Execute subroutine

Example:
Main Program:
  0: LOAD A       PC=0
  1: CALL SUB     PC=1 → Save PC=2, PC=100
  2: ADD B        (After return)

Subroutine at 100:
  100: ...
  110: RET         PC=M[0]=2
```

**Return Operation**:
```
RET (Return)
├─ Load return address from stack or saved location
└─ PC ← saved_address
```

### Program Interrupt

**Interrupt**: An external signal that disrupts normal execution

**Interrupt Sources**:
1. **External Hardware Interrupts**: Devices (printer, timer)
2. **Internal Interrupts**: Errors (divide by zero, overflow)
3. **Software Interrupts**: Special instructions

**Interrupt Processing**:
```
Normal Execution
    ↓
Interrupt Signal Received
    ↓
Check Interrupt Enable Flag
    ↓ (If enabled)
Save Program Status:
├─ Save PC
├─ Save Flags
└─ Save Current State
    ↓
Load ISR Address
    ↓
Execute ISR
    ↓
Restore Program Status
    ↓
Continue Execution
```

### Types of Interrupt

#### 1. **Maskable Interrupts**
- Can be disabled by clearing enable flag
- Examples: I/O device interrupts, timer interrupts

#### 2. **Non-Maskable Interrupts**
- Cannot be disabled
- Examples: Power failure, memory error

#### 3. **Priority Interrupts**
- Different priority levels
- Higher priority interrupts lower priority
- Handled in order of priority

---

## 4.3 RISC vs CISC Architecture

### CISC (Complex Instruction Set Computer)

**Characteristics**:
1. **Complex Instructions**: Perform multiple operations
2. **Fewer Instructions Needed**: Higher-level operations
3. **Variable Instruction Length**: 1-10+ bytes
4. **Complex Addressing Modes**: 10-15+ modes
5. **Slow Instruction Fetch/Decode**: Complex decoding

**Examples**: x86, Intel 8086, Motorola 68000

**Pros**:
- Fewer instructions for complex operations
- High code density
- Backward compatible
- Utilizes complex addressing modes

**Cons**:
- Complex hardware design
- Slow cycle time
- Inefficient pipeline due to variable lengths
- Difficult to parallelize

**Example Instruction**:
```
Multiply and Add:
MUL AC, [M[AX + 4]]    (One instruction does multiple operations)
```

### RISC (Reduced Instruction Set Computer)

**Characteristics**:
1. **Simple Instructions**: One operation per instruction
2. **Large Number of Instructions**: More code for same task
3. **Fixed Instruction Length**: Usually 32-bits
4. **Simple Addressing Modes**: 3-5 modes
5. **Fast Instruction Fetch/Decode**: Simple decoding
6. **Load/Store Architecture**: Separate memory access instructions

**Examples**: ARM, MIPS, PowerPC, SPARC, RISC-V

**Pros**:
- Simple hardware design
- Fast cycle time
- Efficient pipelining
- Easy to parallelize
- Lower power consumption

**Cons**:
- More instructions needed
- Larger code size
- Lower code density
- More memory bandwidth needed

**Example Instructions**:
```
LOAD R1, [AX + 4]      (Load into register)
MUL R2, R1             (Multiply)
ADD R2, AC             (Add)
STORE [BX], R2         (Store result)
```

### Comparison Table

| Feature                    | CISC                                             | RISC                                                |
| -------------------------- | ------------------------------------------------ | --------------------------------------------------- |
| Feature                    | RISC (Reduced Instruction Set Computer)          | CISC (Complex Instruction Set Computer)             |
| **Instruction length**     | **Fixed length** (usually 32 bits)               | **Variable length** (can be 1, 2, 4, or more bytes) |
| **Number of instructions** | **Small, simple instruction set**                | **Large, complex instruction set**                  |
| **Execution**              | Most instructions execute in **one clock cycle** | Instructions may take **multiple clock cycles**     |
| **Addressing modes**       | Few                                              | Many                                                |
| **Hardware complexity**    | Simpler                                          | More complex                                        |
|                            |                                                  |                                                     |
### Overlapped Register Windows

**Purpose**: Reduce overhead of subroutine calls and returns

**Concept**: Multiple register sets, one per subroutine level

**Register Organization**:
```
Global Registers (Shared)
    │
    ├─→ Register Set 1 (Main)
    │
    ├─→ Register Set 2 (Subroutine 1)
    │
    └─→ Register Set 3 (Subroutine 2)
```

**Advantages**:
- No need to save/restore registers
- Faster subroutine calls
- More registers for local variables

**Example**:
```
CALL SUB1
├─ Switch to Register Set 2 (no save needed)
└─ Continue execution

CALL SUB2 (from SUB1)
├─ Switch to Register Set 3 (no save needed)
└─ Continue execution
```

**Used in**: SPARC, RISC architectures

---

## Key Questions & Answers

### Q1: Differentiate RISC and CISC
**Ans**: CISC has complex, variable-length instructions with many addressing modes, providing high code density but complex hardware. RISC has simple, fixed-length instructions with few addressing modes, enabling fast execution and simple hardware but requiring more code.

### Q2: What are addressing modes?
**Ans**: Addressing modes specify how to find the operand for an instruction. They include implied, immediate, register, direct, indirect, displacement, indexed, and stack modes.

### Q3: Explain subroutine call and return
**Ans**: Call saves the return address (usually to stack) and transfers control to the subroutine. Return retrieves the saved address and transfers control back to the caller, resuming execution.

### Q4: What are interrupts and their types?
**Ans**: Interrupts <mark>temporarily</mark> halt execution to handle events. Maskable interrupts can be disabled, <span style="background-color: lightgreen;">non-maskable</span> cannot. Priority interrupts have different priority levels handled in order.

---

## Summary
- CPU contains ALU, registers, control unit, and bus interface
- Multiple organization approaches: single/dual/triple bus
- Instruction formats vary: one/two/three/zero-address
- Addressing modes provide flexibility in operand specification
- Subroutines use call/return mechanism with stack
- Interrupts handle urgent events asynchronously
- RISC: Simple, fast, efficient; CISC: Complex, dense, backward compatible
- Register windows reduce subroutine overhead in RISC
