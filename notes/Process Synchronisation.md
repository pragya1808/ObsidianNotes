![[Pasted image 20250707203802.png]]
![[Pasted image 20250707204019.png]]
## Synchronisation
![[Pasted image 20250707204526.png]]
when interrupt is occurred, the current instruction is executed and then the processor switches.
### Producer Consumer Problem
![[Pasted image 20250707205035.png]]
![[Pasted image 20250707205111.png]]
![[Pasted image 20250707205123.png]]
![[Pasted image 20250707205212.png]]
https://chatgpt.com/share/686be72d-ac40-8004-8c41-06868e3541eb
![[Pasted image 20250707205559.png]]
### Critical Section problem
![[Pasted image 20250707205935.png]]
input abc and print are critical
![[Pasted image 20250707210442.png]]
![[Pasted image 20250707210935.png]]
![[Pasted image 20250707211318.png]]
![[Pasted image 20250707212419.png]]

![[Pasted image 20250707212653.png]]

![[Pasted image 20250707212616.png]]

### Peterson's Algorithm
![[Pasted image 20250707215011.png]]
![[Pasted image 20250707215436.png]]
![[Pasted image 20250707215454.png]]
![[Pasted image 20250708182555.png]]
### Solution to Critical section problems using Locks
![[Pasted image 20250708184210.png]]
## Synchronisation Hardware
![[Pasted image 20250708203018.png]]
### Test and Set Instruction
https://chatgpt.com/share/686d339d-0d64-8004-a2ae-e1905f783eda
![[Pasted image 20250708203218.png]]
![[Pasted image 20250708203557.png]]
### Compare and swap Instruction
https://chatgpt.com/share/686d38a3-6c88-8004-aca6-e39ba81f6460
![[Pasted image 20250708204841.png]]
![[Pasted image 20250708205540.png]]
## 🔐 **Mutex Locks**

- **Purpose**: Ensure that only one process/thread can access a **critical section** (shared resource) at a time.
### ✅ **Key Points**:
1. **Previous solutions** to the critical section problem are complex and hard for application developers.
2. **OS designers** provide software tools (like mutex locks) to make it easier.
3. A **mutex lock** uses a boolean variable (named `available`) to show whether the lock is free (`true`) or taken (`false`).
### 🔁 **Operations on a Mutex Lock**
#### 1. **`acquire()`** — Lock the mutex (enter critical section):

```c
acquire() {     while (!available) // Wait while lock is not available         ;              // Busy wait (does nothing, just keeps checking)     available = false; // Acquire the lock }`
```

- **Busy wait**: The thread keeps checking until the lock becomes available. This wastes CPU cycles.
#### 2. **`release()`** — Unlock the mutex (leave critical section):
```c
release() {     available = true; // Release the lock }`

```
- Once a thread is done using the shared resource, it sets `available` to `true` so others can enter.
### ⚠️ **Problems with This Approach**:

- **Busy Waiting**: Inefficient because it consumes CPU cycles while waiting.
- **Not atomic**: Without hardware support like **test-and-set**, this solution can lead to **race conditions**.
![[Pasted image 20250708210514.png]]
#### **Step 1: `acquire lock`**
- The thread tries to **get the lock** before entering the critical section.
- If the lock is already taken by another thread, it waits (busy-waiting if using a spinlock).
- This ensures **only one thread** can be in the critical section at a time.
#### **Step 2: `critical section`**
- This is the part of the code that **accesses shared resources** (e.g., shared memory, files, variables).
- Since only one thread can be here at a time (due to the lock), this prevents **race conditions** and ensures data **consistency**.
#### **Step 3: `release lock`**
- After finishing its critical work, the thread **releases the lock** so that another waiting thread can enter the critical section.
#### **Step 4: `remainder section`**
- The rest of the thread's code runs here.
- It doesn’t touch the shared resource, so no lock is needed.
- This could include computations, I/O, or other tasks.
## Semaphores
#### 🔸 What is a Semaphore?
- A **semaphore** is a synchronization tool used to control access to a **common resource** by multiple processes in a **concurrent system**.
- It is more sophisticated than a **mutex** lock
- Implemented as an **integer variable** `S`.
#### 🔸 Two Atomic Operations:
Semaphore can only be accessed using two **indivisible (atomic)** operations
1. **`wait(S)`** — also known as `P()`
2. **`signal(S)`** — also known as `V()`
### 🔹 Definition of `wait(S)`:
```c
wait(S) {
    while (S <= 0)
        ;  // busy wait
    S = S - 1;
}
```
- This operation **waits** (or blocks) the process if `S <= 0`, meaning no resources are available.
- It performs **busy waiting** (continuously checking without yielding CPU).
- Once `S > 0`, it decrements `S` and proceeds.
### 🔹 Definition of `signal(S)`:

```c
signal(S) {     
    S = S + 1; }
```
- This operation **increments** the value of `S`.
- It indicates that a process has **released** the resource.
## Semaphore Usage
### 🔸 1. **Solving the Critical Section Problem**
- **Goal:** Ensure **only one process** enters the **critical section** at a time.
- **Approach:**
    - Create a **semaphore `synch` initialized to 1**.
    - Each process wraps its critical section as:
```c
wait(synch);
// Critical Section
signal(synch);
```
**Explanation:**
- `wait(synch)` → checks and decrements the semaphore.
    - If `synch` is 0 → process waits (busy waits or blocks).
- `signal(synch)` → increments semaphore, allowing another process to enter CS.
- Since semaphore is initialized to `1`, **only one process can be inside CS at any time**.
### 🔸 2. **Enforcing Execution Order Between Two Processes**
- **Goal:** Ensure `S₁` (in process P₁) happens **before** `S₂` (in process P₂).
- **Approach:**
    - Initialize semaphore `synch = 0`
    - Code:
```c
// Semaphore synch is initialized to 0
P1:
  S1;
  signal(synch);  // allows P2 to proceed

P2:
  wait(synch);    // waits until P1 signals
  S2;
```
- `P2` calls `wait(synch)` and blocks because `synch` is 0.
- `P1` executes `S1`, then calls `signal(synch)`, setting `synch = 1`.
- Now `P2` can proceed with `S2`.
### Types of Semaphores
- **Counting Semaphore** - integer value can range over an unrestricted domain
- **Binary Semaphore** - integer value can range only between 0 and 1(same as mutex lock)
- can implement a counting semaphore as binary semaphore
### Counting Semaphores Example
Let's say a system has **3 printers**, and **multiple processes** want to print.
We’ll use a counting semaphore `printer` initialized to `3`.
```c
// Initialize semaphore to number of printers
semaphore printer = 3;

Process:
    wait(printer);           // Acquire a printer (decrease count)
    // Critical Section: use printer
    print_document();        // Simulates printing
    signal(printer);         // Release the printer (increase count)
```
 🔸 Step-by-Step Explanation:
 ✅ Initial State:
- `printer = 3` → 3 printers available.
 ▶️ Process A runs `wait(printer)`:
- `printer = 3 → 2`
- A gets a printer and starts printing.
 ▶️ Process B also runs `wait(printer)`:
- `printer = 2 → 1`
- B also gets a printer and prints.
 ▶️ Process C runs `wait(printer)`:
- `printer = 1 → 0`
- C gets the last printer.
 ▶️ Process D runs `wait(printer)`:
- `printer = 0`
- **D waits** (is blocked) because all printers are busy.
 🟢 When Process A finishes:
- It calls `signal(printer)` → `printer = 0 → 1`
- Now D is unblocked and can proceed with printing.
![[Pasted image 20250708212434.png]]
### Semaphore Implementation with no busy waiting
1. **Semaphore with Waiting Queue:**
- An `int value` (which determines if resources are available).
- A **waiting queue** (`struct process *list`) to hold processes waiting for the semaphore.
```c
typedef struct {
    int value;
    struct process *list;  // Points to a queue of waiting processes
} semaphore;
```
 2. **Each Queue Entry Has:
- **Value** (not explicitly shown per process but implied for priority/order).
- **Pointer to next record**, forming a linked list of processes.
##### 🔸 Two Main Operations (Avoid Busy Waiting):
 🟦 `block()`:
- This operation **blocks** the process and **adds it to the semaphore's waiting queue**.
- The process goes from **Running → Blocked**.
 🟩 `wakeup(P)`:
- This operation **removes one process from the waiting queue** and **moves it to the ready queue**.
- The process goes from **Blocked → Ready**.
### ✅ Why This Is Better:
- Avoids **busy waiting**, which wastes CPU cycles.
- Instead of looping and checking (`while` loops), processes **sleep/block** until they're needed.
- ![[Pasted image 20250708213026.png]]
#### Problems with this implementation
- it does not ensure "'progress" reqirement

- The **Progress condition** is one of the three essential criteria for a **correct solution to the critical section problem** (along with mutual exclusion and bounded waiting):
> If no process is currently in the critical section and there exist some processes that wish to enter, **only those processes not in their remainder section** can participate in the decision of which process will enter next—and the selection **must eventually happen**.
In simpler terms:
      - No process should **indefinitely block others** from making progress.
      - If CPU is free and some process wants to enter the critical section, **one of them must be allowed in**.

- It does not ensure "bounded waiting" requirement.
The **Bounded Waiting** condition requires that:

> After a process has made a request to enter the critical section, there must be a **bound on the number of times** other processes are allowed to enter their critical sections before the requesting process is granted access.

![[Pasted image 20250708213757.png]]
#### Deadlock and Starvation due to this implementation
![[Pasted image 20250708213914.png]]
![[Pasted image 20250708214045.png]]
### Monitors
![[Pasted image 20250708214241.png]]
💡 How It Looks (Conceptually)
```
monitor BoundedBuffer {
    int buffer[SIZE];
    int count = 0;
    condition notFull, notEmpty;

    procedure insert(item) {
        if (count == SIZE)
            wait(notFull);         // wait until buffer has space
        buffer[count++] = item;
        signal(notEmpty);         // wake up consumer if waiting
    }

    procedure remove() {
        if (count == 0)
            wait(notEmpty);       // wait until buffer has items
        item = buffer[--count];
        signal(notFull);          // wake up producer if waiting
        return item;
    }
}
```
![[Pasted image 20250708214329.png]]
![[Pasted image 20250708214416.png]]
## 🧩 **What is a Condition Variable?**
A **condition variable** is a synchronization tool used inside monitors to let threads/processes:
- **wait** until a certain condition becomes true.
- **signal** other threads when the condition is met.
It’s like a **"waiting room"** where processes can sleep until they’re allowed to proceed
https://chatgpt.com/share/686d45d6-e92c-8004-a9b7-ae0fab7b5f66
![[Pasted image 20250708215034.png]]
![[Pasted image 20250708215118.png]]
### Monitor Implementation
![[Pasted image 20250708215442.png]]
![[Pasted image 20250708215721.png]]
![[Pasted image 20250708215746.png]]
### 🔄 Example Flow:
1. Process `Q` is in `wait()` and is suspended.
2. Process `P` does some work and executes`signal()`.
3. `Q` is resumed, so `P` must now wait.
4. `P` suspends itself on `next`.
5. `Q` runs, finishes, and then does `signal(next)` to resume `P`.
6. `next_count` tracks how many processes are suspended like this.
- ![[Pasted image 20250708215858.png]]
🔐 **Goal**:
Ensure **mutual exclusion** in procedures (`F`) within a monitor, meaning only one process can execute in the monitor at a time.
🧮 **Variables Used**:
```c
semaphore mutex;     // initially = 1
semaphore next;      // initially = 0
int next_count = 0;
```

- **`mutex`**: Controls access to the monitor. Initialized to 1 (so the first process can enter).
- **`next`**: Used to manage which process should execute next when multiple are waiting.
- **`next_count`**: Tracks how many processes are waiting on `next`.
 
 🔁 **Procedure Replacement**:
Every procedure `F` in the monitor is rewritten like this:
```c++
wait(mutex);      // Enter critical section (acquire lock)
    ...
    body of F;    // Actual function code
    ...
if (next_count > 0)
    signal(next); // Give control to waiting process
else
    signal(mutex); // No one waiting, so release monitor
```
 🔄 **How It Works**:
- **`wait(mutex)`**: A process waits until the monitor is free.
- **`body of F`**: The main critical section code.
- **Exit logic**:
    - If some process is waiting on the monitor (`next_count > 0`), signal `next` to let that process enter.
    - Otherwise, release `mutex` so others can enter.

🧠 **Why `next` and `next_count`?**
This ensures **proper sequencing**:
- When one process is exiting the monitor, it either:
    - **Signals `next`** to wake up a process that had previously been blocked inside the monitor (e.g., due to a `wait` on some condition variable).
    - Or **releases `mutex`** to allow a new process to enter.

This avoids multiple processes entering the monitor **simultaneously**, thus **preserving mutual exclusion**.
![[Pasted image 20250709142600.png]]
This slide discusses **how to decide which process to resume within a monitor** when multiple processes are waiting on the same condition variable `x`.
##### ✅ Solution: `conditional-wait` Construct
This is a more flexible approach where **priority** determines which waiting process should resume.
```c
`x.wait(c);  // conditional wait`
```
- **`c`** is a **priority number**.
- **Lower value of `c` means higher priority**.
- So, the process with the **lowest `c`** gets resumed **first** when `x.signal()` is called.

This allows you to **control the scheduling order** among waiting processes based on importance, urgency, or deadlines.
##### 🛠️ Example Use Case:
Suppose processes are waiting on a resource and you want **high-priority processes to go first**, then you can call:
```c
`x.wait(10);   // lower priority x.wait(1);    // higher priority`

```
When `x.signal()` happens, the one with `1` will resume **before** the one with `10`.

### Resource Allocator Monitor Example
- ![[Pasted image 20250709142920.png]]
- ![[Pasted image 20250709143014.png]]
- ![[Pasted image 20250709143025.png]]
#### Synchronisation Examples : lecture 34 onwards
- Bounded Buffer Problem (lecture 35)
- Readers and Writers Problem
- Dining-Philosopher's Problem
#### Bounded Buffer Problem
![[Pasted image 20250709144738.png]]
![[Pasted image 20250709144824.png]]
1. **`wait(empty)`**
    - Checks if there’s an empty slot in the buffer.
    - If no empty slot, the producer **waits (blocks)**.
    - This prevents overflow.
2. **`wait(mutex)`**    
    - Ensures **mutual exclusion**.
    - Only one producer (or consumer) can access the buffer at a time.
3. **Add to Buffer
    - Safely add the `next_produced` item to the shared buffer.
4. **`signal(mutex)`**
    - **Releases** the mutex lock so others can access the buffer.
5. **`signal(full)`**
    - Increments the count of full slots.
    - **Wakes up a waiting consumer**, if any.
6. **Loop (`while (true)`)**
    - The producer keeps running in an infinite loop, producing items.
###### 🧵 Semaphores Used:
- **`empty`** – Counts available empty slots (initially = buffer size).
- **`full`** – Counts occupied slots (initially = 0).
- **`mutex`** – Binary semaphore for exclusive access to the buffer (initially = 1).
#### Readers Writers Problem
![[Pasted image 20250709145454.png]]
- We want to **allow multiple readers to access the data at the same time**, because reading doesn’t affect the data.
- But we **must not allow multiple writers** or a writer and a reader to access it simultaneously — this can lead to **inconsistency**.
- So:
    - ✅ Multiple readers – OK 
    - ❌ Multiple writers – Not OK
    - ❌ Reader + Writer at the same time – Not OK
###### 🔐 **Shared Data and Synchronization Tools**
To handle synchronization, we use:
1. **`rw_mutex`** (Semaphore):
    - Controls **access to the shared data** (especially for writers).
    - Initialized to 1 (binary semaphore).
2. **`mutex`** (Semaphore):
    - Used to safely **update the reader count** (`read_count`).
    - Also initialized to 1.
3. **`read_count`** (Integer):
    - Keeps track of how many readers are currently accessing the data.
    - Initialized to 0.
### 🔄 Writer Process Structure Explained
```c
do {
    wait(rw_mutex);         // Request access to shared data
    /* writing is performed */
    ...
    signal(rw_mutex);       // Release access to shared data
} while (true);
```
#### 🔐 What’s Happening?
1. **`wait(rw_mutex);`**
    - The writer **waits for exclusive access** to the shared resource.
    - If `rw_mutex == 1` (free), it becomes 0 and the writer enters.
    - If another writer (or readers holding it), the writer **blocks** until it's available.
2. **` writing is performed`**
    - This is the **critical section** where the writer **modifies** the shared data.
    - Only **one writer** can perform this at a time.
3. **`signal(rw_mutex);`**
    - The writer **signals (releases)** the lock after it's done.
    - This allows **other writers or readers** to proceed.
- **`do {...} while (true);`**
    - This implies that the writer is repeatedly trying to access and write (infinite loop for modeling).
#### 🔒 Why is `rw_mutex` Important?
- It ensures **mutual exclusion**: Only **one writer at a time**.
- Also blocks **readers** in some versions of the solution (if readers check `rw_mutex` too), depending on **reader-writer priority** policy.
### 🔄 Reader Process Structure Explained
🧠 **Goal**
- **Allow multiple readers** to access shared data **concurrently**.
- **Writers must have exclusive access** — no readers or other writers should be present during writing.
🔧 **Shared Variables**
- `rw_mutex`: A **binary semaphore** ensuring **exclusive access to writers**.
- `mutex`: A **binary semaphore** for **safely updating** `read_count`.
- `read_count`: An **integer counter** tracking **number of active readers**.
📜 **Reader Process Pseudocode**
```c
do {
    wait(mutex);
    read_count++;
    if (read_count == 1)
        wait(rw_mutex);      // First reader locks writers out
    signal(mutex);

    /* Reading is performed */

    wait(mutex);
    read_count--;
    if (read_count == 0)
        signal(rw_mutex);    // Last reader allows writers in
    signal(mutex);
} while (true);
```
### 🔍 **Explanation (Step-by-step)**
#### 🔐 Entry Section:
```c
wait(mutex);
read_count++;
if (read_count == 1)
    wait(rw_mutex);      // First reader locks writers
signal(mutex);
```
- **`mutex`** is used to **safely increment** `read_count`.
- If it's the **first reader** (`read_count == 1`), it **locks** `rw_mutex` to **block writers**.
- Then it **releases `mutex`** so other readers can update `read_count`.
#### 📖 Critical Section:
```c
/* Reading is performed */
```
- Reader accesses the shared data.
- Multiple readers can be reading **in parallel** now.
#### 🔓 Exit Section:
```c
wait(mutex);
read_count--;
if (read_count == 0)
    signal(rw_mutex);    // Last reader unlocks writers
signal(mutex);
```
- **Decrement** `read_count`.
- If this reader was the **last one**, it **releases** `rw_mutex`, allowing **writers to enter**.
- Use `mutex` again to avoid race conditions when updating `read_count`.
- Think of `mutex` as a **gatekeeper**. Only one process at a time is allowed to **enter the critical section** guarded by `mutex`.
![[Pasted image 20250709162059.png]]
![[Pasted image 20250709162135.png]]

#### Dining-Philosopher's Problem
![[Pasted image 20250709162224.png]]
 🍽️ **Scenario:**
- Five philosophers sit at a round table.
- Between each pair of philosophers is **one chopstick** (5 chopsticks total).
- Each philosopher follows this routine:
    - **Think 🤔**
    - **Get hungry 😋**
    - **Try to eat 🍜** (needs both left and right chopsticks)
    - **Put down chopsticks and think again**
🎯 **Goal:**
Design a solution where:
- **No deadlock** occurs.
- **No starvation** (every philosopher gets a chance to eat).
- **Mutual exclusion** is ensured (no two philosophers use the same chopstick at the same time).
❗ **The Problem:**
If each philosopher:
```c
wait(left_chopstick);
wait(right_chopstick);
eat();
signal(left_chopstick);
signal(right_chopstick);
```
...they may all **pick up the left chopstick** and **wait forever for the right one** → **Deadlock**! 🔒 
######  **Key Issues to Solve:**
1. **Deadlock** – all philosophers hold one chopstick and wait forever.
2. **Starvation** – some philosophers may never get both chopsticks if others are greedy.
3. **Concurrency control** – two philosophers can’t use the same chopstick.
#### 🧾 **Code Breakdown for Philosopher `i`:**
```c
do {
    wait(chopstick[i]);//The philosopher first waits for their left chopstick 
    wait(chopstick[(i + 1) % 5]);//Then waits for their **right chopstick**
    // eat   The philosopher eats once both chopsticks are acquired.
    //Only one philosopher can hold each chopstick at a time due to the `wait()`.
    signal(chopstick[i]);
    signal(chopstick[(i + 1) % 5]);
    //After eating, the philosopher signals(releases) both chopsticks.
    // think
} while (TRUE);
```
- ![[Pasted image 20250709164955.png]]
- ![[Pasted image 20250906172814.png]]
- ![[Pasted image 20250906172922.png]]
- 