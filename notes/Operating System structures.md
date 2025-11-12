
### Services
- Provides an environment for the execution of programs
- provides certain services to -
     - programs
     - users of those programs
- 2 types of services-
    - set of OS services provides functions that are helpful to the user
    - set of OS functions for ensuring the efficient operation of the system itself via resource sharing
### OS Services helpful to the User
- **User Interface**  - Almost all OS have a UI. Several forms-
- **Command Line(CLI)** -uses text commands and a method for entering them (say,a keyboard for typing in commands in a specific format with specific options)
- **Graphic User Interface (GUI)** - the interface is a window system with a pointing device to direct i/o,choose from menu,and make selections and a keyboard to enter text 
- **Batch Interface**-commands and directives to control those commands are entered into files, and those files are executed. (processes that are run at night or during off hours as the output may take a long time)
- Some systems provide 2 or all 3 of these variations.
- **Program Execution** -The system may be able to load a program into memory and to run the program,end execution,either normally or abnormally(indicating error).
- **I/O Operations** - A running program may require I/O, which may involve a file or an I/O device.
- **File-System manipulation** - Programs need and write files and directories, create and delete them,search them,list file information,permission management.
- **Communications** - Processes may exchange information, on the same computer or between computers over  network.  
     - Communications may be via shared memory or through message passing 
     (packets moved my the OS)
- **Error Detections** - OS needs to be constantly aware of possible errors 
     - May occur in the CPU and memory hardware, in I/O devices,in user program
     - For each type of error,OS should take the appropriate action to ensure correct and consistent computing.
     - Debugging facilities can greatly enhance the ability to efficiently use the system (both by the user and prgrammer)
- **Resource Allocation** - When multiple users or multiple jobs are running concurrently, resources must be allocates to each of them.
     - Many types of resources - CPU cycles,main memory, I/O,file storage
 - **Accounting** - To keep track of which users use how much and what kind of resources
 - **Protection and Security** - The owners of information stored in a mult iuser or networked computer system may want to control use of that information, concurrent processes should not interfere with each other.
     - **Protection** involves ensuring that all access to system resources is controlled.
     - **Security** of the system from outsiders requires user authentication,extends to defending external I/O devices from invalid access attempts.
## A view of OS services
![[Pasted image 20250624182231.png]]
user and other programs talk to the OS via these different services

### Command Line Interpreters
- allows users to directly enter commands to be performed by the OS.
- Some OS include the command interpreter in the kernel.
- Some OS,such as Windows and UNIX, treat the command interpreter as a special program that is running when a job is initiated or when a user logs in.
- On systems with multiple interpreters to choose from, the interpreters are known as shells.
- The main function of the command interpreter is to get and execute the next user-specified command.
### Graphical User Interface
- User-friendly desktop metaphor interface
     - Usually mouse,keyboard, and monitor
     - Icons represent files, programs, actions
     - invented at Xerox PARC
- Many sustems now include both CLI and GUI interfaces
     - Microsoft is GUI with CLI "command" shell
     - Apple Mac OS X is "Aqua" GUI interface with UNIX kernel underneath and shells available
     - UNIX and LINUX have CLI with optional GUI interfaces(CDE,KDE,GNOME)
### Touchscreen Interfaces
- mobile phones 

## System Calls
- Programming interface to the services provided by the OS
- Typically written in high level language (C/C++)
- Mostly accessed by programs via a high level Application Programming Interface(API) rather than direct system call.
- 3 most common APIs are 
     - Win32 API for windows
     - POSIX for POSIX based systems (including virtually all versions of UNIX, LINUX and MAC OS X)
     - Java API for the Java virtual machine (JVM)
### Example of System Call
System call sequence to copy the contents of one file to another file
![[Pasted image 20250624184135.png]]

### Example of Std. API
![[Pasted image 20250624184232.png]]
### System Call Implementation

- Typically, a number is associated with each system call
     - System call interface maintains a table indexed according to these numbers.
      ![[Pasted image 20250624184644.png]]
- The system call interface invokes the intended system call in OS kernel and returns status of the system call and any return values.
- The caller need not know a thing about how system call is implemented.
     - Just needs to obey the API and understand what the OS will do as a result call.
     - Most details of OS interface hidden from programmer by API.
         - Managed by runtime support library. (set of functions built into libraries included with compiler)

### System Call --OS Relationship
The handling of a user application invoking the open() system call.
![[Pasted image 20250624185153.png]]

### System Call Parameter Passing
- Often, more information is required than simply identity of desired system call.
     - Exact type and amount of information vary according to OS and call.
 - 3 general methods used to pass parameters to the OS
     - Simplest - pass the parameters in registers.
         - In some cases, may be more parameters than registers.
- Parameters stored in a block, or table, in memory, and address of block passed as a parameter in a register.
     - This approach taken by Linux and Solaris
 - Parameters placed, or pushed, onto the stack by the program and popped off the stack by the operating system.
 - Block and stack methods do not limit the number or length of parameters being passed.
> ![[Pasted image 20250822104520.png]]
- ![[Pasted image 20250822104540.png]]
## Parameter Passing via Table
x points to a block of parameters 
When a **user program** makes a **system call**, it often needs to pass parameters (like file names, buffer sizes, etc.) to the **Operating System**. One efficient way to do this is by placing the parameters in a **table (or block)** in memory, and just passing the **address** of that block to the OS.
![[Pasted image 20250625162211.png]]
#### **Left Side: User Program**
- The user program prepares a **block of parameters** and places it at memory location `X`
- `X` contains the **parameters required** for the system call.
- The program then performs:
```pgsql
load address X
system call 13
```
This means:
- The address of the parameter block (`X`) is loaded into a **register**.
- Then, the system call number (in this case, `13`) is executed.
#### **Middle: Register**
- `X` (the memory address of the parameters) is now in a **CPU register**.
- This register is accessible to the **Operating System** once the system call is invoked.
#### **Right Side: Operating System**
- The OS receives control and now:
    - Uses the address from the register to **access the table X**.
    - Extracts the parameters from the table.
    - Executes the **code for system call 13** using those parameters.
### ✅ Why is this method used?
- Efficient: Only the **address** of parameters is passed, not the entire data.
- Clean separation: OS knows exactly where to find user data.
- Scalable: Supports large or variable numbers of parameters easily.

### Types of System Calls

##### 1. Process control
- create process,terminate process
- end,abort
- load,execute
- get process attributes,set process attributes
- wait for time
- wait event, signal event
- allocate and free memory
- Dump memory if error(eg. segmentation fault- core dumped)
- Debugger for determining bugs,single step execution
- Locks for managing access to shared data between processes
##### 2. File Management
- Create file
- Delete file
- Open and Close file
- Read, Write,Reposition 
    (meaning how many bytes we want to read reposition is to skip some part of reading)
- Get and Set file attributes
     (owner,size of file,created date, modified date etc)
##### 3. Device Management
- request device,release dvice
- read write reposition
- get/set device attributes
- logically attach or detach devices
##### 4. information Maintenance
- get time/date
- set time/date
- get system data
- set system data
- get and set process, file or device attributes
##### 5. Communications
- create, delete communication connection
- if message passing model:
     - send, recieve message
         - To host name or process name
         - from client to server
- ![[Pasted image 20250625164430.png]]
- If shared-memory model:
     - create and gain access to memory regions
 - ![[Pasted image 20250625164604.png]]
 - transfer status information
 - attach and detach remote devices
##### 5. Communications
- Control access to resurces
- Get and set permissions
- Allow and deny user access

Examples of Windows and Unix System Calls
![[Pasted image 20250625164803.png]]

Eg. C program invoking printf() library call, which calls write() system call
![[Pasted image 20250625164948.png]]
### System Programs
- called system programs cuz they are kept in certain directories and can be executed from there.
- provide convenient environment for program development and execution
- Some are simple user interface to system calls. Others are more complex
- Most users's view of OS is defined by System programs not system calls.(system calls may not be visible to user)
#### Types of System Programs
##### 1. File Management
- create,delete,copy,rename,print,dump etc to manipulate files and directories
##### 2. Status Informations
- some programs ask the system for information - date time available memory etc
- other programs provide detailed performance,logging and debugging information
- typically, these prgrams format and print the output to the terminal.
- Some systems implement a registry - used to store and retrieve cunfiguration information

NOTE - System calls return raw data from the system and system programs will format it in the form user has asked for
##### 3. File Modification
- Text editors to create and modify files
- special commands to search contents of files or perform transformations of the text
##### 4. Programming-Language support
- Compilers,assemblers,debuggers and interpreters sometimes provided
##### 5. Program loading and execution
- A **loader** is a **system program** that is responsible for **loading an executable file into memory** and preparing it for execution.
- Absolute loaders, relocatable loaders,linkage editors,and overlay loaders, debugging systems for higher level and machine language
- An **Absolute Loader** is the **simplest type of loader** used in early operating systems. It loads the **machine code** of a program into **a fixed, predefined memory location** and starts its execution **without any modification**.
- A **Relocatable Loader** is a type of system loader that can **load a program into any memory location**, not just a fixed one. It adjusts (or **relocates**) the memory addresses in the program so that it works correctly **regardless of where it’s loaded**.
##### 6. Communications
- Provide the mechanism for creating virtual connections among processes, users, and computer systems.
- Allow users to send texts,log in remotely,trasfer files etc.
##### 7. Background Services
- Launch at boot time
    - some for system startup, then terminate
    - some from system boot to shutdown
- Provide facilities like disk checking,process sceduling, error logging,printing
- run in user context not kernel context
- known as  **services,subsystems,deamons**
##### 8. Application Programs
- Don't pertain to system
- Run by users
- Not typically considered part of OS
- Launched by command line, mouse click etc

## Os Design and Implementation
- not "solvable " but some approaches considered successful
- Internal Structure of OS can vary greatly
- Start the design by defining goals and specifications
- Affected by choice of hardware- batch,time sharing,single user,multi user, distributed, real-time
- 2 groups in terms of defining goals
     - User Goals - should be convenient, easy to use, reliable, safe
     - System Goals - easy to design, implement, maintain as well as flexible, relaible, error-free, and efficient
 - Designing OS is highly creative part of SE
### Implementation
- Much variation
    - Early OS were written in Assemply Language
    - Then with system programming language like like Algol, PL/1
    - Now C,C++
- Actuall usually a mix of language
     - Lowest levels in assemly
     - Main body in C(but slower)
     - System programs in C, C++, scripting language like PERN , Python, Shell scripts
 - High level language easier to port to other hardware(but slower)
 - Emulation can allow an OS to run on non-native hardware
### 🤖 What is **Emulation**?
**Emulation** is the process of **imitating one system using another** so that software or hardware designed for the original system can run on the new one.
![[Pasted image 20250625172942.png]]

### OS Structure
- Monolithic Structure(entire OS is single peice of software)
     - Simple- MS-DOS
     - More complex-UNIX
     - More complex-Linux
 - Layered- An abstraction
 - Microkernel-Mach

#### MS-DOS(Microsoft Disk Operating System)
- **MS-DOS** was a **single-user, single-tasking OS** widely used in the 1980s and early 1990s.
- written to provide most functionality in the least amount of space
- ![[Pasted image 20250625174318.png]]
- It was limited by hardware functionality
     - Not divided into modules
     - interfaces and levels of functionality are not well separated
### UNIX
- original OS had limited structuring and was limited by hardware functionality
- The UNIX OS consists of 2 separable parts
     - system programs
     - The kernel
         - Consists of everything below the system call interface and above the physical hardware
         - Provides the file system, CPU scheduling, memory management,and other OS functions; a large no. of functions for one level
 - ![[Pasted image 20250625175128.png]]

#### LINUX System structure
![[Pasted image 20250625175238.png]]

![[Pasted image 20250625175325.png]]
#### Layered Approach of System Design
- System nac be made modular in many ways. One method is Modular approach.
- OS is broken into no. of layers.
- Bottom layer is hardware, highest is UI
- ![[Pasted image 20250625182511.png]]
- An OS layer, say layer M, consists of data structures and a set of routines that can be invoked by higher level layers. Layer M in turn, can invoke operations on lower levels.
- Each layer is implemented only with operations provided by lower level layers. 
- A layer does not need to know how these operations are implemented, it only needs to know what these operations do.
- Implementation of routines is done at lower level. at higher level we are only looking at interface of routine. if you modify the implementation, higher level routines are not affected as imterface is not modified and vice versa with modifying higher levels.
- Advantage- Simplicity of construction and debugging. layers are selected so each uses functions and services of only lower level layers
- Simplifies debugging and system verification. The first layer can be debugged without any concern for the rest of the system.  

### Microkernel System Structure
A **microkernel** is a minimalistic operating system architecture where **only the most essential functions of the OS run in the kernel**. All other components (like file systems, device drivers, and network protocols) run in **user space** as separate **services** or **servers**.
![[Pasted image 20250625185012.png]]
![[Pasted image 20250625185233.png]]
![[Pasted image 20250625185145.png]]

## Modules
- Many modern OS implement loadable kernel modules
- A **Loadable Kernel Module** is like a **plugin for the OS kernel** — you can load it when needed, and remove it when it's not.
     - Uses Object Oriented Approach
     - Each Core component is separate
     - Each talks to the others over known interfaces
     - Each is loadable as needed within the kernel
 - Overall, similar to layers but more flexible
     - Linux,Solaris,etc.

### Hybrid Systems
- Very few OS adopt a single, strictly defined structure
- Instead, they combine different structures, resulting in hybrid systems that address performance,security and usability issues
- for eg. Linux is monolithic, because having the operating system in a single address space provides very efficient performance. However, Linux are also modular, so that new functionality can be dynamically added to the kernel
![[Pasted image 20250625190856.png]]
![[Pasted image 20250625190910.png]]
![[Pasted image 20250625190933.png]]
![[Pasted image 20250625191025.png]]

### Operating System Debugging
- Debugging is finding and fixing errors, or dumps. 
- Os generste log files containing error informations
- Failure of an application can generate core dump file capturing memory of process
- Operating System failure can generate crash dump file containing kernel memory
- Beyond crashes, performance tuning can optimise system performance
    - sometimes using *trace listings* of activites, recorded for analysis
    - Profiling is periodic sampling of instruction pointer to look for statistical trends.
- ![[Pasted image 20250625191717.png]]
![[Pasted image 20250625191739.png]]
## Operating System Generation
- nOperating Systems are designed to run on any of a class of machines. The system must be configured for each specific computer site.
- nSYSGEN program obtains informations concerning the specific configuration of the hardware system
     - used to build system specific comiled kernel or system-tuned
     - can general more efficient code than one general kernel

### System Boot
![[Pasted image 20250625192136.png]]

