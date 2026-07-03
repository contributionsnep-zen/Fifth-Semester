# Chapter 9: Input Output Organization

## 9.1 Input-Output Interface

### I/O Bus and Interface Modules

**I/O Bus Architecture**:
```
┌──────────────────────────────────────┐
│  CPU         Memory         I/O BUS  │
├──────────────────────────────────────┤
│   │              │             │     │
│   └──────┬───────┘             │     │
│          │                     │     │
│      ┌───▼──────────────────┐  │     │
│      │   System Bus         │  │     │
│      └───┬──────────────────┘  │     │
│          │                     │     │
│      ┌───▼─────────────────────▼─────▼────┐
│      │     I/O Interface Module            │
│      ├────────────────────────────────────┤
│      │ • Address Decoder                  │
│      │ • Data Buffer                      │
│      │ • Status Register                  │
│      │ • Control Register                 │
│      └────────────┬──────────────────────┘
│                   │
│      ┌────────────▼──────────────┐
│      │   I/O Devices Bus         │
│      └────────────┬──────────────┘
│                   │
│      ┌────────────┴──────────────┐
│      │    Peripheral Devices     │
│      ├──────────────────────────┤
│      │ • Keyboard Controller    │
│      │ • Display Controller     │
│      │ • Disk Controller        │
│      │ • Network Interface      │
│      └──────────────────────────┘
```

### I/O vs. Memory Bus

| Feature | Memory Bus | I/O Bus |
|---------|-----------|---------|
| Speed | High speed (CPU speed) | Slower |
| Address Space | Full address range | I/O address space |
| Purpose | CPU ↔ Memory | CPU ↔ I/O |
| Protocol | Synchronous | Async or Sync |
| Examples | FSB, QPI | PCI, USB |

### Isolated vs. Memory-Mapped I/O

#### **1. Isolated I/O (I/O-Mapped)**
- Separate I/O address space (distinct from memory)
- Special instructions for I/O: IN, OUT

```
Address Space Division:
┌─────────────────┐
│ Memory Space    │ (0x00000 - 0x3FFFF)
│ (256 KB)        │
├─────────────────┤
│ I/O Space       │ (0x0000 - 0xFFFF)
│ (64 KB)         │ ← Separate addresses
└─────────────────┘

Instructions:
OUT  0x20, AL    (Write to I/O address 0x20)
IN   AL, 0x20    (Read from I/O address 0x20)

Examples: x86, 8080
```

**Advantages**:
- Separate address space, no conflict with memory
- Special I/O instructions, clear intent
- Simpler hardware

**Disadvantages**:
- Separate address space to manage
- Can't use memory-referencing instructions

#### **2. Memory-Mapped I/O**
- I/O devices occupy address space within memory
- Same instructions as memory access

```
Address Space:
┌─────────────────────────┐
│ Memory (0x00000-0x7FFFF)│
├─────────────────────────┤
│ I/O Devices (0x80000-   │ ← In memory space
│            0xFFFFF)     │
└─────────────────────────┘

Instructions:
MOV AL, [0x8000]  (Read from I/O device)
MOV [0x8000], AL  (Write to I/O device)

Examples: ARM, MIPS, PowerPC
```

**Advantages**:
- Can use all memory instructions
- Simpler instruction set
- Easier to program

**Disadvantages**:
- Uses part of memory space
- I/O addresses look like memory addresses

---

## 9.2 Asynchronous Data Transfer

**Purpose**: Transfer data between CPU and devices operating at different speeds

### Strobe Control

**Concept**: One device controls timing with strobe signal

```
Source Device (Transmitter):
┌─────────────┐
│ Data        │─────────────┐
│ Strobe      │─────┐       │
└─────────────┘     │       │
                    │       │
                    ▼       │
            ┌───────────────▼────┐
            │ Receiving Device   │
            │ Samples on strobe  │
            └────────────────────┘

Timing Diagram:
Data:    ─────┬──────────┬─────
            Old Data   New Data
            │            │
Strobe:  ───┴────┐       └─────
               Sample

Receiver samples data when strobe is high
```

**Types**:

#### **Strobe from Source (Transmitter)**:
```
Source provides:
- Valid Data on data bus
- STROBE signal (indicates data ready)

Receiver:
- Samples data when STROBE = 1
- Processes immediately
```

#### **Strobe from Destination (Receiver)**:
```
Receiver provides:
- Ready signal (indicates can receive)

Source:
- Places data on bus
- Waits for Ready signal
- Transfers when Ready = 1
```

### Handshaking

**Concept**: Bidirectional control signals for synchronization

**Two-way Handshaking**:
```
Timing Sequence:

Time→

Sender:  [Ready Data]
            │
            └─→ STROBE ─────────┐
                                │
Receiver:              ACK ──────┘
            │                │
            └─ Received ──────┘
            
4 steps:
1. Sender sends data + STROBE
2. Receiver detects STROBE
3. Receiver sends ACK
4. Sender removes STROBE (after detecting ACK)
```

**Example**:
```
CPU ←→ Printer

CPU: Place data on bus + Data_Ready signal
                            ↓
Printer: Detect Data_Ready, accept data
                            ↓
Printer: Send Acknowledge signal
                            ↓
CPU: Detect Acknowledge, remove Data_Ready
```

---

## 9.3 Modes of Data Transfer

### 1. Programmed I/O

**Concept**: CPU directly controls all data transfer

**Process**:
```
CPU:
1. Check device status (ready?)
2. If ready: Read/Write data from/to device
3. Repeat until all data transferred
4. Check for errors

Polling Loop:
LOOP: Check_Status
      if NOT Ready, go to LOOP
      Transfer Data
      if more data, go to LOOP
```

**Example**:
```Assembly
      LDA  STATUS    ; Load device status
      AND  READY     ; Check if ready
      BNZ  LOOP      ; If not ready, loop
      
      LDA  DATA      ; Load data from device
      STA  BUFFER    ; Store in memory
      
      BUN  LOOP      ; Repeat for next data
```

**Characteristics**:
- CPU does all work
- CPU must continuously poll device
- Inefficient (CPU wastes cycles)
- Simple hardware

### 2. Interrupt-Initiated I/O

**Concept**: Device interrupts CPU when data ready

**Process**:
```
Normal Execution
      ↓
Device signals interrupt (data ready)
      ↓
CPU saves state (PC, flags)
      ↓
CPU jumps to Interrupt Service Routine (ISR)
      ↓
ISR transfers data
      ↓
CPU resumes normal execution
```

**Advantages**:
- CPU not wasting cycles on polling
- Better performance
- Device-driven

**Implementation**:
```
Device: [INTR] signal → CPU
        (high when interrupt)
        
CPU: Check INTR flag
     if set:
        Save state
        Jump to ISR
```

**Example**:
```Assembly
; Normal program
       LOAD A
       ADD B
       ; INTERRUPT occurs here!
       ; CPU saves state, jumps to ISR
       
; Interrupt Service Routine
ISR:   PUSH AC       ; Save AC
       LDA  DATA     ; Read from device
       STA  BUFFER   ; Store data
       POP  AC       ; Restore AC
       RET           ; Return to normal
```

### 3. Direct Memory Access (DMA)

**Concept**: Device transfers data directly to/from memory without CPU involvement

**Components**:
```
CPU  ←→  DMA Controller  ←→  Device
                ↓
           Memory

DMA Controller:
- Takes control of memory bus
- Handles address generation
- Manages data transfer
- Interrupts CPU when done
```

**Process**:
```
CPU:
1. Set up DMA controller
   - Source/Destination address
   - Data count
   - Direction (read/write)

2. Start DMA transfer

3. Continue normal execution

DMA Controller:
- Takes memory bus control
- Transfers data block
- Increments addresses
- Decrements count

When done:
- Returns bus to CPU
- Interrupts CPU (optional)
```

**Advantages**:
- CPU free for other tasks
- High throughput (bulk data transfer)
- Fastest I/O method

**Disadvantages**:
- Complex hardware
- Memory bus conflicts possible
- Higher cost

**Example**: Reading block from disk to memory
```
Normal: CPU transfers 1 byte at a time (slow)
        100 bytes × 1 μs/byte = 100 μs

DMA: Transfer all bytes without CPU
     100 bytes × 0.1 μs/byte = 10 μs (estimated)
```

---

## 9.4 & 9.5 Priority Interrupts and DMA

### Priority Interrupt

**Concept**: Multiple devices with different priorities

#### **1. Polling (Software Priority)**
- Check devices in fixed order
- Device checked first has highest priority

```
ISR:   PUSH AC
       CMP FLAG1   ; Check device 1
       BNZ DEV1    ; Highest priority
       
       CMP FLAG2   ; Check device 2
       BNZ DEV2    ; Medium priority
       
       CMP FLAG3   ; Check device 3
       BNZ DEV3    ; Lowest priority
       
       POP AC
       RET
       
DEV1:  ; Handle device 1
       POP AC
       RET
```

**Disadvantage**: Software overhead, priority fixed by code

#### **2. Daisy-Chaining (Hardware Priority)**
- Devices connected in series
- Interrupt acknowledge passed through chain
- Device closest to CPU has highest priority

```
                     ┌──────┐
                     │ CPU  │
                     └──┬───┘
                        │ INTA
     ┌────────┐    ┌────▼────┐    ┌───────┐
     │ Dev 1  │◄───┤ Dev 2   │◄───┤ Dev 3 │
     │ Highest│    │ Medium  │    │Lowest │
     └────────┘    └─────────┘    └───────┘
     (gets ack     (passes if     (lowest
      first)       not requesting) priority)

Interrupt Line: Connected in parallel (all see it)
Ack Line: Passed serially (daisy-chain)
```

**Advantage**: Simple hardware, automatic priority
**Disadvantage**: Serial ack propagation, slower

#### **3. Parallel Priority Interrupt (Priority Encoder)**
- All devices connected to priority encoder
- Encoder selects highest priority device
- Hardware determines priority

```
       Interrupt
       Requests    Priority      CPU
         ┐ ┐ ┐ ┐    Encoder      │
         │ │ │ │      │          │
Dev1 ────┤ │ │ ├─→ Priority  ┌──▼──┐
Dev2 ────┤ │ │ ├─→ Vector    │ CPU │
Dev3 ────┤ │ ├───→ Generator │     │
Dev4 ────┴─┘ ├───→           └─────┘
             │    Ack
             │
        Device Number
        selected
```

**Advantage**: Fast, hardware priority, flexible
**Disadvantage**: More complex hardware

---

### Direct Memory Access (DMA) - Detailed

#### **DMA Controller Components**:
```
DMA Controller:
┌────────────────────────────────────┐
│ Address Register (Memory address)  │
├────────────────────────────────────┤
│ Count Register (Words to transfer) │
├────────────────────────────────────┤
│ Control Register (Direction, mode) │
├────────────────────────────────────┤
│ Sequencer (Address increment logic)│
└────────────────────────────────────┘
```

#### **DMA Transfer Process**:
1. **Initialization** (by CPU):
   - Load Address Register with start address
   - Load Count Register with data words
   - Load Control Register (read/write mode)

2. **Transfer**:
   - DMA requests memory bus
   - CPU releases bus if not critical
   - DMA transfers one word
   - Increments address, decrements count
   - Repeats until count = 0

3. **Completion**:
   - DMA releases bus to CPU
   - Interrupts CPU (if enabled)

#### **DMA vs IOP (I/O Processor)**:

| Feature | DMA | IOP |
|---------|-----|-----|
| Independence | Limited | Complete |
| Bus Control | Requests when needed | Shares with CPU |
| Instructions | None (hardwired) | Has instruction set |
| Capability | Simple transfers | Complex I/O operations |
| Cost | Cheaper | More expensive |
| Flexibility | Limited | High |

**IOP Advantages**:
- Can execute programs
- Handle complex I/O sequences
- Process multiple I/O operations
- Reduces CPU load significantly

---

## Key Questions & Answers

### Q1: Difference between Isolated and Memory-Mapped I/O
**Ans**: Isolated I/O has separate address space with special I/O instructions (IN/OUT). Memory-mapped I/O places I/O devices in memory address space and uses regular memory instructions. Memory-mapped is simpler but uses memory space.

### Q2: Compare Programmed and Interrupt I/O
**Ans**: Programmed I/O has CPU polling device continuously (inefficient, simple). Interrupt I/O has device signal CPU when ready (efficient, complex). Interrupt-driven is faster for slow devices.

### Q3: What are DMA priority schemes?
**Ans**: Polling (software priority), Daisy-Chaining (hardware serial priority), Parallel Priority Interrupt (hardware parallel priority). Each trades off simplicity and performance.

### Q4: When to use DMA vs programmed I/O?
**Ans**: Use Programmed I/O for slow devices or small data transfers. Use DMA for fast devices or large bulk transfers to avoid wasting CPU cycles.

---

## Summary
- I/O interface modules mediate between CPU and peripherals
- Isolated I/O has separate address space; Memory-mapped shares with memory
- Asynchronous transfer uses strobe or handshaking signals
- Three I/O transfer modes: Programmed (CPU), Interrupt (device), DMA (direct)
- Priority interrupts: Polling, Daisy-chaining, or Parallel Priority
- DMA enables fast bulk transfers; IOP provides complete I/O independence
