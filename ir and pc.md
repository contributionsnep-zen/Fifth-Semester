## Instruction Register (IR)

An **Instruction Register (IR)** is a special register inside the **CPU** that temporarily stores the **instruction currently being executed**.

### Definition

> **Instruction Register (IR):** A CPU register that holds the instruction fetched from memory until it is decoded and executed by the control unit.

---

## Why is it needed?

The CPU executes a program one instruction at a time. Before it can execute an instruction, it must:

1. Fetch the instruction from memory.
    
2. Store it in the Instruction Register.
    
3. Decode the instruction.
    
4. Execute the instruction.
    

The IR acts as a temporary holding place during this process.

---

## Working of the Instruction Register

Suppose memory contains the following instruction:

```text
Address      Instruction
1000         ADD R1, R2
```

### Step 1: Fetch

The Program Counter (PC) contains the address `1000`.

```
PC → 1000
```

The CPU fetches the instruction from memory.

### Step 2: Store in IR

```
IR = ADD R1, R2
```

Now the Instruction Register holds the instruction.

### Step 3: Decode

The Control Unit examines the instruction in the IR:

```
Opcode: ADD
Operand 1: R1
Operand 2: R2
```

### Step 4: Execute

The ALU performs:

```
R1 = R1 + R2
```

After execution, the CPU fetches the next instruction.

---

## Position in the CPU

```text
                 CPU
+--------------------------------------+
|                                      |
| Program Counter (PC)                 |
|         │                            |
|         ▼                            |
| Memory ───► Instruction Register(IR) |
|                     │                |
|                     ▼                |
|              Control Unit            |
|                     │                |
|                     ▼                |
|                    ALU               |
+--------------------------------------+
```

---

## Contents of an Instruction Register

An instruction stored in the IR usually contains:

|Field|Purpose|
|---|---|
|**Opcode**|Specifies the operation (ADD, SUB, LOAD, etc.)|
|**Operand(s)**|Specifies the data or memory location involved|

Example:

```
ADD R1, R2
```

- Opcode = `ADD`
    
- Operand 1 = `R1`
    
- Operand 2 = `R2`
    

---

## Difference Between Program Counter and Instruction Register

|Program Counter (PC)|Instruction Register (IR)|
|---|---|
|Stores the address of the next instruction.|Stores the current instruction being executed.|
|Updated after each instruction fetch.|Updated whenever a new instruction is fetched.|
|Used to locate instructions in memory.|Used by the Control Unit to decode and execute instructions.|

---

## Simple Analogy

Imagine you're following a recipe:

- **Cookbook (Memory):** Contains all recipes.
    
- **Bookmark (Program Counter):** Marks which recipe step to read next.
    
- **Instruction Register:** The recipe step you've just read and are currently performing.
    

---

## One-Line Exam Definition

> **Instruction Register (IR) is a special CPU register that holds the currently fetched instruction so that the Control Unit can decode and execute it.**
> 