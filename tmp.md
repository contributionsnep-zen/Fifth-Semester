# Chapter 4: Central Processing Unit (CPU)

## Computer Architecture Notes

### (Based on Syllabus)

---

# Chapter 4: Central Processing Unit (CPU)

## 4.1 Major Components of CPU, CPU Organization

## What is CPU?

The **Central Processing Unit (CPU)** is known as the **brain of the computer**. It executes instructions, performs calculations, and controls all operations of the computer.

**Main functions:**

- Fetch instructions from memory
    
- Decode instructions
    
- Execute instructions
    
- Store results
    

---

# Major Components of CPU

```
                +-----------------------+
                |         CPU           |
                |                       |
                | +------------------+  |
                | | Control Unit     |  |
                | +------------------+  |
                | | Arithmetic Logic |  |
                | | Unit (ALU)        | |
                | +------------------+  |
                | | Registers         | |
                | +------------------+  |
                +-----------------------+
```

---

## 1. Arithmetic Logic Unit (ALU)

The ALU performs:

- Arithmetic operations
    
    - Addition (+)
        
    - Subtraction (-)
        
    - Multiplication (*)
        
    - Division (/)
        
- Logical operations
    
    - AND
        
    - OR
        
    - NOT
        
    - XOR
        
    - Comparison (<, >, =)
        

### Example

```
5 + 3 = 8
```

ALU performs the calculation.

---

## 2. Control Unit (CU)

The Control Unit controls all activities inside the computer.

Functions:

- Fetch instruction from memory
    
- Decode instruction
    
- Generate control signals
    
- Coordinate ALU, memory and I/O devices
    

### Simple Flow

```
Memory
   ↓
Control Unit
   ↓
ALU
   ↓
Registers
```

---

## 3. Registers

Registers are **small, high-speed storage locations inside the CPU**.

They temporarily store:

- Instructions
    
- Addresses
    
- Data
    
- Intermediate results
    

### Common Registers

|Register|Purpose|
|---|---|
|PC (Program Counter)|Holds next instruction address|
|IR (Instruction Register)|Holds current instruction|
|MAR|Memory Address Register|
|MDR|Memory Data Register|
|AC|Accumulator|
|General Registers|Temporary data storage|

---

# CPU Organization

CPU organization describes how CPU components communicate.

```
          +--------------+
          | Control Unit |
          +------+-------+
                 |
     -------------------------
     |                       |
+----+----+           +------+------+
| Registers|----------|    ALU      |
+----------+           +------------+
```

Data moves through buses between registers and ALU under the control of the Control Unit.

---

# 4.2 Instruction Formats and Addressing Modes

# Instruction Format

Instruction format defines how an instruction is represented in binary.

Generally,

```
+---------+------------+
| Opcode  | Operand    |
+---------+------------+
```

Opcode → Operation to perform

Operand → Data or address

---

## Types of Instruction Formats

### One Address Instruction

```
ADD X
```

Meaning:

```
AC ← AC + M[X]
```

Example:

Accumulator = 5

Memory[X] = 3

Result:

```
AC = 8
```

---

### Two Address Instruction

```
ADD A,B
```

Meaning

```
A ← A + B
```

Example

```
A = 10
B = 5

Result:
A = 15
```

---

### Three Address Instruction

```
ADD A,B,C
```

Meaning

```
A ← B + C
```

Example

```
B = 4
C = 6

Result:
A = 10
```

---

# Addressing Modes

Addressing mode determines how the operand is obtained.

---

## 1. Immediate Addressing

Operand is inside the instruction.

Example

```
MOV R1,#20
```

Value stored:

```
R1 = 20
```

Advantages

- Fast
    
- No memory access needed
    

Disadvantages

- Limited operand size
    

---

## 2. Direct Addressing

Instruction contains the memory address.

Example

```
LOAD 500
```

Meaning

```
AC ← M[500]
```

---

## 3. Indirect Addressing

Instruction points to an address that contains another address.

```
Instruction
      ↓
Address 500
      ↓
Address 1000
      ↓
Actual Data
```

Requires two memory accesses.

---

## 4. Register Addressing

Operand is stored inside a register.

Example

```
ADD R1,R2
```

Very fast because registers are inside CPU.

---

## 5. Register Indirect Addressing

Register contains memory address.

```
R1 → Address 600 → Data
```

---

## 6. Indexed Addressing

Effective Address

```
EA = Base + Index
```

Example

```
Base = 100
Index = 20

EA = 120
```

Used in arrays.

---

# Data Transfer Instructions

Move data from one location to another.

Examples

```
MOV
LOAD
STORE
PUSH
POP
```

Example

```
MOV R1,R2
```

Copies contents of R2 into R1.

---

# Data Manipulation Instructions

Used for arithmetic and logical operations.

Examples

```
ADD
SUB
INC
DEC
AND
OR
XOR
NOT
```

Example

```
ADD R1,R2
```

Adds R2 into R1.

---

# Program Control Instructions

Used to change execution sequence.

Examples

```
JMP
CALL
RET
LOOP
BRANCH
```

Example

```
JMP 200
```

Program starts execution from address 200.

---

# Subroutines

A subroutine is a reusable block of code that performs a specific task.

Example

```
Main Program
     |
   CALL
     |
Subroutine
     |
   RETURN
     |
Main Program continues
```

---

## CALL Instruction

- Saves return address
    
- Transfers control to subroutine
    

---

## RETURN Instruction

Returns execution to the instruction following CALL.

---

# Program Interrupt

An interrupt is a signal that temporarily stops CPU execution to handle an important event.

```
Program Running
       |
Interrupt Occurs
       |
CPU saves state
       |
Interrupt Service Routine
       |
CPU restores state
       |
Program resumes
```

---

# Types of Interrupt

## 1. Hardware Interrupt

Generated by hardware devices.

Examples:

- Keyboard
    
- Mouse
    
- Timer
    
- Printer
    

---

## 2. Software Interrupt

Generated by executing an instruction.

Used for:

- Operating system services
    
- System calls
    

---

## 3. Internal Interrupt (Exception)

Generated by CPU itself.

Examples:

- Divide by zero
    
- Overflow
    
- Invalid instruction
    

---

## 4. External Interrupt

Generated outside CPU.

Examples:

- I/O devices
    
- Network cards
    
- Timers
    

---

# 4.3 RISC vs CISC

## RISC (Reduced Instruction Set Computer)

Uses a small set of simple instructions.

Examples:

- ARM
    
- MIPS
    
- RISC-V
    

### Characteristics

- Simple instructions
    
- Fixed instruction length
    
- Large register set
    
- Most instructions complete in one clock cycle
    
- Easy pipelining
    

### Advantages

- Faster execution
    
- Lower power consumption
    
- Simpler hardware
    
- Efficient pipelining
    

### Disadvantages

- Larger program size
    
- More instructions required for complex tasks
    

---

# CISC (Complex Instruction Set Computer)

Uses many complex instructions.

Example:

- x86 processors
    

### Characteristics

- Large instruction set
    
- Variable instruction length
    
- Complex addressing modes
    
- Memory-to-memory operations
    

### Advantages

- Smaller program size
    
- Powerful instructions
    
- Fewer instructions per program
    

### Disadvantages

- More complex hardware
    
- Higher power consumption
    
- Difficult pipelining
    
- Slower instruction decoding
    

---

# RISC vs CISC Comparison

|Feature|RISC|CISC|
|---|---|---|
|Instruction Set|Small|Large|
|Instruction Length|Fixed|Variable|
|Execution Time|Usually 1 clock cycle|Multiple clock cycles|
|Hardware|Simple|Complex|
|Registers|More|Fewer|
|Power Consumption|Low|Higher|
|Code Size|Larger|Smaller|
|Pipelining|Easy|Difficult|

---

# Overlapped Register Windows

Register windows improve procedure call performance by reducing memory access.

Instead of saving registers into memory:

```
Procedure A

Window 1

-----------------
Local Registers
Shared Registers
-----------------

CALL

Procedure B

Window 2

-----------------
Local Registers
Shared Registers
-----------------
```

Some registers overlap between adjacent windows.

Advantages:

- Faster subroutine calls
    
- Fewer memory accesses
    
- Improved CPU performance
    

---

# Exam Important Questions

### Short Questions

- Define CPU.
    
- List major components of CPU.
    
- What is ALU?
    
- What is Control Unit?
    
- Define instruction format.
    
- What is addressing mode?
    
- What is subroutine?
    
- What is interrupt?
    
- What is RISC?
    
- What is CISC?
    
- What are overlapped register windows?
    

---

# Long Questions

1. Explain major components and organization of CPU with diagram.
    
2. Explain different instruction formats with examples.
    
3. Explain various addressing modes with suitable examples.
    
4. Describe data transfer, data manipulation and program control instructions.
    
5. Explain subroutines with CALL and RETURN instructions.
    
6. Explain program interrupts and different types of interrupts.
    
7. Compare RISC and CISC with characteristics, advantages and disadvantages.
    
8. Explain overlapped register windows with neat diagram.
    

---

# Quick Revision

✔ CPU = ALU + Control Unit + Registers

✔ Instruction Format = Opcode + Operand

✔ Addressing Modes:

- Immediate
    
- Direct
    
- Indirect
    
- Register
    
- Register Indirect
    
- Indexed
    

✔ Instruction Categories:

- Data Transfer
    
- Data Manipulation
    
- Program Control
    

✔ Interrupt Types:

- Hardware
    
- Software
    
- Internal
    
- External
    

✔ RISC:

- Simple instructions
    
- Fixed length
    
- Fast
    
- Easy pipelining
    

✔ CISC:

- Complex instructions
    
- Variable length
    
- Smaller code
    
- Complex hardware
    

✔ Overlapped Register Windows:

- Faster procedure calls
    
- Less memory access
    
- Better performance
- 