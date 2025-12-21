# Deadlocks

## Deadlock Concepts **IMP**

### Deadlock Definition **IMP**

#### What is Deadlock?
- **Set of processes** blocked indefinitely
- **Each process** waiting for resource held by another process in the set
- **Circular dependency** of resource requests
- **System unable to proceed**

#### Real-World Analogy
**Traffic Intersection Deadlock**:
```
    ↑ Car C
    |
Car D ← + → Car B
    |
    ↓ Car A

Each car waiting for the car in front to move
No car can move → Deadlock!
```

#### System Resource Deadlock Example
```
Process P1: Holds Resource A, Requests Resource B
Process P2: Holds Resource B, Requests Resource A

P1 → A → P1 (holds)
P1 → B → P2 (requests, blocked)
P2 → B → P2 (holds)  
P2 → A → P1 (requests, blocked)

Circular wait: P1 → P2 → P1
```

### Necessary Conditions for Deadlock **IMP**

#### Four Coffman Conditions **IMP**
**All four must be present simultaneously for deadlock to occur**

#### 1. Mutual Exclusion **IMP**
- **At least one resource** must be non-shareable
- **Only one process** can use resource at a time
- **If another process requests** the resource, it must wait

**Example**:
```c
// Printer resource - only one process can use at a time
struct printer {
    int in_use;
    int owner_pid;
};

int acquire_printer(struct printer* p, int pid) {
    if (p->in_use) {
        return -1;  // Must wait - mutual exclusion
    }
    p->in_use = 1;
    p->owner_pid = pid;
    return 0;
}
```

#### 2. Hold and Wait **IMP**
- **Process holds** at least one resource
- **While waiting** for additional resources
- **Resources held** while waiting for others

**Example**:
```c
// Process holds file1, requests file2
int fd1 = open("file1.txt", O_RDWR);  // Acquired and held
// ... process continues to hold fd1 ...
int fd2 = open("file2.txt", O_RDWR);  // Requests while holding fd1
```

#### 3. No Preemption **IMP**
- **Resources cannot be forcibly removed** from processes
- **Process must voluntarily release** resources
- **Only process holding resource** can release it

**Example**:
```c
// Once process acquires mutex, OS cannot forcibly take it away
pthread_mutex_lock(&mutex);
// Process holds mutex - OS cannot preempt it
// Only process can release it
pthread_mutex_unlock(&mutex);
```

#### 4. Circular Wait **IMP**
- **Chain of processes** exists
- **Each process** waits for resource held by next process
- **Last process** waits for resource held by first process

**Example**:
```
P1 holds R1, waits for R2
P2 holds R2, waits for R3  
P3 holds R3, waits for R1

Circular chain: P1 → P2 → P3 → P1
```

### Resource Allocation Graph **IMP**

#### Graph Components
- **Processes**: Represented by circles
- **Resources**: Represented by rectangles
- **Request Edge**: Process → Resource (dashed arrow)
- **Assignment Edge**: Resource → Process (solid arrow)

#### Graph Notation
```
Process Pi: ○ Pi
Resource Rj: □ Rj (with dots representing instances)
Request: Pi → Rj (dashed)
Assignment: Rj → Pi (solid)
```

#### Example Resource Allocation Graph
```
    P1 ○ ←------ □ R1 (2 instances)
     |           ↑
     |           |
     ↓           |
    □ R2 ------→ ○ P2
   (1 instance)   |
                  |
                  ↓
                 □ R3 (1 instance)
```

**Interpretation**:
- P1 holds 1 instance of R1, requests R2
- P2 holds R2 and R3, requests R1
- Circular wait exists: P1 → R2 → P2 → R1 → P1

#### Deadlock Detection in Graphs **IMP**

**If graph contains cycle**:
- **Single instance per resource type**: Deadlock exists
- **Multiple instances per resource type**: Deadlock may exist

**Cycle Detection Algorithm**:
```c
bool has_cycle(struct graph* g) {
    int visited[MAX_NODES] = {0};
    int rec_stack[MAX_NODES] = {0};
    
    for (int i = 0; i < g->num_nodes; i++) {
        if (!visited[i]) {
            if (dfs_cycle_check(g, i, visited, rec_stack)) {
                return true;
            }
        }
    }
    return false;
}

bool dfs_cycle_check(struct graph* g, int node, int visited[], int rec_stack[]) {
    visited[node] = 1;
    rec_stack[node] = 1;
    
    for (int i = 0; i < g->adj_list[node].size; i++) {
        int neighbor = g->adj_list[node].edges[i];
        
        if (!visited[neighbor]) {
            if (dfs_cycle_check(g, neighbor, visited, rec_stack)) {
                return true;
            }
        } else if (rec_stack[neighbor]) {
            return true;  // Back edge found - cycle exists
        }
    }
    
    rec_stack[node] = 0;
    return false;
}
```

## Deadlock Handling Strategies **IMP**

### 1. Deadlock Prevention **IMP**

#### Prevent Mutual Exclusion
- **Make resources shareable** when possible
- **Not always feasible** (e.g., printers, write access to files)
- **Read-only files** can be shared

**Example**:
```c
// Instead of exclusive access to read-only file
int fd = open("config.txt", O_RDONLY);  // Multiple processes can read

// Use shared memory for read-only data
void* shared_data = mmap(NULL, size, PROT_READ, MAP_SHARED, fd, 0);
```

#### Prevent Hold and Wait **IMP**

**Protocol 1**: **Request all resources** at beginning
```c
// Request all resources at once
int acquire_all_resources(int resources[], int count) {
    // Try to acquire all resources atomically
    for (int i = 0; i < count; i++) {
        if (!try_acquire(resources[i])) {
            // Release all previously acquired resources
            for (int j = 0; j < i; j++) {
                release(resources[j]);
            }
            return -1;  // Failed to acquire all
        }
    }
    return 0;  // Successfully acquired all
}
```

**Protocol 2**: **Release all resources** before requesting new ones
```c
void request_additional_resource(int new_resource) {
    // Release all currently held resources
    release_all_held_resources();
    
    // Request all resources (old + new) together
    int all_resources[] = {old_resources..., new_resource};
    acquire_all_resources(all_resources, count + 1);
}
```

**Disadvantages**:
- Low resource utilization
- Starvation possible
- May not know all resources needed in advance

#### Prevent No Preemption **IMP**

**Protocol**: **Preempt resources** when request cannot be satisfied
```c
int request_resource_with_preemption(int pid, int resource) {
    if (is_available(resource)) {
        allocate(resource, pid);
        return 0;
    }
    
    // Resource not available - check if we can preempt
    int holder = get_resource_holder(resource);
    
    if (can_preempt(holder)) {
        // Preempt resource from holder
        preempt_resource(resource, holder);
        allocate(resource, pid);
        
        // Add preempted resource to holder's waiting list
        add_to_waiting_list(holder, resource);
        return 0;
    }
    
    return -1;  // Cannot preempt
}
```

**Applicable to**: CPU, memory (can be saved/restored)
**Not applicable to**: Printers, mutex locks

#### Prevent Circular Wait **IMP**

**Protocol**: **Order resources** and request in ascending order
```c
// Define global resource ordering
enum resource_order {
    RESOURCE_MEMORY = 1,
    RESOURCE_DISK = 2,
    RESOURCE_PRINTER = 3,
    RESOURCE_NETWORK = 4
};

int request_resource_ordered(int pid, int resource) {
    int last_acquired = get_highest_resource(pid);
    
    if (resource <= last_acquired) {
        return -1;  // Violates ordering - request denied
    }
    
    return acquire_resource(pid, resource);
}
```

**Example**:
```c
// Correct ordering
acquire_resource(pid, RESOURCE_MEMORY);    // Order 1
acquire_resource(pid, RESOURCE_DISK);      // Order 2
acquire_resource(pid, RESOURCE_PRINTER);   // Order 3

// Incorrect ordering (prevented)
acquire_resource(pid, RESOURCE_PRINTER);   // Order 3
acquire_resource(pid, RESOURCE_DISK);      // Order 2 - DENIED!
```

### 2. Deadlock Avoidance **IMP**

#### Safe State Concept **IMP**
- **System is in safe state** if there exists safe sequence
- **Safe sequence**: Order of process execution that avoids deadlock
- **Unsafe state**: May lead to deadlock (but not necessarily)

**Safe State Example**:
```
Available resources: 3 units
Process P1: Has 1, Max 3, Need 2
Process P2: Has 1, Max 2, Need 1  
Process P3: Has 1, Max 2, Need 1

Safe sequence: P2 → P3 → P1
1. P2 completes (needs 1, available 3) → releases 2, available = 4
2. P3 completes (needs 1, available 4) → releases 2, available = 5  
3. P1 completes (needs 2, available 5) → releases 3, available = 6
```

#### Banker's Algorithm **IMP**

**Data Structures**:
- **Available[m]**: Available instances of each resource type
- **Max[n][m]**: Maximum demand of each process
- **Allocation[n][m]**: Currently allocated resources
- **Need[n][m]**: Remaining resource need (Max - Allocation)

**Safety Algorithm**:
```c
bool is_safe_state(int available[], int allocation[][MAX_RESOURCES], 
                   int max[][MAX_RESOURCES], int n, int m) {
    int work[MAX_RESOURCES];
    bool finish[MAX_PROCESSES] = {false};
    
    // Initialize work = available
    for (int i = 0; i < m; i++) {
        work[i] = available[i];
    }
    
    // Find safe sequence
    int count = 0;
    while (count < n) {
        bool found = false;
        
        for (int i = 0; i < n; i++) {
            if (!finish[i]) {
                // Check if process i can complete
                bool can_complete = true;
                for (int j = 0; j < m; j++) {
                    int need = max[i][j] - allocation[i][j];
                    if (need > work[j]) {
                        can_complete = false;
                        break;
                    }
                }
                
                if (can_complete) {
                    // Process i can complete
                    for (int j = 0; j < m; j++) {
                        work[j] += allocation[i][j];
                    }
                    finish[i] = true;
                    found = true;
                    count++;
                    break;
                }
            }
        }
        
        if (!found) {
            return false;  // No safe sequence found
        }
    }
    
    return true;  // Safe sequence exists
}
```

**Resource Request Algorithm**:
```c
bool grant_request(int process, int request[], int available[], 
                   int allocation[][MAX_RESOURCES], int max[][MAX_RESOURCES],
                   int n, int m) {
    // Check if request <= need
    for (int i = 0; i < m; i++) {
        int need = max[process][i] - allocation[process][i];
        if (request[i] > need) {
            return false;  // Request exceeds maximum claim
        }
    }
    
    // Check if request <= available
    for (int i = 0; i < m; i++) {
        if (request[i] > available[i]) {
            return false;  // Not enough resources available
        }
    }
    
    // Simulate allocation
    for (int i = 0; i < m; i++) {
        available[i] -= request[i];
        allocation[process][i] += request[i];
    }
    
    // Check if resulting state is safe
    if (is_safe_state(available, allocation, max, n, m)) {
        return true;  // Grant request
    } else {
        // Rollback allocation
        for (int i = 0; i < m; i++) {
            available[i] += request[i];
            allocation[process][i] -= request[i];
        }
        return false;  // Deny request
    }
}
```

**Banker's Algorithm Example**:
```
Processes: P0, P1, P2, P3, P4
Resources: A(10), B(5), C(7)

        Allocation    Max      Need
        A  B  C      A B C    A B C
P0      0  1  0      7 5 3    7 4 3
P1      2  0  0      3 2 2    1 2 2
P2      3  0  2      9 0 2    6 0 0
P3      2  1  1      2 2 2    0 1 1
P4      0  0  2      4 3 3    4 3 1

Available: A=3, B=3, C=2

Safe sequence check:
1. P1 can complete (need 1,2,2 ≤ available 3,3,2)
2. After P1: Available = 3+2, 3+0, 2+0 = 5,3,2
3. P3 can complete (need 0,1,1 ≤ available 5,3,2)
4. After P3: Available = 5+2, 3+1, 2+1 = 7,4,3
5. P4 can complete (need 4,3,1 ≤ available 7,4,3)
6. After P4: Available = 7+0, 4+0, 3+2 = 7,4,5
7. P2 can complete (need 6,0,0 ≤ available 7,4,5)
8. After P2: Available = 7+3, 4+0, 5+2 = 10,4,7
9. P0 can complete (need 7,4,3 ≤ available 10,4,7)

Safe sequence: P1 → P3 → P4 → P2 → P0
```

### 3. Deadlock Detection and Recovery **IMP**

#### Detection Algorithm **IMP**

**Single Instance per Resource Type**:
- **Use wait-for graph**
- **Cycle detection** algorithm
- **O(V²) complexity**

**Multiple Instances per Resource Type**:
- **Similar to Banker's algorithm**
- **Check if system can satisfy** all processes

```c
bool detect_deadlock(int available[], int allocation[][MAX_RESOURCES],
                     int request[][MAX_RESOURCES], int n, int m) {
    int work[MAX_RESOURCES];
    bool finish[MAX_PROCESSES];
    
    // Initialize
    for (int i = 0; i < m; i++) {
        work[i] = available[i];
    }
    
    for (int i = 0; i < n; i++) {
        finish[i] = (allocation[i][0] == 0);  // No resources allocated
    }
    
    // Find processes that can complete
    bool changed = true;
    while (changed) {
        changed = false;
        
        for (int i = 0; i < n; i++) {
            if (!finish[i]) {
                // Check if process i can complete
                bool can_complete = true;
                for (int j = 0; j < m; j++) {
                    if (request[i][j] > work[j]) {
                        can_complete = false;
                        break;
                    }
                }
                
                if (can_complete) {
                    // Process i can complete
                    for (int j = 0; j < m; j++) {
                        work[j] += allocation[i][j];
                    }
                    finish[i] = true;
                    changed = true;
                }
            }
        }
    }
    
    // Check if any process cannot complete
    for (int i = 0; i < n; i++) {
        if (!finish[i]) {
            return true;  // Deadlock detected
        }
    }
    
    return false;  // No deadlock
}
```

#### Recovery Methods **IMP**

**Process Termination**:

*Abort All Deadlocked Processes*:
- **Simple** but **expensive**
- **All work lost**

```c
void abort_all_deadlocked() {
    for (int i = 0; i < n; i++) {
        if (is_deadlocked(i)) {
            terminate_process(i);
            release_all_resources(i);
        }
    }
}
```

*Abort One Process at a Time*:
- **Less expensive**
- **Check for deadlock** after each termination
- **Choose victim** based on criteria

```c
int select_victim() {
    int victim = -1;
    int min_cost = INT_MAX;
    
    for (int i = 0; i < n; i++) {
        if (is_deadlocked(i)) {
            int cost = calculate_termination_cost(i);
            if (cost < min_cost) {
                min_cost = cost;
                victim = i;
            }
        }
    }
    
    return victim;
}

void abort_one_process() {
    int victim = select_victim();
    if (victim != -1) {
        terminate_process(victim);
        release_all_resources(victim);
    }
}
```

**Resource Preemption**:

*Select Victim*:
- **Minimize cost** of preemption
- **Consider**: Priority, computation time, resources held

*Rollback*:
- **Return process** to safe state
- **Restart** from checkpoint

*Starvation*:
- **Same process** may be selected repeatedly
- **Include rollback count** in cost function

```c
struct process_info {
    int pid;
    int priority;
    int computation_time;
    int rollback_count;
    int resources_held;
};

int calculate_preemption_cost(struct process_info* p) {
    int cost = 0;
    
    // Higher priority = higher cost to preempt
    cost += (MAX_PRIORITY - p->priority) * 10;
    
    // More computation time = higher cost
    cost += p->computation_time;
    
    // Prevent starvation - increase cost with rollback count
    cost += p->rollback_count * 50;
    
    // Fewer resources = lower cost
    cost -= p->resources_held * 5;
    
    return cost;
}
```

## Key Interview Points **IMP**

### Deadlock vs Starvation **IMP**

| Aspect | Deadlock | Starvation |
|--------|----------|------------|
| **Definition** | Circular waiting | Process never gets resources |
| **Processes Affected** | Multiple (circular) | Usually one |
| **Recovery** | Requires intervention | May resolve naturally |
| **Prevention** | Break one of 4 conditions | Fair scheduling |

### Livelock **IMP**
- **Processes actively trying** to resolve deadlock
- **Continuously changing states** but making no progress
- **Example**: Two people trying to pass each other in hallway

### Deadlock in Real Systems **IMP**
- **Database systems**: Transaction deadlocks
- **Operating systems**: Resource allocation
- **Distributed systems**: Message passing deadlocks
- **Multithreaded programs**: Lock ordering issues

### Common Interview Questions **IMP**
- Four necessary conditions for deadlock
- Difference between deadlock prevention and avoidance
- Banker's algorithm explanation and example
- Resource allocation graph interpretation
- Deadlock detection methods
- Recovery strategies comparison
- Real-world deadlock examples
- Deadlock vs starvation vs livelock
- Why circular wait prevention works
- Banker's algorithm limitations