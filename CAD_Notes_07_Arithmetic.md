# Chapter 7: Computer Arithmetic

## 7.1 Fixed Point, Floating Point, and Number Representation

### Fixed Point Representation

**Definition**: Numbers with fixed position for decimal/binary point

**Format**:  [Sign]  [Integer part] . [Fractional part]

**Example**:
```
+1234.56   (Sign + Integer . Fractional)
-87.23

Binary: +101.101  (5.625 in decimal)
```

**Range**:
- n-bit fixed point: $$-2^(n-1) to 2^(n-1) - 1$$ (for integers)

### Representing Negative Numbers

#### 1. **Sign-Magnitude Representation**
- MSB = Sign (0 for +, 1 for -)
- Remaining bits = Magnitude

**Example** (8-bit):
```
+5:  00000101
-5:  10000101

Range: -127 to +127
Issue: Two representations for zero (+0, -0)
```

#### 2. **1's Complement**
- Positive: Bit by bit as is
- Negative: Invert all bits

**Example** (8-bit):
```
+5:  00000101
-5:  11111010 (inverted)

Range: -127 to +127
Issue: Two representations for zero
```

#### 3. **2's Complement** (Most Common)
- Positive: Bit by bit as is
- Negative: Invert all bits, add 1

**Example** (8-bit):
```
+5:  00000101
-5:  11111011 (inverted + 1)

Range: -128 to +127
Advantage: Single zero representation, efficient arithmetic
```

**Conversion Table** (4-bit):
```
Decimal | Sign-Mag | 1's Comp | 2's Comp
--------|----------|----------|----------
   +0   |  0000    |  0000    |  0000
   +1   |  0001    |  0001    |  0001
   +2   |  0010    |  0010    |  0010
   +7   |  0111    |  0111    |  0111
   -1   |  1001    |  1110    |  1111
   -2   |  1010    |  1101    |  1110
   -7   |  1111    |  1000    |  1001
   -8   |   —      |   —      |  1000
```

### Floating Point Representation

**Format**: [Sign] [Exponent] [Mantissa/Significand]

**Structure** (32-bit IEEE 754):
```
┌──┬──────────┬─────────────────────────────────┐
│S │ Exponent │      Mantissa (Fraction)        │
├──┼──────────┼─────────────────────────────────┤
│1 │   8 bits │        23 bits                  │
└──┴──────────┴─────────────────────────────────┘

S = Sign (0=+, 1=-)
E = Exponent (Excess-127 notation)
M = Mantissa (Normalized: 1.xxxxx)
```

**Normalized Form**:
- Mantissa always in form: **1.xxxxx** (implicit leading 1)
- Exponent adjusted so mantissa = 1.F
- F = fractional part

**Example**:
```
Decimal: 6.5 = 110.1 in binary

Normalized: 1.101 × 2²
S = 0 (positive)
E = 2 + 127 = 129 (10000001)
M = 101 (fractional part, leading 1 implicit)

Result: 01000000110100000000000000000000
```

**Range** (32-bit):
- Largest: ≈ 3.4 × 10^38
- Smallest: ≈ 1.2 × 10^-38
- Precision: ~7 decimal digits

### Arithmetic with Complements

#### **2's Complement Addition**:
```
Operation: A + B

Rule: Simply add all bits including sign bit
Discard any carry out of MSB

Example (+5) + (-3):
   00000101  (+5)
 + 11111101  (-3 in 2's complement)
 ─────────────
  100000010
   └─ Discard this carry
    00000010  (+2) ✓
```

#### **2's Complement Subtraction**:
```
Operation: A - B = A + (-B)

Rule: Convert B to negative, then add

Example (+5) - (+3):
  +5 - (+3) = +5 + (-3)
  00000101  (+5)
+ 11111101  (-3)
─────────────
 100000010
   └─ Discard carry
   00000010  (+2) ✓
```

### Overflow and Detecting Overflow

**Overflow**: Result too large to fit in allocated bits

**When Overflow Occurs**:
1. **Positive + Positive = Negative**: Overflow
2. **Negative + Negative = Positive**: Overflow
3. **Positive + Negative**: Never overflows

**Detection Methods**:

#### Method 1: **Compare Signs**
```
If (Sign_A = Sign_B) AND (Sign_Result ≠ Sign_A)
   Then OVERFLOW
```

#### Method 2: **Carry Signals**
```
Carry_in(MSB) ≠ Carry_out(MSB) → OVERFLOW
```

**Example**:
```
7 + 5 (4-bit signed, range -8 to +7):
  0111 (7)
+ 0101 (5)
──────
  1100 (-4 in 2's complement) ✗ OVERFLOW

Detection: Carry_in=0, Carry_out=1 → Different → Overflow
```

---

## 7.2 Addition and Subtraction

### Addition with Signed Magnitude

**Rules**:
1. If signs same: Add magnitudes, result sign = operand sign
2. If signs different: Subtract smaller from larger, result sign = larger magnitude's sign

**Example**:
```
(+5) + (+3):
  Signs same, add: 5 + 3 = 8
  Result: +8 ✓

(+5) + (-3):
  Signs different, subtract: 5 - 3 = 2
  Result: +2 ✓

(-5) + (+3):
  Signs different, subtract: 5 - 3 = 2
  Result: -2 ✓
```

### Subtraction with Signed Magnitude

**Rule**: A - B = A + (-B)
```
Change sign of B, then perform addition
```

### Addition with 2's Complement

**Algorithm**:
1. Add A and B including sign bits
2. Discard carry out from MSB
3. Check for overflow

**Examples**:
```
(+7) + (+4):
  01000 (7)      Carry: 0  0  1
+ 01000 (4)      Signs: +  +  -
─────────            (overflow)
  01100 (12)

But with 4-bit signed (-8 to +7), this overflows!

(+5) + (-3):
  0101 (5)       All adds produce: 0010 (2) ✓
+ 1101 (-3)
──────
 10010
  └─ discard
  0010 (2) ✓
```

### Subtraction with 2's Complement

**Algorithm**:
1. Find 2's complement of subtrahend
2. Add minuend to 2's complement of subtrahend
3. Discard final carry

**Example**:
```
(+5) - (+3):
  = (+5) + (-3)
  
+5: 0101
-3: 1101 (2's complement of +3)
    ─────
    10010 → discard carry → 0010 (+2) ✓

(-5) - (+3):
  = (-5) + (-3)
  
-5: 1011
-3: 1101
    ─────
    11000 → discard carry → 1000 (-8) ✓
```

---

## 7.3 Multiplication and Division Algorithms
[booth's algorithm](booths-algorithm)
### Booth's Multiplication Algorithm

**Purpose**: Multiply two signed numbers (using 2's complement)

**Advantages**: Handles both positive and negative numbers, handles consecutive 1s efficiently

**Algorithm**:

1. **Initialization**:
   - Q = Multiplier
   - M = Multiplicand
   - A = 0 (accumulator)
   - Q(-1) = 0 (extra bit)
   - Count = n (number of bits)

2. **Iteration** (repeat n times):
   - Examine Q(0) and Q(-1)
   - If Q(0)Q(-1) = 01: A ← A + M (add)
   - If Q(0)Q(-1) = 10: A ← A - M (subtract)
   - If Q(0)Q(-1) = 00 or 11: Do nothing
   - Arithmetic right shift A, Q (preserve sign bit)
   - Decrement count

3. **Result**: Combine A and Q for final product

**Example**: Multiply 6 × (-5) using 5-bit

```
M = 6 (00110)
Q = -5 (11011)

Initial: A = 00000, Q = 11011, Q(-1) = 0

Iteration 1: Q(0)Q(-1) = 10 → A = A - M = 00000 - 00110 = 11010
            Shift: A = 11101, Q = 01101, Q(-1) = 1

Iteration 2: Q(0)Q(-1) = 11 → No operation
            Shift: A = 11110, Q = 10110, Q(-1) = 1

... (continue for remaining iterations)

Final Result: -30
```

### Restoring Division Algorithm

**Purpose**: Divide dividend by divisor, produce quotient and remainder

**Algorithm**:

1. **Initialization**:
   - A = 0 (for remainder)
   - Q = Dividend (quotient starts as dividend)
   - M = Divisor
   - Count = n (number of bits)

2. **Iteration** (repeat n times):
   - Shift left A, Q (same as multiplying by 2)
   - A = A - M (attempt to subtract divisor)
   - If A ≥ 0: Q(0) = 1 (divisor fits)
   - If A < 0: Q(0) = 0, restore A (add M back)
   - Decrement count

3. **Result**: Q = Quotient, A = Remainder

**Example**: 7 ÷ 3

```
Dividend = 7 (0111), Divisor = 3 (0011)

Initial: A = 0000, Q = 0111

Iteration 1: Shift left: A = 0000, Q = 1110
            A = A - M = 0000 - 0011 = 1101 (negative)
            Q(0) = 0, Restore: A = 0000

Iteration 2: Shift left: A = 0001, Q = 1100
            A = A - M = 0001 - 0011 = 1110 (negative)
            Q(0) = 0, Restore: A = 0001

Iteration 3: Shift left: A = 0010, Q = 1000
            A = A - M = 0010 - 0011 = 1111 (negative)
            Q(0) = 0, Restore: A = 0010

Iteration 4: Shift left: A = 0101, Q = 0000
            A = A - M = 0101 - 0011 = 0010 (positive)
            Q(0) = 1, No restore

Result: Q = 0001 (1, but shifted), A = 0010 (2)
Adjusted: Quotient = 2, Remainder = 1
```

### Non-Restoring Division Algorithm

**Advantage**: Faster than restoring (no restore operation needed)

**Algorithm**:

1. **Iteration** (repeat n times):
   - Shift left A, Q
   - If A ≥ 0: A = A - M
   - If A < 0: A = A + M
   - If A ≥ 0: Q(0) = 1
   - If A < 0: Q(0) = 0

2. **Post-correction**: Adjust result based on final sign

**Difference from Restoring**:
- Doesn't restore A when subtraction makes it negative
- Uses addition for next iteration if negative
- Faster execution

### Divide Overflow

**Definition**: Division result (quotient) too large for allocated bits

**Condition**: Occurs when **Divisor = 0** or **|Dividend| ≥ |Divisor| × 2^n**

**Detection**:
- In restoring: After first iteration, if remainder ≥ divisor
- Signal error before division proceeds

**Example**:
```
Dividend = 127, Divisor = 1
With 4-bit quotient range (-8 to +7):
127 ÷ 1 = 127 → Cannot fit in 4 bits
→ DIVIDE OVERFLOW
```

---

## Key Questions & Answers

### Q1: Explain 2's Complement representation
**Ans**: In 2's complement, positive numbers are represented normally, and negative numbers are obtained by inverting all bits and adding 1. This provides single zero representation and efficient arithmetic operations.

### Q2: What is Booth's multiplication algorithm?
**Ans**: Algorithm for multiplying signed numbers that examines pairs of bits in the multiplier. If bit pair is 01, add; if 10, subtract. Uses arithmetic right shift to maintain sign. Efficient for numbers with consecutive 1s.

### Q3: Differentiate Restoring and Non-Restoring Division
**Ans**: Restoring division restores (adds back) the divisor when subtraction produces negative result. Non-restoring division doesn't restore, making it faster but requiring post-correction adjustment.

### Q4: When does overflow occur?
**Ans**: In fixed-point addition, overflow occurs when adding two positive numbers produces negative result, or adding two negative numbers produces positive result. Detected by comparing sign bits.

---

## Summary
- Fixed point: Fixed position for decimal point; Floating point: Dynamic position
- 2's complement most common for signed integers
- Overflow detection: Sign bits comparison or carry signals
- 2's complement arithmetic: Add including sign bits, discard final carry
- Booth's algorithm: Efficient signed multiplication
- Division algorithms: Restoring (slower, simpler) vs Non-restoring (faster)
- Divide overflow: Occurs when divisor = 0 or result too large
