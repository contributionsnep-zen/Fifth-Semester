### Q4. Three Types of Pipeline Conflicts

**Pipeline Hazards** prevent the next instruction from executing in its designated clock cycle, causing the pipeline to **stall**.

---

**1. Structural Hazard** Occurs when two instructions need the **same hardware resource** simultaneously.

**Example:** I1 (LOAD) and I2 (ADD) both need memory in the same cycle.

**Solutions:** Separate I-cache & D-cache, pipeline stalling (NOP insertion), multi-ported memory.

---

**2. Data Hazard** Occurs when an instruction depends on the **result of a previous instruction** not yet completed (RAW, WAR, WAW).

**Example (RAW):**

```
I1: ADD R1, R2, R3   ← Writes R1 at WB (cycle 5)
I2: SUB R4, R1, R5   ← Reads R1 at ID (cycle 3) — STALE VALUE!
```

**Solutions:** Forwarding/Bypassing, NOP insertion, compiler reordering.

---

**3. Control Hazard** Occurs when a **branch instruction** changes the PC after wrong instructions are already fetched.

**Example:** BEQ fetches wrong-path instructions before branch outcome is known.

**Solutions:** Branch flushing, delayed branching, static/dynamic branch prediction.

---

|Hazard|Cause|Key Solution|
|---|---|---|
|Structural|Resource conflict|Duplication, stalling|
|Data|Data dependency|Forwarding, reordering|
|Control|Branch changes PC|Branch prediction, flushing|

---

### Q5. X = A*B + C*D + E*F

**3-Address** _(OP dest, src1, src2)_ — **5 instructions**

```
MUL T1, A, B    ;  T1 = A*B
MUL T2, C, D    ;  T2 = C*D
ADD T3, T1, T2  ;  T3 = A*B + C*D
MUL T4, E, F    ;  T4 = E*F
ADD X,  T3, T4  ;  X  = result
```

**2-Address** _(dest = dest OP src)_ — **9 instructions**

```
MOV R1,A  MUL R1,B  MOV R2,C  MUL R2,D
ADD R1,R2  MOV R2,E  MUL R2,F  ADD R1,R2  MOV X,R1
```

**1-Address** _(Accumulator implicit)_ — **11 instructions**

```
LOAD A  MUL B  STORE T1  LOAD C  MUL D  ADD T1
STORE T2  LOAD E  MUL F  ADD T2  STORE X
```

**0-Address** _(Stack-based)_ — **12 instructions**

```
PUSH A  PUSH B  MUL  PUSH C  PUSH D  MUL  ADD
PUSH E  PUSH F  MUL  ADD  POP X
```

---

|Type|Instructions|Architecture|
|---|---|---|
|3-Address|5|RISC (MIPS, ARM)|
|2-Address|9|x86|
|1-Address|11|Accumulator-based|
|0-Address|12|Stack machines (JVM)|

> **Key Insight:** Fewer addresses = more instructions, but shorter instruction length. Trade-off between **instruction count** and **instruction size**.