# Introduction to Operating Systems

## OS Fundamentals

### What is an Operating System? **IMP**

#### Definition and Purpose
- **Software layer** between hardware and application programs
- **Resource manager** that allocates CPU, memory, I/O devices efficiently
- **Extended machine** that provides convenient interface to hardware
- **Control program** that manages execution of user programs

#### Key Characteristics **IMP**
- **Convenience**: Makes computer easier to use
- **Efficiency**: Allows efficient use of computer system
- **Ability to evolve**: Permits development, testing, and introduction of new system functions

### Functions of Operating System **IMP**

#### Process Management
- **Process creation and termination**
- **Process scheduling** and CPU allocation
- **Process synchronization** and communication
- **Deadlock handling**

**Example**: When you open multiple applications:
```
Chrome Browser (Process ID: 1234)
Word Document (Process ID: 1235)
Music Player (Process ID: 1236)
```
OS manages which process gets CPU time and for how long.

#### Memory Management **IMP**
- **Memory allocation** and deallocation
- **Virtual memory** management
- **Memory protection** between processes
- **Memory optimization** techniques

**Example**: 
- Physical RAM: 8GB
- Process A needs 2GB
- Process B needs 3GB
- Process C needs 4GB
- OS uses virtual memory to handle 9GB demand with 8GB RAM

#### File System Management
- **File creation, deletion, and modification**
- **Directory structure** maintenance
- **File access control** and permissions
- **Backup and recovery**

#### I/O Management
- **Device driver** management
- **I/O scheduling** and buffering
- **Device allocation** and deallocation
- **Error handling**

#### Security and Protection **IMP**
- **User authentication**
- **Access control** to resources
- **Data encryption**
- **Virus protection**

### Types of Operating Systems **IMP**

#### Batch Operating Systems
- **Jobs processed in batches** without user interaction
- **High throughput** but poor response time
- **No direct user-computer interaction**

**Characteristics**:
- Jobs with similar requirements batched together
- Automatic job sequencing
- Minimal setup time between jobs

**Example**: Early IBM mainframes processing payroll jobs

#### Time-Sharing Systems **IMP**
- **Multiple users** share computer simultaneously
- **Interactive computing** with quick response
- **CPU time divided** among users

**Key Features**:
- Round-robin scheduling
- Virtual memory support
- Multi-programming capability

**Example**: UNIX systems supporting multiple terminal users

#### Real-Time Systems **IMP**
- **Guaranteed response time** for critical tasks
- **Deterministic behavior** required
- **Hard vs Soft real-time** systems

**Hard Real-Time**:
- Missing deadline = system failure
- Example: Aircraft control systems, medical devices

**Soft Real-Time**:
- Missing deadline = degraded performance
- Example: Video streaming, online gaming

#### Distributed Systems
- **Multiple computers** connected via network
- **Resource sharing** across network
- **Fault tolerance** and scalability

**Characteristics**:
- Transparency to users
- Scalability
- Fault tolerance
- Concurrency

#### Mobile Operating Systems
- **Optimized for mobile devices**
- **Touch interface** support
- **Power management** critical
- **App ecosystem** integration

**Examples**: Android, iOS, Windows Mobile

## OS Structure **IMP**

### Monolithic Systems
- **All OS services** in single large kernel
- **Direct function calls** between components
- **High performance** but difficult to maintain

**Advantages**:
- Fast communication between components
- Efficient system calls
- Simple design

**Disadvantages**:
- Large kernel size
- Difficult to debug and maintain
- One bug can crash entire system

**Example**: Traditional UNIX, Linux kernel

### Layered Systems
- **OS organized in layers**
- **Each layer uses services** of layer below
- **Well-defined interfaces** between layers

**Layer Structure Example**:
```
Layer 5: User Programs
Layer 4: I/O Management
Layer 3: Operator-Console Communication
Layer 2: Memory Management
Layer 1: CPU Scheduling
Layer 0: Hardware
```

**Advantages**:
- Modularity and maintainability
- Easy debugging (layer by layer)
- Clear separation of concerns

**Disadvantages**:
- Performance overhead
- Difficulty in defining layers
- Less efficient than monolithic

### Microkernels **IMP**
- **Minimal kernel** with basic services only
- **Most services** run as user-space processes
- **Message passing** for communication

**Kernel Services** (minimal):
- Basic process management
- Memory management
- Inter-process communication

**User-Space Services**:
- File systems
- Device drivers
- Network protocols

**Advantages**:
- Better fault isolation
- Easier to extend and maintain
- Better security
- Portability

**Disadvantages**:
- Performance overhead (message passing)
- Complex design
- More system calls

**Example**: Mach, QNX, Windows NT (partially)

### Client-Server Model
- **Clients request services**
- **Servers provide services**
- **Communication via messages**
- **Can be distributed** across network

**Components**:
- Client processes (user applications)
- Server processes (file server, print server)
- Communication mechanism (RPC, sockets)

### Virtual Machines **IMP**
- **Abstraction layer** above hardware
- **Multiple OS instances** on single hardware
- **Complete isolation** between VMs

**Types**:

#### Type 1 Hypervisor (Bare Metal)
- Runs directly on hardware
- Examples: VMware ESXi, Xen, Hyper-V

#### Type 2 Hypervisor (Hosted)
- Runs on host operating system
- Examples: VMware Workstation, VirtualBox

**Advantages**:
- Complete isolation
- Multiple OS support
- Easy backup and migration
- Testing and development

**Disadvantages**:
- Performance overhead
- Resource consumption
- Complexity

## Key Concepts for Interviews **IMP**

### System Calls **IMP**
- **Interface** between user programs and OS
- **Mechanism** to request OS services
- **Mode switching** from user to kernel mode

**Types of System Calls**:
1. **Process Control**: fork(), exec(), exit(), wait()
2. **File Management**: open(), read(), write(), close()
3. **Device Management**: ioctl(), read(), write()
4. **Information Maintenance**: getpid(), alarm(), sleep()
5. **Communications**: pipe(), shmget(), mmap()

### Kernel vs User Mode **IMP**
- **Kernel Mode**: Full access to hardware and system resources
- **User Mode**: Restricted access, cannot execute privileged instructions

**Mode Switching Triggers**:
- System calls
- Interrupts
- Exceptions/Traps

### Boot Process **IMP**
1. **Power-On Self Test (POST)**
2. **BIOS/UEFI** initialization
3. **Bootloader** execution (GRUB, LILO)
4. **Kernel loading** and initialization
5. **Init process** startup
6. **System services** startup

### Performance Metrics **IMP**
- **Throughput**: Jobs completed per unit time
- **Response Time**: Time from request to first response
- **Turnaround Time**: Time from submission to completion
- **CPU Utilization**: Percentage of time CPU is busy
- **Waiting Time**: Time process waits in ready queue

### Common Interview Questions **IMP**
- What is an operating system and its main functions?
- Difference between kernel and user mode
- Types of operating systems with examples
- Monolithic vs Microkernel architecture
- What happens during system boot?
- Role of device drivers in OS
- Virtual machine concept and benefits
- System call mechanism and types