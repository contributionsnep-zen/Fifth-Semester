## Mapping of Instructions

**Instruction mapping** is the process of **converting an instruction's opcode into the corresponding control signals or the starting address of its execution routine**.

In simple words:

> **Mapping = Finding what operation the CPU should perform based on the instruction code.**

### Simple Example

Suppose the CPU fetches an instruction:

```
Instruction Register (IR) = 0010 1010
```

The first 4 bits (`0010`) are the **opcode**.

|Opcode|Instruction|
|---|---|
|0000|ADD|
|0001|SUB|
|0010|LDA (Load Accumulator)|
|0011|STA (Store Accumulator)|

The CPU looks at the opcode:

```
0010  →  LDA
```

Now it knows it must execute the **Load Accumulator** operation.

This conversion from **opcode → operation** is called **instruction mapping**.

---

## In Basic Computer Organization

After the instruction is fetched:

```
Memory
   │
   ▼
Instruction Register (IR)
   │
   ▼
Opcode bits
   │
   ▼
Mapping Logic
   │
   ▼
Control Unit
   │
   ▼
Generate control signals
```

The mapping logic tells the control unit which sequence of micro-operations to execute.

---

## Mapping in Microprogrammed Control Unit

In a microprogrammed control unit, every instruction has a **microprogram** stored in control memory.

For example:

|Instruction|Opcode|Starting Address in Control Memory|
|---|---|---|
|ADD|0000|64|
|SUB|0001|80|
|LDA|0010|96|
|STA|0011|112|

If the CPU fetches:

```
Opcode = 0010
```

The mapping logic produces:

```
0010  →  Control Memory Address 96
```

Then the control unit begins executing the microinstructions stored at address **96**.

---

## Why is Mapping Needed?

Without mapping, the CPU would not know:

- which instruction it has fetched,
    
- where the execution routine starts,
    
- what control signals to generate.
    

Mapping provides this connection between the **instruction code** and its **execution process**.

---

## One-Line Exam Definition

> **Instruction mapping is the process of translating an instruction's opcode into the corresponding control memory address or control signals required to execute that instruction.**

---

### Easy Analogy

Think of a TV remote:

```
Press Button "1"
        │
        ▼
TV recognizes Button "1"
        │
        ▼
Switches to Channel 1
```

Here:

- **Button number** = Opcode
    
- **Recognizing which channel to open** = Mapping
    
- **Displaying the channel** = Instruction execution
    

Similarly, in a CPU:

```
Opcode
   │
   ▼
Mapping
   │
   ▼
Execution routine
```

This is exactly what **mapping of instructions** means.

