# Booth's Algorithm

**Booth's Algorithm** is a method used to **multiply signed binary numbers (positive and negative) using 2's complement representation**. It reduces the number of addition operations when there are consecutive 1s in the multiplier.

---

# Registers Used

Suppose we are using **n-bit numbers**.

- **A (Accumulator)** = n bits, initially `000...0`
    
- **Q (Multiplier)** = n bits
    
- **M (Multiplicand)** = n bits
    
- **Q₋₁** = 1 bit, initially `0`
    

---

# Rules

Look at the pair **(Q₀, Q₋₁)**, where:

- **Q₀** = Least Significant Bit (LSB) of Q
    
- **Q₋₁** = Extra bit
    

|Q₀ Q₋₁|Operation|
|---|---|
|00|Do nothing|
|01|A = A + M|
|10|A = A − M|
|11|Do nothing|

After the operation:

1. Perform **Arithmetic Right Shift (ARS)** on `(A, Q, Q₋₁)`.
    
2. Repeat **n times**.
    

---

# Example

Multiply:

```text
3 × 2
```

Using **4-bit representation**:

```text
M = 0011   (+3)
Q = 0010   (+2)
A = 0000
Q₋₁ = 0
n = 4
```

---

## Initial Values

```text
A      Q      Q₋₁
0000   0010    0
```

---

## Cycle 1

### Check Q₀Q₋₁

```text
Q₀ = 0
Q₋₁ = 0

00 → No operation
```

Arithmetic Right Shift:

```text
0000 0010 0
↓

0000 0001 0
```

---

## Cycle 2

```text
Q₀ = 1
Q₋₁ = 0

10 → A = A − M
```

Subtract M:

```text
A = 0000 - 0011

Using 2's complement:

0011
↓
1100
+1
----
1101

0000 + 1101 = 1101
```

Now:

```text
A = 1101
Q = 0001
Q₋₁ = 0
```

Arithmetic Right Shift:

```text
1101 0001 0
↓

1110 1000 1
```

---

## Cycle 3

```text
Q₀ = 0
Q₋₁ = 1

01 → A = A + M
```

```text
1110
+0011
-----
0001   (ignore overflow)
```

Now:

```text
A = 0001
Q = 1000
Q₋₁ = 1
```

Arithmetic Right Shift:

```text
0001 1000 1
↓

0000 1100 0
```

---

## Cycle 4

```text
Q₀ = 0
Q₋₁ = 0

00 → No operation
```

Arithmetic Right Shift:

```text
0000 1100 0
↓

0000 0110 0
```

---

# Final Result

Combine A and Q:

```text
A = 0000
Q = 0110

Result = 00000110
```

Binary:

```text
00000110₂ = 6₁₀
```

So,

```text
3 × 2 = 6
```

---

# Exam Shortcut

Remember this table:

|Q₀Q₋₁|Action|
|---|---|
|00|No operation|
|01|A = A + M|
|10|A = A − M|
|11|No operation|

Then repeat:

```text
Check Q₀Q₋₁
      ↓
Perform operation
      ↓
Arithmetic Right Shift
      ↓
Repeat n times
      ↓
Answer = AQ
```

---

## Memory Trick

Think of Booth's algorithm as:

```text
01  → Add
10  → Subtract
00  → Skip
11  → Skip
Shift after every step
```

This simple rule is often enough to solve Booth's algorithm problems in computer architecture exams.