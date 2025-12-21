# Process Management

## Process Concepts **IMP**

### Process Definition **IMP**

#### What is a Process?
- **Program in execution** with associated resources
- **Active entity** (vs program which is passive)
- **Instance of a program** loaded in memory
- **Unit of work** in modern operating systems

#### Process vs Program **IMP**

| Process | Program |
|---------|---------|
| Dynamic (active) | Static (passive) |
| Has process state | Just code and data |
| Temporary existence | Permanent until deleted |
| Uses system resources | Stored on disk |
| Can create other processes | Cannot execute itself |

**Example**:
- **Program**: `notepad.exe` file on disk
- **Process**: Running instance of notepad with PID 1234

### Process States **IMP**

#### Five-State Process Model
1. **New**: Process being created
2. **Ready**: Process waiting for CPU assignment
3. **Running**: Process currently executing
4. **Waiting/Blocked**: Process waiting for I/O or event
5. **Terminated**: Process finished execution

```
    New → Ready → Running → Terminated
            ↑        ↓
            ←─ Waiting/Blocked
```

#### State Transitions **IMP**
- **New → Ready**: Process creation completed
- **Ready → Running**: Process selected by scheduler
- **Running → Ready**: Time quantum expired (preemption)
- **Running → Waiting**: Process requests I/O
- **Waiting → Ready**: I/O completion
- **Running → Terminated**: Process completes or killed

### Process Control Block (PCB) **IMP**

#### PCB Contents
- **Process ID (PID)**: Unique identifier
- **Process State**: Current state of process
- **Program Counter**: Address of next instruction
- **CPU Registers**: Register values when process suspended
- **Memory Management Info**: Base/limit registers, page tables
- **Accounting Info**: CPU time used, time limits
- **I/O Status**: List of open files, I/O devices

**Example PCB Structure**:
```
PCB for Process 1234:
├── PID: 1234
├── State: Ready
├── Priority: 5
├── Program Counter: 0x4000A2B0
├── CPU Registers: [saved register values]
├── Memory Info: Base=0x10000, Limit=0x50000
├── Open Files: [file1.txt, file2.dat]
└── Parent PID: 1000
```

## Process Creation and Termination **IMP**

### Process Creation

#### fork() System Call **IMP**
- **Creates child process** identical to parent
- **Returns PID** of child to parent (>0)
- **Returns 0** to child process
- **Returns -1** on failure

**Example**:
```c
#include <unistd.h>
#include <stdio.h>

int main() {
    pid_t pid = fork();
    
    if (pid == 0) {
        // Child process
        printf("I'm the child process\n");
    } else if (pid > 0) {
        // Parent process
        printf("I'm the parent, child PID: %d\n", pid);
    } else {
        // Fork failed
        printf("Fork failed\n");
    }
    
    return 0;
}
```

#### exec() Family **IMP**
- **Replaces current process image** with new program
- **Does not create new process**
- **Various versions**: execl(), execv(), execp(), etc.

**Common exec() functions**:
- `execl(path, arg0, arg1, ..., NULL)`
- `execv(path, argv[])`
- `execlp(file, arg0, arg1, ..., NULL)` (searches PATH)

**Example**:
```c
#include <unistd.h>

int main() {
    pid_t pid = fork();
    
    if (pid == 0) {
        // Child executes new program
        execl("/bin/ls", "ls", "-l", NULL);
        // This line never reached if exec succeeds
    } else {
        // Parent continues
        wait(NULL); // Wait for child to complete
    }
    
    return 0;
}
```

### Process Hierarchy **IMP**

#### Parent-Child Relationships
- **Every process** (except init) has a parent
- **Parent can create** multiple children
- **Tree structure** of processes
- **Process groups** and sessions

**Example Process Tree**:
```
init (PID: 1)
├── systemd (PID: 100)
├── bash (PID: 1000)
│   ├── vim (PID: 1234)
│   └── gcc (PID: 1235)
└── httpd (PID: 2000)
    ├── httpd (PID: 2001)
    └── httpd (PID: 2002)
```

### Process Termination **IMP**

#### Normal Termination
- **exit() system call** with status code
- **return from main()** function
- **Resources deallocated** by OS

#### Abnormal Termination
- **Signal termination** (SIGKILL, SIGTERM)
- **Exception/Error** conditions
- **Parent termination** (orphan processes)

#### Zombie and Orphan Processes **IMP**

**Zombie Process**:
- **Child terminated** but parent hasn't called wait()
- **PCB remains** in system (holds exit status)
- **No resources** except PCB entry
- **Cleaned up** when parent calls wait()

**Orphan Process**:
- **Parent terminated** before child
- **Child adopted** by init process (PID 1)
- **Init reaps** orphan processes automatically

## Process Scheduling **IMP**

### Scheduling Concepts

#### CPU Burst and I/O Burst **IMP**
- **CPU Burst**: Time process uses CPU continuously
- **I/O Burst**: Time process waits for I/O operation
- **Process alternates** between CPU and I/O bursts

**Example Process Behavior**:
```
Process A: CPU(5ms) → I/O(10ms) → CPU(3ms) → I/O(8ms) → CPU(2ms)
Process B: CPU(15ms) → I/O(5ms) → CPU(20ms) → I/O(3ms)
```

#### CPU-bound vs I/O-bound Processes **IMP**
- **CPU-bound**: Long CPU bursts, infrequent I/O
  - Examples: Mathematical calculations, image processing
- **I/O-bound**: Short CPU bursts, frequent I/O
  - Examples: Text editors, web browsers

#### Preemptive vs Non-preemptive Scheduling **IMP**

**Non-preemptive**:
- Process runs until **completion or voluntary yield**
- **No interruption** by scheduler
- **Simple implementation**
- Examples: FCFS, SJF (non-preemptive)

**Preemptive**:
- Process can be **interrupted** by scheduler
- **Better response time** for interactive systems
- **More complex** implementation
- Examples: Round Robin, Priority (preemptive)

### Scheduling Criteria **IMP**

#### Performance Metrics
- **CPU Utilization**: Keep CPU busy (40-90%)
- **Throughput**: Processes completed per time unit
- **Turnaround Time**: Total time from submission to completion
- **Waiting Time**: Time spent in ready queue
- **Response Time**: Time from request to first response

#### Optimization Goals
- **Maximize**: CPU utilization, Throughput
- **Minimize**: Turnaround time, Waiting time, Response time

## Scheduling Algorithms **IMP**

### First-Come, First-Served (FCFS) **IMP**

#### Characteristics
- **Non-preemptive** algorithm
- **Simple FIFO queue** implementation
- **Fair** but not efficient

#### Example
```
Processes: P1(24ms), P2(3ms), P3(3ms)
Arrival Order: P1, P2, P3

Gantt Chart:
|  P1  |P2|P3|
0     24 27 30

Waiting Times:
P1: 0ms, P2: 24ms, P3: 27ms
Average Waiting Time: (0+24+27)/3 = 17ms
```

#### Advantages and Disadvantages
**Advantages**:
- Simple to implement
- Fair (first come, first served)
- No starvation

**Disadvantages**:
- Poor average waiting time
- Convoy effect (short processes wait for long ones)
- Not suitable for interactive systems

### Shortest Job First (SJF) **IMP**

#### Characteristics
- **Optimal** for minimizing average waiting time
- **Requires knowledge** of CPU burst times
- Can be **preemptive** (SRTF) or **non-preemptive**

#### Non-preemptive SJF Example
```
Processes: P1(6ms), P2(8ms), P3(7ms), P4(3ms)
Execution Order: P4, P1, P3, P2

Gantt Chart:
|P4|  P1  | P3  |  P2  |
0  3     9    16     24

Average Waiting Time: (3+0+9+16)/4 = 7ms
```

#### Shortest Remaining Time First (SRTF) **IMP**
- **Preemptive version** of SJF
- **Process with shortest remaining time** gets CPU
- **Better response time** than non-preemptive SJF

**Example**:
```
Processes with arrival times:
P1: Arrival=0, Burst=8
P2: Arrival=1, Burst=4  
P3: Arrival=2, Burst=9
P4: Arrival=3, Burst=5

Gantt Chart:
|P1|P2|P4| P1 | P3  |
0  1  5  10   17   26
```

### Priority Scheduling **IMP**

#### Characteristics
- **Each process** assigned priority number
- **Higher priority** process gets CPU first
- Can be **preemptive** or **non-preemptive**

#### Priority Assignment
- **Static Priority**: Fixed at process creation
- **Dynamic Priority**: Changes during execution
- **Internal Priority**: Based on system metrics
- **External Priority**: Set by user/administrator

#### Starvation Problem **IMP**
- **Low priority processes** may never execute
- **Solution**: Aging (gradually increase priority)

**Aging Example**:
```
Initial Priority: P1=3, P2=1, P3=4, P4=2
After 10 minutes: P1=4, P2=2, P3=5, P4=3
After 20 minutes: P1=5, P2=3, P3=6, P4=4
```

### Round Robin (RR) **IMP**

#### Characteristics
- **Preemptive** algorithm
- **Time quantum/slice** for each process
- **Circular queue** of ready processes
- **Good for interactive** systems

#### Time Quantum Selection **IMP**
- **Too small**: High context switching overhead
- **Too large**: Degenerates to FCFS
- **Typical values**: 10-100 milliseconds

#### Example
```
Processes: P1(24ms), P2(3ms), P3(3ms)
Time Quantum: 4ms

Gantt Chart:
|P1|P2|P3|P1|P1|P1|P1|P1|P1|
0  4  7 10 14 18 22 26 30

Turnaround Times:
P1: 30ms, P2: 7ms, P3: 10ms
Average: (30+7+10)/3 = 15.67ms
```

### Multilevel Queue Scheduling **IMP**

#### Structure
- **Multiple separate queues** for different process types
- **Fixed priority** between queues
- **Different algorithms** for each queue

**Example Queue Structure**:
```
System Processes (Priority 0) - FCFS
Interactive Processes (Priority 1) - RR (q=8ms)
Interactive Editing (Priority 2) - RR (q=16ms)
Batch Processes (Priority 3) - FCFS
Student Processes (Priority 4) - FCFS
```

#### Characteristics
- **No process movement** between queues
- **Possible starvation** of lower priority queues
- **Simple implementation**

### Multilevel Feedback Queue **IMP**

#### Characteristics
- **Processes can move** between queues
- **Aging mechanism** prevents starvation
- **Most general** scheduling algorithm
- **Adaptive** to process behavior

#### Parameters
- **Number of queues**
- **Scheduling algorithm** for each queue
- **Method to determine** when to upgrade/demote
- **Method to determine** which queue for new process

**Example Configuration**:
```
Queue 0: RR (q=8ms) - Highest Priority
Queue 1: RR (q=16ms) - Medium Priority  
Queue 2: FCFS - Lowest Priority

Rules:
- New processes enter Queue 0
- If time quantum expires, move to next lower queue
- If I/O occurs, move to Queue 0
```

## Inter-Process Communication (IPC) **IMP**

### Shared Memory **IMP**

#### Concept
- **Memory region** shared between processes
- **Fast communication** (no kernel involvement after setup)
- **Synchronization required** to avoid race conditions

#### Implementation Steps
1. **Create shared memory segment**
2. **Attach segment** to process address space
3. **Use shared memory** for communication
4. **Detach and remove** segment when done

**Example (POSIX)**:
```c
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>

// Create shared memory
int shm_fd = shm_open("/myshm", O_CREAT | O_RDWR, 0666);
ftruncate(shm_fd, SIZE);

// Map to process address space
void* ptr = mmap(0, SIZE, PROT_READ | PROT_WRITE, MAP_SHARED, shm_fd, 0);

// Use shared memory
strcpy(ptr, "Hello from shared memory!");

// Cleanup
munmap(ptr, SIZE);
shm_unlink("/myshm");
```

#### Advantages and Disadvantages
**Advantages**:
- Fast communication
- Large data transfer capability
- No message size limitations

**Disadvantages**:
- Synchronization complexity
- No built-in synchronization
- Memory management issues

### Message Passing **IMP**

#### Concept
- **Messages exchanged** between processes
- **Kernel mediates** communication
- **Automatic synchronization** provided

#### Communication Models

**Direct Communication**:
- Processes **explicitly name** each other
- **send(P, message)** and **receive(Q, message)**
- **Symmetric** or **asymmetric** naming

**Indirect Communication**:
- Messages sent to/received from **mailboxes/ports**
- **send(A, message)** and **receive(A, message)**
- **Many-to-many** communication possible

#### Synchronization **IMP**

**Synchronous (Blocking)**:
- **Sender blocks** until message received
- **Receiver blocks** until message available
- **Rendezvous** between sender and receiver

**Asynchronous (Non-blocking)**:
- **Sender continues** after sending
- **Receiver gets message** if available, else continues
- **Buffering required**

#### Buffering
- **Zero Capacity**: No buffering (synchronous)
- **Bounded Capacity**: Finite buffer size
- **Unbounded Capacity**: Infinite buffer (theoretical)

### Pipes **IMP**

#### Anonymous Pipes
- **Unidirectional** communication
- **Parent-child** relationship required
- **Temporary** existence

**Example**:
```c
#include <unistd.h>

int main() {
    int pipefd[2];
    char buffer[100];
    
    pipe(pipefd); // Create pipe
    
    if (fork() == 0) {
        // Child process - writer
        close(pipefd[0]); // Close read end
        write(pipefd[1], "Hello parent!", 13);
        close(pipefd[1]);
    } else {
        // Parent process - reader
        close(pipefd[1]); // Close write end
        read(pipefd[0], buffer, 100);
        printf("Received: %s\n", buffer);
        close(pipefd[0]);
    }
    
    return 0;
}
```

#### Named Pipes (FIFOs) **IMP**
- **Bidirectional** communication
- **Unrelated processes** can communicate
- **Persistent** in file system

**Example**:
```bash
# Create named pipe
mkfifo /tmp/mypipe

# Process 1 (writer)
echo "Hello" > /tmp/mypipe

# Process 2 (reader)
cat < /tmp/mypipe
```

## Key Interview Points **IMP**

### Context Switching **IMP**
- **Save current process state** in PCB
- **Load new process state** from PCB
- **Overhead**: Time spent switching (not doing useful work)
- **Factors affecting overhead**: Register set size, memory management

### Process vs Thread **IMP**
| Process | Thread |
|---------|--------|
| Heavy-weight | Light-weight |
| Separate address space | Shared address space |
| Expensive creation | Cheap creation |
| IPC required | Direct communication |
| Crash isolation | Shared crash risk |

### Common Interview Questions **IMP**
- Difference between process and program
- Process states and transitions
- fork() vs exec() system calls
- Zombie and orphan processes
- Scheduling algorithm comparison
- When to use shared memory vs message passing
- Context switching overhead
- Process creation steps in detail