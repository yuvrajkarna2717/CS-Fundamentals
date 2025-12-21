# Thread Management

## Thread Concepts **IMP**

### Thread Definition **IMP**

#### What is a Thread?
- **Lightweight process** within a process
- **Unit of CPU utilization** with own program counter, register set, and stack
- **Shares code, data, and files** with other threads in same process
- **Independent execution path** in a program

#### Thread Components
- **Thread ID**: Unique identifier within process
- **Program Counter**: Current instruction address
- **Register Set**: CPU register values
- **Stack**: Local variables and function calls
- **State**: Running, ready, blocked, terminated

### Thread vs Process **IMP**

| Aspect | Process | Thread |
|--------|---------|--------|
| **Creation Time** | High (1-10ms) | Low (0.1-1ms) |
| **Memory** | Separate address space | Shared address space |
| **Communication** | IPC mechanisms | Direct memory access |
| **Context Switch** | Expensive | Cheap |
| **Protection** | High isolation | Low isolation |
| **Resource Sharing** | Minimal | Extensive |

**Example**:
```
Process A (Web Browser)
├── Thread 1: User Interface
├── Thread 2: Network Communication  
├── Thread 3: JavaScript Engine
└── Thread 4: Rendering Engine

All threads share:
- Code segment
- Data segment  
- Open files
- Signal handlers
```

### Benefits of Threading **IMP**

#### Responsiveness
- **User interface remains responsive** while background tasks run
- **One thread can continue** while others are blocked

**Example**: Word processor
- Thread 1: Handle user input
- Thread 2: Auto-save document
- Thread 3: Spell checking

#### Resource Sharing
- **Threads share memory** and resources of process
- **No need for IPC** mechanisms
- **Efficient communication** between threads

#### Economy
- **Thread creation** is faster than process creation
- **Context switching** between threads is cheaper
- **Memory overhead** is lower

#### Scalability
- **Utilize multiple CPUs** effectively
- **Parallel execution** on multiprocessor systems
- **Better performance** for CPU-intensive tasks

### Thread States **IMP**

#### Basic Thread States
1. **New**: Thread created but not started
2. **Runnable**: Thread ready to run or running
3. **Blocked**: Thread waiting for resource/event
4. **Terminated**: Thread completed execution

#### State Transitions
```
New → Runnable → Blocked → Runnable → Terminated
      ↑    ↓         ↑         ↓
      └────┘         └─────────┘
```

**Transition Triggers**:
- **New → Runnable**: start() method called
- **Runnable → Blocked**: I/O request, lock acquisition
- **Blocked → Runnable**: I/O completion, lock released
- **Runnable → Terminated**: Thread completes or killed

## Types of Threads **IMP**

### User-Level Threads **IMP**

#### Characteristics
- **Managed by user-space library** (not kernel)
- **Kernel unaware** of individual threads
- **Fast creation and switching**
- **No kernel mode switching** required

#### Implementation
- **Thread library** handles scheduling
- **Cooperative scheduling** typically used
- **All threads appear as single process** to kernel

**Example Libraries**:
- POSIX Pthreads (user-level implementation)
- Java Green Threads (older JVMs)
- GNU Portable Threads

#### Advantages
- **Fast thread operations** (no system calls)
- **Portable** across different OS
- **Customizable scheduling** algorithms
- **No kernel modifications** required

#### Disadvantages
- **Blocking system call** blocks entire process
- **No true parallelism** on multiprocessor systems
- **One thread can monopolize** CPU time
- **Complex signal handling**

**Example Scenario**:
```
Process with 4 user threads:
Thread 1: CPU-bound task
Thread 2: I/O operation (blocks entire process)
Thread 3: Waiting (cannot run)
Thread 4: Waiting (cannot run)

Kernel sees: Single process blocked on I/O
```

### Kernel-Level Threads **IMP**

#### Characteristics
- **Managed directly by kernel**
- **Kernel aware** of each thread
- **True parallelism** on multiprocessor systems
- **System calls** for thread operations

#### Implementation
- **Kernel maintains** thread table
- **Kernel scheduler** handles thread scheduling
- **Each thread** has kernel data structure

#### Advantages
- **True parallelism** on multiprocessors
- **Non-blocking system calls** (other threads continue)
- **Better fault tolerance** (one thread crash doesn't affect others)
- **Kernel can schedule** threads optimally

#### Disadvantages
- **Slower thread operations** (system calls required)
- **Higher memory overhead** (kernel structures)
- **Less portable** (OS-specific)
- **Limited customization** of scheduling

**Example**:
```
Process with 4 kernel threads:
Thread 1: Running on CPU 1
Thread 2: Blocked on I/O (others continue)
Thread 3: Running on CPU 2  
Thread 4: Ready (waiting for CPU)

Kernel sees: 4 separate schedulable entities
```

### Hybrid Threading Models **IMP**

#### Many-to-One Model
- **Many user threads** mapped to **one kernel thread**
- **User-level thread management**
- **Limited parallelism**

**Characteristics**:
- Fast thread management
- No true parallelism
- Blocking system call affects all threads

#### One-to-One Model
- **Each user thread** mapped to **one kernel thread**
- **True parallelism**
- **Higher overhead**

**Examples**: Windows threads, Linux threads (NPTL)

#### Many-to-Many Model **IMP**
- **Many user threads** mapped to **smaller number of kernel threads**
- **Best of both worlds**
- **Complex implementation**

**Advantages**:
- True parallelism
- Efficient thread management
- Scalable

**Example**: Solaris threads, older Windows fiber implementation

## Thread Synchronization **IMP**

### Critical Section Problem **IMP**

#### Definition
- **Code segment** where shared resources are accessed
- **Only one thread** should execute critical section at a time
- **Race condition** occurs without proper synchronization

#### Race Condition Example
```c
// Shared variable
int counter = 0;

// Thread 1
void increment() {
    for (int i = 0; i < 1000; i++) {
        counter++;  // Critical section
    }
}

// Thread 2  
void decrement() {
    for (int i = 0; i < 1000; i++) {
        counter--;  // Critical section
    }
}

// Expected result: counter = 0
// Actual result: Unpredictable due to race condition
```

#### Requirements for Solution **IMP**
1. **Mutual Exclusion**: Only one thread in critical section
2. **Progress**: Decision on next thread cannot be postponed indefinitely
3. **Bounded Waiting**: Limit on waiting time for critical section entry

### Synchronization Tools **IMP**

### Mutex Locks **IMP**

#### Concept
- **Mutual Exclusion** lock
- **Binary semaphore** (locked/unlocked)
- **Atomic operations** for lock/unlock

#### Implementation
```c
#include <pthread.h>

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
int shared_data = 0;

void* thread_function(void* arg) {
    pthread_mutex_lock(&mutex);    // Acquire lock
    
    // Critical section
    shared_data++;
    printf("Shared data: %d\n", shared_data);
    
    pthread_mutex_unlock(&mutex);  // Release lock
    
    return NULL;
}
```

#### Types of Mutexes
- **Normal Mutex**: Basic mutual exclusion
- **Recursive Mutex**: Same thread can lock multiple times
- **Error-Checking Mutex**: Detects deadlock conditions

### Semaphores **IMP**

#### Concept
- **Integer variable** with atomic operations
- **wait(S)** and **signal(S)** operations
- **Counting semaphore** (value ≥ 0) or **Binary semaphore** (0 or 1)

#### Operations
```c
wait(S) {
    while (S <= 0)
        ; // Busy wait
    S--;
}

signal(S) {
    S++;
}
```

#### Binary Semaphore Example
```c
#include <semaphore.h>

sem_t binary_sem;
int shared_resource = 0;

void* producer(void* arg) {
    sem_wait(&binary_sem);  // P operation
    
    // Critical section
    shared_resource++;
    printf("Produced: %d\n", shared_resource);
    
    sem_post(&binary_sem);  // V operation
    return NULL;
}
```

#### Counting Semaphore Example
```c
// Resource pool with 3 instances
sem_t resource_pool;
sem_init(&resource_pool, 0, 3);  // Initialize with count 3

void* worker(void* arg) {
    sem_wait(&resource_pool);  // Acquire resource
    
    // Use resource
    printf("Using resource...\n");
    sleep(2);
    
    sem_post(&resource_pool);  // Release resource
    return NULL;
}
```

### Condition Variables **IMP**

#### Concept
- **Wait for specific condition** to become true
- **Always used with mutex**
- **Avoid busy waiting**

#### Operations
- **wait()**: Release mutex and wait for signal
- **signal()**: Wake up one waiting thread
- **broadcast()**: Wake up all waiting threads

#### Example: Producer-Consumer
```c
#include <pthread.h>

pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t not_empty = PTHREAD_COND_INITIALIZER;
pthread_cond_t not_full = PTHREAD_COND_INITIALIZER;

int buffer[10];
int count = 0;

void* producer(void* arg) {
    while (1) {
        pthread_mutex_lock(&mutex);
        
        while (count == 10) {  // Buffer full
            pthread_cond_wait(&not_full, &mutex);
        }
        
        // Produce item
        buffer[count++] = rand();
        printf("Produced item, count: %d\n", count);
        
        pthread_cond_signal(&not_empty);
        pthread_mutex_unlock(&mutex);
    }
}

void* consumer(void* arg) {
    while (1) {
        pthread_mutex_lock(&mutex);
        
        while (count == 0) {  // Buffer empty
            pthread_cond_wait(&not_empty, &mutex);
        }
        
        // Consume item
        int item = buffer[--count];
        printf("Consumed item: %d, count: %d\n", item, count);
        
        pthread_cond_signal(&not_full);
        pthread_mutex_unlock(&mutex);
    }
}
```

### Read-Write Locks **IMP**

#### Concept
- **Multiple readers** can access simultaneously
- **Only one writer** can access at a time
- **No readers when writer** is active

#### Implementation
```c
#include <pthread.h>

pthread_rwlock_t rwlock = PTHREAD_RWLOCK_INITIALIZER;
int shared_data = 0;

void* reader(void* arg) {
    pthread_rwlock_rdlock(&rwlock);  // Read lock
    
    printf("Reader %ld: data = %d\n", (long)arg, shared_data);
    sleep(1);  // Simulate reading
    
    pthread_rwlock_unlock(&rwlock);
    return NULL;
}

void* writer(void* arg) {
    pthread_rwlock_wrlock(&rwlock);  // Write lock
    
    shared_data++;
    printf("Writer %ld: updated data to %d\n", (long)arg, shared_data);
    sleep(2);  // Simulate writing
    
    pthread_rwlock_unlock(&rwlock);
    return NULL;
}
```

## Classical Synchronization Problems **IMP**

### Producer-Consumer Problem **IMP**

#### Problem Description
- **Producer** creates items and puts in buffer
- **Consumer** removes items from buffer
- **Buffer has limited capacity**
- **Synchronization required** to prevent race conditions

#### Solution Components
- **Mutex**: Protect buffer access
- **Empty semaphore**: Count empty slots
- **Full semaphore**: Count filled slots

#### Complete Solution
```c
#include <pthread.h>
#include <semaphore.h>

#define BUFFER_SIZE 10

int buffer[BUFFER_SIZE];
int in = 0, out = 0;

pthread_mutex_t mutex;
sem_t empty, full;

void* producer(void* arg) {
    int item;
    while (1) {
        item = produce_item();  // Produce item
        
        sem_wait(&empty);       // Wait for empty slot
        pthread_mutex_lock(&mutex);
        
        buffer[in] = item;      // Add item to buffer
        in = (in + 1) % BUFFER_SIZE;
        
        pthread_mutex_unlock(&mutex);
        sem_post(&full);        // Signal item available
    }
}

void* consumer(void* arg) {
    int item;
    while (1) {
        sem_wait(&full);        // Wait for item
        pthread_mutex_lock(&mutex);
        
        item = buffer[out];     // Remove item from buffer
        out = (out + 1) % BUFFER_SIZE;
        
        pthread_mutex_unlock(&mutex);
        sem_post(&empty);       // Signal empty slot
        
        consume_item(item);     // Consume item
    }
}
```

### Readers-Writers Problem **IMP**

#### Problem Description
- **Multiple readers** can read simultaneously
- **Only one writer** can write at a time
- **No reading while writing**
- **Priority policies**: Reader priority vs Writer priority

#### First Readers-Writers Problem (Reader Priority)
```c
#include <pthread.h>
#include <semaphore.h>

int read_count = 0;
pthread_mutex_t read_count_mutex;
sem_t write_sem;

void* reader(void* arg) {
    while (1) {
        pthread_mutex_lock(&read_count_mutex);
        read_count++;
        if (read_count == 1) {
            sem_wait(&write_sem);  // First reader blocks writers
        }
        pthread_mutex_unlock(&read_count_mutex);
        
        // Reading
        printf("Reader %ld is reading\n", (long)arg);
        sleep(1);
        
        pthread_mutex_lock(&read_count_mutex);
        read_count--;
        if (read_count == 0) {
            sem_post(&write_sem);  // Last reader unblocks writers
        }
        pthread_mutex_unlock(&read_count_mutex);
        
        sleep(1);  // Think
    }
}

void* writer(void* arg) {
    while (1) {
        sem_wait(&write_sem);   // Exclusive access
        
        // Writing
        printf("Writer %ld is writing\n", (long)arg);
        sleep(2);
        
        sem_post(&write_sem);   // Release access
        sleep(1);  // Think
    }
}
```

### Dining Philosophers Problem **IMP**

#### Problem Description
- **5 philosophers** sit around circular table
- **5 chopsticks** (one between each pair)
- **Need 2 chopsticks** to eat
- **Potential deadlock** if all pick up left chopstick

#### Solution 1: Asymmetric Solution
```c
#include <pthread.h>
#include <semaphore.h>

#define N 5
sem_t chopsticks[N];

void* philosopher(void* arg) {
    int id = (int)(long)arg;
    int left = id;
    int right = (id + 1) % N;
    
    while (1) {
        // Think
        printf("Philosopher %d is thinking\n", id);
        sleep(rand() % 3);
        
        // Pick up chopsticks (avoid deadlock)
        if (id % 2 == 0) {  // Even philosophers: left first
            sem_wait(&chopsticks[left]);
            sem_wait(&chopsticks[right]);
        } else {            // Odd philosophers: right first
            sem_wait(&chopsticks[right]);
            sem_wait(&chopsticks[left]);
        }
        
        // Eat
        printf("Philosopher %d is eating\n", id);
        sleep(rand() % 3);
        
        // Put down chopsticks
        sem_post(&chopsticks[left]);
        sem_post(&chopsticks[right]);
    }
}
```

#### Solution 2: Monitor Solution
```c
#define N 5
#define LEFT (i + N - 1) % N
#define RIGHT (i + 1) % N
#define THINKING 0
#define HUNGRY 1
#define EATING 2

int state[N];
pthread_mutex_t mutex;
pthread_cond_t self[N];

void test(int i) {
    if (state[i] == HUNGRY && 
        state[LEFT] != EATING && 
        state[RIGHT] != EATING) {
        state[i] = EATING;
        pthread_cond_signal(&self[i]);
    }
}

void pickup(int i) {
    pthread_mutex_lock(&mutex);
    state[i] = HUNGRY;
    test(i);
    while (state[i] != EATING) {
        pthread_cond_wait(&self[i], &mutex);
    }
    pthread_mutex_unlock(&mutex);
}

void putdown(int i) {
    pthread_mutex_lock(&mutex);
    state[i] = THINKING;
    test(LEFT);   // Check left neighbor
    test(RIGHT);  // Check right neighbor
    pthread_mutex_unlock(&mutex);
}
```

## Key Interview Points **IMP**

### Thread Safety **IMP**
- **Function is thread-safe** if multiple threads can call it simultaneously
- **Reentrant functions** are inherently thread-safe
- **Static variables** make functions non-thread-safe
- **Use synchronization** or thread-local storage

### Deadlock in Threading **IMP**
- **Circular waiting** for resources
- **Prevention**: Resource ordering, timeouts
- **Detection**: Wait-for graphs
- **Avoidance**: Banker's algorithm

### Performance Considerations **IMP**
- **Context switching overhead**
- **Synchronization overhead**
- **Cache coherence** in multiprocessor systems
- **False sharing** of cache lines

### Common Interview Questions **IMP**
- Difference between process and thread
- User-level vs kernel-level threads
- Thread synchronization mechanisms
- Producer-consumer problem solution
- Dining philosophers problem
- Deadlock prevention in threading
- When to use threads vs processes
- Thread pool benefits and implementation