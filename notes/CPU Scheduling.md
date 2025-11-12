

https://chatgpt.com/share/6868c7e0-6208-8011-9572-0f5698aafb16

![[Pasted image 20250705120931.png]]
![[Pasted image 20250705121046.png]]
![[Pasted image 20250705121310.png]]
![[Pasted image 20250705121337.png]]
![[Pasted image 20250705121448.png]]
### Nonpreemptive Scheduling
![[Pasted image 20250705121733.png]]
### Preemptive Scheduling
**Preemptive scheduling** is a CPU scheduling method where the operating system can **interrupt (preempt)** a currently running process **and switch** the CPU to another process.
##### 💡 Key Idea:
> The OS **forcibly takes control of the CPU** from a process if a **higher-priority** or **ready** process needs it.

 A **race condition** occurs when **two or more threads or processes access shared resources** (like memory or files) **at the same time**, and the **final outcome depends on the unpredictable timing** of their execution.

This is especially dangerous in **preemptive scheduling**, where the OS can **interrupt a thread at any time** to let another thread run — even if it's in the middle of modifying a shared variable!

![[Pasted image 20250705122044.png]]

### Dispatcher
![[Pasted image 20250705122327.png]]
## Scheduling Criteria
![[Pasted image 20250705122647.png]]
### Optimization criteria for Scheduling
![[Pasted image 20250705123357.png]]
![[Pasted image 20250705123552.png]]
## First-Come,First-Serve Scheduling
![[Pasted image 20250705123847.png]]
0.1 is the throughput : 3 jobs completed over 30 time limit
turn around time cannot be calculated
![[Pasted image 20250705124313.png]]
p1 is compute bound process, p2 p3 are I/O bound process
Convoyt effect- whenever p2 or p3 go to the ready queue they see that there is a long cpu bound process before them in the queue
## Shortest-Job-First(SJF)
![[Pasted image 20250705124615.png]]
![[Pasted image 20250705125056.png]]
![[Pasted image 20250705125559.png]]

![[Pasted image 20250705125705.png]]
![[Pasted image 20250705125722.png]]
![[Pasted image 20250705130040.png]]
https://chatgpt.com/share/6868faed-dd30-8011-8360-c0d10b78e6ff

## Round Robin (RR)
![[Pasted image 20250706204904.png]]
https://chatgpt.com/share/686a9457-a2ec-8004-8466-18043bab36e3
![[Pasted image 20250706205557.png]]
![[Pasted image 20250706205833.png]]
![[Pasted image 20250706205948.png]]

## Priority Scheduling
![[Pasted image 20250706210444.png]]
![[Pasted image 20250706210811.png]]
![[Pasted image 20250706210856.png]]

## Combining Priority Scheduling and Round Robin
![[Pasted image 20250706211027.png]]
## Multilevel Queue
![[Pasted image 20250706211356.png]]
![[Pasted image 20250706211707.png]]
![[Pasted image 20250706211751.png]]

## Multilevel Feedback Queue
![[Pasted image 20250706212926.png]]
![[Pasted image 20250706215626.png]]
#### Examples
![[Pasted image 20250707203620.png]]






