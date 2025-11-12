

# TYPES OF OS: -

### 1.Batch OS: -

- **Definition:**
    
    Executes jobs in batches without user interaction during execution. Another batch of job is executed when the earlier one finishes.
    
- **Process:**
    
    All similar jobs are grouped → loaded → executed one after another.
    
- **Goal:**
    
    Maximize throughput (process as many jobs as possible).
    
- **Response Time:**
    
    Long — output is received after all jobs in the batch are processed.
    
- **Example:**
    
    Payroll processing at the end of the month, bank transaction updates overnight.
    
    ### ALGOS FOLLOWING BATCH OS ARE FCFS, SJF etc.
    

### **2. Interactive OS**

- **Definition:**
    
    Focuses on quick response to **user inputs** (keyboard, mouse, etc.).
    
- **Goal:**
    
    Reduce response time so the system feels responsive during user interaction.
    
- **Key point:**
    
    Often uses **time-sharing techniques** to remain responsive, but the emphasis is on **real-time reaction to inputs**.
    
- **Example:**
    
    When you type in Google Docs, the text appears instantly while background processes still run.
    

### **3. Time Sharing OS / Multi-Tasking (SEE MULTI PROGRAMMING IN PREVIOUS SLIDE TOO - important)**

### PREEMPTIVE APPROACH IS A MECHANISM AND TIME SHARING IS THE IDEA HOW IT PREEMPTIVE APPORACH CAN BE IMPLEMENTED AND ROUND ROBIN IS ONE ALGORITHM THAT USES TIME SHARING

- **Definition:**
    
    CPU time is divided into small time slices and given to multiple users/programs in rotation.
    
- **Goal:**
    
    Maximize CPU utilization and give the illusion that all users/programs are running at the same time.
    
- **Key point:**
    
    Switching happens automatically after each time slice, using a scheduling algorithm.
    
- **Example:**
    
    Running a code editor, music player, and browser together — each gets CPU time in turns.
    

### **4. Real-Time Operating System (RTOS)**

- **Definition:**
    
    Executes tasks **within a guaranteed time** — deadlines must be met.
    
- **Types:**
    
    - **Hard RTOS:** Missing a deadline is unacceptable (e.g., flight control systems).
    - **Soft RTOS:** Occasional delays are tolerable (e.g., video streaming).
- **Goal:**
    
    Provide **predictable** and **time-bound** execution.
    
- **Response Time:**
    
    Immediate or within a strict deadline.
    
- **Example:**
    
    Airbag deployment system in cars, industrial robots, pacemakers.
    

### 5.Multi- Processing

- **Definition:**
    
    System has **two or more CPUs/cores** that can execute multiple processes **truly in parallel**.
    
- **How it works:**
    
    Different processes/threads run **at the same time** on different CPUs.
    
- **Goal:**
    
    Increase **throughput and performance**.
    
- **Example:**
    
    On a quad-core processor, one core runs your video editing, another core handles Chrome, others handle background tasks.
    

# Dual Mode / Multi Mode Operations

In order to ensure the proper execution of the system, we must be able to distinguish between the execution of operating-system code and user-defined code.

At the very least, we need two separate modes of operation: user mode and kernel mode (also called supervisor mode, system mode, or privileged mode). A bit, called the mode bit, is added to the hardware of the computer to indicate the current mode: kernel (0) or user (1).

![[Pasted image 20250918193456.png]]

At system boot time, the hardware starts in kernel mode. The operating system is then loaded and starts user applications in user mode. Whenever a trap or interrupt occurs, the hardware switches from user mode to kernel mode (that is, changes the state of the mode bit to 0). Thus, whenever the operating system gains control of the computer, it is in kernel mode. The system always switches to user mode (by setting the mode bit to 1) before passing control to a user program.

The concept of modes can be extended beyond two modes. For example, Intel processors have four separate protection rings, where ring 0 is kernel modeandring3isusermode.(Although rings 1 and 2 could be used for various operating-system services, in practice they are rarely used.) ARMv8 systems have seven modes. CPUs that support virtualization frequently have a separate mode to indicate when the virtual machine manager (VMM) is in control of the system. In this mode, the VMM has more privileges than user processes but fewer than the kernel. It needs that level of privilege so it can create and manage virtual machines, changing the CPU state to do so.

# Timer

We must ensure that the operating system maintains control over the CPU. We cannot allow a user program to get stuck in an infinite loop or to fail to call system services and never return control to the operating system. To accomplish this goal, we can use a timer. A timer can be set to interrupt the computer after a specified period. The period may be fixed (for example, 1/60 second) or variable (for example, from 1 millisecond to 1 second). A variable timer is generally implemented by a fixed-rate clock and a counter. The operating system sets the counter. Every time the clock ticks, the counter is decremented. When the counter reaches 0, an interrupt occurs.

For instance, a 10-bit counter with a 1-millisecond clock allows interrupts at intervals from 1 millisecond to 1,024 milliseconds, in steps of 1 millisecond i.e. in a 10 bit range can be from 0 to 1023 ,so , the OS can set counter for any value between 0 to 1023 eg. 50ms or 1000ms depending on process and then 1ms clock starts ticking and counter decrements when it becomes 0 interrupt is passed.

# System Calls

System calls provide an interface to the services made available by an operating system. These calls are generally available as functions written in C and C++, although certain low-level tasks (for example, tasks where hardware must be accessed directly) may have to be written using assembly-language instructions.

### 🔹 What happens in a system call:

1. **User program** executes a system call (through a library/API).
2. A special instruction (trap / syscall) is executed. (trap and syscall are the functions written in program to tell the OS to make a system calls (basically interrupts)).
3. CPU **switches mode**:
    - From **user mode** → **kernel mode**.
    - The current process continues, but now the kernel code is running on its behalf.
4. Kernel performs the requested service (e.g., read file, allocate memory).
5. CPU switches back to **user mode** and resumes the same process.

Example: -

Writing a simple program to read data from one file and copy them to another file.

Whenever there is a need of mode switching a system call is made for eg. here is acquiring input file name.. keyboard is a hardware so it’s in user mode, when it finishes, OS switches into kernel mode to fetch the file from memory so mode switching is occurring at each step.

Generally when hardware access is required OS keeps switching between kernel and user mode hence system calls are made repeatedly. eg. taking input through keyboard, showing prompt on monitor etc.

![[Pasted image 20250918193523.png]]

## Types of System Calls

## (For this learn the table and see each point has attribute wala same point to ye cheez to chepna hee h exam m)

- Process control ◦ create process, terminate process ◦ load, execute ◦ get process attributes, set process attributes ◦ wait event, signal event ◦ allocate and free memory
- File management ◦ create file, delete file ◦ open, close ◦ read, write, reposition ◦ get file attributes, set file attributes
- Device management ◦ request device, release device ◦ read, write, reposition ◦ get device attributes, set device attributes ◦ logically attach or detach devices
- Information maintenance ◦ get time or date, set time or date ◦ get system data, set system data ◦ get process, file, or device attributes ◦ set process, file, or device attributes
- Communications ◦ create, delete communication connection ◦ send, receive messages ◦ transfer status information ◦ attach or detach remote devices
- Protection ◦ get file permissions ◦ set file permissions

|**Category**|**Windows**|**Unix**|**Function**|
|---|---|---|---|
|**Process Control**|`CreateProcess()`|`fork()`|Creates a new process.|
||`ExitProcess()`|`exit()`|Terminates a process.|
||`WaitForSingleObject()`|`wait()`|Makes a process wait until another finishes.|
|**File Management**|`CreateFile()`|`open()`|Opens or creates a file.|
||`ReadFile()`|`read()`|Reads data from a file.|
||`WriteFile()`|`write()`|Writes data to a file.|
||`CloseHandle()`|`close()`|Closes a file.|
|**Device Management**|`SetConsoleMode()`|`ioctl()`|Controls device I/O modes/settings.|
||`ReadConsole()`|`read()`|Reads input from console/terminal.|
||`WriteConsole()`|`write()`|Writes output to console/terminal.|
|**Information Maintenance**|`GetCurrentProcessID()`|`getpid()`|Returns process ID of current process.|
||`SetTimer()`|`alarm()`|Sets a timer/raises a signal after time expires.|
||`Sleep()`|`sleep()`|Suspends process execution for given time.|
|**Communications**|`CreatePipe()`|`pipe()`|Creates a unidirectional communication channel between processes.|
||`CreateFileMapping()`|`shm_open()`|Creates a shared memory segment.|
||`MapViewOfFile()`|`mmap()`|Maps shared memory or file into process address space.|
|**Protection**|`SetFileSecurity()`|`chmod()`|Changes file access permissions.|
||`InitializeSecurityDescriptor()`|`umask()`|Sets default permission mask for new files.|
||`SetSecurityDescriptorGroup()`|`chown()`|Changes file owner or group.|

# API ( APPLICATION PROGRAMMING INTERFACE )

## 🔹 What is an API?

**API (Application Programming Interface)** is a **set of rules/functions** that allow one software program to interact with another.

In Operating Systems:

- An **API** lets **applications** talk to the **operating system** without worrying about hardware details.
- Example: If you want to read a file, you don’t directly tell the hard disk how to spin → you call an **API function** like `fopen()` in C.

So:

- **API = User-friendly functions** (like a waiter taking your order).
- **System Call = Actual request to the OS** (like the chef cooking the food).

## 🔹 Everyday Example

- **Google Maps API** → Apps like Uber or Swiggy use it to show maps.
- They don’t need to build maps themselves, they just “call” Google’s API.

# Linkers and Loaders

## 🔹 **Linkers**

- A **linker** is a system program that combines different pieces of code and data into a single executable file.

📌 **Functions of Linker**: **(IMPORTANT)**

1. **Symbol resolution** → matches function/variable references with their definitions.
2. **Relocation** → adjusts addresses so all modules fit together in memory.
3. **Library linking** → pulls functions from libraries (e.g., `printf` from C standard library).

## 🔹 **Loaders**

- A **loader** is part of the OS that loads an executable program into memory for execution.
- It sets up memory space, places code and data, and starts execution.

📌 **Functions of Loader**:

1. **Allocation** → reserves memory for the program.
2. **Relocation** → updates addresses based on where program is loaded.
3. **Linking (sometimes)** → if dynamic linking is used, loader links libraries at runtime.
4. **Transfer control** → jumps to the program’s `main()` entry point.

## ✅ Example program

```c
// file: main.c
#include <stdio.h>
#include "utils.h"   // header for another file

int main() {
    printMessage();
    return 0;
}

```

```c
// file: utils.c
#include <stdio.h>

void printMessage() {
    printf("Hello from utils.c!\\n");
}

```

---

## 🛠 Step 1: Compilation

We compile each file separately:

```bash
gcc -c main.c
gcc -c utils.c

```

- This produces **object files**: `main.o` and `utils.o`.
- Each `.o` contains machine code but with **unresolved references**.
    - `main.o` has a call to `printMessage()` but doesn’t know its address.
    - `utils.o` defines `printMessage()` but doesn’t know where it will be in memory.

👉 At this point, program pieces exist but cannot run yet.

---

## 🛠 Step 2: Linking

Now we use the **linker**:

```bash
gcc main.o utils.o -o program

```

- The linker combines `main.o` and `utils.o`.
- It **resolves the symbol** `printMessage()` → finds it in `utils.o` and connects it.
- It also pulls in standard library functions (like `printf`) from the **C library (`libc`)**.
- Output: an **executable file** called `program`.

👉 Now we have a complete binary, but it’s still just sitting on disk.

---

## 🛠 Step 3: Loading

When we run:

```bash
./program

```

The **loader (part of OS)** does:

1. **Allocates memory** for the program.
2. Loads code & data sections from `program` into RAM.
3. Links in any shared libraries dynamically (like `libc.so` for `printf`).
4. Sets up the process stack & heap.
5. **Jumps to the `main()` function** → program starts executing.

---

## 🎯 Real Flow Summary

1. **Compiler** → `main.c → main.o`, `utils.c → utils.o`
2. **Linker** → combines `.o` files + libraries → `program (executable)`
3. **Loader** → loads `program` into memory and runs it

# System Programs/ System Utilities

## 🔹 What are System Programs?

- **System programs** are utility programs that sit **on top of the operating system** and provide a convenient environment for users to **develop, run, and manage programs**.
- They are **not part of the OS kernel**, but they use **system calls** internally to get work done.

---

## Categories: -

- File management. These programs create, delete, copy, rename, print, list, and generally access and manipulate files and directories.
- Status information. Some programs simply ask the system for the date, time, amount of available memory or disk space, number of users, or similar status information. Others are more complex, providing detailed performance, logging, and debugging information. Typically, these programs format and print the output to the terminal or other output devices or files or display it in a window of the GUI. Some systems also support a registry, which is used to store and retrieve configuration information.
- File modification .Several text editors may be available to create and modify the content of files stored on disk or other storage devices. There may also be special commands to search contents of files or perform transformations of the text.
- Programming-language support. Compilers, assemblers, debuggers, and interpreters for common programming languages (such as C, C++, Java, and Python) are often provided with the operating system or available as a separate download.
- Program loading and execution. Once a program is assembled or com piled, it must be loaded into memory to be executed. The system may provide absolute loaders, relocatable loaders, linkage editors, and overlay loaders. Debugging systems for either higher-level languages or machine language are needed as well.
- Communications. These programs provide the mechanism for creating virtual connections among processes, users, and computer systems. They allow users to send messages to one another’s screens, to browse web pages, to send e-mail messages, to log in remotely, or to transfer files from one machine to another.
- Background services. All general-purpose systems have methods for launching certain system-program processes at boot time. Some of these processes terminate after completing their tasks, while others continue to run until the system is halted. Constantly running system-program processes are known as services, subsystems, or daemons.

# System Components

Operating System works as a **RESOURCE MANAGER** hence its components are

- **Cache Management** -

Caching is an important principle of computer systems. Information is normally kept in some storage system (such as main memory). As it is used, it is copied into a faster storage system—the cache—on a temporary basis. When we need a particular piece of information, we first check whether it is in the cache. If it is, we use the information directly from the cache

Because caches have limited size, cache management is an important design problem.

- **Process Management** –
    
    - A program in execution is a process.
    - A process is unit of work in a system.
    - **Create, schedule, terminate processes**
    - **Thread and Process scheduling on CPUs**
    
    A program is a passive entity, like the contents of a file stored on disk, whereas a process is an active entity. A single-threaded process has one program counter specifying the next instruction to execute. The execution of such a process must be sequential. The CPU executes one instruction of the process after another, until the process completes. Further, at any time, one instruction at most is executed on behalf of the process. Thus, although two processes may be associated with the same program, they are nevertheless considered two separate execution sequences. A multithreaded process has multiple program counters, each pointing to the next instruction to execute for a given thread.
    
    - **Providing mechanisms for process synchronization**
    - **Providing mechanisms for process communication**
- **Memory Management** –
    
    - Keeping track of which parts of memory are currently being used and which process is using them
    - Allocating and deallocating memory space as needed
    - Deciding which processes (or parts of processes) and data to move into and out of memory
- **File System Management** –
    
    - Creating and deleting files
    - Creating and deleting directories to organize files
    - Supporting primitives for manipulating files and directories
    - Mapping files onto mass storage
    - Backing up files on stable (nonvolatile) storage media
- **I/O System Management** –
    
    - One of the purposes of an operating system is to hide the peculiarities of specific hardware devices from the user. For example, in UNIX, the peculiarities of I/O devices are hidden from the bulk of the operating system itself by the I/O subsystem. Only the device driver knows the peculiarities of the specific device to which it is assigned.
- **Secondary/Mass Storage Management** –
    
    - The operating system is responsible for the following activities in connection with secondary storage management:
    - • Mounting and unmounting
    - • Free-space management
    - • Storage allocation
    - • Disk scheduling
    - • Partitioning
    - • Protection
- **Protection & Security** –
    
    - Protection: - Mechanisms that **control access** to system resources so processes and users can’t interfere with each other or the OS itself.
    
    Protection can improve reliability by detecting latent errors at the interfaces between component subsystems.
    
    A protection-oriented system provides a means to distinguish between authorized and unauthorized usage
    
    - Defense of the OS against **unauthorized access, attacks, and data breaches**. It uses the mechanism of
        - **Encryption** – Secure data in storage or during transmission.
        - **Firewalls & Antivirus** – Protect from malicious software and network attacks.
        - **Authentication** – You enter your password (OS checks your identity).
    
    # Operating System Services
    
    - **File Manipulation** – (Same as components)
    - **I/O Operations** – (Same as components)
    - **Protection & Security** (Same as components)
    - **Program Execution** – Load and run programs.
    - **Error Detection** – Find and report system errors.
    - **Resource Allocation** – Assign CPU, memory, devices to processes.
    - Logging —
    
    Logging. We want to keep track of which programs use how much and what kinds of computer resources. This record keeping may be used for accounting (so that users can be billed) or simply for accumulating usage statistics. Usage statistics may be a valuable tool for system administrators who wish to reconfigure the system to improve computing services.
    
    - **Communication/Networking** –
    
    There are many circumstances in which one process needs to exchange information with another process. Such communication may occur between processes that are executing on the same computer or between processes that are executing on different computer systems tied together by a network. Communications may be implemented via shared memory, in which two or more processes read and write to a shared section of memory, or message passing, in which packets of information in predefined formats are moved between processes by the operating system
    
    - **User interface —**
    
    Almost all operating systems have a user interface (UI). This interface can take several forms. Most commonly, a graphical user interface (GUI) is used. Here, the interface is a window system with a mouse that serves as a pointing device to direct I/O, choose from menus, and make selections and a keyboard to enter text. Mobile systems such as phones and tablets provide a touch-screen interface, enabling users to slide their fingers across the screen or press buttons on the screen to select choices. Another option is a command-line interface (CLI), which uses text commands and a method for entering them (say, a keyboard for typing in commands in a specific format with specific options). Some systems provide two or all three of these variations.
    
    # 📘 Why Applications Are Operating-System Specific
    
    ### 🔹 Core Reason
    
    - Applications compiled on one OS **cannot run on another OS**.
    - Reason:
        - Each OS provides a **unique set of system calls** (kernel interface).
        - Even if system calls were uniform, other barriers exist (binary format, instruction set, APIs).
    
    ---
    
    ### 🔹 How Applications Become Cross-Platform (3 ways)
    
    1. **Interpreted Languages (e.g., Python, Ruby)**
        - Interpreter reads source program line by line.
        - Executes equivalent instructions & calls native system calls.
        - ✅ Runs on multiple OS (if interpreter exists).
        - ❌ Performance slower than native.
        - ❌ Only subset of OS features available → limited application features.
    2. **Virtual Machine with RTE (e.g., Java, JVM)**
        - Java RTE (loader, byte-code verifier, JVM).
        - Ported to many OS (mainframes → smartphones).
        - ✅ Apps run wherever JVM exists.
        - ❌ Same disadvantages as interpreters (slower, feature limitations).
    3. **Standard Language + API (e.g., POSIX)**
        - Compiler generates binaries for specific OS/architecture.
        - Application must be **ported to each OS** → time-consuming (compile, test, debug).
        - ✅ POSIX standard maintains **source-code compatibility** across UNIX-like systems.
    
    ---
    
    ### 🔹 Challenges to Cross-Platform Execution
    
    4. **APIs at application level**
        - Libraries contain APIs (e.g., GUI).
        - Example: App using **iOS APIs** won’t run on **Android**.
    5. **Binary Format**
        - Each OS uses specific binary format (header, instructions, variables).
        - Example: Linux/UNIX → ELF (Executable and Linkable Format).
    6. **CPU Instruction Set**
        - CPUs differ (Intel x86 vs ARMv8).
        - App must match CPU instructions.
    7. **System Calls Differences**
        - Number, operands, calling conventions, return values differ across OS.
    
    ---
    
    ### 🔹 Solutions Attempted
    
    - **ELF Format**:
        - Common standard across Linux & UNIX.
        - But not tied to architecture → does not ensure cross-hardware compatibility.
    - **API (Application Programming Interface)**:
        - Defines functions for application development.
        - High-level compatibility.
    - **ABI (Application Binary Interface)**:
        - Defines how binary code interfaces with OS & hardware.
        - Low-level details:
            - Address width
            - Parameter passing
            - Runtime stack organization
            - Binary format of libraries
            - Size of data types
        - ABI is **architecture + OS specific** → not cross-platform.
    
    ---
    
    ### 🔹 Final Summary
    
    - Apps must be written/compiled **for a specific OS + CPU architecture**.
    - Otherwise, they fail to run.
    - Example: Firefox browser runs on Windows, macOS, Linux, iOS, Android → requires **huge effort** to port and maintain across different OS and CPU types.
    
    # OS Implementation
    ![[Pasted image 20250918193626.png]]
    
    
    # OS Structure
    
    ## **1. Simple Structure**
    
    |Feature|Details|
    |---|---|
    |**Important Points**|- Early OS design. - No separation between kernel and user functions. - All OS functions are in **one block**.|
    |**Advantages**|- Easy to design. - Simple to implement.|
    |**Disadvantages**|- Poor reliability: one bug can crash OS. - Hard to maintain. - Not suitable for large systems.|

    ![[Pasted image 20250918193658.png]]
    ---
    
    ## **2. Monolithic Structure**
    ![[Pasted image 20250918193713.png]]
    
    
    ![[Pasted image 20250918193741.png]]
    
    ---
    
    ## **3. Layered Structure**
    
    ![[Pasted image 20250918193806.png]]
    ---
    
    ## **4. Microkernel Structure**
    
    ![[Pasted image 20250918193822.png]]
    
    
    ---
    
    ## **5. Modular Kernel Structure (Important)**
    
    In modern operating systems, the **kernel** can be divided into **modules** .
    
    **Definition:** A **module** is a **separate piece of code** that can be **dynamically** **loaded into the kernel when needed** and **unloaded when not required**.
    
    **Purpose:** This makes the OS **flexible**, **efficient**, and **easy to maintain**.
    
    **Analogy:** Think of a smartphone app store. Your phone doesn't have all apps running all the time. You **load apps (modules)** only when needed and remove them when done.
    
    - It is a combination of Layered and Microkernel as like Microkernel it has a core kernel which has only important services but it’s also somewhat similar to layered as every work is divided into several different modules.
    
    ![[Pasted image 20250918193847.png]]
    
    ## **6. Hybrid Systems**
    
    In practice engineers combine different structures, resulting in hybrid systems that address performance, security, and usability issues.
    
    eg.
    
    LINUX - Monolithic ( has it’s OS in a single address space) + Modular (new functionality can be dynamically added to the kernel)
    
    WINDOWS - largely Monolithic + Microkernel (Some functions require mode switching)+ Modular( dynamically loadable kernel modules)
    
    _**Since monolithic doesn’t need any layer passing or mode switching hence it is very efficient way to structure OS hence engineers use Monolithic structure a lot but again it has disadvantages as if error occurs a large part of OS will get crashed**_
    
    -x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-x-