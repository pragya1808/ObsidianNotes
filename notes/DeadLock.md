- ![[Pasted image 20250709165402.png]]

### Traffic Gridlock : Deadlock example
![[Pasted image 20250709165511.png]]
## System Models
This model helps in understanding **how deadlocks occur** by showing the life cycle of a resource in a process.

**1. System consists of resources**
- These are limited and shared among processes.

 **2. Resource types R1,R2,…,RmR_1, R_2, \dots, R_mR1​,R2​,…,Rm​**
- Denotes different categories of resources (e.g., CPU, memory, devices).
- Example: `R1` = CPU, `R2` = disk drive, etc.

**3. Each resource type Ri​ has Wi instances**
- Example: 3 printers, 2 CPUs, etc. resource=printer ; instances/units=3

**4.Each process uses resources in 3 steps:**
- **Request**: Process asks for the resource.
- **Use**: Process performs tasks using the resource.
- **Release**: Process frees the resource after use.

## Deadlock example with Mutex Locks
🔐 What Are Mutex Locks?
- A **mutex** (mutual exclusion) is a lock used to **protect shared resources** from concurrent access by multiple threads.
- Only one thread can hold a mutex at a time. Others must **wait** (block) until it’s released.
###### Deadlock with Mutex Locks:
 ✅ 1. **Two mutex locks are created:**
```c
pthread_mutex_t first_mutex;
pthread_mutex_t second_mutex;
```
These are two separate locks protecting different shared resources.
✅ 2. **They are initialized:**
```c
pthread_mutex_init(&first_mutex, NULL);
pthread_mutex_init(&second_mutex, NULL);
```
✅ 3. **Two threads are created:**
```c
thread_one and thread_two
```
- Both threads can access **both mutexes**.
- This sets up the condition for **potential deadlock**.
### ⚠️ How Deadlock Can Happen:
![[Pasted image 20250709170329.png]]
This slide shows the **actual code** that causes a **deadlock** using `pthread_mutex_lock()` in a multithreaded C program.
## 🧵 Overview
Two threads:
- `do_work_one()` → thread 1
- `do_work_two()` → thread 2
They both:
- Need access to **two mutexes**: `first_mutex` and `second_mutex`
- Try to lock them in **different orders**, which leads to **deadlock*.
#### 🔐 Function Breakdown
###### 🔹 `do_work_one` (left side):
```c
pthread_mutex_lock(&first_mutex);
pthread_mutex_lock(&second_mutex);

```
- First locks `first_mutex`
- Then tries to lock `second_mutex`
- Then does some work
- Unlocks both in reverse order
###### 🔹 `do_work_two` (right side):
```c
pthread_mutex_lock(&second_mutex);
pthread_mutex_lock(&first_mutex);
```
- First locks `second_mutex`
- Then tries to lock `first_mutex`
- Then does some work
- Unlocks both in reverse order
#### ⚠️ Deadlock Scenario
Imagine this sequence:
1. **Thread 1** locks `first_mutex`
2. **Thread 2** locks `second_mutex`
3. Now:
    - Thread 1 waits for `second_mutex`
    - Thread 2 waits for `first_mutex`
4. ❌ Neither thread can continue. This is **deadlock*
They are **permanently blocked**, each waiting for a resource the other holds.
#### 🧠 Key Deadlock Condition Shown: **Circular Wait**
- Thread 1 → waits for `second_mutex` (held by Thread 2)
- Thread 2 → waits for `first_mutex` (held by Thread 1)
- Forms a **cycle** → classic deadlock pattern.
## Deadlock Charaterisation
**Four necessary conditions for deadlock** in an Operating System, known as the **Coffman Conditions**. All **four must occur simultaneously** for a deadlock to happen.

#### 🔒 **1. Mutual Exclusion**
**Meaning:** Only one process can use a resource at a time.
- Example: A printer cannot be shared by two processes at the same time.
- 🔗 Why it matters: If resources were shareable, no one would have to wait.

#### ✋ **2. Hold and Wait**
**Meaning:** A process that is already holding one resource **is waiting** to acquire more resources that are **held by other processes**.
- Example:
    - Process A holds Printer
    - A now wants Scanner, but Scanner is held by Process B  
        → A waits, holding Printer
- 🔗 Why it matters: Holding and waiting creates chains that lead to deadlocks.

####  🚫 **3. No Preemption**
**Meaning:** Resources **cannot be forcibly taken** from a process.  
They must be **released voluntarily** after the process completes its task.
- Example: OS can’t forcefully take the printer from Process A.  
    A must finish and release it.
- 🔗 Why it matters: If OS could take resources back, deadlocks could be broken. 
####  🔁 **4. Circular Wait**
**Meaning:** There is a **circular chain of processes**, where:
- Each process is waiting for a resource held by the next
- The last is waiting for the first
Example:
- P₀ → waiting for resource held by P₁
- P₁ → waiting for resource held by P₂
- …
- Pₙ → waiting for resource held by P₀  
    🔄 This forms a **loop** = circular wait
- - - 
## Resource Allocation graph
It is a **directed graph** used to represent the allocation of resources to processes in a system. It helps in analyzing and detecting **deadlocks**.
#### Components of the Graph:
 ✅ **Vertices (V)**:
Divided into two types:
- **Processes (P)**: Represented as  
    P={P1,P2,...,Pn}P = \{P_1, P_2, ..., P_n\}P={P1​,P2​,...,Pn​}  
    These are the active entities (programs in execution).
- **Resources (R)**: Represented as  
    R={R1,R2,...,Rm}R = \{R_1, R_2, ..., R_m\}R={R1​,R2​,...,Rm​}  
    These are the system resources (like CPU, printer, memory).
 🔁 **Edges (E)**:
Edges indicate the relationship (request or allocation) between processes and resources.
1. **Request Edge**:
    - Notation: Pi→RjP_i \rightarrow R_jPi​→Rj​
    - Meaning: Process PiP_iPi​ is requesting resource RjR_jRj​.
    - Represented by a directed edge from the process to the resource.
2. **Assignment Edge**:
    - Notation: Rj→PiR_j \rightarrow P_iRj​→Pi​
    - Meaning: Resource RjR_jRj​ has been allocated to process PiP_iPi​.
    - Represented by a directed edge from the resource to the process.
#### 📌 Use in Deadlock Detection:
- **Cycle in the graph**
    - if there is no cycle then there is no deadlock
    - If there is a cycle **and each resource has only one instance**, it indicates a **deadlock**.
    - If resources have **multiple instances**, a cycle **may or may not** imply a deadlock.
- ![[Pasted image 20250709184344.png]]
- ![[Pasted image 20250709184410.png]]
- ![[Pasted image 20250709184626.png]]
- in the above 2 situations there is no deadlock
- the below situation is of deadlock![[Pasted image 20250709184711.png]]
## Method for handling Deadlock
![[Pasted image 20250709184754.png]]
### Deadlock Prevention
Deadlock prevention works by ensuring that at least one of the four necessary conditions for deadlock cannot occur. This is done by restricting how processes can request resources.

 **1. Mutual Exclusion**
- **Why it can't be used for prevention**: Mutual exclusion is required for non-sharable resources that can only be accessed by one process at a time
- **Problem**: You can't eliminate mutual exclusion because some resources (like printers, files being written to) inherently cannot be shared simultaneously
- ![[Pasted image 20250907180737.png]]

 **2. Hold and Wait Prevention**
This approach ensures that when a process requests a resource, it doesn't hold any other resources. Two implementation strategies:

**Strategy A**: Require processes to request and receive ALL needed resources before beginning execution **Strategy B**: Allow processes to request resources only when they currently hold none (must release all held resources before requesting new ones)

**Trade-off**: Both strategies can lead to low resource utilization and potential starvation, where processes may wait indefinitely for resources. This is because it may so happen that the resources required by the process may be held by other's for the entirety of it's lifetime.

> Preemption means "interrupting" a process that’s running and switching the CPU to another process.
> It's mainly used in **multitasking** systems to:
> - Ensure **fair CPU time** for all processes.
> - Allow **higher-priority** tasks to run first.
> - Prevent a single process from **hogging the CPU**.

 **3. No Preemption**
**Why it's not practical for most systems:**
- When a process (A) holding some resources requests another resource that cannot be immediately allocated, the system forcibly releases ALL resources currently held by process A
- These preempted resources are added to the list of resources that the process is waiting for
- Process A can only restart when it can regain both its old resources AND the new ones it originally requested
**Problem**: This approach is impractical because many resources cannot be safely preempted. For example, if a process is in the middle of writing to a file or using a printer, forcibly taking away these resources would leave them in an inconsistent or corrupted state.

 **4. Circular Wait Prevention**
**How it works:**
- Impose a total ordering (numbering system) on all resource types in the system
- Require that each process must request resources only in increasing order of their assigned numbers
- This prevents circular dependencies that are essential for deadlock

**Example**: If resources are numbered as: Keyboard(1), Printer(2), Scanner(3), Monitor(4), then a process must request them in this order. It cannot request Keyboard(1) after already holding Scanner(3).

**Key advantage**: This method "can be used in practice" because it doesn't require preemption of resources or force processes to request all resources at once.

### Deadlock Avoidance
Deadlock avoidance ensures that the system will **never** enter a deadlock state by making intelligent decisions about resource allocation in real-time.

Unlike deadlock prevention (which restricts how processes can request resources), deadlock avoidance allows processes to request resources freely but uses smart algorithms to decide whether to grant those requests.

### Requirements for Deadlock Avoidance
#### 1. A Priori Information
The system needs advance knowledge about possible resource requests. The most common and useful model requires each process to declare the **maximum number of resources of each type** it may need during its execution.
#### 2. Dynamic Algorithm
The deadlock-avoidance algorithm continuously examines the current resource-allocation state to ensure there can never be a circular-wait condition. Before granting any resource request, it checks if doing so would potentially lead to deadlock.

#### 3. Resource-Allocation State
This state is defined by three key components:
- **Available resources**: How many resources of each type are currently free
- **Allocated resources**: How many resources of each type are currently held by each process
- **Maximum demands**: The maximum number of resources each process has declared it might need
#### How It Works
When a process requests resources, the system doesn't immediately grant them. Instead, it simulates what would happen if the request were granted and checks if the resulting state could potentially lead to deadlock. Only if the system can guarantee continued safe operation does it approve the request.

This approach is more flexible than prevention methods because it doesn't impose rigid restrictions on resource requests, but it requires more computational overhead and advance knowledge of resource requirements.

- ![[Pasted image 20250709190525.png]]
The diagram illustrates that **all deadlock states are unsafe, but not all unsafe states lead to deadlock**.
**How Is This Possible?**
An **unsafe state** simply means there's **no guaranteed safe sequence** for all processes to complete. However, processes might not actually request their maximum declared resources, allowing them to complete anyway.

### Safe State
A system is in a **safe state** if there exists a sequence <P₁, P₂, ..., Pₙ> of ALL processes such that for each process Pᵢ, the resources it still needs can be satisfied by:

- Currently available resources +
- Resources held by all processes Pⱼ where j < i
#### How Safe State Works:
1. **If Pᵢ's resource needs aren't immediately available**: Pᵢ can wait until all processes that come before it in the sequence (P₁, P₂, ..., Pᵢ₋₁) have finished executing
2. **When earlier processes finish**: They release all their resources, making them available for Pᵢ
3. **Sequential completion**: Pᵢ can then obtain its needed resources, execute, release its resources, and terminate
4. **Chain reaction**: When Pᵢ terminates, Pᵢ₊₁ can obtain its resources, and so on

This creates a **safe sequence** where all processes can eventually complete without deadlock.

## Deadlock Avoidance Algorithms
![[Pasted image 20250709191108.png]]
## Resource Allocation Graph Scheme
**Resource-Allocation Graph Scheme** is a specific deadlock avoidance algorithm that works with systems having only **single instances** of each resource type.
##### **Key Components and Concepts**

 **1. System Requirements**
- **Single instance of each resource type**: Unlike systems with multiple instances, each resource can only be held by one process at a time
- **A priori claims**: Each process must declare upfront the maximum resources it may need during execution

**2. Graph Structure with Claim Edges**
This uses a modified version of the standard resource-allocation graph by introducing **claim edges**:
**Claim edge** (Pⱼ → Rᵢ): Represented by a **dashed line**, indicates that process Pⱼ **may request** resource Rᵢ in the future (but hasn't requested it yet)

 **3. Edge Transitions**
The edges transform through different states as processes interact with resources:

1. **Claim edge** (dashed) → **Request edge** (solid): When process actually requests the resource
2. **Request edge** → **Assignment edge**: When the resource is allocated to the process
3. **Assignment edge** → **Claim edge** (dashed): When process releases the resource (goes back to "may request" state)

 **4. A Priori Resource Claims**
- **Resources must be claimed a priori**: All potential resource needs must be declared before the process starts
- This allows the system to know all possible future requests and plan accordingly

 **5. Safety Detection**
**Key rule**: **A cycle in the graph implies the system is in an unsafe state**
This is different from deadlock detection where:
- In single-instance systems: Cycle = Deadlock
- In this avoidance scheme: Cycle = Unsafe state (deadlock possible)
## How It Works
1. System starts with all claim edges (dashed lines) based on declared maximum needs
2. When a process requests a resource, claim edge becomes request edge
3. **Before granting the request**, the system checks if creating an assignment edge would form a cycle
4. If no cycle would form → Grant the request (safe)
5. If a cycle would form → Deny the request (would create unsafe state)

This scheme allows the system to avoid unsafe states by simulating the effect of resource allocation before actually granting resources.![[Pasted image 20250709191643.png]]
![[Pasted image 20250709191750.png]]

## Banker's Algorithm
**Banker's Algorithm** is a famous deadlock avoidance algorithm designed for systems with **multiple instances** of each resource type.
##### 1. Multiple Instances
Unlike the previous Resource-Allocation Graph Scheme (which worked with single instances), the Banker's Algorithm handles systems where each resource type can have multiple instances (e.g., 5 printers, 3 scanners, etc.).

##### 2. A Priori Claims
Each process must declare upfront the maximum number of resources of each type it will need during its execution.
##### 3. Resource Request Handling
When a process requests resources, it may have to wait even if the resources are currently available. The algorithm only grants requests if doing so keeps the system in a safe state.
##### 4. Finite Time Guarantee
When a process gets all the resources it needs, it must return them within a finite amount of time. This ensures resources don't remain indefinitely allocated.

## Banking Analogy
The algorithm gets its name from a banking analogy:
**Think of an interest-free bank where:**
- **Customer establishes a line of credit** = Process declares maximum resource needs
- **Borrows money in chunks** = Process requests resources incrementally
- **Total borrowing never exceeds credit limit** = Process never requests more than its declared maximum
- **Must pay back within finite time** = Process must release resources after use
### Banking Safety Principle
Just like a bank shouldn't lend money if it would risk not being able to serve other customers, the Banker's Algorithm only allocates resources if it can guarantee that all processes can eventually complete their execution.

The bank (operating system) maintains enough "cash flow" (available resources) to ensure that even in the worst-case scenario, all customers (processes) can eventually get their maximum credit needs satisfied.

The algorithm simulates resource allocation to check if the resulting state would be safe. It only grants resource requests if the system can guarantee that there exists a safe sequence where all processes can complete their execution.

## Data Structures for the Banker's Algorithm
#### System Parameters
- **n** = number of processes in the system
- **m** = number of different resource types
#### Data Structures

**Available Vector (length m):**
- `Available[j] = k` means there are currently k free instances of resource type Rⱼ available in the system
- **This tracks unallocated resources**

**Max Matrix (n × m):**
- `Max[i,j] = k` means process Pᵢ may request at most k instances of resource type Rⱼ during its entire execution
- This represents the maximum demand declaration each process must make upfront

**Allocation Matrix (n × m):**
- `Allocation[i,j] = k` means process Pᵢ is currently holding k instances of resource type Rⱼ
- This tracks what resources are currently allocated to each process

**Need Matrix (n × m):**
- `Need[i,j] = k` means process Pᵢ may need at most k additional instances of resource type Rⱼ to complete its task
- Calculated as: `Need[i,j] = Max[i,j] - Allocation[i,j]`
- This represents the remaining resource requirements

#### Key Relationship
The fundamental equation is: **Need = Max - Allocation**
This means a process's remaining need equals its maximum declared requirement minus what it already has allocated.

These data structures allow the Banker's Algorithm to determine if granting a resource request would leave the system in a safe state (no potential deadlock) by checking if there's a safe sequence of process execution.

## Safety Algorithm
This slide explains the **Safety Algorithm**, which is a crucial part of the Banker's Algorithm used to determine if the system is in a safe state (no potential for deadlock). Let me walk through each step:
#### Algorithm Overview
The Safety Algorithm simulates whether all processes can complete their execution with the currently available resources, considering their maximum needs.

#### Step-by-Step Breakdown

**Step 1: Initialize**
- `Work = Available` (Work vector tracks resources available for allocation)
- `Finish[i] = false` for all processes (initially, no process has finished)

**Step 2: Find a Process** Look for a process `i` that satisfies both conditions:
- `Finish[i] = false` (process hasn't finished yet)
- `Need[i] ≤ Work` (process's remaining needs can be satisfied with available resources)

This means we're looking for a process that can complete with currently available resources.

**Step 3: Simulate Process Completion** If such a process is found:
- `Work = Work + Allocation[i]` (when process finishes, it releases all its allocated resources)
- `Finish[i] = true` (mark the process as finished)
This simulates the process completing and returning all its resources to the system.

**Step 4: Check Final State**

- If `Finish[i] = true` for all processes → **System is in a SAFE state**
- If any `Finish[i] = false` → **System is in an UNSAFE state**

- ![[Pasted image 20250709194135.png]]
- ![[Pasted image 20250709194158.png]]
- ![[Pasted image 20250709194305.png]]
- so current system is in safe situation

#### Key Logic
The algorithm tries to find a sequence where all processes can complete. If such a sequence exists, the system is safe. If we reach a point where no remaining process can be satisfied with available resources, the system is unsafe and could potentially deadlock.

This algorithm forms the foundation for the Banker's Algorithm's decision-making when processes request resources.

--- 
## Resource-Request Algorithm
When process Pi requests resources, the system must decide whether to grant the request immediately or make the process wait to avoid potential deadlock.

###### Input
- `Request[i][j] = k` means process Pi is requesting k instances of resource type Rj

### Step-by-Step Process

**Step 1: Validity Check**
- Check if `Request[i] ≤ Need[i]`
- If true, proceed to step 2
- If false, raise an error because the process is requesting more than it originally declared as its maximum need

**Step 2: Availability Check**
- Check if `Request[i] ≤ Available`
- If true, resources are available, so proceed to step 3
- If false, the process must wait because there aren't enough resources currently available

**Step 3: Safety Check (Simulation)** The system temporarily simulates granting the request by modifying the state:

- `Available = Available - Request[i]` (reduce available resources)
- `Allocation[i] = Allocation[i] + Request[i]` (increase process's allocation)
- `Need[i] = Need[i] - Request[i]` (reduce process's remaining need)

Then run the Safety Algorithm on this modified state.

#### Final Decision
- **If the system is SAFE**: The request is granted, and the modified state becomes the new actual state
- **If the system is UNSAFE**: The request is denied, the process must wait, and the original state is restored

- ![[Pasted image 20250709195137.png]]
- ![[Pasted image 20250709195223.png]]
- so first one is a safe allocation
- second allocation not possible as (3,3,0) not available
- third request allocation resources are available but not safe so it will be stopped.
##### Key Insight
The algorithm uses a "look-ahead" approach - it simulates what would happen if the request were granted and only actually grants it if the resulting state would be safe. This prevents the system from entering an unsafe state that could lead to deadlock.

---
## Detection and Recovery of Deadlock

- ![[Pasted image 20250709195514.png]]

### Single Instance of Each Resource type
![[Pasted image 20250709195615.png]]
This slide explains an alternative approach to deadlock detection when there's only **one instance of each resource type**. In this simpler case, we can use a **wait-for graph** instead of the more complex resource-allocation graph.

#### Wait-For Graph Structure

**Basic Components:**
- **Nodes**: Represent processes only (no resource nodes needed)
- **Edges**: Direct connections between processes
- **Edge meaning**: Pi → Pj means "Process Pi is waiting for Process Pj"

#### Conversion Process
The slide shows how to convert from a resource-allocation graph to a wait-for graph:

**From Resource-Allocation Graph (left diagram):**
- Has both process nodes (circles) and resource nodes (rectangles)
- Shows explicit allocation and request relationships through resources

**To Wait-For Graph (right diagram):**
- Eliminates resource nodes entirely
- Creates direct process-to-process connections
- If Pi requests a resource that Pj currently holds, create edge Pi → Pj

#### Key Advantage

This simplification is possible because with only one instance per resource type:
- If a process requests a resource, there's exactly one other process that could be holding it
- We can create direct "waiting" relationships between processes
- No need to track multiple instances of the same resource
### Deadlock Detection
It is one when system throughput is pretty low even if degree of multiprogramming is high.

> Throughput:
> The number of processes (or tasks) completed by the system in a given unit of time.
> It measures **how much work** a system can do in a given time — more throughput means **better performance**.
> Degree of multiprogramming:
>  **The number of processes that are kept in the main memory (RAM) at the same time.**
> It tells **how many programs** the operating system is handling **simultaneously** in memory.

With a wait-for graph, deadlock detection becomes simpler:
- **Deadlock exists** if and only if there's a **cycle** in the wait-for graph
- Much easier to detect cycles in a simple directed graph than to analyze complex resource-allocation relationships
This approach significantly reduces the complexity of deadlock detection when the system has only single instances of each resource type.
![[Pasted image 20250709200016.png]]

---
## Multiple Instances of a resource Type
This slide explains the data structures used for deadlock detection when there are **multiple instances of each resource type**. This is a more complex scenario than the single-instance case, requiring different data structures to track the system state.

#### System Parameters
- **n** = number of processes
- **m** = number of resource types

### Data Structures for Deadlock Detection

**1. Available Vector (length m)**
- `Available[j] = k` means there are currently k free instances of resource type Rj available in the system
- This tracks unallocated resources that can be assigned to processes

 **2. Allocation Matrix (n × m)**
- `Allocation[i,j] = k` means process Pi is currently allocated k instances of resource type Rj
- This shows the current resource allocation state for each process

 **3. Request Matrix (n × m)**
- `Request[i,j] = k` means process Pi is currently requesting k additional instances of resource type Rj
- This is different from the Banker's Algorithm where we had a "Need" matrix based on maximum declared needs
- Here we only track current pending requests, not future maximum needs

#### Key Differences from Banker's Algorithm

**Important distinction**: Unlike the Banker's Algorithm which uses a "Need" matrix (based on pre-declared maximum requirements), the deadlock detection algorithm uses a "Request" matrix that only tracks current pending requests.

This is because:
- **Banker's Algorithm**: Prevention/avoidance - needs to know maximum future requirements
- **Deadlock Detection**: Detection only - only needs to know current requests to determine if a deadlock exists right now

The algorithm will use these data structures to determine if the current state represents a deadlock by checking if all processes can be satisfied with available resources.

### Detection Algorithm
The algorithm determines if the system is currently in a deadlock state by trying to find a sequence where all processes can complete with available resources.

#### Step-by-Step Breakdown

**Step 1: Initialization**
- `Work = Available` (tracks resources available for allocation)
- For each process i (i = 1, 2, ..., n):
    - If `Allocation[i] ≠ 0` (process has some resources), then `Finish[i] = false`
    - Otherwise, `Finish[i] = true`

This initialization is different from the Safety Algorithm - processes that have no allocated resources are immediately marked as finished since they can't contribute to deadlock.

**Step 2: Find a Process**
Look for a process index i where:
- `Finish[i] = false` (process hasn't finished)
- `Request[i] ≤ Work` (process's current requests can be satisfied)
If no such process exists, go to Step 4.

 **Step 3: Simulate Process Completion**
If such a process is found:
- `Work = Work + Allocation[i]` (process releases all its allocated resources)
- `Finish[i] = true` (mark process as finished)
- Return to Step 2

**Step 4: Check for Deadlock**
- If `Finish[i] = false` for any process i, then **the system is in deadlock**
- Moreover, any process with `Finish[i] = false` is deadlocked.
#### Key Differences from Safety Algorithm

1. **Initialization**: Only processes with allocated resources are considered initially
2. **Purpose**: Detects existing deadlock rather than preventing future unsafe states
3. **Output**: Identifies which specific processes are deadlocked

The algorithm essentially tries to find a completion sequence for all processes with their current requests. If any process cannot be completed, those processes are in deadlock.

- ![[Pasted image 20250709201132.png]]
- process is not in deadlock state
- ![[Pasted image 20250709201158.png]]
- p1 p2 p3 p4 are part of deadlock.

### Detection Algorithm Usage
- If a deadlock is detected we must abort(rollback) some of the processes involved in deadlock.
- Need to decide when, and how often, to invoke the deadlock detection algorithm, which depends on:
     - How often a deadlock is likely to occur?
     - How many processes will need to be rolled back?
         - one for each disjoint cycle
 - If detection algorithm is invoked arbitrarily, there may be many cycles in the resource graph and so we would not be able to tell which of the many deadlocked processes "caused" the deadlock.

---

## Recovery from deadlock: Process Termination

- Abort all deadlocked processes
- Abort one process at a time until the deadlock cycle is eliminated
- In which order should we choose to abort?
     - Priority of the process
     - How long process has computed, and how much longer to completion?
     - Resources process needs to complete
     - How many processses will need to be terminated?
     - Is process interactive or batch
## Recovery from Deadlock: Resource Preemption
- **Selecting a victim**: minimize cost
- **Rollback**: return to some safe state, restart process from start
- **Starvation**: same process may always be picked as victim, include number of rollbacks in cost factor.

---
![[Pasted image 20250709202347.png]]
