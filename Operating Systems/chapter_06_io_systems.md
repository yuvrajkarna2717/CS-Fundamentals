# I/O Systems

## I/O Hardware **IMP**

### I/O Devices **IMP**

#### Device Categories **IMP**

**Block Devices**:
- **Transfer data** in fixed-size blocks
- **Random access** possible
- **Examples**: Hard disks, SSDs, optical drives
- **Addressable** by block number

**Character Devices**:
- **Transfer data** as stream of characters
- **Sequential access** only
- **Examples**: Keyboards, mice, printers, terminals
- **Not addressable**

**Network Devices**:
- **Transfer data** over network
- **Packet-based** communication
- **Examples**: Ethernet cards, Wi-Fi adapters
- **Special protocols** required

#### Device Characteristics **IMP**

| Characteristic | Block Devices | Character Devices | Network Devices |
|----------------|---------------|-------------------|-----------------|
| **Data Unit** | Fixed blocks | Character stream | Variable packets |
| **Access** | Random | Sequential | Message-based |
| **Addressing** | Block numbers | Not applicable | Network addresses |
| **Buffering** | Usually buffered | May be unbuffered | Packet buffering |
| **Examples** | Disk, SSD | Keyboard, Mouse | Ethernet, Wi-Fi |

### I/O Controllers **IMP**

#### Device Controllers
- **Hardware interface** between device and system bus
- **Contains registers** for communication with CPU
- **Local buffer** for data transfer
- **Device-specific logic**

**Controller Components**:
```
Device Controller:
├── Control Registers (commands from CPU)
├── Status Registers (device status to CPU)
├── Data Registers (data transfer)
├── Local Buffer (temporary storage)
└── Device Interface (connects to actual device)
```

#### Memory-Mapped I/O **IMP**
- **Device registers** mapped to memory addresses
- **Same instructions** used for memory and I/O
- **No special I/O instructions** needed

**Example**:
```c
// Memory-mapped I/O example
#define DEVICE_STATUS  0xFF00  // Status register address
#define DEVICE_DATA    0xFF04  // Data register address

// Check device status
volatile int* status_reg = (int*)DEVICE_STATUS;
while (*status_reg & BUSY_BIT) {
    // Wait for device to be ready
}

// Write data to device
volatile int* data_reg = (int*)DEVICE_DATA;
*data_reg = data_value;
```

#### Port-Mapped I/O
- **Separate address space** for I/O devices
- **Special I/O instructions** (IN, OUT)
- **Used in x86 architecture**

**Example (x86 Assembly)**:
```assembly
; Read from I/O port 0x3F8 (serial port)
mov dx, 0x3F8
in al, dx

; Write to I/O port 0x3F8
mov dx, 0x3F8
mov al, 'A'
out dx, al
```

### Direct Memory Access (DMA) **IMP**

#### Concept
- **Direct data transfer** between device and memory
- **No CPU intervention** during transfer
- **CPU free** to do other work
- **Interrupt when transfer complete**

#### DMA Operation **IMP**
1. **CPU sets up DMA**:
   - Source address
   - Destination address
   - Transfer size
   - Transfer direction

2. **DMA controller** takes over bus
3. **Data transferred** directly
4. **Interrupt generated** when complete

**DMA Transfer Example**:
```
Disk Read Operation:
1. CPU: "DMA, read 4KB from disk block 100 to memory 0x10000"
2. DMA controller takes control of bus
3. DMA reads data from disk controller
4. DMA writes data directly to memory
5. DMA generates interrupt: "Transfer complete"
6. CPU handles interrupt and continues
```

#### DMA vs Programmed I/O **IMP**

| Aspect | Programmed I/O | DMA |
|--------|----------------|-----|
| **CPU Usage** | High (CPU transfers each byte) | Low (CPU sets up, then free) |
| **Transfer Speed** | Slow | Fast |
| **Complexity** | Simple | Complex |
| **Cost** | Low | Higher |
| **Best for** | Small transfers | Large transfers |

**Programmed I/O Example**:
```c
// CPU must transfer each byte
for (int i = 0; i < size; i++) {
    while (!(device_status & READY)) {
        // Wait for device ready
    }
    buffer[i] = device_data_register;
}
```

**DMA Example**:
```c
// Set up DMA transfer
dma_setup(source_addr, dest_addr, size, direction);
dma_start();

// CPU can do other work while transfer happens
do_other_work();

// Handle completion interrupt
void dma_interrupt_handler() {
    // Transfer complete
    process_transferred_data();
}
```

## I/O Software **IMP**

### I/O Software Layers **IMP**

#### Layer Architecture
```
User Programs
    ↓
Device-Independent I/O Software
    ↓
Device Drivers
    ↓
Interrupt Handlers
    ↓
Hardware
```

### Interrupt Handlers **IMP**

#### Interrupt Processing **IMP**
1. **Save processor state** (registers, flags)
2. **Determine interrupt source**
3. **Call appropriate handler**
4. **Process interrupt**
5. **Restore processor state**
6. **Resume interrupted process**

**Interrupt Handler Example**:
```c
void keyboard_interrupt_handler() {
    // Save context (done by hardware/OS)
    
    // Read character from keyboard controller
    char ch = inb(KEYBOARD_DATA_PORT);
    
    // Process keystroke
    if (ch == ESC_KEY) {
        handle_escape();
    } else {
        add_to_input_buffer(ch);
    }
    
    // Send EOI (End of Interrupt) to interrupt controller
    outb(INTERRUPT_CONTROLLER, EOI);
    
    // Context restored and execution resumed by OS
}
```

#### Interrupt Types **IMP**
- **Hardware interrupts**: From I/O devices
- **Software interrupts**: System calls, exceptions
- **Maskable interrupts**: Can be disabled
- **Non-maskable interrupts**: Cannot be disabled (critical errors)

### Device Drivers **IMP**

#### Driver Functions **IMP**
- **Initialize device** at boot time
- **Handle I/O requests** from upper layers
- **Manage device queues**
- **Handle interrupts** from device
- **Provide error handling**

**Driver Structure**:
```c
struct device_driver {
    char* name;
    int (*init)(void);
    int (*open)(struct file*);
    int (*close)(struct file*);
    ssize_t (*read)(struct file*, char*, size_t);
    ssize_t (*write)(struct file*, const char*, size_t);
    int (*ioctl)(struct file*, unsigned int, unsigned long);
};

// Example disk driver operations
static struct device_driver disk_driver = {
    .name = "disk",
    .init = disk_init,
    .open = disk_open,
    .close = disk_close,
    .read = disk_read,
    .write = disk_write,
    .ioctl = disk_ioctl
};
```

#### Driver Communication **IMP**
- **Kernel calls** driver functions
- **Driver communicates** with hardware
- **Interrupts** signal completion
- **Status codes** indicate success/failure

### Device-Independent I/O Software **IMP**

#### Functions **IMP**
- **Uniform interface** to device drivers
- **Buffering** and caching
- **Error reporting**
- **Device allocation** and deallocation
- **Device naming**

#### Buffering **IMP**

**No Buffering**:
- **Direct transfer** between user space and device
- **Simple** but **inefficient**
- **User process blocked** during entire transfer

**Single Buffering**:
- **One buffer** in kernel space
- **User process** can continue while buffer being emptied/filled
- **Better performance** than no buffering

**Double Buffering**:
- **Two buffers** alternate roles
- **One buffer** being filled while other being emptied
- **Smooth data flow**

**Circular Buffering**:
- **Multiple buffers** in circular arrangement
- **Producer** and **consumer** pointers
- **Handles variable rates** well

**Buffering Example**:
```c
// Double buffering implementation
struct double_buffer {
    char buffer1[BUFFER_SIZE];
    char buffer2[BUFFER_SIZE];
    int active_buffer;  // 0 or 1
    int buffer1_count;
    int buffer2_count;
};

void switch_buffers(struct double_buffer* db) {
    db->active_buffer = 1 - db->active_buffer;
}

int read_from_device(struct double_buffer* db, char* user_buffer, int size) {
    // Read from inactive buffer while active buffer being filled
    int inactive = 1 - db->active_buffer;
    int available = (inactive == 0) ? db->buffer1_count : db->buffer2_count;
    
    int to_copy = min(size, available);
    char* source = (inactive == 0) ? db->buffer1 : db->buffer2;
    
    memcpy(user_buffer, source, to_copy);
    return to_copy;
}
```

### User-Space I/O Software **IMP**

#### System Call Interface
- **Standard I/O functions**: open(), read(), write(), close()
- **Library functions**: printf(), scanf(), fgets()
- **Buffering** in user space (stdio library)

**Example**:
```c
#include <stdio.h>
#include <unistd.h>

// High-level I/O (buffered)
FILE* file = fopen("data.txt", "r");
char buffer[100];
fgets(buffer, sizeof(buffer), file);
fclose(file);

// Low-level I/O (unbuffered system calls)
int fd = open("data.txt", O_RDONLY);
read(fd, buffer, sizeof(buffer));
close(fd);
```

## I/O Scheduling **IMP**

### I/O Request Queuing **IMP**

#### Request Queue Management
- **Multiple processes** may request I/O simultaneously
- **Queue requests** for each device
- **Schedule requests** for optimal performance
- **Fairness** vs **efficiency** trade-off

**I/O Request Structure**:
```c
struct io_request {
    int process_id;
    int device_id;
    int operation;      // READ, WRITE
    void* buffer;
    size_t size;
    off_t offset;       // For block devices
    int priority;
    struct io_request* next;
};
```

#### Scheduling Policies **IMP**

**FIFO (First-In, First-Out)**:
- **Simple fairness**
- **Poor performance** for disk I/O
- **Good for character devices**

**Priority-Based**:
- **Higher priority** requests served first
- **Real-time systems** often use this
- **Starvation possible**

**Shortest Job First**:
- **Minimize average wait time**
- **Requires knowledge** of request size
- **May cause starvation**

### Disk Arm Scheduling **IMP**

#### Elevator Algorithms
- **Minimize seek time** by ordering requests
- **Treat disk arm** like elevator
- **Service requests** in order of cylinder numbers

**SCAN Algorithm Implementation**:
```c
void scan_schedule(struct io_request* requests[], int count, int current_cylinder) {
    // Sort requests by cylinder number
    sort_by_cylinder(requests, count);
    
    // Find requests in current direction
    int direction = 1;  // 1 for up, -1 for down
    int current_pos = find_current_position(requests, count, current_cylinder);
    
    // Service requests in current direction
    for (int i = current_pos; i >= 0 && i < count; i += direction) {
        service_request(requests[i]);
        
        // Change direction at end
        if (i == count - 1 || i == 0) {
            direction = -direction;
        }
    }
}
```

## Performance Optimization **IMP**

### Caching **IMP**

#### Buffer Cache
- **Recently accessed blocks** kept in memory
- **Reduce disk I/O** operations
- **LRU replacement** typically used

**Cache Implementation**:
```c
struct buffer_cache {
    struct cache_entry {
        int device_id;
        int block_number;
        char* data;
        int dirty;          // Modified but not written
        int reference_count;
        struct cache_entry* next;
    } entries[CACHE_SIZE];
    
    struct cache_entry* hash_table[HASH_SIZE];
    struct cache_entry* lru_list;
};

struct cache_entry* find_in_cache(int device, int block) {
    int hash = (device + block) % HASH_SIZE;
    struct cache_entry* entry = hash_table[hash];
    
    while (entry) {
        if (entry->device_id == device && entry->block_number == block) {
            // Move to front of LRU list
            move_to_front(entry);
            return entry;
        }
        entry = entry->next;
    }
    return NULL;  // Cache miss
}
```

### Asynchronous I/O **IMP**

#### Concept
- **Non-blocking I/O** operations
- **Process continues** while I/O in progress
- **Callback** or **polling** for completion

**Asynchronous I/O Example**:
```c
#include <aio.h>

struct aiocb aio_request;
char buffer[1024];

// Set up asynchronous read
aio_request.aio_fildes = fd;
aio_request.aio_buf = buffer;
aio_request.aio_nbytes = sizeof(buffer);
aio_request.aio_offset = 0;

// Start asynchronous read
aio_read(&aio_request);

// Do other work while I/O in progress
do_other_work();

// Check if I/O complete
while (aio_error(&aio_request) == EINPROGRESS) {
    // Still in progress, do more work
    do_more_work();
}

// Get result
ssize_t bytes_read = aio_return(&aio_request);
```

### I/O Optimization Techniques **IMP**

#### Read-Ahead
- **Predict future reads** based on access patterns
- **Pre-load data** into cache
- **Sequential access** patterns benefit most

#### Write-Behind
- **Delay writes** to disk
- **Batch multiple writes** together
- **Risk of data loss** if system crashes

#### I/O Clustering
- **Combine small I/O requests** into larger ones
- **Reduce overhead** of multiple system calls
- **Better disk utilization**

**Example**:
```c
// Instead of multiple small writes
write(fd, data1, 100);
write(fd, data2, 200);
write(fd, data3, 150);

// Cluster into single large write
char combined[450];
memcpy(combined, data1, 100);
memcpy(combined + 100, data2, 200);
memcpy(combined + 300, data3, 150);
write(fd, combined, 450);
```

## Key Interview Points **IMP**

### I/O vs CPU Speed Gap **IMP**
- **CPU speed** increases faster than I/O speed
- **I/O bottleneck** in many applications
- **Techniques**: Caching, buffering, asynchronous I/O

### Interrupt vs Polling **IMP**

| Aspect | Interrupt | Polling |
|--------|-----------|---------|
| **CPU Usage** | Low (only when needed) | High (continuous checking) |
| **Response Time** | Fast | Variable |
| **Complexity** | Higher | Lower |
| **Best for** | Infrequent events | Frequent events |

### DMA Benefits **IMP**
- **Reduces CPU overhead**
- **Increases system throughput**
- **Enables parallel processing**
- **Essential for high-speed devices**

### Common Interview Questions **IMP**
- Difference between block and character devices
- DMA vs programmed I/O comparison
- I/O software layer responsibilities
- Interrupt handling mechanism
- Buffering strategies and benefits
- Disk scheduling algorithms
- Asynchronous I/O advantages
- Device driver architecture
- I/O performance optimization techniques