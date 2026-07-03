
## Easy way to remember

- **Immediate addressing** → Use the **number itself**.
    
    ```
    LDA #25AC = 25
    ```
    
- **Direct addressing** → Use the **number as a memory address**.
    
    ```
    LDA 25AC = Memory[25]
    ```
    

note: 
**Immediate = Value is Immediate (already inside the instruction).**  
**Direct = Go to the given memory address and fetch the value.**


**Indirect Addressing Mode** is an addressing mode where the **address given in the instruction is not the actual address of the data**. Instead, it points to **another memory location that contains the actual address of the operand**.

### Definition

> **Indirect Addressing Mode:** The instruction contains the address of a memory location, and that memory location contains the effective address of the actual data.

---

## Simple Example

Suppose we have the instruction:

```text
LOAD 500
```

In **indirect addressing mode**, the CPU does **not** directly read data from address 500.

### Memory Contents

|Memory Address|Value|
|---|---|
|500|1000|
|1000|75|

### Step-by-Step Execution

**Step 1:** Instruction says:

```text
LOAD 500
```

**Step 2:** CPU looks at address **500**.

```text
Memory[500] = 1000
```

This is **not the data**—it is the **actual address**.

**Step 3:** CPU now goes to address **1000**.

```text
Memory[1000] = 75
```

**Step 4:** CPU loads the value **75** into the accumulator (or register).

---

## Diagram

```text
Instruction
LOAD 500
     │
     ▼
Memory[500] = 1000
     │
     ▼
Memory[1000] = 75
     │
     ▼
Accumulator = 75
```

---

## Why Use Indirect Addressing?

It is useful when:

- The actual data location can change.
    
- We want to use **pointers** or **dynamic data structures**.
    
- The same instruction can access different data by changing only the pointer value.
    

---

## Direct vs Indirect Addressing

|Direct Addressing|Indirect Addressing|
|---|---|
|Instruction contains the actual data address.|Instruction contains the address of another address.|
|One memory access for operand.|Two memory accesses for operand.|
|Faster.|Slightly slower but more flexible.|

### Direct Example

```text
LOAD 500

Memory[500] = 75

Result:
Accumulator = 75
```

### Indirect Example

```text
LOAD 500

Memory[500] = 1000
Memory[1000] = 75

Result:
Accumulator = 75
```

---

## Exam Definition (2 Marks)

> **Indirect Addressing Mode** is an addressing mode in which the address field of an instruction contains the address of a memory location that stores the **effective address** of the operand. It requires **two memory accesses** to obtain the data.