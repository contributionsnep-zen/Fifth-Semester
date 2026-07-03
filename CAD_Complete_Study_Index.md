# Computer Architecture and Design (CAD) - Complete Study Notes
## Index and Quick Reference

---

## 📚 Complete Notes Structure

### **Chapter 1: Introduction to Computer Architecture**
📄 File: `CAD_Notes_01_Introduction.md`

**Topics Covered:**
- Computer Organization vs Architecture
- Structure and Function
- Computer Components and Functions
- IAS Machine Structure
- Interconnection Structures
- Bus Interconnection

**Key Concepts:**
- Von Neumann Architecture
- System Bus (Address, Data, Control)
- Common Bus for CPU-Memory-I/O communication

---

### **Chapter 2: Register Transfer and Micro-operations**
📄 File: `CAD_Notes_02_RTL_Microoperations.md`

**Topics Covered:**
- Micro-operations Classification
- Register Transfer Language (RTL)
- Arithmetic Micro-operations (Adder, Subtractor, Incrementer)
- Logic Micro-operations (AND, OR, XOR, NOT)
- Shift Micro-operations (Logical, Circular, Arithmetic)
- Hardware Implementation

**Key Formulas:**
- Full Adder: S = A ⊕ B ⊕ Cin; Cout = AB + (A ⊕ B)Cin
- Register Transfer: R ← X

---

### **Chapter 3: Basic Computer Organization and Design**
📄 File: `CAD_Notes_03_BasicComputer.md`

**Topics Covered:**
- Instruction Code and Operation Code
- Stored Program Concept
- Registers and Memory Organization
- Common Bus System
- Instruction Cycle (Fetch, Decode, Execute)
- Addressing Modes (Direct, Indirect)
- Program Interrupts
- Interrupt Cycle

**Memory Structure:**
- 4096 words (12-bit address)
- 16-bit word length
- Registers: AC, DR, AR, IR, PC, TR

**Instruction Types:**
- Memory Reference (0-6): AND, ADD, LDA, STA, BUN, BSA, ISZ
- Register Reference (7): CLA, CMA, CIL, CIR, INC, SPA
- Input/Output (F): INP, OUT, SKI, SKO, ION, IOF

---

### **Chapter 4: Central Processing Unit**
📄 File: `CAD_Notes_04_CPU.md`

**Topics Covered:**
- Major CPU Components
- CPU Organization (Single/Dual/Triple Bus)
- Instruction Formats (One/Two/Three/Zero-Address)
- Addressing Modes
- Data Transfer and Manipulation Instructions
- Program Control and Subroutines
- Interrupts and Interrupt Types
- RISC vs CISC Architecture
- Overlapped Register Windows

**RISC Characteristics:**
- Simple, fixed-length instructions
- Few addressing modes
- Fast pipeline execution
- Examples: ARM, MIPS

**CISC Characteristics:**
- Complex, variable-length instructions
- Many addressing modes
- High code density
- Examples: x86, 68K

---

### **Chapter 5: Control Unit**
📄 File: `CAD_Notes_05_ControlUnit.md`

**Topics Covered:**
- Hardwired vs Microprogrammed Control
- Microprogram and Control Memory
- Microinstruction Format
- Control Word Structure
- Control Address Register (CAR)
- Sequencer Functions
- Address Sequencing
- Conditional Branching
- Mapping of Instructions
- Microsubroutines

**Control Unit Design Steps:**
1. Define Machine Instructions
2. Create Microinstruction Set
3. Develop Microprogram
4. Encode Microcode
5. Design Hardware

---

### **Chapter 6: Pipelining**
📄 File: `CAD_Notes_06_Pipelining.md`

**Topics Covered:**
- Parallel Processing and Flynn's Classification
- Pipelining Concept
- Pipeline Stages (Fetch, Decode, Execute, Write)
- Speedup Equation
- Three and Four-Stage Pipelines
- Floating Point Operations with Pipelining
- Data Dependency (RAW, WAR, WAW)
- Pipeline Hazards and Solutions
- Vector Processing

**Speedup Formula:**
```
Speedup = (n × k) / (n + k - 1) ≈ k for large n
k = number of stages
```

**Hazard Solutions:**
- Stalling (delays execution)
- Forwarding/Bypassing (data forwarding)
- Branch Prediction (speculate on branches)
- Register Renaming (avoid dependencies)

---

### **Chapter 7: Computer Arithmetic**
📄 File: `CAD_Notes_07_Arithmetic.md`

**Topics Covered:**
- Fixed Point Representation
- Floating Point Representation (IEEE 754)
- Sign-Magnitude, 1's Complement, 2's Complement
- Arithmetic with Complements
- Overflow Detection
- Addition and Subtraction
- Booth's Multiplication Algorithm
- Restoring and Non-Restoring Division
- Divide Overflow

**Number Representations (4-bit):**
```
Decimal | Sign-Mag | 1's Comp | 2's Comp
   +5   |  0101    |  0101    |  0101
   -5   |  1101    |  1010    |  1011
```

**2's Complement:**
- Addition: Add including sign, discard final carry
- Subtraction: A - B = A + (-B)

---

### **Chapter 8: Memory Organization**
📄 File: `CAD_Notes_08_Memory.md`

**Topics Covered:**
- Memory Hierarchy
- Memory Characteristics (Access Time, Bandwidth)
- Associative Memory (CAM)
- Memory Mapping (Direct, Associative, Set-Associative)
- Cache Memory Principles
- Locality of Reference
- Hit and Miss Ratios
- Write Policies (Write-Through, Write-Back)
- Memory Mapping Function

**Memory Hierarchy (Fast to Slow):**
1. Registers (nanoseconds)
2. Cache L1/L2/L3 (1-10 ns)
3. Main Memory (10-100 ns)
4. SSD (microseconds)
5. HDD/Tape (milliseconds)

**Average Access Time:**
```
AAT = Hit_Rate × Cache_Time + Miss_Rate × Memory_Time
```

---

### **Chapter 9: Input/Output Organization**
📄 File: `CAD_Notes_09_IO.md`

**Topics Covered:**
- I/O Interface Modules
- Isolated vs Memory-Mapped I/O
- Asynchronous Data Transfer (Strobe, Handshaking)
- Programmed I/O
- Interrupt-Initiated I/O
- Direct Memory Access (DMA)
- Priority Interrupts (Polling, Daisy-Chaining, Parallel)
- DMA vs IOP

**I/O Transfer Modes:**
1. **Programmed I/O**: CPU polls device (slow, simple)
2. **Interrupt-Initiated**: Device interrupts CPU (faster)
3. **DMA**: Device transfers directly to memory (fastest)

**I/O Addressing:**
- **Isolated**: Separate I/O address space (IN/OUT instructions)
- **Memory-Mapped**: I/O in memory address space (MOV instructions)

---

### **Chapter 10: Multiprocessor Architecture**
📄 File: `CAD_Notes_10_Multiprocessor.md`

**Topics Covered:**
- Multiprocessor Characteristics
- Interconnection Structures
  - Shared Bus (simple, bottleneck)
  - Multiport Memory (high bandwidth)
  - Crossbar Switch (non-blocking, expensive)
  - Multistage Switching Network (balanced)
  - Hypercube (scalable)
- Inter-processor Communication
- Synchronization Mechanisms
- Cache Coherence Problem

**Interconnection Comparison:**
| Structure | Cost | Performance | Scalability |
|-----------|------|-------------|-------------|
| Bus | Low | Low | ~8 |
| Multiport | Medium | Medium | ~16 |
| Crossbar | High | High | ~8 |
| Multistage | Medium | Medium | ~32 |
| Hypercube | Medium | Medium | 2^n |

---

## 📋 Quick Reference Tables

### Important Definitions

| Term | Definition |
|------|-----------|
| **Architecture** | What a computer does (instruction set, memory org) |
| **Organization** | How a computer does it (implementation details) |
| **Micro-operation** | Elementary operation on register data |
| **Pipeline** | Overlapping instruction execution stages |
| **Cache** | Fast memory holding frequently used data |
| **DMA** | Device transfers data directly to memory |
| **Synchronization** | Coordination between parallel processors |

### Instruction Formats

```
One-Address:   [Op Code] [Address]
Two-Address:   [Op Code] [Address1] [Address2]
Three-Address: [Op Code] [Address1] [Address2] [Address3]
Zero-Address:  [Op Code] (uses stack)
```

### Register Functions

| Register | Purpose |
|----------|---------|
| **AC** | Accumulator (primary data) |
| **DR** | Data Register (memory buffer) |
| **AR** | Address Register (memory address) |
| **IR** | Instruction Register (current instruction) |
| **PC** | Program Counter (next instruction) |
| **TR** | Temporary Register |

---

## 🎯 Model Question Bank

### Short Answer Questions (2-4 marks)

1. What is Computer Architecture and how does it differ from Computer Organization?
2. Explain the Stored Program Concept with example
3. What is the IAS machine and its significance?
4. Define and explain Micro-operations
5. Differentiate between Direct and Indirect Addressing
6. Explain the Instruction Cycle with interrupt
7. Compare RISC and CISC architectures
8. What are addressing modes? List and explain any two
9. Explain pipelining concept with an example
10. What is cache memory? Explain hit and miss ratio
11. Differentiate Programmed I/O and DMA
12. What are pipeline hazards? How to resolve them?
13. Explain Booth's multiplication algorithm
14. Compare different memory mapping techniques
15. What is cache coherence problem?

### Long Answer Questions (8 marks)

1. Explain the common bus system of basic computer with diagram
2. Describe the instruction cycle with interrupt processing
3. Explain microprogrammed and hardwired control units
4. Write algorithm for Booth's multiplication and explain
5. Describe cache memory principles in detail
6. Explain different I/O transfer modes with comparison
7. Describe interconnection structures for multiprocessors
8. Explain synchronization mechanisms in multiprocessor systems

---

## 📊 Performance Formulas

```
PIPELINE:
Speedup = (n × k) / (n + k - 1) ≈ k (large n)

MEMORY:
Average Access Time = Hit_Rate × Cache_Time + Miss_Rate × Memory_Time
Bandwidth = Width × Frequency

ARITHMETIC:
Booth's: Examine pairs of bits (01→add, 10→subtract)
Division: A=0, Q=dividend, repeat: shift, subtract, set Q(0)

MULTIPROCESSOR:
Ideal Speedup ≈ Number_of_Processors
Practical Speedup < N due to overhead
```

---

## ✅ Exam Preparation Checklist

### Essential Topics
- [ ] Von Neumann Architecture and Basic Computer
- [ ] Instruction Cycle and Instruction Formats
- [ ] Addressing Modes and Instruction Types
- [ ] Pipelining and Pipeline Hazards
- [ ] Memory Hierarchy and Cache Organization
- [ ] Computer Arithmetic (2's Complement, Booth's Algorithm)
- [ ] I/O Mechanisms (Programmed, Interrupt, DMA)
- [ ] Multiprocessor Interconnection and Synchronization

### High-Weight Topics (Likely in Exam)
- [ ] Instruction Cycle with Interrupt
- [ ] Common Bus System
- [ ] Addressing Modes
- [ ] Pipeline Conflicts and Solutions
- [ ] Cache Memory Principles
- [ ] Booth's and Division Algorithms
- [ ] DMA and Priority Interrupts
- [ ] Multiprocessor Interconnection Structures

### Practice Areas
- [ ] Draw diagrams (IAS machine, pipeline, memory hierarchy)
- [ ] Compare and contrast (RISC vs CISC, mapping techniques)
- [ ] Algorithms (Booth's, Division, Address Sequencing)
- [ ] Calculations (Speedup, Average Access Time)
- [ ] Design problems (synchronization, interrupt handling)

---

## 🔗 Cross-Reference Guide

### Topics by Application Area

**For Basic Computer Understanding:**
→ Chapters 1, 3, 4

**For Performance Improvement:**
→ Chapters 5, 6, 8

**For Data Processing:**
→ Chapters 2, 7

**For System Connectivity:**
→ Chapters 9, 10

**For Parallel Processing:**
→ Chapters 6, 10

---

## 📝 Important Points to Remember

1. **Cache Hierarchy**: Speeds increase, capacities decrease going up
2. **Pipelining Speedup**: Maximum ≈ Number of Stages
3. **2's Complement**: Most common for negative numbers
4. **DMA**: Fastest I/O method but most complex
5. **Interrupt Priority**: Can be software (polling) or hardware (chains/encoder)
6. **Cache Coherence**: Critical issue in multiprocessors
7. **Bus Bottleneck**: Main limitation of shared bus multiprocessors
8. **Synchronization**: Essential for parallel execution correctness

---

## 🎓 Final Study Tips

1. **Practice Drawing**: Diagrams for pipelines, buses, memory, I/O
2. **Memorize Algorithms**: Booth's, Division, Address Sequencing
3. **Understand Trade-offs**: Speed vs Cost, Simplicity vs Flexibility
4. **Compare Technologies**: RISC vs CISC, Direct vs Associative Cache
5. **Solve Numerical**: Speedup calculations, memory calculations
6. **Time Management**: Focus on high-weight topics first
7. **Review Model Questions**: Practice with provided questions
8. **Clarify Concepts**: Understand, don't just memorize

---

**Document Created**: Academic Study Material
**Subject**: Computer Architecture and Design
**Total Chapters**: 10
**Total Notes Files**: 10 (one per chapter)

For detailed information on any topic, refer to the respective chapter file.

Good Luck with Your Exams! 📚✨
