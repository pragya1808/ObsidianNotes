## Concepts Covered
- Overview
- Multicore Programming
- MUltithreading Models
- Thread LIbraries
- IMplicit Threading
- Threading Issues

### Motivation
![[Pasted image 20250705004722.png]]
The **kernel** is the **core part of an operating system (OS)**.  
It acts like a **bridge between the hardware and software** of a computer
in single threaded kernel, we cannot do multiple jobs at once
advantage of single threaded kernel is synchronisation problem will be solved
two peocesses should not be allowed to access the process table at the same time


Each thread can see the data stack of all other threads but cannot manipulate any other stack except it's own
![[Pasted image 20250705005232.png]]
### Multithreaded Server Architecture
![[Pasted image 20250705103522.png]]
### Benefits
- **Responsiveness** - May allow continued execution if part of process is blocked, ispecially important for user interfaces
- **Resource Sharing** - threads share resources of process, easier than shared memory or message passing(in case of processes)
- **Economy** - cheaper than process creation, thread switching lower over head the context switching 
- **Scalability** - process can take advantage of multi process architecture


## Multicore Programming
- **Multi-CPU systems**. Multiple CPUs are placed in the computer to provide more computing performance.
- ![[Pasted image 20250705105041.png]]
- **Multicore systems**. Multiple computing cores are placed on a single processing chip where each core appears as a separate CPU to the operating system.
- ![[Pasted image 20250705105022.png]]
- Multithreaded programming provides a mechanism for more efficient use of these multiple computing cores and improved concurrency.

- Consider an application with four threads
     - On a system with multiple cores, concurrency means that some threads can run in parallel, because the system can assign a separate thread to each core.

- There is a fine but clear distinction between **concurrency** and **parallelism**
- A **concurrent** system supports more than one task by allowing all the tasks to make progress
- (eg. one host talks to one guest then another then third guest then again goes to talk to first guess)
- In contrast, a system is **parallel** if it can perform more than one task simultaneously
- (eg. two hosts talking to one guest each)
- Thus, it is possible to have concurrency without prallelism.
###### Types of Parallelism
- **Data Parallelism** : distributes subsets of same data across multiple cores, same operation is done on each.
- `a[1], a[2] ,a[3]` etc assigned to different cores, same operation done
- ![[Pasted image 20250705110001.png]]
- **Task** **Parallelism**: distributing threads/tasks across cores, each thread performing unique operation. Different threds ma be operating on same or different data.
- ![[Pasted image 20250705110119.png]]
- ![[Pasted image 20250705111733.png]]
- As number of threads grows, so does architectural support for threading
     - CPUs have cores as well as *hardware threads*
     - eg. Oracle SPARC T4 with 8 cores, and 8 hardware threads per core.


![[Pasted image 20250705110155.png]]

### Concurrency vs Parallelism
- Concurrency on single core system ![[Pasted image 20250705110445.png]]
- Parallelism in multi core system![[Pasted image 20250705110544.png]]
### Amdahl's Law
- Identifies Performance gains from adding additional cores to an application that has both serial and parallel components
- *N* processing cores and *S* is serial portion![[Pasted image 20250705110944.png]]
- ie, If an application is 75% parallel and 25% serial, moving from 1 to 2 cores results in speedup of 1.6 times (an application cannot be 100% parallel, there is always some inherent serial behaviour)
- As N approaches infinity, speedup approaches 1/S
- **Serial portion of an application has dispropotionate effect on performance gained by adding additional cores**
- This law givs the theoratical upper limit on the degree of speedup you can achieve and may not be accurate with contemporary multicore systems as they are much more complex
- ##### Figure Amdahl![[Pasted image 20250705111510.png]]

### User and Kernel Threads
- Support for threads may be provided at 2 different levels:
     - **User Threads** - are supported above the kernel and are managed without kernel support, primarily by user-level threads library.
     - **Kernel Threads** - are supported and managed directly by the OS
 - Virtually all contemporary systems support kernel threads:
     - Windows, Linux, Mac OS![[Pasted image 20250705112247.png]]
#### Relationship b/w User and Kernel Threads
##### One-to-One
- Each user level thread maps to a single kernel thread
- Creating a user-level thread creates a kernel thread
- More concurrency than Many-to-One
- Number of threads per process sometimes restricted due to overhead![[Pasted image 20250705112621.png]]
- eg. linux, windows
#### Many-to-One
- Many user-level threads mapped to a single kernel thread
- One thread blocking causes all to block
- Multiple threads may not run in parallel on multicore system becuse only one may be in kernel at a time
- ![[Pasted image 20250705113204.png]]
#### Many-to-Many
 - Allows many userl level threads to me mapped to many kernel level threads
 - Allows the OS to create sufficient no. of kernel threads
 - Solaris prior to ver9, Windows with the threadfiber package
 - ![[Pasted image 20250705113358.png]]
### Thread Libraries
- Provide programmer with API for creating and managing threads
- Two primary ways of implementing
     - Library entirely in user space
     - Kernel-level library supported by OS
 - **3 Primary thread libraries**
     - POSIX Pthreads
     - Windows threads
     - Java threads
#### Pthreads
- May be provided either as user-level or kernel level
- A POSIX standard(IEEE 1003.1c)API for thread creation and emplementation
- *specification*, not *impelentation*
- API specifies behaviour of the thread library, implementation is up to development of library
- Common in UNIX operating systems(Solaris, Linux,Mac OS X)![[Pasted image 20250705114013.png]]
- ![[Pasted image 20250705114145.png]]
- ![[Pasted image 20250705114220.png]]
#### Pthread Code for joining 10 Threads
- the summation program in the prev slides creates a single thread![[Pasted image 20250705114544.png]]
### Threading Issues
- Semantics of fork() and exec() system calls
- Signal handling: synchronous and asynchrounous
- Thread local storage
- Schedular activations
##### Semantics of fork() and exec() system calls
https://chatgpt.com/share/6868c831-6380-8011-9e4b-81b8550dc283
- Does fork() duplicate only the calling thread or all threads
- some unix systems have 2 versions of fork![[Pasted image 20250705114924.png]]
- exec() usually works as normal -  replace the running process including all threads
#### Signal Handling
![[Pasted image 20250705115121.png]]
![[Pasted image 20250705115232.png]]
#### Thread Cancellation
![[Pasted image 20250705115335.png]]
![[Pasted image 20250705115435.png]]![[Pasted image 20250705115435 1.png]]

#### Pthread Cancellation
![[Pasted image 20250705115518.png]]
![[Pasted image 20250705115531.png]]
![[Pasted image 20250705115947.png]]
#### Thread Local Storage
![[Pasted image 20250705120110.png]]

## Schedular Activations
![[Pasted image 20250705120308.png]]
![[Pasted image 20250705120352.png]]


![[Pasted image 20250705120409.png]]
