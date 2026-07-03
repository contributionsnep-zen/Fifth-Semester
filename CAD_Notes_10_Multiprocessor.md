# Chapter 10: Multiprocessor Architecture

## 10.1 Multiprocessor Characteristics

### Definition
**Multiprocessor System**: Multiple processors working together, sharing memory and I/O, under unified control

### Characteristics

#### 1. **Shared Resources**
```
         CPU 1  CPU 2  CPU 3  CPU 4
           │      │      │      │
           └──────┬──────┬──────┘
                  │      │
            ┌─────▼──────▼─────┐
            │  Shared Memory   │
            │   & I/O Devices  │
            └──────────────────┘
```

All processors can access:
- Same main memory
- Same I/O devices
- Same system software

#### 2. **Tight Coupling**
- Processors connected via high-speed interconnect
- Low-latency communication
- Cache coherence issues

#### 3. **Concurrent Execution**
- Multiple instructions executed simultaneously
- Different processors can execute different programs
- Or work on same problem in parallel

#### 4. **Shared Memory**
- Single address space
- All processors see same memory contents
- Synchronization needed (mutual exclusion)

#### 5. **Scalability**
- Performance increases with number of processors
- Linear speedup (ideally)
- Practical: Speedup < N (N = number of processors)

### Advantages of Multiprocessor
1. **Increased throughput**: Multiple tasks simultaneously
2. **Reliability**: Fault tolerance (if one fails, others continue)
3. **Scalability**: Add more processors for more power
4. **Cost-effective**: Cheaper than one very fast processor

### Disadvantages
1. **Complex design**: Synchronization, cache coherence
2. **Software complexity**: Parallel programming harder
3. **Shared memory contention**: Bus bottleneck
4. **Overhead**: Communication between processors

---

## 10.2 Interconnection Structures

### Purpose
Connect multiple processors together for efficient communication and memory access

### 1. Time-Shared Common Bus

**Architecture**:
```
       ┌────┐  ┌────┐  ┌────┐  ┌────┐
       │CPU1│  │CPU2│  │CPU3│  │CPU4│
       └──┬─┘  └──┬─┘  └──┬─┘  └──┬─┘
          │       │       │       │
          └───────┴───┬───┴───────┘
                      │
            ┌─────────▼──────────┐
            │  Shared Bus        │
            │  (Address, Data,   │
            │   Control)         │
            └─────────┬──────────┘
                      │
        ┌─────────────┴─────────────┐
        │                           │
   ┌────▼────┐              ┌──────▼────┐
   │  Memory │              │ I/O       │
   │         │              │ Devices   │
   └─────────┘              └───────────┘
```

**Characteristics**:
- Single shared bus for all communication
- Processors arbitrate for bus access
- Simple, inexpensive
- Main memory and I/O devices connected to bus

**Advantages**:
- Simple design
- Low cost
- Easy to expand
- Broadcast communication possible

**Disadvantages**:
- **Bus bottleneck**: Limited bandwidth (shared resource)
- Cache coherence problem
- Contention increases with processors
- Scalability limited (typically 4-8 processors)

**Bus Arbitration Methods**:
- Priority-based
- Round-robin
- First-come, first-served

### 2. Multiport Memory

**Architecture**:
```
       ┌────┐  ┌────┐  ┌────┐  ┌────┐
       │CPU1│  │CPU2│  │CPU3│  │CPU4│
       │    │  │    │  │    │  │    │
       └──┬─┘  └──┬─┘  └──┬─┘  └──┬─┘
          │       │       │       │
          ▼       ▼       ▼       ▼
    ┌─────────────────────────────────┐
    │   Multiport Memory              │
    │  (4 independent ports)          │
    │ Can handle 4 simultaneous       │
    │ accesses (one per processor)    │
    └─────────────────────────────────┘
```

**Characteristics**:
- Memory has multiple independent ports
- Each processor has dedicated connection
- Simultaneous memory accesses possible

**Advantages**:
- High bandwidth
- Multiple concurrent accesses
- No bus bottleneck

**Disadvantages**:
- Expensive (complex memory system)
- Limited scalability (memory ports expensive)
- Cache coherence still needed

### 3. Crossbar Switch (Matrix Switch)

**Architecture**:
```
Inputs  │  │  │  │  │
        │0 │1 │2 │3 │
        └──┴──┴──┴──┘
         │  │  │  │
    ┌────┼──┼──┼──┼────┐
    │ ───┼──┼──┼──┼─ 0  │  Outputs
    │ ───┼──┼──┼──┼─ 1  │
    │ ───┼──┼──┼──┼─ 2  │
    │ ───┼──┼──┼──┼─ 3  │
    └────┴──┴──┴──┴─────┘

Switch matrix allows any input 
connected to any output
(Non-blocking: all connections possible simultaneously)
```

**Routing Example**:
```
CPU 0 to Memory 0: Path established
CPU 1 to Memory 1: Path established (simultaneously)
CPU 2 to Memory 2: Path established (simultaneously)
CPU 3 to Memory 3: Path established (simultaneously)

All paths independent, no contention
```

**Characteristics**:
- Full connectivity (any-to-any connections)
- Non-blocking (all simultaneous connections possible)
- Parallel paths for all processor-memory pairs

**Advantages**:
- Highest performance
- No bottlenecks
- All processors can access memory simultaneously

**Disadvantages**:
- Very expensive (O(n²) switch elements)
- Complex control
- Practical limit: 8-16 processors
-
![[Pasted image 20260618095345.png|464]]
### 4. Multistage Switching Network

**Concept**: Partially connected network in stages

**2-Stage Example** (3-in-3-out crossbar):
```
Stage 1: Input buffers → 2×2 switches
Stage 2: 2×2 switches → Output buffers

Inputs        Stage 1           Stage 2        Outputs
│ 0 │────┬────────────┬────┬──────────────┬─────  0
│   │    │ [2×2 SW]   │    │  [2×2 SW]    │
│ 1 │────┤   #0       ├────┤    #0        ├────  1
│   │    │            │    │              │
│ 2 │────┴────────────┴────┴──────────────┴─────  2
       
Each 2×2 switch: 1 control bit determines routing
```

**Characteristics**:
- Logarithmic stages: log₂(N) stages for N inputs
- Some paths may have collisions
- Trade-off between cost and performance

**Advantages**:
- Less expensive than crossbar (O(n log n))
- Still good performance
- Scalable to many processors

**Disadvantages**:
- Not non-blocking (some collisions possible)
- More complex than shared bus
- Control complexity

### 5. Hypercube Interconnection

**Concept**: Processors arranged in n-dimensional hypercube

**2-Cube (4 processors)**:
```
    0 ─── 1
    │ ╲   │
    │   ╲ │
    2 ─── 3
    
Connections:
0: connected to 1, 2
1: connected to 0, 3
2: connected to 0, 3
3: connected to 1, 2
```

**3-Cube (8 processors)**:
```
    4 ─── 5
    │╱   ╱│
    0 ─── 1
    │  ╲  │╱
    │    ╲│
    6 ─── 7   (and more connections)
    │      │
    2 ─── 3
```

**Characteristics**:
- n-dimensional hypercube: 2^n processors
- Each processor has n neighbors
- Distance between any two: at most n hops
- Path: Change one bit position at a time

**Advantages**:
- Local connections (reduced long cables)
- Logarithmic distance
- Regular structure
- Scales well

**Disadvantages**:
- Limited connectivity per processor
- Longer communication paths than crossbar
- Irregular for partial systems

---

## 10.3 Inter-processor Communication and Synchronization

### Inter-processor Communication

#### **1. Shared Memory Communication**
```
CPU 1                          CPU 2
  │                              │
  ├─→ Write to shared location    │
  │   ┌──────────────┐            │
  │   │ Shared Var   │            │
  │   └──────────────┘            │
  │         ▲                     │
  │         │                     │
  │         └──────────┬──────────┤
  │                    │          │
  └────────────────────┤          │
                       └──→ Read from shared location
                            
Simplest method: Use shared variables
But needs synchronization!
```

**Advantages**: Natural, simple
**Disadvantages**: Race conditions, cache coherence

#### **2. Message Passing**
```
CPU 1                          CPU 2
  │                              │
  ├─→ Send message               │
  │   ┌──────────────┐            │
  │   │ Message      │ ─────────→ │
  │   │ Format:      │            │
  │   │ • To (CPU #) │            │
  │   │ • Data       │            │
  │   └──────────────┘            │
  │                               │
  │                              Receive message
```

**Advantages**: No cache coherence, natural for distributed systems
**Disadvantages**: Higher overhead, explicit communication

### Synchronization Mechanisms

#### **1. Mutual Exclusion (Lock)**
**Purpose**: Ensure only one processor accesses resource at a time

```
Lock := available

CPU 1:                    CPU 2:
ACQUIRE(lock)            ...
  Wait if locked           ...
  Set lock to busy       ACQUIRE(lock)
  Continue                 Waits (lock busy)
  ...                      ...
RELEASE(lock)            RELEASE(lock)
  Free lock               Acquires, continues
  ...                     ...
```

**Implementation**:
```
test-and-set instruction (atomic):
TAS(lock):
  temp = lock
  lock = 1
  return temp  (returns old value)

Usage:
ACQUIRE:
  do {
    while (TAS(lock)) {}
  } until lock acquired
  
RELEASE:
  lock = 0
```

#### **2. Semaphore**
**Purpose**: Coordinate access to shared resources

```
Semaphore s := N (N = resource count)

WAIT(s):              SIGNAL(s):
  if s > 0              s++
    s--                 wakeup waiting process
  else                  
    block
```

#### **3. Barrier Synchronization**
**Purpose**: Wait until all processors reach same point

```
Barrier(N):  N = number of processors

CPU 1: Reach barrier ─┐
                      │
CPU 2: Reach barrier ─┼─→ All continue
                      │    only when all
CPU 3: Reach barrier ─┤    have reached
                      │
CPU 4: Reach barrier ─┘

Wait before barrier, proceed after all arrive
```

### Cache Coherence Problem

**Problem**: Multiple copies of same data in different caches

```
Shared Memory: x = 5

CPU 1 Cache: x = 5        CPU 2 Cache: x = 5
CPU 1: Read x → x = 5
CPU 1: Write x ← x = 10

CPU 1 Cache: x = 10
Shared Memory: x = 5 (not updated if write-back)
CPU 2 Cache: x = 5 (stale data!)

Incoherent state!
```

**Solutions**:

#### **1. Write-Through**
- Always write to main memory
- Slow but maintains coherence

#### **2. Invalidate Protocol**
- On write: Invalidate copies in other caches
- Other CPUs must refetch data

#### **3. Update Protocol**
- On write: Update copies in all caches
- More communication, but all have latest

---

## Key Questions & Answers

### Q1: What are characteristics of multiprocessor systems?
**Ans**: Multiple processors sharing common memory and I/O, tight coupling via high-speed interconnect, concurrent execution, single address space, synchronization needs, and potential scalability.

### Q2: Compare Crossbar and Multistage switching
**Ans**: Crossbar is non-blocking (all simultaneous connections possible) but expensive (O(n²)). Multistage is partially connected, more economical (O(n log n)), but some collisions possible and more complex.

### Q3: What is cache coherence problem?
**Ans**: When multiple processors have different copies of same data in their caches, updates to one copy don't reflect in others, causing inconsistency. Solutions: Write-through, invalidate, or update protocols.

### Q4: Explain synchronization mechanisms
**Ans**: Mutual exclusion (locks) prevents simultaneous resource access. Semaphores count available resources. Barriers wait for all processors to reach same point. All needed for coordinated parallel execution.

---

## Summary

### Interconnection Structures:
- **Shared Bus**: Simple, scalable to ~8 processors, bottleneck issue
- **Multiport Memory**: Higher bandwidth, expensive, scalable to ~16 processors
- **Crossbar Switch**: Non-blocking, highest performance, very expensive
- **Multistage Network**: Balance of cost and performance, intermediate scalability
- **Hypercube**: Local connections, logarithmic distance, good scalability

### Communication & Synchronization:
- Shared memory communication: Natural but needs synchronization
- Message passing: Explicit, reduces coherence issues
- Locks, semaphores, barriers: Essential for coordination
- Cache coherence: Critical issue requiring protocols

### Performance Considerations:
- Communication overhead grows with processor count
- Synchronization overhead increases with contention
- Cache coherence introduces latency
- Ideal speedup = N processors; practical < N due to overhead
- Scalability depends on interconnect architecture and synchronization efficiency

---

## Additional Notes for Exam Preparation

### Important Formulas:
- **Speedup** = Original_Time / Parallel_Time ≈ N (number of processors)
- **Average Access Time** = Hit_Rate × Cache_Time + Miss_Rate × Memory_Time
- **Memory Address Bits** = log₂(Memory_Size)

### Common Model Questions:
1. Compare different interconnection structures
2. Explain cache coherence and solutions
3. Design synchronization for shared resource access
4. Calculate performance metrics
5. Analyze trade-offs in system design

### Practice Problems:
- Design a multiprocessor system for N processors
- Analyze bottlenecks in different interconnections
- Solve race conditions
- Calculate effective bandwidth
- Design synchronization protocol
