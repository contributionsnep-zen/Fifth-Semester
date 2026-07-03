# Assignment III

1. Compare RISC and CISC architectures with their advantages and disadvantages.
2. Explain the concept of overlapped register windows in RISC processors.
3. Differentiate between hardwired control unit and microprogrammed control unit.
4. Explain address sequencing and conditional branching in microinstructions.
5. Describe the microinstruction format and its key components.

# Computer Architecture
**Faculty of Engineering**
**Full Marks: 60 | Pass Marks: 24 | Time: 3 Hours**

> *Candidates are required to give their answers in their own words as far as practicable.*

---

## Section B — Short Answer Questions
### [4 Marks Each]

---

### Q1. Compare RISC and CISC architectures with their advantages and disadvantages.

**RISC (Reduced Instruction Set Computer)** uses a small, highly optimized set of instructions,
whereas **CISC (Complex Instruction Set Computer)** uses a large set of instructions, some of
which can execute complex operations.

| Feature          | RISC                        | CISC                     |
| ---------------- | --------------------------- | ------------------------ |
| Instructions     | Simple, fixed-length        | Complex, variable-length |
| Execution        | Single clock cycle (mostly) | Multiple clock cycles    |
| Addressing Modes | Few                         | Many                     |
| Registers        | Large register set          | Fewer registers          |
| Memory Access    | Load/Store only             | Direct memory operations |
| Hardware         | Simple, hardwired control   | Complex, microprogrammed |

**Advantages of RISC:**
- Faster execution due to simple instructions
- Easier pipelining
- Low power consumption

**Disadvantages of RISC:**
- More instructions needed per task
- Larger program size (more memory required)

**Advantages of CISC:**
- Compact code (fewer instructions per program)
- Easier for compiler design

**Disadvantages of CISC:**
- Complex hardware design
- Harder to pipeline efficiently

---

### Q2. Explain the concept of overlapped register windows in RISC processors.

In RISC processors, frequent procedure calls cause overhead due to saving/restoring registers.
**Overlapped Register Windows** solve this by maintaining multiple sets (windows) of registers,
one per procedure, with adjacent windows **partially overlapping**.

**Structure of a Register Window:**
| High Parameters | ← Overlap with caller's Low locals 
| Local Registers | | Low Parameters | ← Overlap with callee's High parameters

Each window is divided into three parts:
1. **Parameters** — Arguments passed from the calling procedure
2. **Local Registers** — Local variables of the current procedure
3. **Temporary/Return values** — Results returned to the caller

**Key Points:**
- On a **CALL**, the **Current Window Pointer (CWP)** advances to the next window.
- On a **RETURN**, CWP moves back — no actual data copying occurs.
- The **overlap region** acts as a shared communication area between caller and callee.
- A **Saved Window Pointer (SWP)** tracks the oldest window saved to memory.
- If all windows are used up, a **window overflow trap** is triggered.

**Benefit:** Eliminates most memory traffic caused by procedure calls, significantly
speeding up execution.

---

### Q3. Differentiate between Hardwired Control Unit and Microprogrammed Control Unit.

A **Control Unit** generates control signals to coordinate the operation of the processor.
It can be implemented in two ways:

| Feature             | Hardwired Control Unit               | Microprogrammed Control Unit             |
|---------------------|--------------------------------------|------------------------------------------|
| Implementation      | Logic gates and flip-flops (hardware)| Microprogram stored in control memory    |
| Speed               | Faster (direct circuit logic)        | Slower (memory access required)          |
| Flexibility         | Rigid, difficult to modify           | Flexible, easy to modify/update          |
| Design Complexity   | Complex for large instruction sets   | Simpler design approach                  |
| Cost                | Expensive to redesign                | Easy and cheaper to update               |
| Usage               | RISC processors                      | CISC processors                          |
| Debugging           | Difficult                            | Easier (modify microcode)                |

**Hardwired Control Unit:**

- Control signals are produced by combinational/sequential logic directly.
- Uses FSM (Finite State Machine) approach.
- Example: Intel 8085 (early designs), RISC-V

**Microprogrammed Control Unit:**
- Each machine instruction maps to a sequence of **microinstructions** stored in a
  **Control Memory (CM)**.
- A **Microprogram Counter (µPC)** sequences through microinstructions.
- Example: Intel x86 family

---

### Q4. Explain address sequencing and conditional branching in microinstructions.

**Address Sequencing** refers to the method by which the address of the **next microinstruction** is determined during execution of a microprogram.

**Methods of Address Sequencing:**

1. **Incrementing the µPC:**
   - The most common method.
   - µPC = µPC + 1 (sequential execution of microinstructions).

2. **Unconditional Branch:**
   - A branch address field in the microinstruction directly specifies the next address.
   - Used to jump to a different routine.

3. **Conditional Branching:**
   - The next address depends on a **status/condition flag** (e.g., Zero, Carry, Overflow).
   - If condition is TRUE → branch to specified address
   - If condition is FALSE → µPC increments normally
   - Example:
   if (Zero flag == 1) → µPC = Branch Address
    else               → µPC = µPC + 1

4. **Mapping from Machine Instruction:**
   - The opcode of the fetched instruction is **mapped** to the starting address of its
     corresponding microprogram routine in control memory.

5. **Subroutine Call in Microprogram:**
   - A return address register saves the current µPC before branching to a subroutine.

**Conditional branching** allows the microprogram to make decisions based on processor
state, enabling implementation of complex conditional machine instructions at the
micro-operation level.

---

### Q5. Describe the microinstruction format and its key components.

A **microinstruction** is a binary word stored in **Control Memory (CM)** that specifies
one or more micro-operations to be performed in a single clock cycle.

**General Microinstruction Format:**

![0260526201343](C:\Users\StudyAcer\OneDrive\Documents\Obsidian Vault\Fifth-Semester\computer architecture and design\assets\0260526201343.png)

**Key Components:**

1. **Control Fields (Micro-operations):**
   - Specify the actual operations: <span style="background-color: lightgreen;">ALU ops</span>, register transfers, memory reads/writes.
   - Can be **horizontal** (one bit per control signal — wide but fast) or
     **vertical** (encoded fields — narrow but needs decoder).

2. **Condition Field:**
   - Selects which status flag (Zero, Carry, Sign, Overflow) to test for conditional
     branching.

3. **Branch Address Field:**
   - Contains the address in Control Memory to jump to if the condition is satisfied.

4. **Next Address / Sequencing Field:**
   - Determines how the next microinstruction address is selected:
     - Increment µPC
     - Load branch address
     - Map from opcode

**Types of Microinstruction Formats:**

| Type       | Description                                         |
|------------|-----------------------------------------------------|
| Horizontal | Wide format; all control signals explicit; fast     |
| Vertical   | Narrow format; encoded fields; requires decoder     |
| Diagonal   | Compromise between horizontal and vertical          |

**Example (simplified 24-bit microinstruction):**
Bits [23–16] : Control signals (ALU op, MUX select, etc.) 
Bits [15–12] : Condition select 
Bits [11–0] : Branch / Next address

