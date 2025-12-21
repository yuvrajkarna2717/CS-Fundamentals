# Memory Management

## Memory Hierarchy **IMP**

### Storage Structure **IMP**

#### Memory Hierarchy Levels
1. **CPU Registers** (fastest, smallest)
2. **Cache Memory** (L1, L2, L3)
3. **Main Memory** (RAM)
4. **Secondary Storage** (SSD, HDD)
5. **Tertiary Storage** (Tape, Optical)

#### Characteristics by Level

| Level | Access Time | Capacity | Cost per Byte | Volatility |
|-------|-------------|----------|---------------|------------|
| Registers | 1 ns | Bytes | Highest | Volatile |
| L1 Cache | 2-4 ns | KB | Very High | Volatile |
| L2 Cache | 10-20 ns | MB | High | Volatile |
| L3 Cache | 20-50 ns | MB | High | Volatile |
| Main Memory | 50-100 ns | GB | Medium | Volatile |
| SSD | 0.1-1 ms | TB | Low | Non-volatile |
| HDD | 5-20 ms | TB | Very Low | Non-volatile |

#### Memory Access Patterns **IMP**
- **Temporal Locality**: Recently accessed items likely to be accessed again
- **Spatial Locality**: Items near recently accessed items likely to be accessed
- **Cache utilization** based on these principles

**Example**:
```c
// Good spatial locality
int array[1000];
for (int i = 0; i < 1000; i++) {
    array[i] = i;  // Sequential access
}

// Poor spatial locality  
for (int i = 0; i < 1000; i += 100) {
    array[i] = i;  // Scattered access
}
```

### Memory Management Requirements **IMP**

#### Relocation **IMP**
- **Programs loaded at different addresses** each time
- **Logical addresses** translated to **physical addresses**
- **Dynamic relocation** during execution

**Example**:
```
Program compiled with base address 0x1000
Loaded at physical address 0x5000
Logical address 0x1200 → Physical address 0x5200
```

#### Protection **IMP**
- **Prevent processes** from accessing each other's memory
- **Base and limit registers** for simple protection
- **Memory management unit (MMU)** enforces protection

#### Sharing **IMP**
- **Multiple processes** share same code/data
- **Shared libraries** reduce memory usage
- **Copy-on-write** for efficient sharing

#### Logical Organization
- **Segmentation** matches program structure
- **Modules, procedures, data** as separate segments
- **Different protection** for different segments

## Memory Allocation Strategies **IMP**

### Contiguous Memory Allocation **IMP**

#### Fixed Partitioning
- **Memory divided** into fixed-size partitions
- **Each partition** holds one process
- **Simple implementation** but inefficient

**Characteristics**:
- Internal fragmentation
- Limited number of processes
- Partition size determines max process size

**Example**:
```
Memory Layout (1MB total):
┌─────────────┐ 0x00000
│ OS (100KB)  │
├─────────────┤ 0x19000
│ Partition 1 │ 200KB
├─────────────┤ 0x4B000
│ Partition 2 │ 200KB  
├─────────────┤ 0x7D000
│ Partition 3 │ 300KB
├─────────────┤ 0xC5000
│ Partition 4 │ 300KB
└─────────────┘ 0x100000
```

#### Dynamic Partitioning **IMP**
- **Variable-size partitions** created dynamically
- **Exact memory allocation** for each process
- **External fragmentation** problem

**Allocation Algorithms**:

**First Fit**:
- **First available block** that fits
- **Fast allocation**
- **Poor memory utilization**

**Best Fit**:
- **Smallest block** that fits
- **Better memory utilization**
- **Slower allocation** (search entire list)

**Worst Fit**:
- **Largest available block**
- **Leaves larger remaining blocks**
- **Generally poor performance**

**Example Scenario**:
```
Available blocks: 100KB, 500KB, 200KB, 300KB
Request: 150KB

First Fit: Allocate from 500KB block → 350KB remaining
Best Fit: Allocate from 200KB block → 50KB remaining  
Worst Fit: Allocate from 500KB block → 350KB remaining
```

#### Buddy System **IMP**
- **Memory blocks** in powers of 2
- **Split blocks** when smaller size needed
- **Merge blocks** when freed (if buddy is free)

**Example**:
```
Initial: 1MB block
Request 100KB:
1MB → 512KB + 512KB
512KB → 256KB + 256KB  
256KB → 128KB + 128KB
Allocate 128KB block

Free 128KB:
Check if buddy (other 128KB) is free
If yes, merge to 256KB
Continue merging if possible
```

### Non-contiguous Memory Allocation **IMP**

### Paging **IMP**

#### Concept
- **Physical memory** divided into **frames**
- **Logical memory** divided into **pages** (same size as frames)
- **Page table** maps pages to frames
- **No external fragmentation**

#### Address Translation **IMP**
- **Logical address** = Page number + Offset
- **Physical address** = Frame number + Offset
- **Page table** provides page-to-frame mapping

**Example**:
```
Page size: 4KB (4096 bytes)
Logical address: 8196 (0x2004)

Page number = 8196 / 4096 = 2
Offset = 8196 % 4096 = 4

Page table: Page 2 → Frame 5
Physical address = 5 * 4096 + 4 = 20484 (0x5004)
```

#### Page Table Structure **IMP**

**Simple Page Table**:
```
Page Table for Process A:
Page 0 → Frame 3
Page 1 → Frame 7  
Page 2 → Frame 1
Page 3 → Frame 9
```

**Multi-level Page Tables**:
- **Reduce page table size** for large address spaces
- **Two-level, three-level** page tables
- **Only allocate** page table entries as needed

**Example Two-level**:
```
32-bit address: 10 bits | 10 bits | 12 bits
                P1      | P2      | Offset

Page Directory → Page Table → Frame
```

#### Translation Lookaside Buffer (TLB) **IMP**
- **Cache for page table entries**
- **Fast address translation**
- **Hit ratio** critical for performance

**TLB Operation**:
```
1. Check TLB for page number
2. If TLB hit: Use frame number directly
3. If TLB miss: Access page table, update TLB
4. Calculate physical address
```

**Performance Impact**:
```
TLB hit ratio: 90%
TLB access time: 1ns
Memory access time: 100ns

Effective access time = 0.9 × (1 + 100) + 0.1 × (1 + 100 + 100)
                     = 0.9 × 101 + 0.1 × 201
                     = 90.9 + 20.1 = 111ns
```

### Segmentation **IMP**

#### Concept
- **Memory divided** into variable-size segments
- **Each segment** represents logical unit (code, data, stack)
- **Segment table** maps segments to physical memory
- **Matches program structure**

#### Segment Table Entry
- **Base address**: Starting physical address
- **Limit**: Segment size
- **Protection bits**: Read, write, execute permissions

**Example**:
```
Segment Table for Process:
Segment 0 (Code): Base=0x10000, Limit=5000, R-X
Segment 1 (Data): Base=0x25000, Limit=3000, RW-
Segment 2 (Stack): Base=0x30000, Limit=2000, RW-
```

#### Address Translation
```
Logical address: Segment number + Offset
Check: Offset < Limit (protection)
Physical address = Base + Offset
```

#### Advantages and Disadvantages
**Advantages**:
- Matches program structure
- Easy sharing and protection
- Dynamic growth possible

**Disadvantages**:
- External fragmentation
- Complex memory management
- Variable segment sizes

### Segmented Paging **IMP**
- **Combines benefits** of paging and segmentation
- **Segments divided** into pages
- **Two-level address translation**

**Address Structure**:
```
Logical Address: Segment | Page | Offset
```

**Translation Process**:
1. Use segment number to find segment table entry
2. Use page number to find page table entry
3. Combine frame number with offset

## Virtual Memory **IMP**

### Virtual Memory Concepts **IMP**

#### Definition
- **Separation** of logical and physical memory
- **Programs larger** than physical memory can run
- **Only needed pages** loaded in memory
- **Illusion of unlimited memory**

#### Benefits **IMP**
- **Larger programs** can execute
- **More programs** can run simultaneously
- **Less I/O** needed for loading programs
- **Faster program startup**

### Demand Paging **IMP**

#### Concept
- **Pages loaded** only when accessed
- **Page fault** occurs when accessing non-resident page
- **Lazy loading** strategy

#### Page Fault Handling **IMP**
1. **Check page table** - page not in memory
2. **Generate page fault** interrupt
3. **OS page fault handler**:
   - Find free frame or select victim
   - Load page from storage
   - Update page table
   - Restart instruction

**Example**:
```
Process accesses page 5
Page table: Page 5 → Invalid bit set
Page fault occurs
OS loads page 5 from disk to frame 3
Update page table: Page 5 → Frame 3, Valid bit set
Restart instruction
```

#### Valid-Invalid Bit **IMP**
- **Valid (v)**: Page in memory
- **Invalid (i)**: Page not in memory or not part of process

```
Page Table:
Page 0 → Frame 2, v
Page 1 → -, i (not loaded)
Page 2 → Frame 5, v  
Page 3 → -, i (not part of process)
```

#### Performance Considerations
- **Page fault rate** (p): 0 ≤ p ≤ 1
- **Memory access time**: ma
- **Page fault time**: pft

**Effective Access Time** = (1-p) × ma + p × pft

**Example**:
```
Memory access time: 200ns
Page fault time: 8ms = 8,000,000ns
Page fault rate: 0.001 (0.1%)

EAT = 0.999 × 200 + 0.001 × 8,000,000
    = 199.8 + 8,000 = 8,199.8ns
```

### Page Replacement Algorithms **IMP**

#### FIFO (First-In, First-Out) **IMP**
- **Oldest page** replaced first
- **Simple implementation** using queue
- **Belady's anomaly** possible (more frames → more faults)

**Example**:
```
Reference string: 7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2
Frames: 3

Step | Pages in Memory | Page Fault?
-----|-----------------|------------
7    | [7, -, -]      | Yes
0    | [7, 0, -]      | Yes  
1    | [7, 0, 1]      | Yes
2    | [2, 0, 1]      | Yes (replace 7)
0    | [2, 0, 1]      | No
3    | [2, 3, 1]      | Yes (replace 0)
0    | [2, 3, 0]      | Yes (replace 1)
...

Total page faults: 9
```

#### LRU (Least Recently Used) **IMP**
- **Replace page** not used for longest time
- **Good performance** but expensive to implement
- **Approximation algorithms** used in practice

**Implementation Methods**:

**Counter Method**:
- **Logical clock** incremented on each access
- **Page table entry** stores time of last access
- **Replace page** with smallest time value

**Stack Method**:
- **Stack of page numbers**
- **Most recently used** page on top
- **LRU page** at bottom

**Example**:
```
Reference string: 7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2
Frames: 3

Step | Pages in Memory | LRU Order
-----|-----------------|----------
7    | [7, -, -]      | 7
0    | [7, 0, -]      | 7, 0
1    | [7, 0, 1]      | 7, 0, 1
2    | [2, 0, 1]      | 2, 0, 1 (replace 7)
0    | [2, 0, 1]      | 2, 1, 0
3    | [2, 3, 1]      | 2, 3, 0 (replace 1)
...

Total page faults: 7
```

#### Optimal Algorithm **IMP**
- **Replace page** that will be used farthest in future
- **Theoretical optimum** (requires future knowledge)
- **Used for comparison** with other algorithms

**Example**:
```
Reference string: 7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2
Frames: 3

At step with pages [2, 0, 1] and reference to 3:
- Page 2 next used at position 8
- Page 0 next used at position 6  
- Page 1 next used at position 10
Replace page 1 (used farthest in future)

Total page faults: 6 (optimal)
```

#### Clock Algorithm (Second Chance) **IMP**
- **Approximation of LRU**
- **Reference bit** for each page
- **Circular list** of pages

**Algorithm**:
1. **Check reference bit** of current page
2. **If 0**: Replace page
3. **If 1**: Set to 0, move to next page
4. **Repeat** until page with reference bit 0 found

**Example**:
```
Pages in circular order: A(1), B(0), C(1), D(1)
Clock hand points to A

Need to replace:
A(1) → A(0), move to B
B(0) → Replace B

Result: B replaced, hand points to C
```

### Thrashing **IMP**

#### Definition
- **High page fault rate**
- **More time spent** in paging than execution
- **System performance** severely degraded

#### Causes
- **Too many processes** in memory
- **Insufficient memory** for working sets
- **Poor locality** of reference

#### Working Set Model **IMP**
- **Working set**: Pages referenced in last Δ time units
- **Working set size** varies over time
- **Total working sets** must fit in memory

**Example**:
```
Process working sets:
P1: 10 pages
P2: 15 pages  
P3: 8 pages
P4: 12 pages
Total: 45 pages

If physical memory: 40 pages → Thrashing likely
If physical memory: 50 pages → Should be fine
```

#### Prevention Strategies **IMP**
- **Working set algorithm**: Keep working set in memory
- **Page fault frequency**: Monitor fault rate per process
- **Load control**: Suspend processes if thrashing detected
- **Locality-based replacement**: Consider spatial locality

## Memory Mapping **IMP**

### Memory-Mapped Files **IMP**

#### Concept
- **File mapped** to virtual memory region
- **File I/O** through memory operations
- **Shared mapping** for IPC
- **Private mapping** for copy-on-write

#### Implementation
```c
#include <sys/mman.h>
#include <fcntl.h>

// Open file
int fd = open("data.txt", O_RDWR);

// Map file to memory
void* ptr = mmap(NULL, file_size, PROT_READ | PROT_WRITE, 
                 MAP_SHARED, fd, 0);

// Use memory operations
strcpy(ptr, "Hello, memory-mapped file!");

// Unmap when done
munmap(ptr, file_size);
close(fd);
```

#### Advantages
- **Simplified file I/O**
- **Efficient for large files**
- **Shared memory** between processes
- **Lazy loading** of file content

### Shared Memory Mapping **IMP**

#### Anonymous Mapping
- **No backing file**
- **Shared between** parent and child processes
- **Used for IPC**

```c
// Create shared memory region
void* shared_mem = mmap(NULL, size, PROT_READ | PROT_WRITE,
                        MAP_SHARED | MAP_ANONYMOUS, -1, 0);

if (fork() == 0) {
    // Child process can access shared_mem
    strcpy(shared_mem, "Data from child");
} else {
    // Parent process can access shared_mem
    wait(NULL);
    printf("Received: %s\n", (char*)shared_mem);
}
```

## Key Interview Points **IMP**

### Internal vs External Fragmentation **IMP**

**Internal Fragmentation**:
- **Wasted space** within allocated memory blocks
- **Occurs in**: Fixed partitioning, paging
- **Example**: 1000-byte process in 1024-byte page (24 bytes wasted)

**External Fragmentation**:
- **Free memory** scattered in small blocks
- **Occurs in**: Dynamic partitioning, segmentation
- **Solution**: Compaction, paging

### Swapping vs Paging **IMP**

| Aspect | Swapping | Paging |
|--------|----------|--------|
| **Unit** | Entire process | Individual pages |
| **Granularity** | Coarse | Fine |
| **Overhead** | High | Lower |
| **Flexibility** | Less | More |
| **Memory utilization** | Poor | Better |

### Memory Protection Mechanisms **IMP**
- **Base and limit registers**
- **Page table protection bits**
- **Segmentation with protection**
- **Memory management unit (MMU)**

### Common Interview Questions **IMP**
- Difference between logical and physical addresses
- Page replacement algorithm comparison
- Virtual memory benefits and implementation
- Thrashing causes and prevention
- Memory-mapped files advantages
- Internal vs external fragmentation
- Working set model explanation
- TLB role in address translation
- Demand paging mechanism
- Multi-level page tables necessity