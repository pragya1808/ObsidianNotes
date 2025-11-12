

**** All types of managements - Book kholo aur 5-5 points sbke ratto****

# PROCESS and THREADS

Process is the “program under execution”
Thread is the unit of execution in process.
A process can contain one to many threads in it.
Basically Process is a big program written in high level language and threads are different functions written in it.
Eg. Running MS Word is a process and there are different functions for
- Taking keyboard input
- Spell Checking
- Autosaving in background
These all are threads.

# Process State

![[Pasted image 20250918194125.png]]


# Process Control Block ( PCB )

Each process is represented in the operating system by a process control block (PCB)—also called a task control block. It contains many pieces of information associated with a specific process, including these:

- Process state - The state may be new, ready, running, waiting, halted, and so on.
- Program counter - The counter indicates the address of the next instruction to be executed for this process.

- ![[Pasted image 20250918194155.png]]

- CPU registers. The registers vary in number and type, depending on the computer architecture. They include accumulators, index registers, stack pointers, and general-purpose registers, plus any condition-code information. Along with the program counter, this state information must be saved when an interrupt occurs, to allow the process to be continued correctly afterward when it is rescheduled to run.
- CPU-scheduling information. This information includes a process priority, pointers to scheduling queues, and any other scheduling parameters.
- Memory-management information- information may include such items as the value of the base and limit registers and the page tables, or the segment tables, depending on the memory system used by the operating system.
- Accounting information. This information includes the amount of CPU and real time used, time limits, account numbers, job or process numbers, and so on.
- I/O status information. This information includes the list of I/O devices allocated to the process, a list of open files, and so on.

# PROCESS SCHEDULING

The aim is to utilize CPU to it’s fullest ..The CPU should not become idle

## Scheduling Queues

Job Queue - As process enters the system ,they are put into a large job queue which consists all the processes in the system

Ready Queue - The processes that are residing in main memory and are ready and waiting to be executed are kept on a list called READY QUEUE

![[Pasted image 20250918194212.png]]

There could be 3 cases CPU can work on processes

- A simple process from ready queue goes to CPU and gets executed
- The process from ready queue goes to CPU but at that point an interrupt occurs and a process of higher priority is required to be first executed then current process goes into ready queue again and CPU stores registers and other data (context switching) of this process in it’s PCB
- If the process requires I/O for it’s execution and that time I/O is used somewhere else then the process has to wait in I/O waiting queue …. In such case the next process from ready queue starts executing in CPU and once the earlier process gets it’s I/O then it comes in ready queue again . Further which process executes depend on the Algos the CPU is following
- Context Switching
- ![[Pasted image 20250918194236.png]]
### When Context Switching occurs CPU switches from first process to second so CPU becomes idle as it is not processing anything between this time period hence it is a pure overhead (Costly)

# SEE IPC, Operation on process, SOCKETS ACC. TO SYLLABUS

# CPU SCHEDULING

In a single processor system if the executing process wants to access I/O devices then CPU sits idle till the process gets I/O and then further start executing so here a lot of time gets wasted while process gets I/O hence concept of multiprogramming was introduced which emphasized that CPU shouldn’t remain idle to max it’s utilization hence when a process waits for I/O start executing other processes.
![[Pasted image 20250918194314.png]]

![[Pasted image 20250918194343.png]]


(DONE IN PROCESS STATE) CPU-scheduling decisions may take place under the following four circumstances:

1. When a process switches from the running state to the waiting state (for example, as the result of an I/O request or an invocation of wait() for then termination of a child process)
2. When a process switches from the running state to the ready state (for example, when an interrupt occurs)
3. When a process switches from the waiting state to the ready state (for example, at completion of I/O)
4. When a process terminates
![[Pasted image 20250918194417.png]]

## SCHEDULING CRITERIA

- CPU utilization. We want to keep the CPU as busy as possible. Conceptually, CPU utilization can range from 0 to 100 percent. In a real system, it should range from 40 percent (for a lightly loaded system) to 90 percent (for a heavily loaded system). (CPU utilization can be obtained by using the top command on Linux, macOS, and UNIX systems.)
- Throughput. If the CPU is busy executing processes, then work is being done. One measure of work is the number of processes that are completed per time unit, called throughput. For long processes, this rate may be one process over several seconds; for short transactions, it may be tens of processes per second.
- Turnaround time. From the point of view of a particular process, the important criterion is how long it takes to execute that process. The interval from the time of submission of a process to the time of completion is the turnaround time. Turnaround time is the sum of the periods spent waiting in the ready queue, executing on the CPU, and doing I/O.
- Waiting time. The CPU-scheduling algorithm does not affect the amount of time during which a process executes or does I/O. It affects only the amount of time that a process spends waiting in the ready queue. Waiting time is the sum of the periods spent waiting in the ready queue.
- Response time. In an interactive system, turnaround time may not be the best criterion. Often, a process can produce some output fairly early and can continue computing new results while previous results are being output to the user. Thus, another measure is the time from the submission of a request until the first response is produced. This measure, called response time, is the time it takes to start responding, not the time it takes to output the response.

# ALGORITHMS

## FCFS (First Come First Served)

Non-preemptive Algorithm

First to come in Ready Queue gets executed first

### 🔹 Tie-Breaker in FCFS

**Order in the ready queue (arrival sequence)**

- If multiple processes come at the same arrival time, the one that is **listed first (or entered first)** in the ready queue is chosen.
- So, effectively, it depends on **the input order** given to the system.

*Not a fair approach because if a long process comes in queue first then it gets executed first and the smaller ones have to wait. This is also called CONVOY effect.

### 🔹 Definition

The **convoy effect** happens when **a long (CPU-bound) process holds the CPU**, and all the shorter (I/O-bound) processes have to **wait in the ready queue** until the long one finishes.

This leads to **poor CPU utilization** and **delays for short processes**, even though many could have finished quickly.

---

### 🔹 Example

Suppose we have three processes:

- **P1**: CPU burst = 20 ms
- **P2**: CPU burst = 2 ms
- **P3**: CPU burst = 3 ms

Using **FCFS (First-Come, First-Served)** scheduling:

- If P1 comes first → it occupies the CPU for 20 ms.
- Meanwhile, P2 and P3 are stuck waiting, even though they could finish in just a few milliseconds.
- Once P1 completes, P2 and P3 finally execute.

👉 Here, the **short processes are forced to "convoy" behind the long one.**

### 🔹 Why it happens?

- In **non-preemptive scheduling** (like FCFS, non-preemptive SJF), once a process gets CPU, it cannot be interrupted until it finishes.
- If that process is long, all others wait → **convoy effect**.

### 🔹 Solution / How to Avoid

1. **Use preemptive scheduling** (e.g., SRTF, Round Robin, Priority Scheduling).
    - These allow shorter or interactive processes to interrupt long ones.
2. **Time-sharing systems** → divide CPU into small time slices (avoids long monopolization).

### Do all CODES (Only for labs and interviews)

[FCFS Code](https://www.notion.so/FCFS-Code-270c7a73bd988150be0ec3c2b7b7b8b8?pvs=21)

## Other Algos

[Microsoft OneDrive](https://1drv.ms/u/c/bed69bb56f4c183c/Ec8cfFD8X0VHt7liTp-r_IgBza0bgzczJ7s2srBgO030YQ)

## MULTI-LEVEL QUEUE SCHEDULING

![image.png](attachment:fbc0051a-c9ac-4f4e-b7da-30e57b564673:image.png)

![image.png](attachment:893af0f8-c060-44a8-9c17-c76647d58778:image.png)

## Multi-Level Feedback Queue Scheduling

[https://youtu.be/1KLuC0knvs8?si=-oTuaOzxlAdkMwne](https://youtu.be/1KLuC0knvs8?si=-oTuaOzxlAdkMwne)

## Practice questions

[https://youtu.be/g6QjVDyGgSE?si=Pfe4nc1bG_HGkRe9](https://youtu.be/g6QjVDyGgSE?si=Pfe4nc1bG_HGkRe9)

# 7. Process Synchronization

[Process Synchronization_compressed.pdf](attachment:606eb91f-8fcb-4033-9f02-9be45786e5b5:Process_Synchronization_compressed.pdf)

[https://youtu.be/FYUi-u7UWgw?si=nfwpohL8PsID4uz8](https://youtu.be/FYUi-u7UWgw?si=nfwpohL8PsID4uz8)

# MONITORS??

# DO PRACTICE QUESTIONS FROM NESO

# ***IMPORTANT

![image.png](attachment:d62ea0d2-6508-4d51-bada-16989a90efa1:image.png)

# 🔹 Types of Schedulers in CPU

The **scheduler** decides which process should run and when. There are mainly **three types** of schedulers:

---

## 1. **Long-Term Scheduler** (Job Scheduler)

- **Role:** Controls the degree of multiprogramming (how many processes stay in memory).
- **When:** Runs **less frequently**.
- **What it does:**
    - Selects **processes from job pool (disk)** → loads them into **main memory** → ready queue.
    - Decides whether a process will be **I/O-bound** or **CPU-bound** (balance needed).

✅ Example:

- If too many CPU-bound processes are admitted → CPU gets busy but I/O devices remain idle.
- If too many I/O-bound processes are admitted → CPU stays idle.
- Long-term scheduler balances this.

---

## 2. **Medium-Term Scheduler**

- **Role:** Improves process mix and resource utilization.
- **When:** Runs **occasionally** (not as frequent as short-term).
- **What it does:**
    - Can **suspend (swap out)** a process from memory → put it back to disk (ready-suspended queue).
    - Can later **resume (swap in)** the process.

✅ Example:

- If system is overloaded → medium-term scheduler may **suspend** some processes (especially those waiting for I/O) to free memory.
- Later, it may **resume** them when resources are free.

---

## 3. **Short-Term Scheduler** (CPU Scheduler)

- **Role:** Decides which process from the **ready queue** gets CPU next.
- **When:** Runs **very frequently** (milliseconds).
- **What it does:**
    - Selects the **ready process** that will be executed next by the CPU.
    - Uses algorithms like **FCFS, SJF, Priority, Round Robin, Multilevel Queue**.

✅ Example:

- If 4 processes are ready in memory → short-term scheduler picks one for CPU execution.

# FORK() AND EXEC() CALLS

[https://youtu.be/IFEFVXvjiHY?si=KIRcO1fzhq0lPN5S](https://youtu.be/IFEFVXvjiHY?si=KIRcO1fzhq0lPN5S)

CODE YAAD KRLENA