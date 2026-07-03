# Computer Architecture and Design - New Syllabus

## Course Information

| Field | Details |
|---|---|
| Program | B.E. Computer |
| Subject | Computer Architecture and Design |
| Code | ****** |
| Year | III |
| Semester | V |
| Credit | 3 |
| Lecture | 3 hours/week |
| Tutorial | 1 hour/week |
| Practical | 2 hours/week |
| Total Marks | 125 |

## Examination Scheme

| Component | Marks / Duration |
|---|---:|
| Internal Theory | 40 |
| Internal Practical | 25 |
| Final Theory Duration | 3 hours |
| Final Theory Marks | 60 |
| Final Practical | -- |
| Total | 125 |

## Course Objective

This course includes concepts of instruction set architecture, organization or micro-architecture, and system architecture. It provides knowledge of the basic computer and micro-programmed control unit, memory and I/O organization of a typical computer system, and the benefits of pipelined systems.

## Course Contents

### 1. Introduction - 3 Hrs.

- **1.1** ==Computer organization== and ==architecture== [model, 2024, 2025]
- **1.2** Structure and Function
- **1.3** Computer components and Functions
- **1.4** Structure of IAS machine [model, 2025]
- **1.5** Interconnection structure
- **1.6** ==Bus interconnection== [2025]

### 2. Register Transfer and Micro-operations - 5 Hrs.

- **2.1** ==Micro-operation==, Register Transfer Language, Register Transfer, Control Function
- **2.2** Arithmetic Micro-operations: Binary Adder, Binary Adder-Subtractor, Binary Incrementor, Arithmetic Circuit
- **2.3** Logic Micro-operations, ==Hardware Implementation==, Applications of Logic Micro-operations
- **2.4** Shift Micro-operations [model, 2025] : Logical Shift, Circular shift, Arithmetic Shift, Hardware Implementation of Shifter

### 3. Basic Computer Organization and Design - 6 Hrs.

- **3.1** Instruction Code, Operation Code, Stored Program Concept
- **3.2** Registers and memory of Basic Computer, ==Common Bus System for Basic Computer== [assignment II, 2024, 2025]
- **3.3** ==Instruction Cycle of Basic computer== [model, assignment II, 2024, 2025], Determining Type of Instruction, Memory Reference Instructions, Input-Output Instructions, Program Interrupt and Interrupt Cycle
- **3.4** Description and Flowchart of Basic Computer

### 4. Central Processing Unit - 3 Hrs.

- **4.1** Major Components of CPU, CPU Organization
- **4.2** Instruction Formats, ==Addressing Modes== [model, 2025], Data Transfer and manipulation, Program Control, Subroutines: Call and Return, Program interrupt, Types of Interrupt
- **4.3** RISC vs CISC [model, 2024, 2025], Characteristics, Pros and Cons of RISC and CISC, Overlapped Register Windows

### 5. Control Unit - 6 Hrs.

- **5.1** ==Micro-program and Hardwired Control Unit== [assignment III, 2024, 2025]
- **5.2** Control Word, Microprogram, Control Memory, Control Address Register, Sequencer
- **5.3** ==Address Sequencing==, Conditional Branch, Mapping of Instructions, Subroutines, Microinstruction Format, Symbolic Microinstructions
- **5.4** Design of Control Unit

### 6. Pipelining - 5 Hrs.

- **6.1** Parallel Processing, Multiple Functional Units, Flynn's Classification
- **6.2** Pipelining[2025, syllabus] : Concept and Demonstration with Example, Speedup Equation, Floating Point addition and Subtraction with Pipelining
- **6.3** Instruction Level Pipelining: Instruction Cycle, Three and Four-Segment Instruction Pipeline, Data Dependency, ==Pipeline Conflicts and Solutions== [2025, model]
- **6.4** Vector Processing, Applications, Vector Operations, Matrix Multiplication

### 7. Computer Arithmetic - 6 Hrs.

- **7.1** Fixed Point representation, Representing Negative Numbers, Floating Point Representation and Operations, Arithmetic with Complements, Overflow, Detecting Overflow
- **7.2** Addition and Subtraction with Signed Magnitude Data, Addition and Subtraction with Signed 2's Complement Data
- **7.3** Booth's Multiplication [model, 2024, 2025] and Division Algorithms, Restoring and Non-Restoring Division algorithms [model, 2025], Divide Overflow

### 8. Memory Organization - 4 Hrs.

- **8.1** ==Memory Hierarchy== [model, 2024, 2025], Memory Characteristics
- **8.2** Associative Memory: Read and Write Operations, Associative Mapping, Direct Mapping, Set-Associative Mapping
- **8.3** Cache memory and Principles: Locality of Reference, Hit and Miss Ratio, Mapping, Write Policies
- **8.4** Memory mapping function

### 9. Input Output Organization - 4 Hrs.

- **9.1** Input-Output Interface: I/O Bus and Interface Modules, I/O vs. Memory Bus, Isolated vs. Memory-Mapped I/O
- **9.2** Asynchronous Data Transfer: Strobe, Handshaking
- **9.3** Modes of Transfer: Programmed I/O, Interrupt-Initiated I/O, Direct memory Access
- **9.4** Priority Interrupt: Polling, Daisy-Chaining, Parallel Priority Interrupt
- **9.5** ==Direct Memory Access== [model, 2024], Input-Output Processor, DMA vs. IOP

### 10. Multiprocessor - 3 Hrs.

- **10.1** Multiprocessor Characteristics
- **10.2** Interconnection Structures: Time-Shared Common Bus, Multiport Memory, Crossbar Switch [model, 2025], Multistage Switching Network, and Hypercube interconnection
- **10.3** Inter-processor communication and synchronization

## Laboratory Works

The laboratory work includes implementing and simulating the algorithms studied in the course by using high-level languages like C or VHDL.

The laboratory work should include at least the following concepts:

- Simulate features like overflow and data representation by using VHDL
- Simulate design of different units by using VHDL
- Simulate pipelining by using VHDL
- Implement algorithms for computer arithmetic using a high-level language like C or C++

## Text Book

1. M. Morris Mano, *Computer System Architecture*, Prentice-Hall of India, Pvt. Ltd., Third edition, 2007.

## References

1. William Stallings, *Computer Organization and Architecture*, Prentice-Hall of India, Pvt. Ltd., Seventh edition, 2005.
2. Vincent P. Heuring and Harry F. Jordan, *Computer System Design and Architecture*, Prentice-Hall of India, Pvt. Ltd., Second edition, 2003.

## Depth Legend

| Abbreviation | Meaning |
|---|---|
| D | Define |
| Des | Description |
| DR | Derive |
| DSG | Design |
| I | Illustration |
| Alg | Algorithm |
| A | Application |
| P/H | Experiment: Program / Hardware |
| N | Numerical |

## Detailed Course Contents

| Chapter | Topic | Subtopic | Hours |
|---:|---|---|---:|
| 1 | Introduction | Computer organization and architecture | 3 |
| 1 | Introduction | Structure and Function | 3 |
| 1 | Introduction | Computer components and Functions | 3 |
| 1 | Introduction | Structure of IAS machine | 3 |
| 1 | Introduction | Interconnection structure | 3 |
| 1 | Introduction | Bus interconnection | 3 |
| 2 | Register Transfer and Micro-operations | Microoperation, Register Transfer Language, Register Transfer, Control Function | 5 |
| 2 | Register Transfer and Micro-operations | Arithmetic Microoperations: Binary Adder, Binary Adder-subtractor, Binary Incrementer, Arithmetic Circuit | 5 |
| 2 | Register Transfer and Micro-operations | Logic Microoperations, Hardware Implementation, Applications of Logic Microoperations | 5 |
| 2 | Register Transfer and Micro-operations | Shift Microoperations: Logical Shift, Circular shift, Arithmetic Shift, Hardware Implementation of Shifter | 5 |
| 3 | Basic Computer Organization and Design | Instruction Code, Operation Code, Stored Program Concept | 6 |
| 3 | Basic Computer Organization and Design | Registers and memory of Basic Computer, Common Bus System for Basic Computer | 6 |
| 3 | Basic Computer Organization and Design | Instruction Cycle of Basic computer, Determining Type of Instruction, Memory Reference Instructions, Input-Output Instructions, Program Interrupt and Interrupt Cycle | 6 |
| 3 | Basic Computer Organization and Design | Description and Flowchart of Basic Computer | 6 |
| 4 | Central Processing Unit | Major Components of CPU, CPU Organization | 3 |
| 4 | Central Processing Unit | Instruction Formats, Addressing Modes, Data Transfer and manipulation, Program Control, Subroutines: Call and Return, Program interrupt, Types of Interrupt | 3 |
| 4 | Central Processing Unit | RISC vs CISC, Characteristics, Pros and Cons of RISC and CISC, Overlapped Register Windows | 3 |
| 5 | Control Unit | Microprogram and hardwired control unit | 6 |
| 5 | Control Unit | Control Word, Microprogram, Control Memory, Control Address Register, Sequencer | 6 |
| 5 | Control Unit | Address Sequencing, Conditional Branch, Mapping of Instructions, Subroutines, Microinstruction Format, Symbolic Microinstructions | 6 |
| 5 | Control Unit | Design of Control Unit | 6 |
| 6 | Pipelining | Parallel Processing, Multiple Functional Units, Flynn's Classification | 5 |
| 6 | Pipelining | Pipelining: Concept and Demonstration with Example, Speedup Equation, Floating Point addition and Subtraction with Pipelining | 5 |
| 6 | Pipelining | Instruction Level Pipelining: Instruction Cycle, Three and Four-Segment Instruction Pipeline, Data Dependency, Pipeline Conflicts and Solutions | 5 |
| 6 | Pipelining | Vector Processing, Applications, Vector Operations, Matrix Multiplication | 5 |
| 7 | Computer Arithmetic | Fixed Point representation, Representing Negative Numbers, Floating Point Representation, Arithmetic with Complements, Overflow, Detecting Overflow | 6 |
| 7 | Computer Arithmetic | Addition and Subtraction with Signed Magnitude Data, Addition and Subtraction with Signed 2's Complement Data | 6 |
| 7 | Computer Arithmetic | Booth's Multiplication and Division Algorithms, Restoring and Non-Restoring Division algorithms, Divide Overflow | 6 |
| 8 | Memory Organization | Memory Hierarchy, Memory Characteristics | 4 |
| 8 | Memory Organization | Associative Memory: Read and Write Operations, Associative Mapping, Direct Mapping, Set-Associative Mapping | 4 |
| 8 | Memory Organization | Cache memory and Principles: Locality of Reference, Hit and Miss Ratio, Mapping, Write Policies | 4 |
| 8 | Memory Organization | Memory mapping function | 4 |
| 9 | Input Output Organization | Input-Output Interface: I/O Bus and Interface Modules, I/O vs. Memory Bus, Isolated vs. Memory-Mapped I/O | 4 |
| 9 | Input Output Organization | Asynchronous Data Transfer: Strobe, Handshaking | 4 |
| 9 | Input Output Organization | Modes of Transfer: Programmed I/O, Interrupt-Initiated I/O, Direct memory Access | 4 |
| 9 | Input Output Organization | Priority Interrupt: Polling, Daisy-Chaining, Parallel Priority Interrupt | 4 |
| 9 | Input Output Organization | Direct Memory Access, Input-Output Processor, DMA vs. IOP | 4 |
| 10 | Multiprocessor | Multiprocessor Characteristics | 3 |
| 10 | Multiprocessor | Interconnection Structures: Time-Shared Common Bus, Multiport Memory, Crossbar Switch, Multistage Switching Network, and Hypercube interconnection | 3 |
| 10 | Multiprocessor | Inter-processor communication and synchronization | 3 |

## Marks Distribution

| Chapter | Hours | Tentative Marks Distribution |
|---:|---:|---|
| 1 | 3 | 2, 4 |
| 2 | 5 | 2, 4 |
| 3 | 6 | 2, 4, 8 |
| 4 | 3 | 2, 4 |
| 5 | 6 | 2, 4, 8 |
| 6 | 5 | 2, 4 |
| 7 | 6 | 2, 4, 8 |
| 8 | 4 | 2, 4 |
| 9 | 4 | 2, 4 |
| 10 | 3 | 2, 4 |
| **Total** | **45** | **60** |

## Model Question

**PURBANCHAL UNIVERSITY**  
**B.E Computer / Final**  
**Time:** 3:00 hrs.  
**Full Marks:** 60  
**Pass Marks:** 24  
**Subject:** Computer Architecture and Design

Attempt all questions.

### Group A: Very Short Questions - 4 x 2 = 8

1. What is Computer Architecture? Clarify with examples. **[2]**
2. What are multiprocessor characteristics? **[2]**
3. What is the importance of cache memory? **[2]**
4. What is pipelining and parallel processing? **[2]**

### Group B: Short Questions - 7 x 4 = 28

1. With neat diagram explain about IAS machine in brief. **[4]**
2. What is instruction cycle? Explain instruction cycle with interrupt in brief. **[1+3]**
3. List different types of shift micro-operation. Explain any two of them. **[1+3]**
4. What is addressing modes? Also explain any two of them. **[1+3]**
5. Explain read and write operations of associative memory. **[4]**
6. Explain Three and Four-Segment Instruction Pipelining. **[1+3]**
7. Differentiate between RISC and CISC architecture. **[4]**

### Group C: Long Questions - 3 x 8 = 24

1. Write algorithm for Booth's multiplication. Also explain Restoring and Non-Restoring Division algorithms. **[3+5]**
2. Explain Cache Memory and its Principles in detail. **[8]**
3. Write short notes on any two. **[4+4]**
   - Crossbar Switch and Multistage Switching Network
   - CPU Organization
   - DMA
