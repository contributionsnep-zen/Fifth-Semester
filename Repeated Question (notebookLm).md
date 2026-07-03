### Unit 1: Introduction

1. **Differentiate between Computer Organization and Computer Architecture with examples.** _Frequency: 3 times (Model Question, 2024, 2025)_

**Computer Architecture** refers to those attributes of a system visible to a programmer, having a direct impact on the logical execution of a program (e.g., the instruction set, number of bits for data representation, and addressing techniques). **Computer Organization** refers to the operational units and their interconnections that realize the architectural specifications, which are transparent to the programmer (e.g., control signals, memory technology, and interfaces). For example, determining if a "multiply" instruction exists is an architectural issue, while deciding if that instruction is implemented via a dedicated multiply unit or repeated addition is an organizational issue.

2. **With a neat diagram (described), explain the structure of the IAS machine.** _Frequency: 2 times (Model Question, 2025)_

The IAS machine structure consists of a **Central Processing Unit (CPU)**, a **Main Memory**, and **I/O equipment**. The CPU contains the **ALU** for processing and a **Control Unit** for sequencing. Internally, it uses specific registers: the **Program Counter (PC)** and **Instruction Register (IR)** for the control unit, and the **Memory Address Register (MAR)** and **Memory Buffer Register (MBR)** to interface with the memory. The memory contains 4096 words of 40 bits each, storing both instructions and data.

---

### Unit 2: Register Transfer and Micro-operations

1. **List different types of shift micro-operations and explain any two.** _Frequency: 2 times (Model Question, 2025)_

Shift micro-operations are used for the serial transfer of data and are classified into three types: **Logical Shift**, **Circular Shift**, and **Arithmetic Shift**.

- **Logical Shift**: Transfers 0 through the serial input; `shl` (shift left) inserts a 0 into the least significant bit, while `shr` (shift right) inserts a 0 into the most significant bit.
- **Arithmetic Shift**: Shifts a signed binary number to the left or right; an arithmetic shift-right leaves the sign bit unchanged while shifting all other bits, effectively dividing the number by two.

---

### Unit 3: Basic Computer Organization and Design

1. **Explain the Common Bus System for a basic computer with a diagram (described).** _Frequency: 3 times (Assignment II, 2024, 2025)_

A **Common Bus System** is required to provide an efficient path for transferring information between the eight registers and memory in a basic computer. Instead of separate wires between every unit, the outputs of seven registers and memory are connected to a set of common lines. The specific unit that places its data on the bus is determined by three selection variables (**S2, S1, S0**). For example, if S2S1S0 = 111, the memory unit is selected to place its 16-bit output on the bus for a read operation.

2. **Describe the Instruction Cycle with a flowchart, including interrupt handling.** _Frequency: 3 times (Model Question, 2024, Assignment II)_

The **Instruction Cycle** consists of four major phases: **Fetch** the instruction from memory, **Decode** the instruction, **Read** the effective address (if indirect), and **Execute** the instruction. If an **interrupt** is enabled and occurs, the normal cycle is suspended. The computer enters an **Interrupt Cycle** where the current **Program Counter (PC)** value is stored in a temporary location (usually address 0), and the PC is set to a new address (usually address 1) to branch to the interrupt service routine. Once handled, the PC is restored to resume the original program.

---

### Unit 4: Central Processing Unit

1. **What are addressing modes? Explain any two types.** _Frequency: 2 times (Model Question, 2025)_

**Addressing Modes** are techniques used in instructions to specify the location of an operand.

- **Direct Addressing**: The address field of the instruction contains the actual effective address of the operand in memory.
- **Indirect Addressing**: The address field contains the address of a memory word, which in turn holds the effective address of the operand. This requires two memory references: one to get the address and one to get the data.

2. **Differentiate between RISC and CISC architectures with their characteristics.** _Frequency: 3 times (Model Question, 2024, Assignment III)_

**RISC (Reduced Instruction Set Computer)** uses a small, highly optimized set of instructions, typically executing one per cycle using hardwired control and many registers. **CISC (Complex Instruction Set Computer)** provides a large number of instructions (100–250) of variable lengths, some performing specialized, infrequent tasks using microprogrammed control and fewer registers. CISC focuses on hardware complexity to simplify compilers, while RISC focuses on software/compiler efficiency to simplify hardware.

---

### Unit 5: Control Unit

1. **Differentiate between Hardwired and Microprogrammed Control Units.** _Frequency: 3 times (Assignment III, 2024, 2025)_

In a **Hardwired Control Unit**, control signals are generated by hardware using conventional logic gates, flip-flops, and decoders, offering high speed but being difficult to modify. In a **Microprogrammed Control Unit**, the control signals (control words) are stored as binary variables in a special **Control Memory**. While slower due to memory access time, microprogrammed units are flexible and easier to update by simply changing the microprogram in memory.

---

### Unit 7: Computer Arithmetic

1. **Explain Booth’s Multiplication Algorithm with a flowchart (described).** _Frequency: 3 times (Model Question, 2024, 2025)_

**Booth's Algorithm** is an efficient method for multiplying signed binary numbers in 2's complement representation. It examines pairs of multiplier bits ($Q_n$ and $Q_{n+1}$); if they are `10`, the multiplicand is subtracted from the partial product; if `01`, the multiplicand is added; and if `00` or `11`, no arithmetic operation is performed. After each step, an arithmetic right shift is performed on the combined registers containing the partial product and the multiplier. This process repeats for each bit in the multiplier.

2. **Explain Restoring and Non-Restoring Division algorithms.** _Frequency: 2 times (Model Question, 2025)_

Both algorithms are used for binary division. In **Restoring Division**, the divisor is subtracted from the dividend; if the result is negative, the original value is "restored" by adding the divisor back before shifting. In **Non-Restoring Division**, the restoration step is skipped. If a subtraction results in a negative value, the algorithm simply shifts and adds the divisor in the next step, which is mathematically equivalent but more efficient in terms of hardware cycles.

---

### Unit 8: Memory Organization

1. **Discuss Cache Memory and its mapping principles.** _Frequency: 3 times (Model Question, 2024, 2025)_

**Cache Memory** is a small, high-speed memory placed between the CPU and main memory to store frequently accessed data, improving overall performance based on the **Locality of Reference** principle. **Mapping** defines how data is transferred from main memory to cache:

- **Associative Mapping**: Any block of main memory can be stored in any cache line; it is flexible but requires expensive hardware for simultaneous comparison.
- **Direct Mapping**: Each block of main memory maps to exactly one specific cache line, making it simple but prone to conflict misses.
- **Set-Associative Mapping**: A compromise where blocks map to a specific "set" of lines.

---

### Unit 9: Input Output Organization

1. **What is Direct Memory Access (DMA)? Explain its working mechanism.** _Frequency: 2 times (Model Question, 2024)_

**DMA** is a method that allows I/O devices to transfer large blocks of data directly to or from main memory without continuous CPU intervention. The CPU initializes the **DMA Controller** with the starting memory address, word count, and transfer mode (read/write). The DMA then takes control of the system bus ("cycle stealing"), transfers the data block, and finally sends an interrupt signal to the CPU to indicate completion.

---

### Unit 10: Multiprocessor

1. **Explain the Crossbar Switch interconnection structure.** _Frequency: 2 times (Model Question, 2025)_

A **Crossbar Switch** is an interconnection structure used in multiprocessor systems where a grid of switching elements connects every processor bus to every memory module bus. It allows for multiple simultaneous data transfers as long as they are directed at different memory modules. While it provides the highest total transfer rate, it requires complex hardware as the number of switching points increases with the square of the number of processors and modules.

Would you like me to find more sources on specific modern CPU architectures like ARM big.LITTLE or GPUs to supplement these pre-board answers?