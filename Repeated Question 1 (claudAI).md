# Computer Architecture & Design — Exam Preparation Notes

**Full Marks:** 80 | **Pass Marks:** 24

---

## 📝 Quick Revision Table — Highly Repeated Topics

| Unit    | Topic                            | Times Repeated |
| ------- | -------------------------------- | -------------- |
| Unit 1  | Architecture vs Organization     | ⭐⭐⭐ 3 times    |
| Unit 3  | Common Bus System                | ⭐⭐⭐ 3 times    |
| Unit 3  | Instruction Cycle + Interrupts   | ⭐⭐⭐ 3 times    |
| Unit 4  | RISC vs CISC                     | ⭐⭐⭐ 3 times    |
| Unit 5  | Hardwired vs Microprogrammed     | ⭐⭐⭐ 3 times    |
| Unit 7  | Booth's Algorithm                | ⭐⭐⭐ 3 times    |
| Unit 8  | Cache Memory & Mapping           | ⭐⭐⭐ 3 times    |
| Unit 2  | Shift Micro-operations           | ⭐⭐ 2 times     |
| Unit 4  | Addressing Modes                 | ⭐⭐ 2 times     |
| Unit 7  | Restoring/Non-Restoring Division | ⭐⭐ 2 times     |
| Unit 9  | DMA                              | ⭐⭐ 2 times     |
| Unit 10 | Crossbar Switch                  | ⭐⭐ 2 times     |

---

## Unit 1: Introduction

### Q1. Differentiate between Computer Organization and Computer Architecture with examples.
> ⭐ Appeared: 3 times (Model Question, 2024, 2025)

| Feature    | Computer Architecture                | Computer Organization                              |
| ---------- | ------------------------------------ | -------------------------------------------------- |
| Definition | Attributes visible to the programmer | Physical implementation of architecture            |
| Concern    | WHAT the system does                 | HOW the system does it                             |
| Example    | Does a multiply instruction exist?   | Is multiply done by hardware or repeated addition? |
| Visibility | Visible to programmer                | Transparent to programmer                          |

**Key Points to Remember:**
- Architecture = Logical design (Instruction set, data types, addressing)
- Organization = Physical design (Control signals, memory tech, interfaces)
- Same architecture can have different organizations (e.g., Intel x86 family)

---

### Q2. With a neat diagram, explain the structure of the IAS machine.
> ⭐ Appeared: 2 times (Model Question, 2025)

**IAS Machine Structure:**

```
+-------------------+        +------------------+
|       CPU         |        |   Main Memory    |
|  +------------+   |<------>|  (4096 x 40-bit  |
|  | Control    |   |        |      words)      |
|  |   Unit     |   |        +------------------+
|  | (PC, IR)   |   |
|  +------------+   |        +------------------+
|  +------------+   |<------>|   I/O Equipment  |
|  |    ALU     |   |        +------------------+
|  +------------+   |
|  MAR | MBR        |
+-------------------+
```

**Key Registers:**
- **PC** — Program Counter (holds address of next instruction)
- **IR** — Instruction Register (holds current instruction)
- **MAR** — Memory Address Register (address to read/write)
- **MBR** — Memory Buffer Register (data to/from memory)
- **ALU** — Performs arithmetic and logic operations

**Memory:** 4096 words × 40 bits each (stores both data and instructions)

---

## Unit 2: Register Transfer and Micro-operations

### Q3. List different types of shift micro-operations and explain any two.
> ⭐ Appeared: 2 times (Model Question, 2025)

**Three Types of Shift Micro-operations:**
1. Logical Shift
2. Circular Shift (Rotate)
3. Arithmetic Shift

**Explanation:**

**1. Logical Shift:**
- ==`shl` (Shift Left) → inserts **0** into the LSB (Least Significant Bit)
- `shr` (Shift Right) → inserts **0** into the MSB (Most Significant Bit)
- Used for unsigned numbers

**2. Arithmetic Shift:**
- Used for **signed binary numbers**
- Arithmetic Right Shift → preserves the **sign bit**, shifts other bits right
- Effectively **divides** the number by 2 without changing its sign
- Example: `1110` (−2) → Arithmetic Right = `1111` (−1) ✓
---
**3. Circular Shift (Rotate Shift)

A **circular shift** (also called a **rotate operation**) is a shift operation where bits shifted out from one end are **reinserted at the other end** — no bits are lost.
#### Four Key Points
**1. No Bit Loss** Unlike logical or arithmetic shifts, circular shift **preserves all bits**. The bit shifted out from one end wraps around and re-enters from the opposite end, so no information is discarded.

**2. Two Directions — Left and Right**

- **==Rotate Left (ROL)** — bits shift left; the leftmost bit (MSB) wraps to the rightmost position (LSB).
- **==Rotate Right (ROR)** — bits shift right; the rightmost bit (LSB) wraps to the leftmost position (MSB).

```
Original:       1 0 1 1 0 1 0 0

Rotate Left:    0 1 1 0 1 0 0 1   ← MSB (1) moves to LSB
Rotate Right:   0 1 0 1 1 0 1 0   ← LSB (0) moves to MSB
```

**3. Cyclic Nature** Rotating an _n_-bit number by _n_ positions returns it to the **original value**. For example, rotating an 8-bit number 8 times gives back the same pattern — hence the name _circular_.

**4. Used in Cryptography and Hashing** Circular shifts are heavily used in **encryption algorithms** (like AES, SHA, MD5) because they mix bits thoroughly without losing any data, making them ideal for creating complex, reversible transformations in security operations.

---

## Summary Table

|Feature|Logical Shift|Circular Shift|
|---|---|---|
|Bits lost?|✅ Yes|❌ No|
|Wraps around?|❌ No|✅ Yes|
|Used in crypto?|Rarely|Very common|
---

## Unit 3: Basic Computer Organization and Design

### Q4. Explain the Common Bus System for a basic computer.
> ⭐ Appeared: 3 times (Assignment II, 2024, 2025)

**What is a Common Bus System?**
==Instead of connecting every register to every other register with separate wires,
all registers share a single set of common lines (bus) to transfer data efficiently.

**Structure:**
- 8 registers + memory connected to a common 16-bit bus
- **3 selection variables (S2, S1, S0)** determine which unit places data on the bus

**Selection Table:**

| S2 | S1 | S0 | Selected Unit |
|---|---|---|---|
| 0 | 0 | 0 | AR (Address Register) |
| 0 | 0 | 1 | PC (Program Counter) |
| 0 | 1 | 0 | DR (Data Register) |
| 0 | 1 | 1 | AC (Accumulator) |
| 1 | 0 | 0 | IR (Instruction Register) |
| 1 | 0 | 1 | TR (Temporary Register) |
| 1 | 1 | 0 | Input Register |
| 1 | 1 | 1 | Memory Unit |

**Key Point:** Only ONE unit can place data on the bus at a time,
but all units can receive from the bus simultaneously.

---

### Q5. Describe the Instruction Cycle with interrupt handling.
> ⭐ Appeared: 3 times (Model Question, 2024, Assignment II)

**Four Phases of the Instruction Cycle:**

```
[Fetch] → [Decode] → [Read Effective Address] → [Execute]
                                                      |
                                              Interrupt? (IEN=1)
                                                      |
                                             [Interrupt Cycle]
```

**Step-by-Step:**
1. **Fetch** — PC sends address to MAR, instruction is loaded into IR
2. **Decode** — Control unit decodes the opcode in IR
3. **Effective Address** — If indirect addressing, fetch the actual address
4. **Execute** — ALU performs the required operation

**Interrupt Cycle:**
- Triggered when IEN (Interrupt Enable) = 1 and an interrupt occurs
- Current **PC value** is saved at **Memory Address 0**
- PC is set to **Address 1** (start of interrupt service routine)
- After handling, PC is restored to resume original program

---

## Unit 4: Central Processing Unit

### Q6. What are addressing modes? Explain any two types.
> ⭐ Appeared: 2 times (Model Question, 2025)

**Definition:** Addressing modes are techniques to specify where the operand is located in an instruction.

**Common Addressing Modes:**

| Mode      | How it Works                          | Speed                    |
| --------- | ------------------------------------- | ------------------------ |
| Immediate | Operand is in the instruction itself  | Fastest                  |
| Direct    | Instruction has actual memory address | Fast                     |
| Indirect  | Instruction has address of address    | Slow (2 memory accesses) |
| Register  | Operand is in a CPU register          | Fastest                  |

**Detailed Explanation of Two:**

**1. Direct Addressing:**
- The address field directly gives the location of the operand
- `EA = A` (Effective Address = Address in instruction)
- Simple but limited address space

**2. Indirect Addressing:**
- The address field gives address of a memory word that CONTAINS the address
- `EA = M[A]` (Content of memory at address A)
- More flexible but slower (requires 2 memory reads)

---

### Q7. Differentiate between RISC and CISC architectures.
> ⭐ Appeared: 3 times (Model Question, 2024, Assignment III)

| Feature | RISC | CISC |
|---|---|---|
| Full Form | Reduced Instruction Set Computer | Complex Instruction Set Computer |
| No. of Instructions | Small (50–100) | Large (100–250+) |
| Instruction Length | Fixed | Variable |
| Execution Time | 1 clock cycle per instruction | Multiple clock cycles |
| Control Unit | Hardwired | Microprogrammed |
| Registers | Many general-purpose registers | Fewer registers |
| Memory Access | Load/Store instructions only | Any instruction can access memory |
| Focus | Simple hardware, smart compiler | Complex hardware, simple compiler |
| Examples | ARM, MIPS, SPARC | Intel x86, VAX |

**Easy Memory Trick:**
- **RISC** = "Keep It Simple" for hardware
- **CISC** = "Do Everything" in hardware

---

## Unit 5: Control Unit

### Q8. Differentiate between Hardwired and Microprogrammed Control Units.
> ⭐ Appeared: 3 times (Assignment III, 2024, 2025)

| Feature | Hardwired Control | Microprogrammed Control |
|---|---|---|
| Implementation | Logic gates & flip-flops | Control signals stored in memory |
| Speed | Very fast | Slower (memory access needed) |
| Flexibility | Difficult to modify | Easy to modify (update microprogram) |
| Cost | Higher for complex instructions | Lower for complex instruction sets |
| Design | Complex wiring | Simpler, more structured |
| Used In | RISC processors | CISC processors |

**In Simple Words:**
- **Hardwired** = Like a fixed circuit — fast but hard to change
- **Microprogrammed** = Like software stored in memory — flexible but slower

---

## Unit 7: Computer Arithmetic

### Q9. Explain Booth's Multiplication Algorithm.
> ⭐ Appeared: 3 times (Model Question, 2024, 2025)

**Purpose:** Efficiently multiply two signed binary numbers in 2's complement.

**Key Idea:** Instead of always adding, it examines pairs of multiplier bits
to decide whether to Add, Subtract, or Do Nothing.

**Booth's Decision Table:**

| Qn | Qn+1 | Operation |
|---|---|---|
| 0 | 0 | No operation (just shift) |
| 0 | 1 | Add Multiplicand |
| 1 | 0 | Subtract Multiplicand |
| 1 | 1 | No operation (just shift) |

**Algorithm Steps:**
1. Initialize: A = 0, Q−1 = 0
2. Examine Qn and Qn+1 → perform Add/Subtract/Nothing on A
3. Perform **Arithmetic Right Shift** on {A, Q, Q−1}
4. Repeat for n cycles (n = number of bits)
5. Final result is in {A, Q}

**Advantage:** Works correctly for both positive and negative numbers in 2's complement.

---

### Q10. Explain Restoring and Non-Restoring Division algorithms.
> ⭐ Appeared: 2 times (Model Question, 2025)

| Feature | Restoring Division | Non-Restoring Division |
|---|---|---|
| Method | Subtract divisor; if negative, restore by adding back | Skip restore; use add/subtract alternately |
| Restoration Step | Yes — adds divisor back if result is negative | No — compensates in next step |
| Efficiency | Less efficient (extra addition step) | More efficient (fewer operations) |
| Complexity | Simpler to understand | Slightly more complex |

**Restoring Division Steps:**
1. Shift left the dividend
2. Subtract divisor
3. If result ≥ 0 → Quotient bit = 1
4. If result < 0 → **Restore** (add divisor back), Quotient bit = 0
5. Repeat

**Non-Restoring Division:**
- If current remainder is **positive** → subtract divisor next step
- If current remainder is **negative** → add divisor next step
- More hardware-efficient, no wasted restore step

---

## Unit 8: Memory Organization

### Q11. Discuss Cache Memory and its mapping principles.
> ⭐ Appeared: 3 times (Model Question, 2024, 2025)

**What is Cache Memory?**
A small, ultra-fast memory between CPU and Main Memory that stores
frequently accessed data to improve performance.

**Principle:** Locality of Reference
- **Temporal** — Recently used data will likely be used again soon
- **Spatial** — Data near recently used data will likely be used soon

**Three Mapping Techniques:**

| Mapping | How It Works | Pros | Cons |
|---|---|---|---|
| Direct Mapping | Each memory block maps to ONE specific cache line | Simple, cheap | High conflict misses |
| Associative Mapping | Any block can go in ANY cache line | Most flexible | Expensive hardware |
| Set-Associative | Block maps to a specific SET of lines | Balance of both | Moderate complexity |

**Memory Analogy:**
- **Direct** = Assigned parking spot (only one option)
- **Associative** = Park anywhere (total freedom)
- **Set-Associative** = Park in a specific zone (some freedom)

---

## Unit 9: Input Output Organization

### Q12. What is Direct Memory Access (DMA)? Explain its working.
> ⭐ Appeared: 2 times (Model Question, 2024)

**Problem DMA Solves:**
Without DMA, the CPU must handle every byte of I/O transfer,
wasting CPU time on simple data movement.

**DMA Solution:**
A dedicated **DMA Controller** handles data transfer between I/O
devices and memory directly, without CPU involvement.

**DMA Working Steps:**

```
1. CPU initializes DMA Controller with:
   - Starting Memory Address
   - Word Count (how much data)
   - Direction (Read/Write)

2. DMA takes control of system bus ("Cycle Stealing")

3. Data is transferred block by block directly to/from memory

4. DMA sends INTERRUPT to CPU when transfer is complete

5. CPU resumes its original task
```

**Key Term — Cycle Stealing:**
DMA "steals" bus cycles from the CPU temporarily to perform transfers.
CPU is not interrupted; it just pauses briefly between instructions.

**Advantage:** CPU is free to do other tasks during bulk data transfer.

---

## Unit 10: Multiprocessor

### Q13. Explain the Crossbar Switch interconnection structure.
> ⭐ Appeared: 2 times (Model Question, 2025)

**What is a Crossbar Switch?**
An interconnection network that connects every processor to every
memory module through a grid of switching elements.

**Structure (Described):**

```
         M0    M1    M2    M3   <- Memory Modules
P0  ->  [ X ] [ X ] [ X ] [ X ]
P1  ->  [ X ] [ X ] [ X ] [ X ]
P2  ->  [ X ] [ X ] [ X ] [ X ]
P3  ->  [ X ] [ X ] [ X ] [ X ]
^
Processors        X = Switching Point
```

**Key Features:**

| Feature | Detail |
|---|---|
| Simultaneous Transfers | Multiple transfers allowed if different memory modules |
| Switching Points | N × M (N processors × M memory modules) |
| Performance | Highest among all interconnects |
| Cost | Expensive — grows as N² |

**Advantage:** No contention if transfers go to different memory modules.

**Disadvantage:** Hardware complexity increases rapidly with more processors.

---

*End of Notes — Good Luck on Your Exam!* 🎯
