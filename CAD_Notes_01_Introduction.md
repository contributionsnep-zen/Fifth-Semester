# Chapter 1: Introduction to Computer Architecture

## 1.1 Computer Organization vs Architecture

### Definition:
- **Computer Architecture**: The set of attributes of a computing system as seen by the programmer, including instruction set, memory organization, and I/O organization
- **Computer Organization**: The operational units and their interconnections that realize the architectural specifications

### Key Differences:
| Aspect | Architecture | Organization |
|--------|--------------|--------------|
| Focus | What the computer does | How the computer does it |
| Visible | Yes (to programmer) | No (internal implementation) |
| Scope | Instruction set | Circuit design, signals |
| Example | Instruction format | CPU implementation |

### Examples:
- **Architecture**: x86, ARM, MIPS instruction sets
- **Organization**: Pipeline design, cache configuration, memory hierarchy

---

## 1.2 Structure and Function

### Computer Functions:
1. **Data Processing** - Performing arithmetic and logical operations
2. **Data Storage** - Storing data temporarily and permanently
3. **Data Movement** - Moving data between various components
4. **Control** - Directing the operation of components

### Basic Structure:
```
┌─────────────────────────────────────────┐
│   PROCESSOR (CPU)                       │
│  ┌──────────────────────────────────┐   │
│  │ ALU (Arithmetic Logic Unit)      │   │
│  │ Registers (Fast Memory)          │   │
│  │ Control Unit                     │   │
│  └──────────────────────────────────┘   │
└──────────────────────────────────────────┘
         ↕ Bus ↕ Bus ↕ Bus
┌──────────────────────────────────────────┐
│ Main Memory                              │
└──────────────────────────────────────────┘
         ↕ Bus ↕ Bus ↕ Bus
┌──────────────────────────────────────────┐
│ I/O Modules                              │
│ (Input/Output)                           │
└──────────────────────────────────────────┘
```

---

## 1.3 Computer Components and Functions

### Major Components:

#### 1. **Processor (CPU)**
- **Function**: Executes instructions and controls system
- **Contains**: ALU, Registers, Control Unit
- **Speed**: Fastest component

#### 2. **Main Memory**
- **Function**: Stores instructions and data
- **Characteristics**: Fast access, volatile, limited size
- **Speed**: Slower than CPU, faster than secondary storage

#### 3. **I/O Modules**
- **Function**: Interfaces external devices with the system
- **Examples**: Keyboard controller, Display controller, Disk controller

#### 4. **System Bus**
- **Function**: Transfers data, address, and control signals
- **Types**: Data bus, Address bus, Control bus

#### 5. **Control Unit**
- **Function**: Directs operation of all components
- **Role**: Fetches instructions, decodes them, executes them

---

## 1.4 Structure of IAS Machine

### Overview:
IAS (Institute for Advanced Study) machine - First stored-program computer, designed by von Neumann

### Memory Organization:
- **Total Memory**: 1024 words (40-bit words)
- **Word Structure**: Divided into two 20-bit instructions
- **Address Space**: 10 bits for addressing

### Instruction Format:
```
Instruction Format (20 bits):
┌─────────┬─────────────────┐
│ Op Code │   Address       │
│ (8 bits)│ (12 bits)       │
└─────────┴─────────────────┘
```

### Main Registers:
1. **Accumulator (AC)** - Stores operands and results
2. **Multiplier-Quotient (MQ)** - Stores operands and results
3. **Memory Buffer Register (MBR)** - Holds data from memory
4. **Memory Address Register (MAR)** - Holds address of memory location
5. **Instruction Register (IR)** - Holds current instruction
6. **Instruction Buffer Register (IBR)** - Holds next instruction

### Functional Units:
- **ALU**: Performs arithmetic operations
- **Control Circuits**: Manage instruction execution
- **I/O Equipment**: Input/Output devices

### IAS Machine Block Diagram:
```
┌─────────────────────────────────────────┐
│   PROCESSOR                             │
│ ┌─────────────────────────────────────┐ │
│ │ AC, MQ, IR, IBR, MAR, MBR          │ │
│ │ (Registers)                         │ │
│ ├─────────────────────────────────────┤ │
│ │ ALU & Control Circuits              │ │
│ └─────────────────────────────────────┘ │
└──────────┬──────────────────────────────┘
           │
      System Bus
           │
┌──────────┴──────────────────────────────┐
│        MEMORY                           │
│ 1024 × 40-bit words                     │
└─────────────────────────────────────────┘
           │
      System Bus
           │
┌──────────┴──────────────────────────────┐
│     I/O Equipment                       │
└─────────────────────────────────────────┘
```

---

## 1.5 Interconnection Structure

### Purpose:
- Allows components to communicate with each other
- Transfers data, address, and control signals

### Types:

#### 1. **Point-to-Point Connections**
- Direct connection between two components
- Used for high-speed transfers
- Example: CPU to Cache

#### 2. **Bus Interconnection**
- Single communication pathway shared by multiple devices
- Most common in computer systems

#### 3. **Switched Interconnection**
- Uses switches to route data between components
- Used in multiprocessor systems

### Interconnection Bus:
A bus is a pathway that allows data and control signals to be transferred between various components.

---

## 1.6 Bus Interconnection

### Definition:
A bus is a shared communication pathway consisting of a set of lines that carry address, data, and control signals.

### Types of Bus Lines:

#### 1. **Address Bus**
- **Width**: Determines maximum memory size
- **Direction**: Unidirectional (from CPU)
- **Function**: Carries address information
- **Formula**: With n-bit address bus → 2^n memory locations

#### 2. **Data Bus**
- **Width**: Typically 8, 16, 32, or 64 bits
- **Direction**: Bidirectional
- **Function**: Carries actual data
- **Speed**: Bandwidth = Width × Clock Frequency

#### 3. **Control Bus**
- **Direction**: Bidirectional
- **Function**: Carries control signals (Read, Write, Interrupt, etc.)
- **Signals**: Various control and status signals

### Bus Architecture:

```
        CPU
         │
    ┌────┼────┐
    │    │    │
   AC   MAR   MBR
    │    │    │
    └────┼────┘
         │
    ┌────────────────┐
    │   System Bus   │
    ├────────────────┤
    │ Address Bus    │ → Memory Address
    │ Data Bus       │ ↔ Data Transfer
    │ Control Bus    │ ← Control Signals
    └────────────────┘
         │    │
    Memory  I/O
```

### Bus Standards:
- **ISA** (Industry Standard Architecture)
- **PCI** (Peripheral Component Interconnect)
- **USB** (Universal Serial Bus)
- **AGP** (Accelerated Graphics Port)

### Bus Characteristics:
| Characteristic | Description |
|---|---|
| Width | Number of lines (8, 16, 32, 64-bit) |
| Speed | Clock frequency (MHz/GHz) |
| Bandwidth | Width × Frequency (MB/s or GB/s) |
| Protocol | Rules for using the bus |

---

## Key Questions & Answers

### Q1: Differentiate between Computer Organization and Architecture
**Ans**: Computer Architecture refers to the attributes of a system visible to a programmer, such as instruction set and memory organization, while Computer Organization refers to the operational units and their interconnections that realize the architectural specifications.

### Q2: What are the main functions of a computer?
**Ans**: The main functions are:
1. Data Processing (arithmetic and logical operations)
2. Data Storage (temporary and permanent storage)
3. Data Movement (between components)
4. Control (directing operations)

### Q3: What is the purpose of the IAS machine structure?
**Ans**: The IAS machine was the first stored-program computer that demonstrated the principle of storing both instructions and data in memory, which became the basis for modern computer design.

### Q4: What is the significance of bus interconnection?
**Ans**: Bus interconnection allows multiple components to communicate efficiently through a shared pathway, reducing the number of connections needed compared to point-to-point connections.

---

## Summary
- Computer architecture defines WHAT a computer does; organization defines HOW it does it
- IAS machine introduced stored-program concept with von Neumann architecture
- Bus interconnection provides efficient communication between CPU, Memory, and I/O
- Understanding system structure is fundamental to computer design
