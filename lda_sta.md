**STA (Store Accumulator)** does the opposite of **LDA**.

- **LDA:** `AC ← M[address]` (Load data from memory into AC)
    
- **STA:** `M[address] ← AC` (Store data from AC into memory)
    

---

## Example 1

Suppose:

### Initial State

|Memory Address|Data|
|---|---|
|100|25|
|101|40|
|102|0|

Accumulator:

```text
AC = 75
```

### Instruction

```text
STA 102
```

### Execution

The CPU stores the value in the accumulator into memory location 102.

```text
Before:
AC = 75
Memory[102] = 0

Execute:
STA 102

After:
AC = 75      (unchanged)
Memory[102] = 75
```

---

## Memory Diagram

```text
Before

Accumulator (AC)
+------+
|  75  |
+------+

Memory
+---------+------+
| Address | Data |
+---------+------+
|   100   |  25  |
|   101   |  40  |
|   102   |   0  |  <-- destination
+---------+------+

          STA 102
             │
             ▼

After

Accumulator (AC)
+------+
|  75  |
+------+

Memory
+---------+------+
| Address | Data |
+---------+------+
|   100   |  25  |
|   101   |  40  |
|   102   |  75  |
+---------+------+
```

---

## Example 2 (LDA + ADD + STA)

Suppose memory contains:

|Address|Data|
|---|---|
|200|15|
|201|30|
|202|0|

Instructions:

```text
LDA 200
ADD 201
STA 202
```

### Step 1: LDA 200

```text
AC ← M[200]
AC ← 15
```

### Step 2: ADD 201

```text
AC ← AC + M[201]
AC ← 15 + 30
AC ← 45
```

### Step 3: STA 202

```text
M[202] ← AC
M[202] ← 45
```

### Final State

|Address|Data|
|---|---|
|200|15|
|201|30|
|202|**45**|

Accumulator:

```text
AC = 45
```

---

## Easy way to remember

|Instruction|Meaning|Formula|
|---|---|---|
|**LDA address**|Load data into AC|`AC ← M[address]`|
|**STA address**|Store AC into memory|`M[address] ← AC`|

### Memory flow

```text
LDA 100
Memory[100]  ─────►  AC

STA 100
AC           ─────►  Memory[100]
```

So, **LDA reads from memory into the accumulator**, while **STA writes the accumulator's value back to memory**.