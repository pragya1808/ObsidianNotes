- A program that is under execution is called process; process execution progresses in sequential fashion.
- One program can be of several processes
     - consider multiple users executing the same program
- ![[Pasted image 20250625192407.png]]
## Process Structure
- Process is more than the program code, which is sometimes known as the **text** section
- It also includes the current activity: 
     - The value of the **program counter**
     - The contents of the **processor's registers**
 - It also includes the process **stack** , which contains temporary data (such as function parameters, return addresses and local variables)
 - It also includes the **data section**, which contains global variables.
 - It may also include a **heap**, which is memory that is dynamically allocated during process run time.
- ![[Pasted image 20250625194029.png]]
- heap is for dynamic space
### Process State
- as a process executes, it changes states
     - new: the process is being created
         - (copy program from secondary storage to main memory, ready for execution)
         - it has to wait for CPU to be free as CPu must be doing some other week
     - ready: The process is waiting to be assigned to a prosecuter
	 - running: Instructions are being executed
     - waiting: The process is waiting for some event to occur
         - first process put on waiting state to wait for I/O event
         - next ready process put into running state by CPU scheduler  
         - every process is given some time quanta which when expired , that process is taken back to ready state using Interrupt and next process is given a chance
     - terminated: The process has finished execution
 - **Diagram of process state**
 - ![[Pasted image 20250625194907.png]]


### Process Control Block(PCB)
**Process Control Block (PCB)** is a data structure used by the operating system to store all the information about a specific process. It's like an identity and status card for each process, and it helps the OS manage and schedule processes efficiently.

- All the important information associated with process is stored here
- aka Task Control Block                                                                            
- ![[Pasted image 20250625200043.png]]
- Process state - running, waiting, etc.
- Program Counter - location of instruction to next execute
- CPU registers - contents of all process-centric registers
- CPU scheduling information - priorities, scheduling queue, pointers
- Memory-Management information - memory allocated to the process
- Accounting information - CPU used, clock time elapsed since start, time limits
- I/O status information - I/O devices allocated to process, list of open files
- ![[Pasted image 20250702202656.png]]
### Process Scheduling
- Maximise CPU usage
     - quickly switch processes into CPU for time sharing
 - Process "gives up" the CPU under  2 conditions
     - i/o request
     - after N units of time have passed
 - once a proces gives up it is added to the "ready queue"
 - Process Scheduler selects among available processes in the ready queue for next execution on CPU

### Scheduling Queues
- OS maintains scheduling queues of processes
- **Job Queue** - set of all processes in the system 
- **Ready Queue** - set of all processes residing in main memory, ready and waiting to execute
- **Device Queue** - set of processes waiting for an I/O device
- Processes migrate among the various queues
- ![[Pasted image 20250702203434.png]]
- ![[Pasted image 20250702203538.png]]
- ![[Pasted image 20250702203731.png]]

## Schedulers
![[Pasted image 20250625194907.png]]
- **Short term Schedulers(CPU scheduler)** -selects which process should be executed next and allocates a CPU
     - ready to running state
     - Sometimes the only scheduler in a system
     - it is invoked frequently(milliseconds)-> must be fas
 - **Long term Schedulers(job scheduler)** - selects which processes should be brought into the ready queue
     - it is invoked infrequently (seconds,minutes) -> may be slow
     - it controls *the degree of multiprogramming* (how many jobs in the system)
     - The **degree of multiprogramming** refers to the **number of processes loaded into the memory (RAM) at the same time** in a system.
     - If the degree of multiprogramming is 5, it means **5 processes** are in memory ready to be executed.
     - 🔻 If Degree of Multiprogramming is **Low**:
         - **CPU might be idle** if the current process is waiting for I/O
- ❌ **CPU might be idle** if the current process is waiting for I/O
 - Processes can be described as either:
     - I/O bound process - spends more time doing I/O than computations, many short CPU bursts
     - CPU-bound process - spends more time doing computations; few very long CPU bursts
     - ![[Pasted image 20250702205907.png]]
 - Long term scheduler strives for good *processing mix*
![[Pasted image 20250702205936.png]]
![[Pasted image 20250702210204.png]]

## Operations on Processes
- System must provide mechanisms for:
     - process creation
     - process termination
### Process Creation
- A process may create other processes
- Parent process create children processes , which, in turn create other processes, forming a tree of processes
- Generally, a process is identified and managed via a process identifier (pid)
- A tree of processes in UNIX
- ![[Pasted image 20250702210639.png]]
- Resource sharing among parents and children has 3 options:
     - parent and children share all resources
     - childrem share subset of parent's resources
     - parent and child share no resources
 - Execution option
     - parent and children excute concurrently
     - parens wait until children terminate
 - Address Space
     - child is duplicate of parent address space
     - child loads a program into the address space
 - UNIX examples
     - fork() system call creates new process
     - exec() system call used after fork() replaces the process' memory space with a new program
 - ![[Pasted image 20250702211148.png]]
 - ![[Pasted image 20250702213225.png]]
 - ![[Pasted image 20250702213325.png]]
## Process Termination
- A process terminates when it finishes executing it's final statement and it asks the OS to delete it by using the exit() system call
     - At that point, the process may return a status value(typically an integer) to it's parent process via the wait() system call
     - All the resources of the process are deallocated by the operating system.
 - A parent may terminate the execution of children processes using the abort() system call. Some reasons for doing so:
     - Children has exceeded allocated resources
     - Task assigned to child is no longer required
     - The parent is exiting and the OS does not allow the child to continue if the parent terminates, i.e. if a process terminates, then all it's children must also be terminated.
         - cascading termination: All children, grandchildren, etc. are terminated
         - The termination is initiated by the OS
 - The parent process may wait for termination of a child process by using the wait() system call. The call returns status information and the pid of the terminated process
      - pid=wait(&status);
  - if no parent waiting(did not invoke wait()) process is **zombie**
  - if parent terminated without invoking wait, process is *orphan*

## Interprocess Comunication
- Processes within a system may be independent or cooperating
     - Cooperating process can affect or be affected by other processes, including sharing data
     - Independent processes cannot affect other processes
 - Reasons for having cooperating processes
     - Information sharing
     - Computation speedup(multiple processes running in parallel)
     - Modularity
     - Convenience
 - Cooperating Processes need Interprocess Communication (IPC)
![[Pasted image 20250702214926.png]]
## Communication Models
- Two models of IPC
     - Shared memory
     - Message passing
- ![[Pasted image 20250702215051.png]]
### Shared Memory Systems
- An area of memory shared among the processes that wish to communicate
- The communication is under the control of the users processes not the OS
- Major issues is to provide mechanisms that will allow the user processes to synchronise their actions when they access shared memory
- ![[Pasted image 20250702220715.png]]
-  if the producer is fast, it will write onto that buffer and consumer will be taking from this buffer
- unbounded-no fixed size: producer will never be able to fill the buffer
- bounded-defined size; after some time producer will have to wait
- ![[Pasted image 20250704223718.png]]
- ![[Pasted image 20250704224049.png]]
- ![[Pasted image 20250704224131.png]]
### Message Passing Systems
- Mechanism for processes to **communicate** and to **syncronize** their actions
     - without resorting to shared variables
 - IPC facility provides  facilities
     - send(message)
     - recieve(messsge)
 - The message size is either fix or variable
 - ![[Pasted image 20250704225247.png]]
#### Implementation of Communication Link
- Physical:
     - shared memory
     - hardware bus
 - Logical:
     - Direct or Indirect
     - Synchronous or Asychronous
     - Automatic or explicit buffering
### Direct Communication
- Processes must name each other explicitly:
     - send(P,message)- send a message to process P
     - recieve(Q,message)-recieve a message from process Q
 - Properties of communication Link:
     - Links are established  automatically
     - A link is associated with exactly one pair of communicating pocesses
     - Between each pair there exists exactly one link
     - The link may be unidirectional, but is usually bidirectional
### Indirect Communication
- Messages are directed and recieved from mailboxes (also referred to as ports)
     - Each mailbox has a unique id
     - Processes can communicate only if they share a mailbox
 - Operations:
     - create a new mailbox(port)
     - send and recieve messages through mailbox
     - delete a mailbox
 - Primitives are defined as:
     - send(A,message): send a message to mailbox A
     - receive(A,message):recieve a message from mailbox A
 - Properties of Communication Link
     - Link established only if processes share a common mailbox/port
     - A link maybe associated with many processes
     - Each pair of processes may share several communication links
     - Links may be unidirectional or bidirectional
 - Issues:
     - Mailbox Sharing
          - P1,P2,and P3 share a mailbox A
          - P1 sends; P2 and P3 recieve
          - Who gets the message?
      - Solutions
          - Allow the link to be associated with atmost to processes(b/w p1 and p2 and b/w p1 and p3)
          - Allow only one process at a time to execute a recieve operation
          - Allow the system to select arbitrarily the reciever Sender is notified who the reciever was.
## Blocking and Non Blocking schemes
- ![[Pasted image 20250705000744.png]]
## Buffering
![[Pasted image 20250705001020.png]]
unbounded capacity is hypothetical situation
![[Pasted image 20250705001121.png]]
synchronisation becomes trivial because the buffer full buffer empty conditions are taken care of by the underlying message passing system that the OS supports
## Pipes(another IPC)
![[Pasted image 20250705001405.png]]
#### Ordinary Pipes
- Ordinary Pipes allow two process communication in standard producer-consumer style
- Producer write to one end (write end of pipe)
- Consumer reads from the other end (read end of the pipe)
- Ordinary pipes are unidirectional,allowing only one way communication
- if two way communication is required , two pipes must be used, with each pipe sending data in different directions
- ![[Pasted image 20250705001930.png]]
- Require parent-child relationship between communicationg processes
#### Ordinary pipes(UNIX implementation)
![[Pasted image 20250705002028.png]]
![[Pasted image 20250705002152.png]]

### Names Pipes
- More poweful than ordinary pipes
- Communication is birdirectional
- No parent child relationship necessary for communication processes
- provided on both windows and UNIX

### Communications in Client Server Systems
- sockets
- Remote Procedure Calls
- Remote method Invocation(Java)

### Sockets
- ![[Pasted image 20250705002517.png]]
- Socket Communication system![[Pasted image 20250705002828.png]]

### Remote Procedure Calls
https://chatgpt.com/share/6868251c-f85c-8011-ba16-2d750d57a3c0
![[Pasted image 20250705003047.png]]
![[Pasted image 20250705003255.png]]
##### Execution of RPC
![[Pasted image 20250705003645.png]]
A **daemon** (pronounced _dee-muhn_) is a **background process** that runs **without direct user interaction**. It typically starts when the operating system boots and continues running to perform **system or network services**.
##### 🔧 In Simple Terms:
A **daemon** is like a **silent helper program** in the background.  
It waits for events, performs tasks, or manages resources without needing to be started manually every time.


A **thread** is the **smallest unit of execution** within a process.  
You can think of it as a **lightweight sub-process** that shares the same memory and resources of the parent process but **runs independently**.

### Memory Layout of a C program
![[Pasted image 20250705004239.png]]
argc argv are activation record



![[Pasted image 20250705004342.png]]
