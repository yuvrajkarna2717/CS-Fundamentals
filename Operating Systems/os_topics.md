# Operating Systems (OS) - Complete Topics

## 1. Introduction to Operating Systems

### 1.1 OS Fundamentals
- **What is an Operating System?**
  - Definition and purpose
  - OS as resource manager
  - OS as extended machine
- **Functions of Operating System**
  - Process management
  - Memory management
  - File system management
  - I/O management
  - Security and protection
- **Types of Operating Systems**
  - Batch operating systems
  - Time-sharing systems
  - Real-time systems
  - Distributed systems
  - Mobile operating systems

### 1.2 OS Structure
- **Monolithic Systems**
- **Layered Systems**
- **Microkernels**
- **Client-Server Model**
- **Virtual Machines**

## 2. Process Management

### 2.1 Process Concepts
- **Process Definition**
  - Process vs program
  - Process states
  - Process control block (PCB)
- **Process Creation and Termination**
  - Fork() system call
  - Exec() family
  - Process hierarchy
  - Zombie and orphan processes

### 2.2 Process Scheduling
- **Scheduling Concepts**
  - CPU burst and I/O burst
  - Preemptive vs non-preemptive
  - Scheduling criteria
- **Scheduling Algorithms**
  - First-Come, First-Served (FCFS)
  - Shortest Job First (SJF)
  - Priority scheduling
  - Round Robin (RR)
  - Multilevel queue scheduling
  - Multilevel feedback queue

### 2.3 Inter-Process Communication (IPC)
- **Shared Memory**
  - Implementation
  - Advantages and disadvantages
- **Message Passing**
  - Direct vs indirect communication
  - Synchronous vs asynchronous
  - Pipes and named pipes
- **Synchronization Primitives**
  - Semaphores
  - Monitors
  - Message queues

## 3. Thread Management

### 3.1 Thread Concepts
- **Thread Definition**
  - Thread vs process
  - Benefits of threading
  - Thread states
- **Types of Threads**
  - User-level threads
  - Kernel-level threads
  - Hybrid threading models

### 3.2 Thread Synchronization
- **Critical Section Problem**
  - Race conditions
  - Mutual exclusion
- **Synchronization Tools**
  - Mutex locks
  - Semaphores
  - Condition variables
  - Read-write locks

### 3.3 Classical Synchronization Problems
- **Producer-Consumer Problem**
- **Readers-Writers Problem**
- **Dining Philosophers Problem**
- **Sleeping Barber Problem**

## 4. Memory Management

### 4.1 Memory Hierarchy
- **Storage Structure**
  - Registers
  - Cache memory
  - Main memory
  - Secondary storage
- **Memory Management Requirements**
  - Relocation
  - Protection
  - Sharing
  - Logical organization

### 4.2 Memory Allocation Strategies
- **Contiguous Memory Allocation**
  - Fixed partitioning
  - Dynamic partitioning
  - Buddy system
- **Non-contiguous Memory Allocation**
  - Paging
  - Segmentation
  - Segmented paging

### 4.3 Virtual Memory
- **Virtual Memory Concepts**
  - Demand paging
  - Page replacement algorithms
  - Thrashing
- **Page Replacement Algorithms**
  - FIFO (First-In, First-Out)
  - LRU (Least Recently Used)
  - Optimal algorithm
  - Clock algorithm
- **Memory Mapping**
  - Memory-mapped files
  - Shared memory mapping

## 5. File Systems

### 5.1 File System Interface
- **File Concepts**
  - File attributes
  - File operations
  - File types
  - File structure
- **Directory Structure**
  - Single-level directory
  - Two-level directory
  - Tree-structured directory
  - Acyclic graph directory

### 5.2 File System Implementation
- **File Allocation Methods**
  - Contiguous allocation
  - Linked allocation
  - Indexed allocation
- **Free Space Management**
  - Bit vector
  - Linked list
  - Grouping
  - Counting
- **Directory Implementation**
  - Linear list
  - Hash table
  - B-tree

### 5.3 File System Performance and Reliability
- **Disk Scheduling Algorithms**
  - FCFS
  - SSTF (Shortest Seek Time First)
  - SCAN
  - C-SCAN
  - LOOK and C-LOOK
- **File System Consistency**
  - Journaling
  - Backup and recovery
  - RAID systems

## 6. I/O Systems

### 6.1 I/O Hardware
- **I/O Devices**
  - Block devices
  - Character devices
  - Network devices
- **I/O Controllers**
  - Device controllers
  - Memory-mapped I/O
  - Direct Memory Access (DMA)

### 6.2 I/O Software
- **I/O Software Layers**
  - Interrupt handlers
  - Device drivers
  - Device-independent I/O software
  - User-space I/O software
- **I/O Scheduling**
  - I/O queuing
  - Disk arm scheduling

## 7. Deadlocks

### 7.1 Deadlock Concepts
- **Deadlock Definition**
- **Necessary Conditions**
  - Mutual exclusion
  - Hold and wait
  - No preemption
  - Circular wait
- **Resource Allocation Graph**

### 7.2 Deadlock Handling
- **Deadlock Prevention**
- **Deadlock Avoidance**
  - Banker's algorithm
  - Safe state
- **Deadlock Detection and Recovery**
  - Detection algorithms
  - Recovery methods

## 8. Security and Protection

### 8.1 Security Threats
- **Types of Security Violations**
- **Security Measures**
- **Authentication Methods**

### 8.2 Protection Mechanisms
- **Access Control**
  - Access matrix
  - Access control lists
  - Capability lists
- **Security Models**
  - Bell-LaPadula model
  - Biba model

## 9. Interview-Specific Topics
- **System Calls and their types**
- **Context Switching overhead**
- **Kernel vs User mode**
- **Interrupt handling mechanism**
- **Memory fragmentation (Internal vs External)**
- **Swapping vs Paging**
- **File system journaling**
- **Boot process and bootloader**
- **Device driver architecture**
- **Real-time scheduling algorithms**
- **Multiprocessor scheduling**
- **Cache coherence protocols**