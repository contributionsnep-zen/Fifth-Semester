# Chapter 2: Register Transfer and Micro-operations
**Subject:** Computer Architecture and Design (CAD)  
**University:** Purbanchal University | **College:** KCC  
**Chapter Hours:** 5 Hrs  

> 📌 **[model, 2025]** tag marks topics frequently asked in model/board exams.

---

## Table of Contents
- [2.1 Micro-operation, RTL, Register Transfer, Control Function](#21-micro-operation-rtl-register-transfer-control-function)
- [2.2 Arithmetic Micro-operations](#22-arithmetic-micro-operations)
- [2.3 Logic Micro-operations](#23-logic-micro-operations)
- [2.4 Shift Micro-operations ⭐ \[model, 2025\]](#24-shift-micro-operations--model-2025)

---

## 2.1 Micro-operation, RTL, Register Transfer, Control Function

### 🔹 Micro-operation
A **micro-operation** is an elementary operation performed on data stored in one or more registers in a **single clock pulse**.

- It is the most basic building block of computer operations.
- ==Multiple micro-operations can be performed simultaneously in one clock cycle.==
- The result is either stored in the same register or transferred to another.

**Four types of micro-operations:**

| Type | Description | Example |
|------|-------------|---------|
| Register Transfer | Move data between registers | R2 ← R1 |
| Arithmetic | Perform arithmetic operations | R3 ← R1 + R2 |
| Logic | Perform bitwise logical operations | R1 ← R1 XOR R2 |
| Shift | Shift contents of a register | R1 ← shl R1 |

---

### 🔹 Register Transfer Language (RTL)
**RTL** is a symbolic notation used to describe micro-operations and data transfers among registers.

**RTL Symbols and Conventions:**

| Symbol               | Meaning                     | Example                                  |
| -------------------- | --------------------------- | ---------------------------------------- |
| Capital letters      | Denote registers            | `R1`, `PC`, `MAR`                        |
| Numbers after letter | Specific register number    | `R1`, `R2`                               |
| Parentheses `( )`    | Specific bits of a register | `R1(7)` = bit 7; `R1(0-7)` = bits 0 to 7 |
| `←` (arrow)          | Transfer / assignment       | `R2 ← R1`                                |
| `,` (comma)          | Simultaneous operations     | `R1 ← R2, R2 ← R1`                       |
| `:` (colon)          | Conditional transfer        | `P: R2 ← R1`                             |

**Examples of RTL Notation:**
```
R2 ← R1              → Transfer content of R1 to R2
R1(0-7) ← R2(0-7)   → Transfer lower 8 bits of R2 to R1
R1 ← R1 + R2         → Add R1 and R2, store result in R1
P: R2 ← R1           → Transfer R1 to R2 only if P = 1
```

---

### 🔹 Register Transfer

A **register transfer** moves binary data stored in one register to another.

**Basic Notation:**
```
R2 ← R1
```
This means: "Transfer the content of R1 into R2."

**Key points:**
- Both registers must have the **same number of bits**.
- The source register `R1` is **not destroyed**; it still holds its old value.
- Transfer is **parallel** (all bits at once, simultaneously).

**Hardware Implementation:**
- Requires **a data path** (wire bus) from source to destination.
- Requires a **load enable signal** to tell the destination register when to accept data.
- Often implemented using **multiplexers (MUX)** for multiple source options.

```
       ┌─────────┐             ┌─────────┐
       │   R1    │─────────────│   R2    │
       └─────────┘    Load     └─────────┘
                     ──────►
```

**Simultaneous Transfer:**
```
R1 ← R2, R2 ← R1   (Swap the contents of R1 and R2)
```
This works correctly because both transfers happen at the same clock edge.

---

### 🔹 Control Function
A **control function** is a Boolean expression that determines **when** a micro-operation takes place.

**Notation:**
```
P: R2 ← R1
```
Meaning: Transfer R1 to R2 **only if control condition P = 1**.

**Example with timing:**
```
if (P = 1) then (R2 ← R1)
```

**Hardware:**
- P is derived from control logic (e.g., decoder, state machine).
- It drives the **load input** of the destination register.

```
P ──────────────────────────► Load Enable of R2
                                    │
R1 ──────────────────────────► Data Input of R2
```

**Multiple Control Conditions:**
```
P: R2 ← R1       (if P=1, transfer R1 to R2)
Q: R1 ← R2 + R3  (if Q=1, add R2 and R3, store in R1)
```

---


## 2.2 Arithmetic Micro-operations

Arithmetic micro-operations perform **arithmetic computations** on data stored in registers.

### 🔹 Binary Adder

A **full adder** adds three inputs: **A**, **B**, and **Cin** (carry-in), producing **Sum** and **Cout** (carry-out).

**Full Adder Truth Table:**

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 | 0   | 0   | 0    |
| 0 | 0 | 1   | 1   | 0    |
| 0 | 1 | 0   | 1   | 0    |
| 0 | 1 | 1   | 0   | 1    |
| 1 | 0 | 0   | 1   | 0    |
| 1 | 0 | 1   | 0   | 1    |
| 1 | 1 | 0   | 0   | 1    |
| 1 | 1 | 1   | 1   | 1    |

**Boolean Equations:**
```
Sum  = A ⊕ B ⊕ Cin
Cout = AB + Cin(A ⊕ B)
```

**4-bit Ripple Carry Adder:**
- Chain 4 full adders in series.
- Carry-out of one stage → Carry-in of the next.
- Input: A[3:0], B[3:0], C0=0 → Output: S[3:0], C4

```
     A3 B3    A2 B2    A1 B1    A0 B0
      │  │     │  │     │  │     │  │
    ┌─┴──┴─┐ ┌─┴──┴─┐ ┌─┴──┴─┐ ┌─┴──┴─┐
C4←─│  FA  │←│  FA  │←│  FA  │←│  FA  │← C0=0
    └──────┘ └──────┘ └──────┘ └──────┘
       S3       S2       S1       S0
```

**RTL:** `R3 ← R1 + R2`

---

### 🔹 Binary Adder-Subtractor

Performs both **addition** and **subtraction** using a **mode control input M** and XOR gates.

**Principle (2's Complement Subtraction):**
```
A - B = A + (-B) = A + B' + 1
```

**Operation of XOR Gate with Mode M:**
- When **M = 0**: `B ⊕ 0 = B` → acts as **adder** (A + B)
- When **M = 1**: `B ⊕ 1 = B'` → acts as **subtractor** (A + B' + 1, since M=1 feeds into C0)

**Circuit:**
```
B[i] ─────┬──────── XOR ──────────► input to FA
          M ────────┘              (M also connects to C0)
```

**Operation Table:**

| M | Operation | Result |
|---|-----------|--------|
| 0 | Addition  | S = A + B |
| 1 | Subtraction | S = A - B (2's complement) |

**RTL:**
```
M=0: R3 ← R1 + R2
M=1: R3 ← R1 - R2
```

**Overflow Detection:**
- Overflow occurs when the carry into the sign bit ≠ carry out of the sign bit.
- `V = Cn ⊕ Cn-1` (where Cn is carry out, Cn-1 is carry into MSB)

---

### 🔹 Binary Incrementer

Adds **1** to a binary number. Uses **half adders** (simpler than full adders since one input is always 1).

**Half Adder:**
```
Sum  = A ⊕ B
Carry = A · B
```

**4-bit Incrementer:**
```
A[0] ──► HA ──► S[0] (Carry → next HA)
A[1] ──► HA ──► S[1]
A[2] ──► HA ──► S[2]
A[3] ──► HA ──► S[3], Cout
         ↑
         1 (constant input)
```

**RTL:** `R1 ← R1 + 1`

**Example:**
```
0111 + 0001 = 1000
1100 + 0001 = 1101
```

---

### 🔹 Arithmetic Circuit

A **general-purpose arithmetic circuit** performs multiple operations controlled by selection inputs S1, S0 and carry-in Cin.

**Structure:**
- One 4-bit binary adder
- XOR gates at the B inputs

**Input Y (after XOR):**
```
Y = B   when S0 = 0   (B passes through)
Y = B'  when S0 = 1   (B is complemented)
```

**Input to Adder:**
- Also controlled by S1: S1=0 → Y used; S1=1 → 0 used

**8 Arithmetic Operations:**

| S1 | S0 | Cin | Output D = A + Y + Cin | Operation |
|----|----|-----|------------------------|-----------|
| 0  | 0  | 0   | A + 0                  | Transfer A |
| 0  | 0  | 1   | A + 1                  | Increment A |
| 0  | 1  | 0   | A + B                  | Addition |
| 0  | 1  | 1   | A + B + 1              | Add with Carry |
| 1  | 0  | 0   | A + B̄                 | Subtract with Borrow |
| 1  | 0  | 1   | A + B̄ + 1 = A − B     | Subtraction |
| 1  | 1  | 0   | A − 1                  | Decrement A |
| 1  | 1  | 1   | A                      | Transfer A |

---

## 2.3 Logic Micro-operations

Logic micro-operations perform **bitwise logical operations** on register data.

### 🔹 The 16 Boolean Functions

For two binary variables x and y, there are **2⁴ = 16** possible boolean functions.

| Function | Expression | Name |
|----------|-----------|------|
| F0 | 0 | Clear |
| F1 | xy | AND |
| F2 | xy' | Inhibit |
| F3 | x | Transfer A |
| F4 | x'y | Inhibit |
| F5 | y | Transfer B |
| F6 | x ⊕ y | XOR |
| F7 | x + y | OR |
| F8 | (x + y)' | NOR |
| F9 | (x ⊕ y)' | XNOR |
| F10 | y' | Complement B |
| F11 | x + y' | Implication |
| F12 | x' | Complement A |
| F13 | x' + y | Implication |
| F14 | (xy)' | NAND |
| F15 | 1 | Set all 1s |

**Most commonly used in computers:**
```
AND, OR, XOR, Complement
```

---

### 🔹 Four Basic Logic Micro-operations

**RTL Notation:**

| Operation | RTL | Description |
|-----------|-----|-------------|
| AND | R1 ← R1 ∧ R2 | Bitwise AND |
| OR  | R1 ← R1 ∨ R2 | Bitwise OR |
| XOR | R1 ← R1 ⊕ R2 | Bitwise XOR |
| NOT | R1 ← R1'     | Bitwise Complement |

**Example (8-bit registers):**
```
R1 = 1010 1010
R2 = 1100 1100

AND: R1 ∧ R2 = 1000 1000
OR:  R1 ∨ R2 = 1110 1110
XOR: R1 ⊕ R2 = 0110 0110
NOT: R1'     = 0101 0101
```

---

### 🔹 Hardware Implementation

A single-bit logic cell can implement all 4 operations using MUX.

**Logic Unit (per bit):**

| S1 | S0 | Output F |
|----|----|----------|
| 0  | 0  | A AND B  |
| 0  | 1  | A OR B   |
| 1  | 0  | A XOR B  |
| 1  | 1  | A' (NOT A) |

- S1, S0 are **selection inputs** to the MUX.
- For an n-bit register, use **n** such cells in parallel (each cell processes 1 bit).

```
Ai ──┬──────────────── AND ─────┐
     │ Bi                       │ S1 S0
     ├──────────────── OR ──────┤──────── Fi
     │                          │
     ├──────────────── XOR ─────┤
     │                          │
     └──────────────── NOT ─────┘
                   (MUX selects based on S1, S0)
```

---

### 🔹 Applications of Logic Micro-operations

#### 1. Selective Set (using OR)
Set certain bits to **1** without affecting others.  
The **mask** (B) has 1s at positions to be set.
```
A    = 1010 0000
Mask = 0000 1111
A OR Mask = 1010 1111   ← lower nibble bits are set to 1
```
**RTL:** `R1 ← R1 ∨ R2`

#### 2. Selective Complement (using XOR)
Complement specific bits.  
The **mask** (B) has 1s at positions to be complemented.
```
A    = 1010 0101
Mask = 0000 1111
A XOR Mask = 1010 1010  ← lower 4 bits are complemented
```
**RTL:** `R1 ← R1 ⊕ R2`

#### 3. Selective Clear (using AND with Complement)
Clear specific bits to **0**.  
AND with 0 at the desired positions (mask has 0s there).
```
A      = 1010 1111
Mask   = 1111 0000      ← 0s at positions to clear
A AND Mask = 1010 0000  ← lower nibble cleared
```
**RTL:** `R1 ← R1 ∧ R2'`

#### 4. Mask (Extract bits using AND)
Extract or isolate specific bits (clear unwanted bits).
```
A    = 1011 0110
Mask = 0000 1111
A AND Mask = 0000 0110  ← only lower nibble remains
```
**RTL:** `R1 ← R1 ∧ R2`

#### 5. Insert (Mask then OR)
Insert a value into specific bit positions.
```
Step 1: Clear target bits → A AND Mask (with 0s at target)
Step 2: Insert value      → Result OR NewValue
```

#### 6. Clear (using XOR with itself)
```
A XOR A = 0000 0000     ← always clears to zero
```
**RTL:** `R1 ← R1 ⊕ R1`

---


## 2.4 Shift Micro-operations ⭐ [model, 2025]

Shift micro-operations move the bits of a register **left or right** by a specified number of positions.

### 🔹 Three Types of Shifts

```
┌─────────────────────────────────────┐
│        SHIFT MICRO-OPERATIONS       │
├─────────────┬───────────────────────┤
│   Logical   │   Circular  │  Arith  │
│    Shift    │    Shift    │  Shift  │
└─────────────┴─────────────┴─────────┘
```

---

### 🔹 1. Logical Shift

Bits shift left or right; **vacated positions are filled with 0**.

#### Logical Shift Left (shl)
- All bits move **one position to the left**.
- **MSB (leftmost bit) is lost** (shifted out).
- **LSB (rightmost bit) becomes 0**.
- Equivalent to multiplying by 2 (unsigned).

```
Before: [b7][b6][b5][b4][b3][b2][b1][b0]
After:  [b6][b5][b4][b3][b2][b1][b0][ 0]
         ←──────────────────────────      lost: b7
```

**Example:**
```
1011 0110  →  shl  →  0110 1100   (0 inserted at right)
```
**RTL:** `R1 ← shl R1`

#### Logical Shift Right (shr)
- All bits move **one position to the right**.
- **LSB (rightmost bit) is lost** (shifted out).
- **MSB (leftmost bit) becomes 0**.
- Equivalent to integer divide by 2 (unsigned).

```
Before: [b7][b6][b5][b4][b3][b2][b1][b0]
After:  [ 0][b7][b6][b5][b4][b3][b2][b1]
              ──────────────────────────►    lost: b0
```

**Example:**
```
1011 0110  →  shr  →  0101 1011   (0 inserted at left)
```
**RTL:** `R1 ← shr R1`

---

### 🔹 2. Circular Shift (Rotate)

Bits shifted out from one end are **re-entered at the other end**. No bits are lost.

#### Circular Shift Left (cil / rol)
- Bits move left.
- **MSB wraps around to LSB position**.

```
Before: [b7][b6][b5][b4][b3][b2][b1][b0]
After:  [b6][b5][b4][b3][b2][b1][b0][b7]
     ┌───────────────────────────────────┐
     │            ← rotate left         │
     └───────────────────────────────────┘
```

**Example:**
```
1011 0110  →  cil  →  0110 1101    (b7=1 wraps to LSB)
```
**RTL:** `R1 ← cil R1`

#### Circular Shift Right (cir / ror)
- Bits move right.
- **LSB wraps around to MSB position**.

```
Before: [b7][b6][b5][b4][b3][b2][b1][b0]
After:  [b0][b7][b6][b5][b4][b3][b2][b1]
     ┌───────────────────────────────────┐
     │            rotate right →         │
     └───────────────────────────────────┘
```

**Example:**
```
1011 0110  →  cir  →  0101 1011    (b0=0 wraps to MSB)
```
**RTL:** `R1 ← cir R1`

---

### 🔹 3. Arithmetic Shift

Treats the register content as a **signed 2's complement number**. Preserves the **sign bit (MSB)**.

#### Arithmetic Shift Left (ashl)
- Bits shift left.
- **LSB position filled with 0**.
- **Sign bit (MSB) may change** → overflow possible.
- Equivalent to multiplying by 2 (signed).
- **Overflow** occurs if MSB changes during the shift.

```
Before: [sign][b6][b5][b4][b3][b2][b1][b0]
After:  [ b6][b5][b4][b3][b2][b1][b0][ 0]
          ↑ sign bit may change → OVERFLOW if different from original
```

**Examples:**
```
0011 (= +3)  →  ashl  →  0110 (= +6)   ✅ correct (×2)
0110 (= +6)  →  ashl  →  1100 (= -4)   ❌ overflow! (sign changed)
1110 (= -2)  →  ashl  →  1100 (= -4)   ✅ correct (×2)
```
**RTL:** `R1 ← ashl R1`

#### Arithmetic Shift Right (ashr)
- Bits shift right.
- **Sign bit (MSB) is replicated** (copied into the new MSB position).
- **No overflow** possible.
- Equivalent to dividing by 2 (signed, floor division).

```
Before: [sign][b6][b5][b4][b3][b2][b1][b0]
After:  [sign][sign][b6][b5][b4][b3][b2][b1]
           ↑ sign bit replicated → preserved
```

**Examples:**
```
0110 (= +6)  →  ashr  →  0011 (= +3)   ✅ divide by 2
1110 (= -2)  →  ashr  →  1111 (= -1)   ✅ divide by 2 (floor)
1100 (= -4)  →  ashr  →  1110 (= -2)   ✅ divide by 2
```
**RTL:** `R1 ← ashr R1`

---

### 🔹 Comparison Table of All Shifts

| Feature | Logical Shift | Circular Shift | Arithmetic Shift |
|---------|--------------|----------------|-----------------|
| Left fill | 0 | Bit from MSB (wrap) | 0 |
| Right fill | 0 | Bit from LSB (wrap) | Sign bit (replicated) |
| Bits lost? | Yes | No | Yes (LSB on right) |
| Sign preserved? | No | No | Yes |
| Overflow possible? | No | No | Yes (left shift only) |
| Use case | Unsigned multiply/divide | Cyclic data rotation | Signed multiply/divide |
| RTL (left) | shl R1 | cil R1 | ashl R1 |
| RTL (right) | shr R1 | cir R1 | ashr R1 |

---

### 🔹 RTL Summary for All Shifts

| Operation | RTL Notation | Action |
|-----------|-------------|--------|
| Logical Shift Left | `R1 ← shl R1` | R1[n] ← R1[n-1], R1[0] ← 0 |
| Logical Shift Right | `R1 ← shr R1` | R1[n] ← R1[n+1], R1[MSB] ← 0 |
| Circular Shift Left | `R1 ← cil R1` | R1[n] ← R1[n-1], R1[0] ← R1[MSB] |
| Circular Shift Right | `R1 ← cir R1` | R1[n] ← R1[n+1], R1[MSB] ← R1[0] |
| Arithmetic Shift Left | `R1 ← ashl R1` | R1[n] ← R1[n-1], R1[0] ← 0, Check overflow |
| Arithmetic Shift Right | `R1 ← ashr R1` | R1[n] ← R1[n+1], R1[MSB] ← R1[MSB] (preserve) |

---

### 🔹 Hardware Implementation of Shifter

A **combinational shifter** uses **multiplexers** to route bits to the correct positions.

#### 4-bit Combinational Shifter:

Each output bit is selected from one of three possible sources using a 2-input MUX:

| Select | Operation |
|--------|-----------|
| 00 | No shift (pass through) |
| 01 | Shift right (logical) |
| 10 | Shift left (logical) |

**Wiring (Logical Left Shift of 4 bits: [H, G, F, E]):**
```
Output:  [G, F, E, 0]   ← G goes to MSB, 0 inserted at LSB
```

**Wiring (Logical Right Shift):**
```
Output:  [0, H, G, F]   ← 0 inserted at MSB, F goes to LSB
```

**Generic n-bit Shifter:**
```
For bit position i:
  - No shift:    Out[i] = In[i]
  - Shift left:  Out[i] = In[i-1]   (In[0] = serial_in = 0)
  - Shift right: Out[i] = In[i+1]   (In[n-1] = serial_in = 0 or sign)
```

**For Arithmetic Right Shift:** serial_in = In[MSB] (sign bit replicated)

**Combined Arithmetic/Logic Circuit (ALU):**
- The full arithmetic/logic unit combines an **arithmetic circuit** + **logic circuit** + **shifter**.
- Selection lines choose between arithmetic, logic, or shift operations.

| S3 | S2 | S1 | S0 | Operation Group |
|----|----|----|----|-|
| 0  | 0  | -  | -  | Arithmetic operation |
| 0  | 1  | -  | -  | Logic operation |
| 1  | 0  | -  | -  | Shift operation |

---

## 📝 Quick Revision Summary

| Topic | Key Points |
|-------|-----------|
| **Micro-operation** | Elementary register-level operation in 1 clock cycle |
| **RTL** | Symbolic language; uses `←` for transfer, `,` for simultaneous, `:` for conditional |
| **Register Transfer** | Move data R2 ← R1; source unchanged; needs load enable |
| **Control Function** | Boolean P; `P: R2 ← R1` means transfer only if P=1 |
| **Binary Adder** | Ripple carry; n full adders for n-bit addition |
| **Adder-Subtractor** | Mode M=0: add, M=1: subtract (2's complement via XOR) |
| **Binary Incrementer** | Adds 1; uses half adders |
| **Arithmetic Circuit** | 8 operations via S1, S0, Cin selection inputs |
| **Logic Micro-ops** | AND, OR, XOR, NOT; 16 possible boolean functions |
| **Logic Hardware** | n-bit logic unit; MUX selects op via S1, S0 |
| **Selective Set** | OR with mask (1s at target positions) |
| **Selective Complement** | XOR with mask |
| **Selective Clear** | AND with complement of mask |
| **Logical Shift** | Fill with 0; bits lost; unsigned ×2 or ÷2 |
| **Circular Shift** | No bits lost; wrap around |
| **Arithmetic Shift** | Sign preserved; ashr replicates MSB; overflow on ashl |
| **Shifter Hardware** | MUX-based; selects adjacent bit based on direction |

---

## 🎯 Expected Exam Questions

1. What is a micro-operation? List its types with RTL notation.
2. Explain Register Transfer Language with symbols and examples.
3. Draw and explain a 4-bit ripple carry binary adder.
4. How does a binary adder-subtractor work? Explain with a circuit diagram.
5. What is a binary incrementer? How is it implemented using half adders?
6. Give the operation table for a 4-bit arithmetic circuit.
7. Explain selective set, selective complement, and selective clear operations with examples.
8. **⭐ Differentiate between logical, circular, and arithmetic shifts with examples.** [model, 2025]
9. **⭐ What happens during arithmetic shift right? Why is the sign bit replicated?** [model, 2025]
10. **⭐ Explain hardware implementation of a 4-bit shifter using multiplexers.** [model, 2025]

---

*Notes compiled for 5th Semester CAD — Purbanchal University / KCC*
