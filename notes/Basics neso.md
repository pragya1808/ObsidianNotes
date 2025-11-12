

# BASICS (Must be read before starting)

# 0.What is Operating System?

An operating system is software that manages a computer’s hardware. It also provides a basis for application programs and acts as an intermediary between the computer user and the computer hardware.

# 1.Basics

### 1.1.What operating systems do?

A computer system can be divided roughly into four components:

1. The hardware: - The central processing unit (CPU), the memory, and the input/output (I/O) devices—provides the basic computing resources for the system.
2. The application programs: - Word processors, spreadsheets, compilers, and web browsers—define the ways in which these resources (Hardware) are used to solve users’ computing problems.
3. The operating system: - The operating system controls the hardware and coordinates its use among the various application programs for the various users.
4. A user: - The human or other system that requests and uses the computer’s resources to accomplish a task.

![[Pasted image 20250918192851.png]]

### 1.2.Evolution of operating system

- Computing started as an experiment to determine what could be done and quickly moved to fixed-purpose systems for military uses, such as code breaking and trajectory plotting, and governmental uses, such as census calculation.
- Those early computers evolved into general-purpose, multifunction main frames, and that’s when operating systems were born.
- In the 1960s, Moore’s Law predicted that the number of transistors on an integrated circuit would double every 18 months, and that prediction has held true.
- Computers gained in functionality and shrank in size, leading to a vast number of uses and a vast number and variety of operating systems.

The most common definition is that the OPERATING SYSTEM is the one program running at all times on the computer—usually called the KERNEL (Kernel is a code program). Along with the kernel, there are two other types of programs:

SYSTEM PROGRAMS which are associated with the operating system but are not necessarily part of the kernel.

APPLICATION PROGRAMS which include all programs not associated with the operation of the system.

# 2.Computer-System Organization

- A modern general-purpose computer system consists of one or more CPUs and a number of device controllers connected through a common bus that provides access between components and shared memory.
- Each device controller is in charge of a specific type of device (for example, a disk drive, audio device, or graphics display).
- The CPU and the device controllers can execute in parallel, competing for memory cycles.
- To ensure orderly access to the shared memory, a memory controller synchronizes access to the memory.

# BASICS

# BASICS (Must be read before starting)

# 0.What is Operating System?

An operating system is software that manages a computer’s hardware. It
also provides a basis for application programs and acts as an intermediary
between the computer user and the computer hardware.

# 1.Basics

### 1.1.What operating systems do?

A computer system can be divided roughly into four components: 

1. The hardware: - The central processing unit (CPU), the memory, and the
input/output (I/O) devices—provides the basic computing resources for the
system.
2. The application programs: - Word processors, spreadsheets, compilers, and web browsers—define the ways in which these resources (Hardware) are used to solve users’ computing problems.
3. The operating system: - The operating system controls the hardware and coordinates its use among the various application programs for the various users.
4.  A user: - The human or other system that requests and uses the computer’s resources to accomplish a task.

![image.png](attachment:8fabbc6b-2e45-44e9-b885-5aa8b69317d6:image.png)

### 1.2.Evolution of operating system

- Computing started as an experiment to determine what could be done and quickly moved to fixed-purpose systems for military uses, such as code breaking and trajectory plotting, and governmental uses, such as census calculation.
- Those early computers evolved into general-purpose, multifunction main frames, and that’s when operating systems were born.
- In the 1960s, Moore’s Law predicted that the number of transistors on an integrated circuit would double every 18 months, and that prediction has held true.
- Computers gained in functionality and shrank in size, leading to a vast number of uses and a vast number and variety of operating systems.

The most common definition is that the OPERATING SYSTEM is the one program running at all times on the computer—usually called the KERNEL (Kernel is a code program). Along with the kernel, there are two other types of programs: 

SYSTEM PROGRAMS which are associated with the operating system but are not necessarily part of the kernel.

APPLICATION PROGRAMS which include all programs not associated with the operation of the system.

# 2.Computer-System Organization

- A modern general-purpose computer system consists of one or more CPUs and a number of device controllers connected through a common bus that provides access between components and shared memory.
- Each device controller is in charge of a specific type of device (for example, a disk drive,
audio device, or graphics display).
- The CPU and the device controllers can execute in parallel, competing for memory cycles.
- To ensure orderly access to the shared memory, a memory controller synchronizes access to the memory.

![image.png](attachment:76ae5b4e-9f97-4aa4-ac38-91c238ec31cb:image.png)

### 2.1.Important Terminologies: -

- Bootstrap Program: -
    - Initial Program that runs when a computer is started/rebooted
    - Stored in ROM
    - It must know how to load OS and execute the system
    - It must locate and load OS KERNEL into the memory
- Interrupt: -
    - Hardware may trigger an interrupt at any time by sending a signal to the CPU, usually by way of the system bus. (There may be many buses within a computer system, but the system bus is the main communications path between the major components.)
    - When the CPU is interrupted, it stops what it is doing and immediately transfers execution to a fixed location. The fixed location usually contains the starting address where the service routine for the interrupt is located. The interrupt service routine executes; on completion, the CPU resumes the interrupted computation.
    - SERVICE ROUTINE: - A special block of code in the operating system (or firmware) that runs in response to an **interrupt** — an event that signals the CPU to temporarily pause what it’s doing and handle the event.
    - SYSTEM CALL/ MONITOR CALL: - Software too can trigger an interrupt by executing a special operation called System Call.

# 3.STORAGE STRUCTURE

![[Pasted image 20250918192914.png]]

The top four levels of memory in the figure are constructed using semiconductor memory, which consists of semiconductor-based electronic circuits. NVM devices, at the fourth level, have several variants but in general are faster than hard disks. The most common form of NVM device is flash memory, which is popular in mobile devices such as smartphones and tablets. Increasingly, flash memory is being used for long-term storage on laptops, desktops, and
servers as well.

### 3.1.Overview

- Registers only store bits hence have the lowest memory and hence fastest access time
- Volatile Storage: - Loses it’s content when power is removed
- Non-Volatile Storage: - Retains it’s contents even when power is removed
- EXCEPTION : - In main memory there’s a part which is non-volatile called NVRAM i.e. Non-Volatile Random Access Memory

### 3.2. RAM (EACH SENTENCE IS IMPORTANT)

Random Access Memory is the memory which is used by program when it is being executed.

RAM is like your desk space while working. A bigger desk (more RAM) means you can keep more books and papers (programs and data) open at once without having to go back to the bookshelf (slow hard disk/SSD).

- **RAM access time** (the time it takes to read/write a value in memory) is determined by the **type** and **speed** of the RAM (e.g., DDR4 3200 MHz, DDR5 5600 MHz), not by how many gigabytes it has.
- If you upgrade from 8 GB to 16 GB of the *same* RAM type and speed, access time basically stays the same — you just have more “workspace.”
- What *does* make things slower is when the OS runs out of RAM and starts using your hard drive/SSD as **virtual memory**. That’s thousands of times slower than RAM.

So in short:

- **More RAM** = more apps open without slowdown.
- **Access time** stays the same unless you also change RAM speed or type.
- **Too little RAM** = big slowdown from swapping to disk.

Question)  Assume I am searching something in ram so if there will be less size of ram searching will it be faster?

ANSWER:-

### **Why “search” in RAM doesn’t slow down with size**

- RAM is **random access** — the “RA” in its name.
- Every memory location has a unique **address** (like a house number).
- When the CPU wants data from RAM, it sends the address to the memory controller, and the data is fetched in **the same time** no matter if the RAM is 4 GB or 64 GB.
- There’s no “looking through each byte” — the hardware goes directly to the location.

# 4.I/O STRUCTURE

### 4.1 Terms: -

- **Local Buffer**

A **local buffer** is a small, temporary memory area (usually in the **device controller** or inside the kernel) used to hold data **in transit** between the CPU/memory and the device.

Think of it as a “waiting room” where data can sit before it’s processed or transferred.

- Registers

Registers here are **special memory locations inside the device controller** (not the CPU’s general-purpose registers) that the CPU or driver uses to **control the device or read status**.

**Types:**

1. **Data register** – holds a byte/word of data being transferred (in PIO mode).
2. **Status register** – tells the CPU if device is ready, busy, error, etc.
3. **Control register** – lets CPU send commands (e.g., “start read from sector 100”).
4. **Address/length registers** – store DMA target address and number of bytes to transfer.

- Device Driver

Main **job** of a device driver is to **pass values to the device controller’s registers** (and read them back) so that the controller knows **what to do**, **where to put data**, and **how much data to handle**.

- PCIe

**PCIe** stands for **Peripheral Component Interconnect Express** — it’s basically the **super-highway** that connects your CPU (and RAM) to high-speed devices like:

- Graphics cards (GPUs)
- SSDs (NVMe drives)
- Network cards
- Capture cards
- Special accelerators (AI, FPGA, etc.)

### 4.2 Important Points (Do Properly)

- In Operating system for each device controller there is a device driver whose main function is to provide an interface for device and operating system.
- Each device controller has a local buffer storage and a set of special purpose registers
- For smaller amounts of data generally the path is
    
    CPU (system call) → Device→ CPU→ Main Memory
    
    But for larger amounts of data the path chosen is 
    
    CPU (system call) → Device → Main Memory {using DMA (Direct Memory Access)}
    
- **IMPORTANT**

When the action is completed device controller raises an interrupt in CPU to finish the system call. The first path uses CPU as the path to access memory which passes 1 byte at 1 time whereas the second path transfer a whole block of data between memory and device. So, first path raises an interrupt per byte whereas second one raises an interrupt per block hence second path is more efficient.

### 4.3 Paths and components (using DMA)

**OUTPUT PATH**

**Example: Writing "Hello" to an SSD**

We’ll assume the SSD is connected via PCIe, has a controller with registers and a local buffer, and supports DMA.

**SSD is the device here**

**SSD is the device here**

---

### **Step-by-step:**

### **Step 1 – CPU → Device Driver**

Your program calls:

```c
write(fd, "Hello", 5);

```

- This causes a system call into the kernel.
- The **device driver** for the SSD gets control.
- The driver’s job: convert your request into something the SSD controller understands.

---

### **Step 2 – Device Driver → Controller Registers**

- The driver writes **control registers** inside the SSD controller over PCIe:
    - **Command Register**: e.g., “WRITE_BLOCK”
    - **Address Register**: DMA starting address in RAM where “Hello” is stored.
    - **Length Register**: number of bytes to transfer (5 bytes here).
    - **LBA Register**: the Logical Block Address on the SSD where data should be written.

*(This is a **register write**, not data transfer yet.)*

---

### **Step 3 – Controller Fetches Data from Main Memory**

- The **controller** sees the command in its registers.
- It uses its **DMA engine** to pull 5 bytes from your RAM buffer into its **local buffer** without bothering the CPU.

---

### **Step 4 – Local Buffer → Device**

- The **local buffer** in the controller now contains “Hello”.
- The controller sends this data to the **flash memory chips** inside the SSD, handling wear leveling, error correction, etc.
- The driver doesn’t care about this internal flash logic — that’s the controller’s job.

---

### **Step 5 – Completion Interrupt**

- When the write finishes, the controller raises an **interrupt**.
- The driver’s interrupt handler runs, marking the write as complete.
- The `write()` system call returns to your program.

**Relationships in this example**

```
CPU (program)
   ↓ system call
Device Driver  →  writes to →  Controller Registers
Controller     →  moves data →  Local Buffer
Local Buffer   →  sends data →  SSD device (flash chips)

```

- **Device driver** only talks to the **controller** via register access.
- The **controller** is the one that actually talks to the **device hardware** and moves the data.
- **Local buffer** is just a temporary staging area in the controller to absorb timing differences between PCIe DMA and flash write speed.

**INPUT PATH**

**Example: Reading “Hello” from an SSD**

We’ll assume:

- SSD is connected via PCIe
- It has a controller with **registers** and a **local buffer**
- It supports **DMA** for fast transfers

---

### **Step-by-step:**

### **Step 1 – CPU → Device Driver**

Your program calls:

```c
read(fd, buf, 5);

```

- This triggers a **system call** into the kernel.
- The kernel’s **device driver** for the SSD gets the request.
- The driver needs to tell the SSD **what data to read** and **where in RAM to put it**.

---

### **Step 2 – Device Driver → Controller Registers**

- The driver writes to the SSD controller’s **control registers**:
    - **Command Register**: “READ_BLOCK”
    - **LBA Register**: which logical block to read from
    - **Length Register**: number of bytes to read (5 here)
    - **Address Register**: physical RAM address where the data should be stored

*(Again — at this point, only register writes are happening; no file data yet.)*

---

### **Step 3 – Controller Reads from Device**

- The SSD **controller** fetches data from the **flash chips** on the SSD.
- It first places that data into its **local buffer** (a small RAM on the controller board).

---

### **Step 4 – Local Buffer → Main Memory**

- The controller uses **DMA** to transfer the data from its local buffer to the RAM address given in the registers.
- CPU doesn’t have to copy the bytes; it just waits (or does other work) until the DMA finishes.

---

### **Step 5 – Completion Interrupt**

- Once DMA completes, the controller raises an **interrupt**.
- The driver’s **interrupt handler** runs, marks the read as complete, and wakes the process waiting for data.

---

### **Step 6 – Return to User**

- The kernel copies data to the program’s buffer (if needed) and returns from `read()`.
- Your `buf` now contains “Hello”.

---

## **Relationships in this example**

```
CPU (program)
   ↓ system call
Device Driver  → writes to → Controller Registers
Controller     → gets data from → SSD Device
SSD Device     → sends to → Local Buffer
Local Buffer   → DMA → Main Memory (RAM)

```

- **Device driver** never directly touches SSD flash chips.
- **Controller** is the one that “talks” to the device and moves data.
- **Local buffer** is a staging area to match device speed with memory transfer speed.

# 5. Computer System Architecture

## 5.1. Single Processor Systems

- **Only one CPU core** executes instructions.
- The CPU uses **time-sharing**:
    1. Run video editing task for a slice of time.
    2. Pause it and switch to rendering.
    3. Pause rendering and handle OS/music tasks.
- In a **single processor system**, there’s only **one brain** doing all the work, so it **cannot** truly do two things at the same time. Instead, it uses **time slicing**:

**Example: Video Editing While Rendering 3D Graphics**

Imagine you’re a content creator:

- You’re **editing a 4K video** in Adobe Premiere Pro.
- At the same time, your 3D software (like Blender) is **rendering a scene**.
- Meanwhile, your OS is running background tasks: antivirus scan, music player, browser tabs, etc.

**How it works**

1. The CPU gives a **tiny time slot** (like a few milliseconds) to the music player.
2. Then it quickly **switches** to the video editing program.
3. Then it switches to browser tasks, OS work, etc.
4. It keeps repeating this cycle **thousands of times per second**.

Because the switch happens so fast, our brain **perceives** it as things happening at the same time — but in reality, it’s just **very fast multitasking**, not parallel execution.

**DISADVANTAGES: -**

- If the time slot dedicated for a task wasn’t enough then the program would show lag
- Since there’s only single processor if it get’s harmed then other processes would also not work.

## 5.2. Multiprocessor Systems

- Multiple CPUs (or cores) work **truly in parallel**.
- Task allocation might look like:
    - Core 1–4 → Dedicated to rendering
    - Core 5–6 → Handle video editing UI and processing
    - Core 7 → Run OS background tasks
    - Core 8 → Handle I/O like reading/writing to SSD
- Benefits:
    1. **No waiting for CPU time** — tasks run concurrently.
    2. **Better responsiveness** — editing remains smooth even while rendering.
    3. **Higher throughput** — total work done per second is much higher.
    4. **Specialization** — some cores can be optimized for specific workloads (e.g., GPU communication, AI inference).
    5. Reliability — If one core gets harmed still there would be other leftover cores that would keep the work going though the speed may get bit affected.
    
    ### 5.2.1 Types of multiprocessor systems
    
    | Symmetric | Asymmetric |
    | --- | --- |
    | All processors are equal | Follows Master Slave theorem i.e. **Processors are not equal** — one is the **master i.e. it is in HotStandby mode**, others are **slaves**. |
    | Shared workload i.e. Since all cores are equal any core can do any work  | Slaves might be specialized |
    | **Operating System** decides which core gets which work to get but  | Master CPU handles OS and scheduling. Slave processors handle specific jobs (e.g., GPU for graphics, DSP for audio).  |
    | Processors can communicate through each other | Slaves may not directly communicate with each other — all coordination goes through master. |

## 5.3. Clustered System

- NOT ONLY CPU’s or cores these systems include full fledge cluster of systems which further include many CPUs and cores.
- Hence, they provide very high availability cuzz if any one core fucks out still there would be a lot of cores that would still be working.

![[Pasted image 20250918193121.png]]

# 6. OS OPERATIONS (IMPORTANT)

## 6.1 Multiprogramming vs Multi-tasking (Time - Sharing)

### Multiprogramming

In **multiprogramming**, the whole idea is:

> While one program is waiting for I/O, give the CPU to another program so CPU never sits idle.
> 

---

Let’s say we have **two programs**:

- **Program A**: needs to read data from disk.
- **Program B**: does calculations.

### **Without multiprogramming**

1. Program A starts.
2. It requests disk read (I/O).
3. CPU waits doing nothing until disk read is done. (Big waste)

---

### **With multiprogramming**

- **Program A** starts running on CPU.
- A requests I/O (e.g., read from SSD).
- CPU sends the request to the **device driver**, which passes it to the **device controller**.
- Device controller starts the I/O operation **independently** of CPU.
- CPU switches to **Program B** (because A is now waiting).
- When A’s I/O is done, the **device controller** triggers an **interrupt** to CPU.
- CPU pauses B (after finishing current instruction) and **runs the interrupt service routine (ISR)**.
- ISR tells OS: “A’s I/O is done, it’s ready to run again.”
- OS scheduler decides when to switch back to A.

### Multi-tasking or Time-Sharing

**Goal:** Provide interactive use of the computer to multiple users simultaneously.

- **How it works:**
    - Multiple users/programs share CPU **by small time slices**
    - CPU switches so fast between programs that it looks like they run **at the same time**.
    - Enables **interactive systems** — user can type, click, see results instantly.
- **User perspective:**
    - Designed for **responsiveness**.
    - Common in **modern OS** (Windows, Linux, macOS).

**Example:**

- You’re typing in Google Docs, while music plays, and downloads run.
- CPU gives a tiny slice to Docs, then music player, then browser, and repeats.
- You don’t notice the switching because it’s so fast.

### 2.1.Important Terminologies: -

- Bootstrap Program: -
    - Initial Program that runs when a computer is started/rebooted
    - Stored in ROM
    - It must know how to load OS and execute the system
    - It must locate and load OS KERNEL into the memory
- Interrupt: -
    - Hardware may trigger an interrupt at any time by sending a signal to the CPU, usually by way of the system bus. (There may be many buses within a computer system, but the system bus is the main communications path between the major components.)
    - When the CPU is interrupted, it stops what it is doing and immediately transfers execution to a fixed location. The fixed location usually contains the starting address where the service routine for the interrupt is located. The interrupt service routine executes; on completion, the CPU resumes the interrupted computation.
    - SERVICE ROUTINE: - A special block of code in the operating system (or firmware) that runs in response to an **interrupt** — an event that signals the CPU to temporarily pause what it’s doing and handle the event.
    - SYSTEM CALL/ MONITOR CALL: - Software too can trigger an interrupt by executing a special operation called System Call.

# 3.STORAGE STRUCTURE

![image.png](attachment:7520d97f-693f-40e9-8eeb-4a2a26987042:image.png)

The top four levels of memory in the figure are constructed using semiconductor memory, which consists of semiconductor-based electronic circuits. NVM devices, at the fourth level, have several variants but in general are faster than hard disks. The most common form of NVM device is flash memory, which is popular in mobile devices such as smartphones and tablets. Increasingly, flash memory is being used for long-term storage on laptops, desktops, and servers as well.

### 3.1.Overview

- Registers only store bits hence have the lowest memory and hence fastest access time
- Volatile Storage: - Loses it’s content when power is removed
- Non-Volatile Storage: - Retains it’s contents even when power is removed
- EXCEPTION : - In main memory there’s a part which is non-volatile called NVRAM i.e. Non-Volatile Random Access Memory

### 3.2. RAM (EACH SENTENCE IS IMPORTANT)

Random Access Memory is the memory which is used by program when it is being executed.

RAM is like your desk space while working. A bigger desk (more RAM) means you can keep more books and papers (programs and data) open at once without having to go back to the bookshelf (slow hard disk/SSD).

- **RAM access time** (the time it takes to read/write a value in memory) is determined by the **type** and **speed** of the RAM (e.g., DDR4 3200 MHz, DDR5 5600 MHz), not by how many gigabytes it has.
- If you upgrade from 8 GB to 16 GB of the _same_ RAM type and speed, access time basically stays the same — you just have more “workspace.”
- What _does_ make things slower is when the OS runs out of RAM and starts using your hard drive/SSD as **virtual memory**. That’s thousands of times slower than RAM.

So in short:

- **More RAM** = more apps open without slowdown.
- **Access time** stays the same unless you also change RAM speed or type.
- **Too little RAM** = big slowdown from swapping to disk.

Question) Assume I am searching something in ram so if there will be less size of ram searching will it be faster?

ANSWER:-

### **Why “search” in RAM doesn’t slow down with size**

- RAM is **random access** — the “RA” in its name.
- Every memory location has a unique **address** (like a house number).
- When the CPU wants data from RAM, it sends the address to the memory controller, and the data is fetched in **the same time** no matter if the RAM is 4 GB or 64 GB.
- There’s no “looking through each byte” — the hardware goes directly to the location.

# 4.I/O STRUCTURE

### 4.1 Terms: -

- **Local Buffer**

A **local buffer** is a small, temporary memory area (usually in the **device controller** or inside the kernel) used to hold data **in transit** between the CPU/memory and the device.

Think of it as a “waiting room” where data can sit before it’s processed or transferred.

- Registers

Registers here are **special memory locations inside the device controller** (not the CPU’s general-purpose registers) that the CPU or driver uses to **control the device or read status**.

**Types:**

1. **Data register** – holds a byte/word of data being transferred (in PIO mode).
2. **Status register** – tells the CPU if device is ready, busy, error, etc.
3. **Control register** – lets CPU send commands (e.g., “start read from sector 100”).
4. **Address/length registers** – store DMA target address and number of bytes to transfer.

- Device Driver

Main **job** of a device driver is to **pass values to the device controller’s registers** (and read them back) so that the controller knows **what to do**, **where to put data**, and **how much data to handle**.

- PCIe

**PCIe** stands for **Peripheral Component Interconnect Express** — it’s basically the **super-highway** that connects your CPU (and RAM) to high-speed devices like:

- Graphics cards (GPUs)
- SSDs (NVMe drives)
- Network cards
- Capture cards
- Special accelerators (AI, FPGA, etc.)

### 4.2 Important Points (Do Properly)

- In Operating system for each device controller there is a device driver whose main function is to provide an interface for device and operating system.
    
- Each device controller has a local buffer storage and a set of special purpose registers
    
- For smaller amounts of data generally the path is
    
    CPU (system call) → Device→ CPU→ Main Memory
    
    But for larger amounts of data the path chosen is
    
    CPU (system call) → Device → Main Memory {using DMA (Direct Memory Access)}
    
- **IMPORTANT**
    

When the action is completed device controller raises an interrupt in CPU to finish the system call. The first path uses CPU as the path to access memory which passes 1 byte at 1 time whereas the second path transfer a whole block of data between memory and device. So, first path raises an interrupt per byte whereas second one raises an interrupt per block hence second path is more efficient.

### 4.3 Paths and components (using DMA)

**OUTPUT PATH**

**Example: Writing "Hello" to an SSD**

We’ll assume the SSD is connected via PCIe, has a controller with registers and a local buffer, and supports DMA.

**SSD is the device here**

---

### **Step-by-step:**

### **Step 1 – CPU → Device Driver**

Your program calls:

```c
write(fd, "Hello", 5);

```

- This causes a system call into the kernel.
- The **device driver** for the SSD gets control.
- The driver’s job: convert your request into something the SSD controller understands.

---

### **Step 2 – Device Driver → Controller Registers**

- The driver writes **control registers** inside the SSD controller over PCIe:
    - **Command Register**: e.g., “WRITE_BLOCK”
    - **Address Register**: DMA starting address in RAM where “Hello” is stored.
    - **Length Register**: number of bytes to transfer (5 bytes here).
    - **LBA Register**: the Logical Block Address on the SSD where data should be written.

_(This is a **register write**, not data transfer yet.)_

---

### **Step 3 – Controller Fetches Data from Main Memory**

- The **controller** sees the command in its registers.
- It uses its **DMA engine** to pull 5 bytes from your RAM buffer into its **local buffer** without bothering the CPU.

---

### **Step 4 – Local Buffer → Device**

- The **local buffer** in the controller now contains “Hello”.
- The controller sends this data to the **flash memory chips** inside the SSD, handling wear leveling, error correction, etc.
- The driver doesn’t care about this internal flash logic — that’s the controller’s job.

---

### **Step 5 – Completion Interrupt**

- When the write finishes, the controller raises an **interrupt**.
- The driver’s interrupt handler runs, marking the write as complete.
- The `write()` system call returns to your program.

**Relationships in this example**

```
CPU (program)
   ↓ system call
Device Driver  →  writes to →  Controller Registers
Controller     →  moves data →  Local Buffer
Local Buffer   →  sends data →  SSD device (flash chips)

```

- **Device driver** only talks to the **controller** via register access.
- The **controller** is the one that actually talks to the **device hardware** and moves the data.
- **Local buffer** is just a temporary staging area in the controller to absorb timing differences between PCIe DMA and flash write speed.

**INPUT PATH**

**Example: Reading “Hello” from an SSD**

We’ll assume:

- SSD is connected via PCIe
- It has a controller with **registers** and a **local buffer**
- It supports **DMA** for fast transfers

---

### **Step-by-step:**

### **Step 1 – CPU → Device Driver**

Your program calls:

```c
read(fd, buf, 5);

```

- This triggers a **system call** into the kernel.
- The kernel’s **device driver** for the SSD gets the request.
- The driver needs to tell the SSD **what data to read** and **where in RAM to put it**.

---

### **Step 2 – Device Driver → Controller Registers**

- The driver writes to the SSD controller’s **control registers**:
    - **Command Register**: “READ_BLOCK”
    - **LBA Register**: which logical block to read from
    - **Length Register**: number of bytes to read (5 here)
    - **Address Register**: physical RAM address where the data should be stored

_(Again — at this point, only register writes are happening; no file data yet.)_

---

### **Step 3 – Controller Reads from Device**

- The SSD **controller** fetches data from the **flash chips** on the SSD.
- It first places that data into its **local buffer** (a small RAM on the controller board).

---

### **Step 4 – Local Buffer → Main Memory**

- The controller uses **DMA** to transfer the data from its local buffer to the RAM address given in the registers.
- CPU doesn’t have to copy the bytes; it just waits (or does other work) until the DMA finishes.

---

### **Step 5 – Completion Interrupt**

- Once DMA completes, the controller raises an **interrupt**.
- The driver’s **interrupt handler** runs, marks the read as complete, and wakes the process waiting for data.

---

### **Step 6 – Return to User**

- The kernel copies data to the program’s buffer (if needed) and returns from `read()`.
- Your `buf` now contains “Hello”.

---

## **Relationships in this example**

```
CPU (program)
   ↓ system call
Device Driver  → writes to → Controller Registers
Controller     → gets data from → SSD Device
SSD Device     → sends to → Local Buffer
Local Buffer   → DMA → Main Memory (RAM)

```

- **Device driver** never directly touches SSD flash chips.
- **Controller** is the one that “talks” to the device and moves data.
- **Local buffer** is a staging area to match device speed with memory transfer speed.

# 5. Computer System Architecture

## 5.1. Single Processor Systems

- **Only one CPU core** executes instructions.
- The CPU uses **time-sharing**:
    1. Run video editing task for a slice of time.
    2. Pause it and switch to rendering.
    3. Pause rendering and handle OS/music tasks.
- In a **single processor system**, there’s only **one brain** doing all the work, so it **cannot** truly do two things at the same time. Instead, it uses **time slicing**:

**Example: Video Editing While Rendering 3D Graphics**

Imagine you’re a content creator:

- You’re **editing a 4K video** in Adobe Premiere Pro.
- At the same time, your 3D software (like Blender) is **rendering a scene**.
- Meanwhile, your OS is running background tasks: antivirus scan, music player, browser tabs, etc.

**How it works**

1. The CPU gives a **tiny time slot** (like a few milliseconds) to the music player.
2. Then it quickly **switches** to the video editing program.
3. Then it switches to browser tasks, OS work, etc.
4. It keeps repeating this cycle **thousands of times per second**.

Because the switch happens so fast, our brain **perceives** it as things happening at the same time — but in reality, it’s just **very fast multitasking**, not parallel execution.

**DISADVANTAGES: -**

- If the time slot dedicated for a task wasn’t enough then the program would show lag
- Since there’s only single processor if it get’s harmed then other processes would also not work.

## 5.2. Multiprocessor Systems

- Multiple CPUs (or cores) work **truly in parallel**.
    
- Task allocation might look like:
    
    - Core 1–4 → Dedicated to rendering
    - Core 5–6 → Handle video editing UI and processing
    - Core 7 → Run OS background tasks
    - Core 8 → Handle I/O like reading/writing to SSD
- Benefits:
    
    1. **No waiting for CPU time** — tasks run concurrently.
    2. **Better responsiveness** — editing remains smooth even while rendering.
    3. **Higher throughput** — total work done per second is much higher.
    4. **Specialization** — some cores can be optimized for specific workloads (e.g., GPU communication, AI inference).
    5. Reliability — If one core gets harmed still there would be other leftover cores that would keep the work going though the speed may get bit affected.
    
    ### 5.2.1 Types of multiprocessor systems
    
    |Symmetric|Asymmetric|
    |---|---|
    |All processors are equal|Follows Master Slave theorem i.e. **Processors are not equal** — one is the **master i.e. it is in HotStandby mode**, others are **slaves**.|
    |Shared workload i.e. Since all cores are equal any core can do any work|Slaves might be specialized|
    |**Operating System** decides which core gets which work to get but|Master CPU handles OS and scheduling. Slave processors handle specific jobs (e.g., GPU for graphics, DSP for audio).|
    |Processors can communicate through each other|Slaves may not directly communicate with each other — all coordination goes through master.|
    

## 5.3. Clustered System

- NOT ONLY CPU’s or cores these systems include full fledge cluster of systems which further include many CPUs and cores.
- Hence, they provide very high availability cuzz if any one core fucks out still there would be a lot of cores that would still be working.

![image.png](attachment:97838a56-c3bc-4643-a4dc-eaeb8eb72440:image.png)

# 6. OS OPERATIONS (IMPORTANT)

## 6.1 Multiprogramming vs Multi-tasking (Time - Sharing)

### Multiprogramming

In **multiprogramming**, the whole idea is:

> While one program is waiting for I/O, give the CPU to another program so CPU never sits idle.

---

Let’s say we have **two programs**:

- **Program A**: needs to read data from disk.
- **Program B**: does calculations.

### **Without multiprogramming**

1. Program A starts.
2. It requests disk read (I/O).
3. CPU waits doing nothing until disk read is done. (Big waste)

---

### **With multiprogramming**

- **Program A** starts running on CPU.
- A requests I/O (e.g., read from SSD).
- CPU sends the request to the **device driver**, which passes it to the **device controller**.
- Device controller starts the I/O operation **independently** of CPU.
- CPU switches to **Program B** (because A is now waiting).
- When A’s I/O is done, the **device controller** triggers an **interrupt** to CPU.
- CPU pauses B (after finishing current instruction) and **runs the interrupt service routine (ISR)**.
- ISR tells OS: “A’s I/O is done, it’s ready to run again.”
- OS scheduler decides when to switch back to A.

### Multi-tasking or Time-Sharing

**Goal:** Provide interactive use of the computer to multiple users simultaneously.

- **How it works:**
    - Multiple users/programs share CPU **by small time slices**
    - CPU switches so fast between programs that it looks like they run **at the same time**.
    - Enables **interactive systems** — user can type, click, see results instantly.
- **User perspective:**
    - Designed for **responsiveness**.
    - Common in **modern OS** (Windows, Linux, macOS).

**Example:**

- You’re typing in Google Docs, while music plays, and downloads run.
- CPU gives a tiny slice to Docs, then music player, then browser, and repeats.
- You don’t notice the switching because it’s so fast.