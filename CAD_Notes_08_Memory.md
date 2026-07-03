# Chapter 8: Memory Organization

## 8.1 Memory Hierarchy and Memory Characteristics

### Memory Hierarchy

**Concept**: Multiple levels of memory with different speeds and capacities

**Hierarchy** (from fastest to slowest):
```
        Cost/Bit ↑
        Capacity ↑
        Access Time ↓
        Speed ↓

1. Registers
   ├─ Speed: Nanoseconds (ns)
   ├─ Capacity: Bytes to KBs
   └─ Cost: Highest per bit

2. Cache Memory (L1, L2, L3)
   ├─ Speed: 1-10 ns
   ├─ Capacity: KBs to MBs
   └─ Cost: High per bit

3. Main Memory (RAM)
   ├─ Speed: 10-100 ns
   ├─ Capacity: GBs
   └─ Cost: Moderate per bit

4. Secondary Storage (SSD)
   ├─ Speed: Microseconds (μs)
   ├─ Capacity: TBs
   └─ Cost: Low per bit

5. Tertiary Storage (HDD, Tape)
   ├─ Speed: Milliseconds (ms)
   ├─ Capacity: TBs to PBs
   └─ Cost: Very low per bit
```

**Why Hierarchy?**
- Cost: Faster memory is expensive
- Performance: Locality of reference principle
- Practical: Compromise between speed and capacity

### Memory Characteristics

#### 1. **Access Time (τ)**
Time from read request to data availability
- Registers: 0.2-1 ns
- Cache: 1-10 ns
- Main Memory: 10-100 ns

#### 2. **Memory Cycle Time**
Time between consecutive read/write operations
- Usually longer than access time (includes setup)

#### 3. **Bandwidth**
Amount of data transferred per unit time
- Formula: Data Width × Clock Frequency
- Example: 64-bit × 3 GHz = 24 GB/s

#### 4. **Latency**
Time to first bit transferred

#### 5. **Access Mode**
- **Random**: Any location in equal time (RAM, Cache)
- **Sequential**: Must read sequentially (Tape)
- **Associative**: Search by content (Associative memory)

---

## 8.2 Associative Memory: Mapping and Operations

### Associative Memory (Content-Addressable Memory)

**Definition**: Memory addressed by content rather than address

**Concept**:
```
Normal Memory:          Associative Memory:
Address → Data          Content → Data

[100] → 5               [Search for 5] → Found
[101] → 3               [Search for 7] → Not Found
[102] → 8
```

### Read and Write Operations

#### **WRITE Operation**:
1. Provide key and data
2. Hardware searches for key in all locations simultaneously
3. If key found: Update associated data
4. If key not found: Error or write to new location

```
Write Sequence:
┌──────────────────┐
│ Input Key & Data │
└────────┬─────────┘
         │
         ▼
┌──────────────────────────┐
│ Parallel Search (All)    │ ← Hardware checks all entries
└────────┬─────────────────┘
         │
    ┌────┴────┐
    │          │
    ▼          ▼
Found      Not Found
    │          │
    ▼          ▼
 Update      Store New
```

#### **READ Operation**:
1. Provide search key
2. All locations searched in parallel
3. If found: Output associated data
4. If not found: Return error flag

```
Read Sequence:
┌──────────────┐
│ Input Key    │
└────────┬─────┘
         │
         ▼
┌──────────────────────────┐
│ Parallel Search          │ ← Hardware searches all entries
└────────┬─────────────────┘
         │
    ┌────┴────┐
    │          │
    ▼          ▼
Found      Not Found
    │          │
    ▼          ▼
Output     Error
```

### Associative Mapping

**Use**: Map main memory to associative (cache) memory

**Process**:
```
Main Memory Address = [Tag | Offset]
                      └─────┘
                         │
                    Associative
                    Search Key
```

**Tag Comparison**:
- Extract tag from memory address
- Search associative memory for matching tag
- If match: Retrieve cache data
- If miss: Fetch from main memory, store in cache

**Example**:
```
32-bit Address: [Tag (20 bits)] [Offset (12 bits)]
Main Memory Address: 0x12345678

Tag = 0x12345
Offset = 0x678

Associative Memory Search:
┌─────────────────┐
│ Tag    │ Data   │
├─────────────────┤
│ 0x11111│ ...    │  ← No match
│ 0x12345│ 0xABCD │  ← MATCH! Return data
│ 0x99999│ ...    │  ← No match
└─────────────────┘
```

### Direct Mapping

**Concept**: Use address bits to directly index cache

**Formula**: $$
Cache_Location = (Memory_Address) mod (Cache_Size)
$$

**Process**:
```
Memory Address: 0x1234
Cache Size: 256 entries (8-bit index)

Cache Index = 0x34 (last 8 bits)
└─→ Check location 0x34 in cache

Advantages: Fast (no search), simple
Disadvantages: Collisions (conflicts)
```

**Example**:
```
Memory: 0x0034 → Cache[0x34]
Memory: 0x1034 → Cache[0x34]  ← Conflict!
Memory: 0x2034 → Cache[0x34]  ← Also conflicts
```

### Set-Associative Mapping

**Concept**: Hybrid of direct and associative mapping

**Process**:
1. Use some bits for direct index (set number)
2. Use remaining bits as tag for associative search within set

**Example** (2-way set-associative):
```
Address: [Tag (19 bits)] [Set (8 bits)] [Offset (5 bits)]

Set = 0x34 (index into set array)
Cache has 2 blocks per set

Set #0x34:
┌──────┬─────────┐
│ Tag  │ Data    │
├──────┼─────────┤
│ 0x11 │ 0xAAAA  │ ← Tag compare
│ 0x22 │ 0xBBBB  │ ← Tag compare
└──────┴─────────┘
     ↑
  Search for matching tag
```

**Comparison**:
| Mapping | Speed | Flexibility | Conflicts |
|---------|-------|-------------|-----------|
| Direct | Fast | Low | High |
| Associative | Slow | High | None |
| Set-Assoc | Medium | Medium | Low |

---

## 8.3 Cache Memory and Principles

### Cache Memory Concept

**Definition**: Small, fast memory storing frequently accessed data

**Principles**:

#### **1. Locality of Reference**
- **Temporal Locality**: Recently accessed data likely to be accessed again
- **Spatial Locality**: Nearby addresses likely to be accessed

**Example**:
```
Program Loop:
for i = 1 to 1000:
    sum += array[i]    ← Temporal: loop variable used repeatedly
                        ← Spatial: consecutive array elements

Cache benefits:
- Loop counter in cache
- Array elements loaded together
```

#### **2. Hit and Miss Ratio**

**Cache Hit**: Data found in cache
- Takes fast access time (1-10 ns)

**Cache Miss**: Data not in cache, fetch from main memory
- Takes slow access time (10-100 ns)

**Metrics**:
- **Hit Rate** = Hits / Total Accesses
- **Miss Rate** = 1 - Hit Rate
- **Average Access Time** = Hit_Time × Hit_Rate + Miss_Time × Miss_Rate

**Example**:
```
Hit Rate = 95% (0.95)
Hit Time = 2 ns
Miss Time = 50 ns

Average Time = 2 × 0.95 + 50 × 0.05
            = 1.9 + 2.5 = 4.4 ns
```

#### **3. Cache Mapping**
- Associative Mapping
- Direct Mapping
- Set-Associative Mapping
(See section 8.2 above)

### Write Policies

#### **1. Write-Through**
- Write data to cache AND main memory simultaneously
- Slow but ensures consistency

```
CPU Write Request
    │
    ├─→ Cache Update
    │
    └─→ Main Memory Update
         └─→ Complete
```

**Advantages**: Simple, consistent
**Disadvantages**: Slow (must wait for main memory)

#### **2. Write-Back**
- Write data only to cache
- Write to main memory only when cache block replaced

```
CPU Write Request
    │
    ├─→ Cache Update (Mark as dirty)
    │
    └─→ Continue
    
When block replaced:
    │
    ├─→ Check dirty bit
    │
    └─→ If set: Write to main memory
```

**Advantages**: Fast (don't wait for main memory)
**Disadvantages**: Complex, potential data inconsistency

#### **3. Write-Allocate (With Allocation)**
- Cache miss on write: Fetch block from memory first
- Then perform write

#### **4. Write-No-Allocate (Without Allocation)**
- Cache miss on write: Write directly to memory
- Don't fetch into cache

---

## 8.4 Memory Mapping Function

**Purpose**: Determine how memory addresses map to physical storage

### Virtual to Physical Mapping

```
Virtual Address (from CPU)
        │
        ▼
   [Memory Management Unit (MMU)]
   - Translation Lookaside Buffer (TLB)
   - Page Table
        │
        ▼
Physical Address (to Memory)
```

### Page-Based Mapping

**Concept**: Divide memory into fixed-size pages

**Virtual Address Format**:
```
Virtual Address: [Virtual Page Number] [Page Offset]
                     10 bits              12 bits
                  (1024 pages)        (4096 bytes/page)
```

**Physical Address Format**:
```
Physical Address: [Physical Frame Number] [Page Offset]
                      10 bits              12 bits
```

**Mapping Process**:
```
Virtual Page 5 → Page Table → Physical Frame 8
Page Offset: 0xABC → stays same
Final Physical Address: [Frame 8][Offset 0xABC]
```

**Example**:
```
Virtual Address: 0x15ABC
┌─────────────┬────────┐
│ VPN: 0x15   │ Offset │
└─────────────┴────────┘
  
Page Table[0x15] = 0x8 (Physical Frame 8)

Physical Address: 0x8ABC
┌──────────────┬────────┐
│ PFN: 0x8     │ Offset │
└──────────────┴────────┘
```

### Segment-Based Mapping

**Concept**: Divide memory into variable-size segments

**Address Format**:
```
Segment Address: [Segment Number] [Segment Offset]
                      4 bits         12 bits
```

**Mapping**:
```
Segment Table[Segment#] = Base Address
Physical Address = Base + Offset
```

---

## Key Questions & Answers

### Q1: What is memory hierarchy and why it exists?
**Ans**: Memory hierarchy arranges memory from fast/expensive (registers, cache) to slow/cheap (disk, tape). It exists because a single memory technology can't be both fast and cheap. Hierarchy exploits locality of reference.

### Q2: Explain hit rate and average access time
**Ans**: Hit rate = successful cache accesses / total accesses. Average access time = (Hit_Time × Hit_Rate) + (Miss_Time × Miss_Rate). Higher hit rate reduces average access time.

### Q3: Differentiate Direct and Set-Associative mapping
**Ans**: Direct mapping uses address bits to directly index cache, fast but high conflict. Set-Associative groups cache into sets and searches associatively within each set, providing balance between speed and flexibility.

### Q4: Compare Write-Through and Write-Back
**Ans**: Write-Through writes to both cache and memory (consistent but slow). Write-Back writes to cache only, updates memory when block is replaced (fast but complex).

---

## Summary
- Memory hierarchy balances speed and cost
- Cache exploits temporal and spatial locality
- Three mapping strategies: Direct, Associative, Set-Associative
- Hit rate critically affects performance
- Write policies: Through (safe), Back (fast)
- Virtual-to-physical memory mapping enables protection and flexibility
