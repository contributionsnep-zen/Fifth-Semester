# Computer Architecture and Design: Frequently Repeated Questions

**Source used:** Computer Architecture and Design syllabus/model question and the visible CAD paper in `5th_Sem_Old_Question.pdf` (Purbanchal University, 2025, page 132 of the scanned PDF).

**Note:** The old-question PDF is scanned, so only the clearly readable CAD paper was used for year marking. Questions below are grouped strictly by the syllabus units and prioritized when the same question/topic appears in both the model paper and the 2025 final paper.

---

## Unit 1: Introduction

1. **Explain the structure of the IAS machine with a neat diagram.**

   *Frequency: 2 times - Model Question and 2025 final paper*

   The IAS computer is an early stored-program computer in which both instructions and data are kept in the same memory. Its main parts are main memory, the arithmetic logic unit (ALU), the control unit, and input-output equipment. Memory stores 40-bit words, and each word may contain either data or two 20-bit instructions.

   The main registers are:

   - **PC (Program Counter):** Holds the address of the next instruction.
   - **MAR (Memory Address Register):** Holds the address of the memory word to be accessed.
   - **MBR (Memory Buffer Register):** Holds data or instruction read from or written to memory.
   - **IR (Instruction Register):** Holds the opcode of the current instruction.
   - **IBR (Instruction Buffer Register):** Temporarily holds the right-hand instruction from a memory word.
   - **AC and MQ:** Used by the ALU for arithmetic operations.

   Text diagram:

   ```text
   Input/Output <--> Main Memory <--> CPU
                                  +----------------+
                                  | Control Unit   |
                                  | PC, MAR, MBR,  |
                                  | IR, IBR        |
                                  +----------------+
                                  | ALU            |
                                  | AC, MQ         |
                                  +----------------+
   ```

2. **What is a bus, and why is it needed in a computer system?**

   *Frequency: 2 times - 2025 final paper and syllabus/model bus-interconnection topic*

   A bus is a shared communication path used to transfer data, addresses, and control signals among the CPU, memory, and input-output devices. It reduces the number of separate wires needed between components and makes the system easier to organize.

   A computer normally uses three types of buses:

   - **Data bus:** Carries actual data.
   - **Address bus:** Carries the address of the memory or I/O location.
   - **Control bus:** Carries control signals such as read, write, interrupt, and clock.

   A bus is needed because all major components must communicate during instruction execution. Without a bus, each component would need separate direct connections with many other components, making the hardware complex and expensive.

---

## Unit 2: Register Transfer and Micro-operations

1. **What is a binary adder? Explain its use in arithmetic micro-operations.**

   *Frequency: 2 times - 2025 final paper and syllabus arithmetic micro-operation topic*

   A binary adder is a digital circuit that adds two binary numbers. It is built using full adders connected in cascade. Each full adder adds two input bits and a carry-in bit, then produces a sum bit and a carry-out bit.

   In computer architecture, a binary adder is used inside the arithmetic logic unit for arithmetic micro-operations such as addition, subtraction, increment, and address calculation. Subtraction can be performed by adding the 2's complement of the subtrahend. A binary adder-subtractor uses XOR gates and a control input to select addition or subtraction.

2. **List the different types of shift micro-operations and explain them.**

   *Frequency: 2 times - Model Question and syllabus shift micro-operation topic*

   Shift micro-operations move the bits of a register left or right. The main types are:

   - **Logical shift:** Shifts bits left or right and fills the vacant position with 0. It is mainly used for unsigned data.
   - **Circular shift or rotate:** The bit shifted out from one end is inserted back at the other end. No bit is lost.
   - **Arithmetic shift:** Used for signed numbers. In arithmetic right shift, the sign bit is preserved while other bits move right.

   For example, logical right shift of `1010` gives `0101`, while circular right shift gives `0101` only if the last bit is 0; otherwise the shifted-out bit returns to the MSB position. Arithmetic right shift is useful for signed division by 2.

---

## Unit 3: Basic Computer Organization and Design

1. **Explain the common bus system for a basic computer.**

   *Frequency: 2 times - Model Question and 2025 final paper*

   A common bus system provides a shared path for transferring data among registers and memory in a basic computer. Instead of connecting every register directly to every other register, all registers are connected to a common set of bus lines. This reduces hardware complexity and makes register transfer easier to control.

   In Mano's basic computer, registers such as AR, PC, DR, AC, IR, TR, INPR, and memory are connected to a 16-bit common bus. Selection lines choose which register places its contents on the bus. Only one source can send data to the bus at a time, but one or more destination registers may load data from the bus under control signals.

   A common bus can be implemented using multiplexers or tri-state buffers. Multiplexer-based design selects one input source using selection lines, while tri-state bus design enables only one register output at a time.

2. **Describe the instruction cycle with interrupt handling.**

   *Frequency: 2 times - Model Question and syllabus instruction-cycle topic*

   The instruction cycle is the sequence of steps followed by the CPU to fetch, decode, and execute an instruction. In a basic computer, the main phases are:

   - **Fetch:** The address in PC is used to read the instruction from memory into IR. PC is incremented.
   - **Decode:** The opcode is decoded to identify the operation.
   - **Effective address calculation:** If indirect addressing is used, the effective address is obtained from memory.
   - **Execute:** The required memory-reference, register-reference, or I/O operation is performed.

   If an interrupt is enabled and an interrupt request occurs, the CPU enters the interrupt cycle after completing the current instruction. The return address is saved, the interrupt service routine address is loaded into PC, and control transfers to the service routine. After servicing the interrupt, the original program resumes.

---

## Unit 4: Central Processing Unit

1. **What are addressing modes? Explain common addressing modes.**

   *Frequency: 2 times - Model Question and 2025 final paper*

   Addressing modes specify how the operand of an instruction is located. They make instruction formats flexible and allow data to be accessed from registers, memory, or directly from the instruction.

   Common addressing modes are:

   - **Immediate addressing:** Operand is part of the instruction itself.
   - **Direct addressing:** Address field directly gives the memory address of the operand.
   - **Indirect addressing:** Address field points to a memory location that contains the effective address.
   - **Register addressing:** Operand is stored in a CPU register.
   - **Register indirect addressing:** Register contains the memory address of the operand.
   - **Indexed addressing:** Effective address is obtained by adding an index register to the address field.

   Direct addressing is simple and fast but has limited address range. Indirect addressing is more flexible but slower because it needs an extra memory access.

2. **Differentiate between RISC and CISC architectures.**

   *Frequency: 2 times - Model Question and 2025 final paper through CISC advantages*

   RISC stands for Reduced Instruction Set Computer, while CISC stands for Complex Instruction Set Computer. RISC uses a small number of simple instructions, usually executed in one clock cycle. CISC uses a large number of complex instructions that may take multiple cycles.

   | Basis | RISC | CISC |
   |---|---|---|
   | Instruction set | Small and simple | Large and complex |
   | Instruction length | Usually fixed | Usually variable |
   | Execution | Mostly one cycle | Often multiple cycles |
   | Memory access | Load/store only | Many instructions can access memory |
   | Control unit | Usually hardwired | Often microprogrammed |
   | Registers | More general-purpose registers | Fewer registers |
   | Examples | ARM, MIPS, SPARC | x86, VAX |

   Advantages of CISC include compact programs, fewer instructions per program, easier assembly-level programming, and strong support for complex operations. RISC is usually faster and easier to pipeline because of its simple instruction format.

3. **Explain data dependency in instruction pipelining.**

   *Frequency: 2 times - 2025 final paper and syllabus pipeline-conflict topic*

   Data dependency occurs when an instruction depends on the result of a previous instruction that has not yet completed. In a pipeline, later instructions may enter execution before earlier instructions have written their results, causing incorrect output if not handled.

   Example:

   ```text
   I1: R1 <- R2 + R3
   I2: R4 <- R1 + R5
   ```

   Here, `I2` depends on the value of `R1` produced by `I1`. This is a read-after-write dependency. Solutions include pipeline stalling, operand forwarding, compiler instruction scheduling, and register renaming where applicable.

---

## Unit 5: Control Unit

1. **Differentiate between hardwired control unit and microprogrammed control unit.**

   *Frequency: 3 times - Model Question, 2025 final paper short question, and 2025 final paper long question*

   A hardwired control unit generates control signals using fixed logic circuits such as gates, flip-flops, decoders, and counters. A microprogrammed control unit generates control signals by reading microinstructions stored in control memory.

   | Basis | Hardwired control | Microprogrammed control |
   |---|---|---|
   | Implementation | Fixed logic circuit | Control memory and microinstructions |
   | Speed | Faster | Slower because memory access is needed |
   | Flexibility | Difficult to modify | Easy to modify by changing microprogram |
   | Design complexity | Complex for large instruction sets | More systematic |
   | Cost | Costly for complex CPUs | Better for complex instruction sets |
   | Common use | RISC processors | CISC processors |

   Hardwired control is preferred where speed is important. Microprogrammed control is preferred where the instruction set is complex and easier modification is required.

---

## Unit 6: Pipelining

1. **Explain pipeline efficiency.**

   *Frequency: 2 times - 2025 final paper and syllabus pipelining speedup/efficiency topic*

   Pipeline efficiency measures how effectively the stages of a pipeline are used. It is the ratio of actual speedup to the number of pipeline stages.

   If a pipeline has `k` stages and executes `n` tasks, the ideal pipeline time is:

   ```text
   Pipeline cycles = k + n - 1
   Non-pipeline cycles = k x n
   Speedup = (k x n) / (k + n - 1)
   Efficiency = Speedup / k
   ```

   Efficiency approaches 1 when the number of tasks is very large and all stages take equal time. Efficiency decreases due to hazards, unequal stage delays, branch instructions, memory conflicts, and pipeline stalls.

2. **Explain pipeline conflicts and their solutions.**

   *Frequency: 2 times - 2025 final paper through data dependency and syllabus/model pipeline topic*

   ==Pipeline conflicts, also called hazards, are conditions that prevent the next instruction from executing in the next clock cycle.

   - **Structural hazard:** Occurs when two instructions need the same hardware resource at the same time. It can be solved by duplicating resources or scheduling instructions.
   - **Data hazard:** Occurs when an instruction needs data produced by a previous instruction. It can be solved using forwarding, stalling, or compiler scheduling.
   - **Control hazard:** Occurs due to branch or jump instructions. It can be reduced using branch prediction, delayed branching, or flushing incorrect instructions.

   Proper hazard handling is essential to maintain correct execution and improve pipeline performance.

---

## Unit 7: Computer Arithmetic

1. **Write Booth's multiplication algorithm.**

   *Frequency: 2 times - Model Question and syllabus arithmetic-algorithm topic*

   Booth's algorithm is used to multiply signed binary numbers in 2's complement form. It reduces the number of additions when the multiplier has consecutive 1s.

   Registers used are accumulator `A`, multiplier `Q`, multiplicand `M`, and an extra bit `Q-1`. Initially, `A = 0` and `Q-1 = 0`.

   Decision table:

   | Q0 | Q-1 | Operation |
   |---|---|---|
   | 0 | 0 | Arithmetic right shift |
   | 0 | 1 | A = A + M, then shift |
   | 1 | 0 | A = A - M, then shift |
   | 1 | 1 | Arithmetic right shift |

   Steps:

   - Load the multiplier in `Q` and multiplicand in `M`.
   - Check the pair `(Q0, Q-1)`.
   - Add, subtract, or do nothing according to the table.
   - Perform arithmetic right shift on `A`, `Q`, and `Q-1`.
   - Repeat for the number of bits in the multiplier.
   - The final product is stored in `AQ`.

2. **Explain restoring division algorithm.**

   *Frequency: 2 times - Model Question and 2025 final paper*

   Restoring division is a binary division method in which the partial remainder is restored if subtraction gives a negative result.

   Steps:

   - Initialize accumulator `A = 0`, dividend in `Q`, divisor in `M`, and count equal to the number of bits.
   - Shift left the pair `AQ`.
   - Subtract divisor: `A = A - M`.
   - If `A` is negative, set quotient bit `Q0 = 0` and restore by `A = A + M`.
   - If `A` is positive or zero, set quotient bit `Q0 = 1`.
   - Repeat until all bits are processed.

   At the end, `Q` contains the quotient and `A` contains the remainder. Restoring division is simple but less efficient than non-restoring division because it may require an extra addition step to restore the partial remainder.

3. **Explain non-restoring division algorithm and compare it with restoring division.**

   *Frequency: 2 times - Model Question and syllabus division-algorithm topic*

   Non-restoring division avoids the immediate restore step used in restoring division. If the partial remainder becomes negative, the next step adds the divisor instead of restoring immediately.

   Basic rule:

   - If the current partial remainder is positive, subtract the divisor after shifting.
   - If the current partial remainder is negative, add the divisor after shifting.
   - Set quotient bit according to the sign of the result.
   - If the final remainder is negative, add the divisor once to correct it.

   | Basis | Restoring division | Non-restoring division |
   |---|---|---|
   | Negative remainder | Restored immediately | Corrected in next step |
   | Operations | May need extra addition | Fewer operations |
   | Speed | Slower | Faster |
   | Logic | Easier to understand | Slightly more complex |

---

## Unit 8: Memory Organization

1. **Explain cache memory and its principles.**

   *Frequency: 2 times - Model Question and syllabus/model cache topic*

   Cache memory is a small and fast memory placed between the CPU and main memory. It stores recently or frequently used instructions and data so that the CPU can access them quickly.

   Cache works on the principle of locality of reference:

   - **Temporal locality:** Recently used data is likely to be used again.
   - **Spatial locality:** Data near recently used data is likely to be used soon.

   When the CPU finds required data in cache, it is called a cache hit. If the data is not found, it is a cache miss and the block must be brought from main memory. Cache improves average memory access time and overall system performance.

2. **What are hit ratio and miss ratio in cache memory?**

   *Frequency: 2 times - 2025 final paper and syllabus cache-principles topic*

   Hit ratio is the fraction of memory accesses found in cache. Miss ratio is the fraction of accesses not found in cache.

   ```text
   Hit ratio = Number of cache hits / Total memory accesses
   Miss ratio = Number of cache misses / Total memory accesses
   Miss ratio = 1 - Hit ratio
   ```

   A high hit ratio means better cache performance because the CPU gets most data from fast cache memory. A high miss ratio increases average memory access time because more data must be fetched from slower main memory.

3. **Explain cache mapping techniques.**

   *Frequency: 2 times - Model Question and syllabus cache-mapping topic*

   Cache mapping defines where a block of main memory can be placed in cache.

   - **Direct mapping:** Each main memory block maps to exactly one cache line. It is simple and cheap but causes more conflict misses.
   - **Associative mapping:** A memory block can be placed in any cache line. It gives flexibility and fewer conflicts but needs expensive associative search hardware.
   - **Set-associative mapping:** Cache is divided into sets, and each memory block maps to one set but can occupy any line within that set. It balances cost and performance.

   Set-associative mapping is commonly used because it reduces conflict misses without requiring fully associative hardware.

---

## Unit 9: Input Output Organization

1. **What is DMA? Explain its working.**

   *Frequency: 2 times - Model Question and syllabus I/O-transfer topic*

   Direct Memory Access (DMA) is a data transfer technique in which an I/O device transfers data directly to or from main memory without continuous CPU involvement. It is useful for high-speed devices such as disks and network interfaces.

   Working steps:

   - CPU initializes the DMA controller with starting address, word count, transfer direction, and device information.
   - DMA controller requests control of the system bus.
   - CPU grants the bus after completing its current bus cycle.
   - DMA transfers data directly between I/O device and memory.
   - After completion, DMA sends an interrupt to the CPU.

   DMA improves system performance because the CPU does not need to execute an instruction for every byte or word transferred.

2. **Differentiate between isolated I/O and memory-mapped I/O.**

   *Frequency: 2 times - 2025 final paper and syllabus I/O-interface topic*

   Isolated I/O and memory-mapped I/O are two methods of connecting I/O devices with the CPU.

   | Basis | Isolated I/O | Memory-mapped I/O |
   |---|---|---|
   | Address space | Separate I/O address space | Same address space as memory |
   | Instructions | Special I/O instructions | Normal memory read/write instructions |
   | Control signals | Separate I/O read/write signals | Memory read/write signals |
   | Memory address range | Not reduced | Reduced because I/O uses memory addresses |
   | Programming | Less flexible | More flexible |

   In isolated I/O, the CPU uses separate instructions such as `IN` and `OUT`. In memory-mapped I/O, device registers are treated like memory locations.

---

## Unit 10: Multiprocessor

1. **Explain crossbar switch interconnection structure.**

   *Frequency: 2 times - Model Question and 2025 final paper*

   A crossbar switch is an interconnection network used in multiprocessor systems to connect multiple processors with multiple memory modules. It contains a grid of switching points at the intersection of processor lines and memory lines.

   Text diagram:

   ```text
             M0    M1    M2    M3
   P0       [x]   [x]   [x]   [x]
   P1       [x]   [x]   [x]   [x]
   P2       [x]   [x]   [x]   [x]
   P3       [x]   [x]   [x]   [x]
   ```

   Each `x` is a switching point. Multiple processors can access different memory modules at the same time, so performance is high. However, if two processors request the same memory module, conflict occurs and one request must wait.

   The main advantage of a crossbar switch is high speed and parallel access. The main disadvantage is high hardware cost because the number of switching points increases rapidly as the number of processors and memory modules increases.

2. **What are multiprocessor characteristics?**

   *Frequency: 2 times - Model Question and syllabus multiprocessor topic*

   A multiprocessor system contains two or more processors connected together to share memory, I/O devices, and system resources. Its main characteristics are:

   - Two or more processors work under one operating system.
   - Processors may share common memory and I/O channels.
   - It improves throughput by executing multiple tasks in parallel.
   - It provides better reliability because failure of one processor may not stop the whole system.
   - Interprocessor communication and synchronization are required.
   - Hardware and software are more complex than in a single-processor system.

   Multiprocessor systems are used in servers, scientific computing, database systems, and high-performance applications where parallel processing is important.

