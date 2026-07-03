# Chapter 3: Basic Computer Organization and Design
*(6 Hrs — based on the classic “Basic Computer” model used in Computer Organization & Architecture courses.)*

## 3.1 Instruction Code, Operation Code, Stored Program Concept

### Stored Program Concept
A computer runs a **program**: a sequence of instructions stored in memory along with the data those instructions act on.  
Because the program is kept in ordinary read/write memory rather than being hard-wired, the computer’s behavior can be changed simply by loading a different program.

**Example:** To add 1000 pairs of numbers, you do not need 1000 separate `ADD` instructions. You write one `ADD` inside a loop, and the program updates the operand addresses each time.

### Instruction Code
An **instruction code** is a group of bits that tells the computer which operation to perform.

It usually has two parts:

| Part | Purpose |
|---|---|
| Operation Code (Opcode) | What to do — add, load, branch, etc. |
| Address | Where the operand is — a register or memory location |

The number of opcode bits needed is:
$$
\[
\log_2(\text{number of distinct operations})
\]
$$
### Basic Computer Instruction Word
The Basic Computer uses a **16-bit instruction word**:

| Bit 15 | Bits 14–12 | Bits 11–0 |
|---|---|---|
| I (Indirect bit) | Opcode (3 bits) | Address (12 bits) |

### Two Categories of Instructions
1. **Memory-Reference Instruction (MRI)** — opcode `000` to `110`.  
   The 12-bit address field points to a memory operand.

2. **Non-memory-reference instruction** — opcode `111`.  
   Here the address field is no longer treated as an address:
   - `I = 0` → **Register-Reference Instruction**
   - `I = 1` → **Input–Output Instruction**

---

## 3.2 Registers and Memory of Basic Computer, Common Bus System

### Memory
The basic computer has:

- **4096 words**
- **16 bits per word**

Since $$ \(2^{12} = 4096\) $$, a **12-bit address** is enough to select one memory location.

### Registers

| Register | Symbol | Size | Purpose |
|---|---|---:|---|
| Data Register | DR | 16 bits | Holds the operand read from memory |
| Address Register | AR | 12 bits | Holds the address sent to memory |
| Accumulator | AC | 16 bits | General-purpose processing register |
| Instruction Register | IR | 16 bits | Holds the fetched instruction |
| Program Counter | PC | 12 bits | Holds the address of the next instruction |
| Temporary Register | TR | 16 bits | Holds temporary data during execution |
| Input Register | INPR | 8 bits | Holds a character from the input device |
| Output Register | OUTR | 8 bits | Holds a character for the output device |

### Flip-Flops and Control Registers

| Flip-Flop | Purpose |
|---|---|
| E | Extra bit; stores carry-out or overflow from AC |
| I | Holds the indirect-addressing bit copied from IR bit 15 |
| S | Start/stop control for the clock (`1` = running, `0` = halted) |
| R | Interrupt flip-flop |
| IEN | Interrupt-enable; master switch for interrupts |
| FGI | Input flag; set when INPR has a fresh character |
| FGO | Output flag; set when the output device is ready |
| SC | Sequence Counter; generates timing signals `T0`, `T1`, `T2`, ... |

### Why a Common Bus?
If every register were directly connected to every other register, the wiring would become very complex.  
So the basic computer uses **one 16-bit common bus**, and a 3-bit selector chooses which unit drives the bus.

### Bus Selection Table

| S2 | S1 | S0 | Unit placed on the bus |
|---:|---:|---:|---|
| 0 | 0 | 0 | none (external input) |
| 0 | 0 | 1 | AR |
| 0 | 1 | 0 | PC |
| 0 | 1 | 1 | DR |
| 1 | 0 | 0 | AC |
| 1 | 0 | 1 | IR |
| 1 | 1 | 0 | TR |
| 1 | 1 | 1 | Memory |

### Important Notes
- Each register also has its own **LD** (load), **INR** (increment), or **CLR** (clear) control line.
- Selecting a register onto the bus and loading a register are two separate actions.
- **AC** does not load directly from the bus. Its input comes from the **Adder/Logic circuit**.
- Memory address comes directly from **AR**, not through the 16-bit bus.
- **INPR → AC** and **AC → OUTR** are direct paths, not common-bus transfers.

---

## 3.3 Instruction Cycle of Basic Computer

The **instruction cycle** repeats for every instruction:

**Fetch → Decode → Resolve effective address (if needed) → Execute**

### Fetch and Decode
These steps are common to all instructions.

| Timing | Micro-operation | Meaning |
|---|---|---|
| T0 | `AR ← PC` | Load the next instruction address into AR |
| T1 | `IR ← M[AR]`, `PC ← PC + 1` | Fetch instruction into IR; advance PC |
| T2 | `AR ← IR(0–11)`, `I ← IR(15)` | Decode address field and indirect bit |

The opcode bits `IR(12–14)` go to a 3-to-8 decoder, which produces `D0` to `D7`.

### Determining the Type of Instruction

| Condition | Instruction Type |
|---|---|
| `D7 = 0` | Memory-Reference Instruction |
| `D7 = 1`, `I = 0` | Register-Reference Instruction |
| `D7 = 1`, `I = 1` | Input–Output Instruction |

### Effective Address for MRI
If a memory-reference instruction uses indirect addressing (`I = 1`), one extra step is required:

- `D7' I T3: AR ← M[AR]`

This fetches the real effective address.

If `I = 0`, no extra step is needed because `AR` already contains the effective address.

---

### Memory-Reference Instructions (MRI)

These are the 7 memory-reference instructions:

| Opcode | Symbol | Register Transfer | Description |
|---|---|---|---|
| `000` | AND | `AC ← AC ∧ M[AR]` | Logical AND into AC |
| `001` | ADD | `AC ← AC + M[AR]`, `E ← Cout` | Add to AC; carry into E |
| `010` | LDA | `AC ← M[AR]` | Load AC from memory |
| `011` | STA | `M[AR] ← AC` | Store AC into memory |
| `100` | BUN | `PC ← AR` | Branch unconditionally |
| `101` | BSA | `M[AR] ← PC`, `PC ← AR + 1` | Branch and Save Return Address |
| `110` | ISZ | `M[AR] ← M[AR] + 1`; if result = 0, `PC ← PC + 1` | Increment and Skip if Zero |

#### Simple meaning of BSA
Before jumping to a subroutine, BSA stores the return address in memory, then jumps to the first instruction of the subroutine.

#### Simple meaning of ISZ
ISZ is often used for loops: it increments a counter, and if the result becomes zero, the next instruction is skipped.

### Detailed Execution Timing

| Instruction | Indirect step (`T3`) | Execution |
|---|---|---|
| AND | `AR ← M[AR]` | `T4: DR ← M[AR]` → `T5: AC ← AC ∧ DR`, `SC ← 0` |
| ADD | `AR ← M[AR]` | `T4: DR ← M[AR]` → `T5: AC ← AC + DR`, `E ← Cout`, `SC ← 0` |
| LDA | `AR ← M[AR]` | `T4: DR ← M[AR]` → `T5: AC ← DR`, `SC ← 0` |
| STA | `AR ← M[AR]` | `T4: M[AR] ← AC`, `SC ← 0` |
| BUN | `AR ← M[AR]` | `T4: PC ← AR`, `SC ← 0` |
| BSA | `AR ← M[AR]` | `T4: M[AR] ← PC`, `AR ← AR + 1` → `T5: PC ← AR`, `SC ← 0` |
| ISZ | `AR ← M[AR]` | `T4: DR ← M[AR]` → `T5: DR ← DR + 1` → `T6: M[AR] ← DR`; if `DR = 0`, `PC ← PC + 1`; `SC ← 0` |

---

### Register-Reference Instructions
These occur when `opcode = 111` and `I = 0`.

Common timing:
$$
\[
r = D7 \cdot I' \cdot T3
\]
$$

| Bit | Symbol | Register Transfer | Description |
|---|---|---|---|
| B11 | CLA | `AC ← 0` | Clear AC |
| B10 | CLE | `E ← 0` | Clear E |
| B9 | CMA | `AC ← AC'` | Complement AC |
| B8 | CME | `E ← E'` | Complement E |
| B7 | CIR | circulate AC and E right | Rotate right |
| B6 | CIL | circulate AC and E left | Rotate left |
| B5 | INC | `AC ← AC + 1` | Increment AC |
| B4 | SPA | if `AC(15) = 0`, `PC ← PC + 1` | Skip if AC positive |
| B3 | SNA | if `AC(15) = 1`, `PC ← PC + 1` | Skip if AC negative |
| B2 | SZA | if `AC = 0`, `PC ← PC + 1` | Skip if AC zero |
| B1 | SZE | if `E = 0`, `PC ← PC + 1` | Skip if E zero |
| B0 | HLT | `S ← 0` | Halt the computer |

#### Notes
- `AC(15)` is the sign bit of the accumulator.
- `CIR` and `CIL` treat **E:AC** as a 17-bit ring.

---

### Input–Output Instructions
These occur when `opcode = 111` and `I = 1`.

Common timing:
$$
\[
p = D7 \cdot I \cdot T3
\]
$$

| Bit | Symbol | Register Transfer | Description |
|---|---|---|---|
| B11 | INP | `AC(0–7) ← INPR`, `FGI ← 0` | Input a character |
| B10 | OUT | `OUTR ← AC(0–7)`, `FGO ← 0` | Output a character |
| B9 | SKI | if `FGI = 1`, `PC ← PC + 1` | Skip on input flag |
| B8 | SKO | if `FGO = 1`, `PC ← PC + 1` | Skip on output flag |
| B7 | ION | `IEN ← 1` | Turn interrupts on |
| B6 | IOF | `IEN ← 0` | Turn interrupts off |

---

### Program Interrupt
I/O devices are much slower than the CPU. Instead of continuously checking their status, the CPU can be interrupted only when a device is ready.

#### Important interrupt signals
- **IEN**: master enable for interrupts
- **FGI / FGO**: set when input or output device is ready
- **R**: set to 1 when an interrupt is accepted

Interrupt request condition:
$$
\[
IEN \land (FGI \lor FGO) \rightarrow R = 1
\]
$$
This is checked at the end of every instruction.

### Interrupt Cycle
When `R = 1`, the next cycle becomes the interrupt cycle.

| Timing | Micro-operation | Meaning |
|---|---|---|
| RT0 | `AR ← 0`, `TR ← PC` | Put 0 in AR; save return address in TR |
| RT1 | `M[AR] ← TR`, `PC ← 0` | Store return address in memory location 0 |
| RT2 | `PC ← PC + 1`, `IEN ← 0`, `R ← 0`, `SC ← 0` | Start ISR at address 1; disable interrupts |

The Interrupt Service Routine begins at address **1** and returns by using an indirect `BUN` through address 0.

---

## 3.4 Description and Flowchart of Basic Computer

### Description
The basic computer follows a fixed sequence:
1. Fetch the instruction from memory.
2. Decode the opcode and address field.
3. Determine the instruction type.
4. Resolve the effective address if indirect addressing is used.
5. Execute the instruction.
6. Clear the sequence counter.
7. Check for interrupt request.

### Flowchart

```mermaid
flowchart TD
    Start(["Start — SC = 0"]) --> T0["T0: AR ← PC"]
    T0 --> T1["T1: IR ← M[AR], PC ← PC+1"]
    T1 --> T2["T2: Decode opcode → D0..D7, AR ← IR(0-11), I ← IR(15)"]
    T2 --> D7{"D7 = 1 ? (opcode = 111)"}

    D7 -- "No, Memory-Reference" --> IndCheck{"I = 1 ? (Indirect)"}
    IndCheck -- "Yes" --> T3a["T3: AR ← M[AR]"]
    T3a --> ExecMRI["T4-T6: Execute AND / ADD / LDA / STA / BUN / BSA / ISZ"]
    IndCheck -- "No" --> ExecMRI

    D7 -- "Yes" --> IBranch{"I = 0 or I = 1 ?"}
    IBranch -- "I = 0, Register-Ref" --> ExecReg["T3: Execute CLA / CLE / CMA / CIR / INC / SPA / HLT etc."]
    IBranch -- "I = 1, I-O" --> ExecIO["T3: Execute INP / OUT / SKI / SKO / ION / IOF"]

    ExecMRI --> SCclr["SC ← 0"]
    ExecReg --> SCclr
    ExecIO --> SCclr

    SCclr --> IntCheck{"IEN and (FGI or FGO) ?"}
    IntCheck -- "Yes" --> R1["R ← 1"]
    R1 --> RT0["RT0: AR ← 0, TR ← PC"]
    RT0 --> RT1["RT1: M[AR] ← TR, PC ← 0"]
    RT1 --> RT2["RT2: PC ← PC+1, IEN ← 0, R ← 0, SC ← 0"]
    RT2 --> T0
    IntCheck -- "No" --> T0
```

### Step-by-step Answer for Exams
1. **Fetch** the instruction addressed by `PC` into `IR` and increment `PC`.
2. **Decode** the opcode, address field, and indirect bit.
3. **Determine the instruction type**: memory-reference, register-reference, or I/O.
4. If memory-reference and indirect, resolve the **effective address**.
5. **Execute** the instruction using the required micro-operations.
6. Clear `SC` so the next instruction cycle can begin.
7. Check for interrupt request and, if needed, run the interrupt cycle.

---

## Quick Revision Summary

- Instruction word = **16 bits** = 1 (`I`) + 3 (opcode) + 12 (address)
- Memory = **4096 × 16**
- Registers: **AR, PC, DR, AC, IR, TR, INPR, OUTR**
- Flip-flops: **E, I, S, R, IEN, FGI, FGO**
- Sequence counter: **SC**
- Total instructions: **7 Memory-Reference + 12 Register-Reference + 6 I/O = 25**
- **D7** decides whether an instruction is memory-reference or non-memory-reference
- Interrupt sequence:
  `AR ← 0, TR ← PC` → `M[AR] ← TR, PC ← 0` → `PC ← PC + 1, IEN ← 0, R ← 0`
- **BSA** saves the return address before branching
- **ISZ** increments a memory word and skips the next instruction if the result becomes zero
