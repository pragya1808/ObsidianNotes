![[Pasted image 20250714111819.png]]

## Background
- A program must be brought(from disk) into memory and placed within a process for it to be run.
- A program can be written in machine language, assembly language or high-level language.
- Main Memory and register are the only storage entities that a CPU can access directly.
- The CPU fetches instructions from main memory according to the value of the program counter.
- Typical instruction execution cycle - fetch instruction from memory, decode instruction, operand fetch, possible storage of result in memory.
- Memory unit only sees a stream of one ofthe following: 
     - address+read requests (e.g. load memory location 20010 into reguster number 8)
     - address+data and write requests (e.g store content of register 6 into memory location 1090)
 - Memory unit does not know how these addresses were generated
 - Register access can me done in one CPU clock or less
 - Completing a memory access may take many cycles of the CPU clock. In such the processor needs to stall since it does not have the data required to complete the instruction it is executing.
 - **Cache** sits between the main memory and CPU register to deal with the "stall" issue.
 - Protection of memory is required to ensure correct operation:
     - User process cannot access OS memory.
         - User processes **cannot access OS memory** for **security, stability, and integrity** reasons.
         - The OS memory (kernel space) contains **critical data**, such as: I/O etc.

- I/O control structures
     - One user process cannot access the memory of another user process.

## Memory Protection
![[Pasted image 20250714114755.png]]
![[Pasted image 20250714114909.png]]
## Adress Binding
- ![[Pasted image 20250714115337.png]]
Here's what each point means:
**Program Loading Process:**
- Programs are stored on disk as binary executable files in an "input queue" (a queue of programs waiting to be executed)
- To run, these programs must be loaded from disk into main memory (RAM)

**The Address Problem:**
- When a program is written and compiled, we don't know exactly where in memory it will be placed when it runs
- For simplicity, compilers typically assume the program will start at memory address 0000 (hexadecimal)
- However, in reality, multiple programs may be running simultaneously, so not every program can actually start at address 0000

**Why This Creates Issues:**
- If every program assumes it starts at address 0000, but the operating system loads it at a different location (say, address 5000), the program's internal address references would be incorrect
- This would cause the program to malfunction or crash

**The Solution:**
- Modern computer systems provide hardware and/or software support for memory management
- This support handles "address binding" - the process of converting the program's assumed addresses (logical addresses) to the actual memory locations (physical addresses) where it's loaded
- This allows programs to run correctly regardless of where they're actually placed in memory
![[Pasted image 20250714115930.png]]
This slide continues the explanation of address binding by showing the **three-stage transformation** that addresses go through during a program's lifecycle:
## The Three Address Spaces:

**1. Symbolic Addresses (Source Code Level):**
- When you write source code, you use symbolic names for variables and functions
- Example: A variable named `"count"` in your C/Java/Python code
- These are human-readable names that don't correspond to actual memory locations

**2. Relocatable Addresses (After Compilation):**
- The compiler converts symbolic addresses to relocatable addresses
- These are relative addresses expressed as offsets from a reference point
- Example: `"14 bytes from beginning of this module"`
- The compiler doesn't know the final memory location, so it uses relative positioning
- This allows the program to be loaded anywhere in memory

**3. Absolute (Physical) Addresses (After Loading):**
- The linker or loader converts relocatable addresses to absolute physical addresses
- These are the actual memory addresses where data will be stored
- Example: `74014` (an actual RAM address)
- This happens when the program is loaded into memory for execution

### Binding of Instructions and data to Memory
![[Pasted image 20250714131649.png]]
This slide explains the **timing of address binding** - when during a program's lifecycle the address translation actually occurs. Building on the previous concepts, it shows there are three possible timing options:
#### 1. Compile Time Binding
- **When it happens:** During compilation
- **Condition:** If the final memory location is known in advance
- **Result:** Generates **absolute code** with fixed memory addresses
- **Limitation:** If the program needs to start at a different location, you must recompile the entire program
- **Use case:** Embedded systems or single-program systems where memory layout is predetermined
#### 2. Load Time Binding
- **When it happens:** When the program is loaded into memory
- **Condition:** Memory location is unknown at compile time AND no special hardware support exists
- **Result:** Generates **relocatable code** that gets converted to absolute addresses during loading
- **Method:** Done in software by the loader
- **Advantage:** Same compiled program can be loaded at different memory locations without recompilation
#### 3. Execution Time Binding
- **When it happens:** During program execution (runtime)
- **Condition:** When processes can be moved between different memory locations while running
- **Requirement:** Needs hardware support (like base and limit registers)
- **Use case:** Advanced memory management systems that support process migration or dynamic memory allocation
- **Advantage:** Maximum flexibility - processes can be relocated even while running
- ![[Pasted image 20250714131011.png]]
This diagram illustrates the **complete lifecycle of a program** from source code to execution, showing how the three types of address binding from the previous slides fit into the overall process. It demonstrates the "multistep processing" that transforms a program through various stages:
## The Three Main Phases:
##### 1. **Compile Time**
- **Input:** Source program (written in high-level language)
- **Process:** Compiler or assembler converts source code
- **Output:** Object module(s) with relocatable addresses
- **Address Binding:** Symbolic addresses → Relocatable addresses
##### 2. **Load Time**
- **Input:** Object modules + other object modules + system libraries
- **Process:**
    - **Linkage editor** combines multiple object modules and resolves external references
    - **Loader** loads the combined program into memory
- **Output:** Load module ready for execution
- **Address Binding:** Relocatable addresses → Absolute addresses (for static linking)
##### 3. **Execution Time (Runtime)**
- **Input:** In-memory binary image
- **Process:** **Dynamic linking** with dynamically loaded system libraries
- **Output:** Running process in memory
- **Address Binding:** Can involve runtime address translation (for dynamic linking)
#### Key Concepts Illustrated:
**Multiple Input Sources:** The diagram shows that a final program combines:
- Your main object module
- Other object modules (libraries, separate compilation units)
- System libraries
- Dynamically loaded system libraries

**Two Types of Linking:**
- **Static linking** (at load time): Libraries are permanently incorporated
- **Dynamic linking** (at runtime): Libraries are loaded on-demand during execution
- ![[Pasted image 20250714131739.png]]

## Logical v/s Physical address space
the concept of a **logical address space** that is bound to a separate **physical address space** is central to proper memory management
   -  **Logical Address** - generated by the CPU.
   -  **Physical Address** - address seen by the memory unit
- Logical and physical addresses are:
     - The same in **compile-time** and **load-time** address-binding schemes.
     - They differ in execution-time **address-binding** schemes. In that case, the logical address is referred to as **virtual address**.
     - We use Logical address and virtual address interchangeably.
 - **Logical address space** is the set of all logical addresses generated by program
 - **Physical address space** is the set of all physical addresses corresponding to a given logical address space.
## Memory Management Unit
- Hardware device that at runtime maps virtual addresses to physical address
- ![[Pasted image 20250714134028.png]]
- The user program deals with *logical* addresses; it never sees the *real* physical addresses
     - Execution-time binding occurs when reference is made to location in memory.
     - Logical address bound to Physical address at that time.
### Dynamic relocation using relocation register
- To start, consider simple sceme where value in the base register is added to every address generated by a user process at the time it is sent to memory.
     - base register is now called **relocation register**
     - MS-DOS on intel 80x60 used 4 relocation addresses![[Pasted image 20250714143459.png]]
The **relocation register** (also called base register) contains the starting physical address where a process is loaded in memory. Every time the CPU generates a logical address, the MMU (Memory Management Unit) automatically adds the relocation register value to convert it to a physical address.
- **Program generates logical address:** The CPU executes an instruction that references address `346` (this is a relative address from the program's perspective)
- **Relocation register contains base address:** The relocation register holds `14000` - this is where the process actually starts in physical memory
- **MMU performs address translation:**
    - Logical address (346) + Relocation register (14000) = Physical address (14346)
    - The MMU hardware automatically does this addition
- **Memory access:** The actual memory access happens at physical address `14346`
#### Key Advantages:
- **Dynamic relocation:** The process can be loaded anywhere in memory by simply changing the relocation register value
- **Hardware support:** The address translation happens automatically in hardware (fast)
- **Process mobility:** A running process can be moved to different memory locations by updating the relocation register
- **Memory protection:** Can be combined with limit registers to prevent processes from accessing memory outside their allocated space

# Dynamic loading
A memory management technique that optimizes memory usage by loading program modules only when they're actually needed.
##### The Problem It Solves:
Previously, we assumed that **entire programs** must be loaded into memory before execution. This wastes memory because:
- Not all parts of a program are used in every execution
- Large programs might have many routines that are rarely called
- Memory is occupied by unused code
#### How Dynamic Loading Works:
**Load-on-Demand:** Instead of loading everything at startup, routines (modules) are loaded into memory only when they're called/used for the first time.

**Storage Format:** All routines are kept on disk in **relocatable load format** - ready to be loaded at any memory location when needed.

#### Key Benefits:
1. **Better Memory Utilization:** Memory is only used for code that's actually running
2. **Reduced Load Time:** Programs start faster since only essential parts are loaded initially
3. **Support for Large Programs:** Programs can be larger than available memory since unused parts stay on disk

#### Practical Use Cases:
**Exception Handling:** Perfect example - error handling code takes up significant space but is rarely used. With dynamic loading, it only occupies memory when an exception actually occurs.
**Infrequently Used Features:** Menu systems, help functions, advanced features that most users never access.

#### Implementation Details:
- **No Special OS Support Required:** This can be implemented at the application level
- **Programmer Responsibility:** Developers must design their programs to take advantage of dynamic loading
- **OS Can Help:** Operating systems can provide libraries and tools to make dynamic loading easier to implement

## Dynamic Linking
A more advanced technique than dynamic loading that deals with how libraries are connected to programs at runtime.
- **Dynamically linked libraries** - system libraries that are linked to user programs when the programs are run.
     - Similar to dynamic loading, but linking, rather han loading is postponed until execution time.
#### How It Works:
##### 1. **Stub Mechanism:**
- Instead of including the actual library code, programs contain small pieces of code called **stubs**
- Each stub is responsible for locating one specific library routine in memory
- The stub initially contains code to find and load the library routine
##### 2. **Runtime Linking Process:**
- When a library function is called for the first time, the stub executes
- The stub locates the appropriate library routine in memory
- Once found, the **stub replaces itself** with the actual address of the routine
- Future calls go directly to the library routine (no more stub overhead)
##### 3. **Operating System Role:**
- The OS checks if the required library routine is already in the process's memory address space
- If not present, the OS loads it into the address space
- Multiple processes can share the same library code in memory

>  Comparison with Dynamic Loading:
> - **Dynamic Loading:** Loads different parts of the same program on demand
> - **Dynamic Linking:** Links external libraries to the program at runtime

## Linking vs Loading
##### **Linking** - Connecting Code Modules
**Purpose:** Combines separate code modules and resolves references between them
**What it does:**
- Takes multiple object files (your code + libraries) and combines them
- Resolves external references (when your code calls a function from a library)
- Creates a single executable or prepares modules to work together
- Handles symbol resolution (matching function calls with function definitions)
**Types:**
- **Static Linking:** Done at compile time - libraries become part of executable
- **Dynamic Linking:** Done at runtime - libraries remain separate
**Example:** Your program calls `printf()` - linking finds the actual `printf()` function in the C library and connects your call to it

#### **Loading** - Bringing Code into Memory
**Purpose:** Brings executable code from storage (disk) into memory for execution
**What it does:**
- Copies program code from disk to RAM
- Allocates memory space for the program
- Sets up the program's memory layout (code, data, stack, heap)
- Prepares the program for execution by the CPU
**Types:**
- **Static Loading:** Entire program loaded at once
- **Dynamic Loading:** Parts loaded on-demand during execution

## Contiguous Memory Allocation
- Main Memory must support both OS and user processes
- Limited resource- must allocate efficiently
- Contiguous Allocation is one early method
- Main memory is usually divided into 2 partitions:

**Basic Approach**: Contiguous allocation divides main memory into two distinct partitions:
1. **Lower Memory Partition**: Reserved for the resident operating system, which includes the interrupt vector table (used to handle hardware and software interrupts)
2. **Higher Memory Partition**: Dedicated to user processes

**Process Organization**: Each user process gets allocated a single, uninterrupted block of memory addresses. This means all the memory locations assigned to a process are physically adjacent to each other in RAM.

 **Why "Contiguous"?**
The term "contiguous" means "touching" or "adjacent." In this context, it means that when a process is loaded into memory, it occupies a continuous block of memory addresses rather than being scattered across different memory locations.

- **Relocation registers** used to protect user processes from each other and from changing OS code and data
     - Base register contains value of smallest physical address
     - Limit register contains range of logical addresses - each logical address must be less than the limit register.
     - MMU maps logical address *dynamically*
     - Can then allow actions such as kernel code being **transient** - comes and goes as needed. Thus, kernel can change size dynamically.![[Pasted image 20250714155240.png]]

## Multiple-partition Allocation

**Variable-partition System**
- Memory partitions are created dynamically based on each process's actual memory requirements
- Unlike fixed partitions, these can be any size needed
**Holes (Free Memory Blocks)**
- **Definition**: Blocks of available memory scattered throughout the system
- **Characteristics**: Various sizes, distributed across different memory locations
- **Purpose**: Available space where new processes can be allocated
**Allocation Process**
1. When a new process arrives, the OS searches for a hole large enough to accommodate it
2. The process is allocated memory from a suitable hole
3. If the hole is larger than needed, it gets split (process takes what it needs, remainder stays as a smaller hole)
 **Deallocation Process**
- When a process terminates, its memory partition becomes a new hole
- **Coalescing**: Adjacent free partitions are automatically combined into larger holes to reduce fragmentation

**OS Bookkeeping**
The operating system maintains data structures to track:
- **Allocated partitions**: Which memory blocks are currently in use and by which processes
- **Free partitions (holes)**: Which memory blocks are available for allocation![[Pasted image 20250714160122.png]]
The sequence shows:
1. **Initial state**: OS, Process 5, Process 8, Process 2
2. **Process 8 terminates**: Creates a hole where Process 8 was
3. **Process 9 arrives**: Gets allocated to the hole left by Process 8
4. **Process 5 terminates**: Creates another hole, and adjacent free spaces get combined

### Dynamic Storage-Allocation Problem
![[Pasted image 20250714160737.png]]

## Fragmentation
![[Pasted image 20250714160855.png]]
![[Pasted image 20250714161057.png]]
## Non-contiguous Allocation
- Partition the program into a number of small units , each of which can reside in a different part of the memory.
- need hardware support.
- Various methods to do the partitions:
     - Segmentation
     - Paging
     - Paged Segmentation

### Segmentation

**User-Centric Memory View**
- Segmentation supports the programmer's logical view of memory organization
- Instead of seeing memory as one continuous block, it matches how developers conceptually structure their programs

 **Segments as Logical Units**
A program is divided into meaningful, logical components called **segments**:
**Code Segments:**
- **Main program**: The primary execution code
- **Procedures/Functions/Methods**: Individual callable routines
**Data Segments:**
- **Global variables**: Data accessible throughout the program
- **Local variables**: Data specific to particular functions
- **Arrays**: Collections of related data
- **Common block**: Shared data areas
**System Segments:**
- **Stack**: For function calls and local variables
- **Symbol table**: For debugging and linking information

###### **Non-Contiguous Memory Allocation**
- **Key Advantage**: Each segment can be placed in different, non-adjacent parts of physical memory
- **Flexibility**: Unlike contiguous allocation, segments don't need to be placed next to each other
- **Dynamic Loading**: Segments can be loaded and unloaded independently

###### **Circumventing Contiguous Allocation**
- **Problem Solved**: Eliminates the requirement that an entire program must occupy one continuous block of memory
- **Benefits**: Better memory utilization, reduced fragmentation, and ability to load larger programs than available contiguous memory would allow
- ![[Pasted image 20250714163113.png]]
- ![[Pasted image 20250714163230.png]]
### Segmentation Architecture
![[Pasted image 20250714164119.png]]
![[Pasted image 20250714164322.png]]
### 🧠 **Understanding the Diagram Step-by-Step**
1. **Logical Address from CPU:**
    - The CPU generates a logical address in two parts:
        - **Segment number `s`**
        - **Offset `d`**
2. **Segment Table Lookup:**
    - The **segment number `s`** is used to index into the **segment table**.
    - The **segment table** entry gives:
        - **Base**: Starting physical address of that segment.
        - **Limit**: Size (length) of the segment.
3. **Bounds Check (Limit Comparison):**
    - The hardware checks:  
        **Is `d` < `limit`?**
        - ✅ **Yes** → Offset is valid.
        - ❌ **No** → Trap → Addressing error (illegal access).
4. **Address Translation:**
    - If the offset is valid, the final **physical address** is calculated as:  
        **Physical Address = Base + Offset (d)**    
5. **Accessing Physical Memory:**
    - The translated address is then used to access **physical memory**.

# Paging
> https://claude.ai/share/4115610b-ab2a-4ddb-a2ee-4a966e1365ee
> important explanation with example provided
##### Why Paging is Required
**Problem**: In early computing systems, processes needed to be loaded entirely into contiguous blocks of physical memory. This created several issues:

- **External fragmentation**: Free memory becomes scattered in small, unusable chunks
- **Memory waste**: Large contiguous blocks were hard to find
- **Inflexibility**: Process size was limited by the largest available contiguous block

##### How Paging Solves This
Paging allows a process's memory to be **non-contiguous** by dividing memory into fixed-size blocks:

1. **Physical memory** is divided into **frames** (typically 4KB each)
2. **Logical memory** (process view) is divided into **pages** of the same size
3. **Storage/disk** is divided into **blocks** of the same size

**1. Process is divided into fixed-size blocks**
- The process (in logical memory) is split into equal-sized chunks called **pages**
- Each page can be placed in any available frame in physical memory
- This uniform size makes management much simpler
**2.Physical memory divided into frames**
-  **Frames** are the physical memory equivalent of pages
- Frame size is a power of 2, typically between 512 bytes and 16 MB
- Common sizes: 4KB, 8KB, 16KB (4KB is most common)
- Power of 2 sizing makes address calculations efficient using bit operations
**3. Logical memory divided into pages**
- **Pages** are the logical memory blocks as seen by the process
- Same size as frames to ensure perfect fit
- Process thinks its memory is contiguous, but pages can map to any frames
**4. Backing store split into blocks**
- **Backing store** = secondary storage (hard disk) where programs are permanently stored
- Also divided into blocks of the same size as frames and pages
- Ensures seamless transfer between disk, memory, and process space
**5. Physical memory allocated when available**
- **Dynamic allocation**: Frames are assigned to pages only when needed
- No need to pre-allocate large contiguous blocks
**6. Avoids external fragmentation**
- **External fragmentation**: Free memory exists but is scattered in unusable small pieces
- Paging eliminates this because any free frame can hold any page
**7. Still have internal fragmentation**
- **Internal fragmentation**: Wasted space within allocated blocks
- The last page of a process may not be completely filled
- However, this waste is minimal (at most one page size per process)
> ![[Pasted image 20250716233026.png]]

##### Key Benefits
- **Eliminates external fragmentation**: Since all blocks are the same size, any free frame can hold any page
- **Efficient memory utilization**: Memory can be allocated in small, uniform chunks
- **Process flexibility**: A process can be loaded into any available frames, regardless of their physical location
- **Simplified allocation**: The OS just needs to find any free frame, not a large contiguous block
##### The Trade-off
While paging eliminates external fragmentation, it still has **internal fragmentation** - the last page of a process may not be completely filled, wasting some space within that page. However, this waste is minimal (at most one page size per process) compared to the significant external fragmentation problems it solves.

This foundation enables advanced features like virtual memory, demand paging, and efficient multitasking.
- ![[Pasted image 20250716233520.png]]
- **Paging :**
- keeps track of all free frames
- To run a program of size N pages, need to find N free frames and load program from backing store.
- Set up a page table to translate logical to physical addresses
- Page table itself is stored in RAM (fast access needed)
- **PTBR (Page Table Base Register)**: Points to where this process's page table starts in memory
- **PTLR (Page Table Length Register)**: Tells how many entries the page table has
- Still have internal fragmentation
#### Address Translation Scheme
- Assume the logical address space is 2^m
- Assume page size is 2^n
- Address generated by CPU is divided into 2 parts:
     **Page Number (p)**:
     - Size: (m - n) bits
     - Used as an index into the **page table**
     - The page table contains the base address of each page in physical memory
     - This tells us which physical page frame contains our data
    **Page Offset (d)**:
    - Size: n bits
    - Combined with the base address from the page table to calculate the exact physical memory address
    - This tells us the specific location within that page![[Pasted image 20250717000845.png]]
- ![[Pasted image 20250717001655.png]]
- ((DOUBT IN EXAMPLE)) LEC45
- ![[Pasted image 20250717001721.png]]
- ![[Pasted image 20250717002019.png]]
- ![[Pasted image 20250717002309.png]]
> **TLB (Translation Lookaside Buffer)** is a high-speed cache that stores recent page table entries to speed up address translation in paging systems.
- ![[Pasted image 20250717002839.png]]
> A **Context Switch** is the process of saving the state of a currently running process and loading the state of another process so that the CPU can switch from executing one process to another.
- ![[Pasted image 20250717002942.png]]
- ![[Pasted image 20250717003006.png]]
> **Effective Access Time (EAT)** is the average time it takes to access memory when using a Translation Lookaside Buffer (TLB) in a paging system. It accounts for both TLB hits and misses.

## Memory Protection
![[Pasted image 20250717003125.png]]
![[Pasted image 20250717003227.png]]
![[Pasted image 20250717003249.png]]
![[Pasted image 20250717003451.png]]
### Structure of Page Table
![[Pasted image 20250717003552.png]]
This slide illustrates the **Structure of the Page Table** and highlights a major problem with simple paging implementations - the enormous size of page tables in modern systems.
#### The Problem with Straight-Forward Paging:

**32-bit Address Space Example:**
**Given:**
- 32-bit logical address space = 2^32 addresses
- Page size = 1 KB = 2^10 bytes
- Each page table entry = 4 bytes
**Calculations:**
- **Number of pages** = 2^32 ÷ 2^10 = 2^22 = 4 million pages
- **Page table size** = 4 million entries × 4 bytes = **16 MB per process**
 **Address Breakdown:**
The diagram shows how a 32-bit address is divided:
- **Page number (p)**: 22 bits (can represent 2^22 = 4M pages)
- **Page offset (d)**: 10 bits (can represent 2^10 = 1024 bytes within each page)
#### Major Issues:

**1. Massive Memory Overhead:**
- **Every process** needs its own 16 MB page table
- With 100 processes running: 100 × 16 MB = **1.6 GB just for page tables**
- This was enormous when typical systems had much less RAM
 **2. Contiguous Memory Allocation:**
- Traditional approach requires page table to be stored contiguously in memory
- Finding 16 MB of contiguous memory becomes difficult
- Wastes memory even when process doesn't use full address space
**3. The 64-bit Problem:**
The slide hints at an even bigger issue: **"What about a 64-bit logical address space?"**

For 64-bit systems with 4 KB pages:
- Page number bits = 64 - 12 = 52 bits
- Number of pages = 2^52 entries
- Page table size = 2^52 × 8 bytes = **36 million terabytes per process!**
This is clearly impossible with current technology.

This slide sets up the motivation for more sophisticated page table structures like:
- **Hierarchical page tables** (multi-level)
- **Hashed page tables**
- **Inverted page tables**

## **Hierarchical page tables**
- **Break up the logical address space** into multiple page tables
- **"Page the page table"** - treat page table entries like pages themselves
##### Two-Level Page Table Structure:
**Components:**
1. **Outer Page Table** (left side):
    - Small, always kept in memory
    - Contains pointers to inner page tables
    - Each entry points to a "page of page table"
2. **Inner Page Tables** (middle):
    - Multiple smaller page tables
    - Each covers a portion of the address space
    - Only created when needed (for used address regions)
3. **Actual Memory Pages** (right side):
    - The final data pages in physical memory
![[Pasted image 20250717004412.png]]
##### How It Works:

**Address Translation Process:**
1. **First level**: Use part of logical address to index into outer page table
2. **Second level**: Use another part to index into the appropriate inner page table
3. **Final step**: Use page offset to find exact location in physical memory

 **Address Structure:**
For a two-level system, the logical address is divided into:
- **Outer page number** (indexes outer page table)
- **Inner page number** (indexes inner page table)
- **Page offset** (offset within the final page)

#### Major Advantages:

**1. Space Efficiency:**
- **Only allocate inner page tables for used address regions**
- If a process only uses 10% of its address space, you only need 10% of the page table entries
- Dramatically reduces memory overhead

 **2. No Contiguous Memory Requirement:**
- Inner page tables can be scattered throughout memory
- No need to find large contiguous blocks for page tables

 **3. Demand Allocation:**
- Inner page tables created only when that portion of address space is accessed
- Supports sparse address spaces efficiently
![[Pasted image 20250717004825.png]]
![[Pasted image 20250717004855.png]]
![[Pasted image 20250717004914.png]]
![[Pasted image 20250717004927.png]]
![[Pasted image 20250717004941.png]]
## Hashed page table
![[Pasted image 20250717005424.png]]
 **Structure:**
- Page table is organized as a **hash table**
- Each hash table entry contains a **chain (linked list)** of elements
- Multiple virtual page numbers can hash to the same location (**hash collisions**)

**Each Chain Element Contains:**
1. **Virtual page number** - to identify which page this entry represents
2. **Physical frame number** - the actual translation
3. **Pointer to next element** - to handle hash collisions

![[Pasted image 20250717005029.png]]
#### Address Translation Process:
**Steps:**
1. **Hash the virtual page number** using a hash function
2. **Access the hash table** at the computed index
3. **Search the chain** at that location
4. **Compare virtual page numbers** in the chain until a match is found
5. **Extract the physical frame number** when match is found
6. **Combine with page offset** to get final physical address

## Inverted Page Table

![[Pasted image 20250717005642.png]]
##### How It Works
Each entry in the inverted page table contains:
- The **virtual address** of the page currently stored in that physical memory location
- **Process information** identifying which process owns that page
The slide asks about the maximum size of the inverted page table, which is an important consideration because:
- The size is directly proportional to the amount of **physical memory** in the system
- If you have N physical page frames, you need exactly N entries in the inverted page table
- This makes the table size predictable and bounded by physical memory constraints
 
 **Advantage**
This approach can be more memory-efficient than traditional page tables, especially when processes don't use their entire virtual address space, since you only track pages that are actually in physical memory rather than all possible logical pages.
> https://claude.ai/share/d47feb03-4913-4d5f-89e2-7a62efacba6c
> ![[Pasted image 20250717010001.png]]
![[Pasted image 20250717010328.png]]
![[Pasted image 20250717010429.png]]

## Example Architecture
![[Pasted image 20250717010517.png]]
![[Pasted image 20250717010522.png]]
![[Pasted image 20250717010533.png]]
![[Pasted image 20250717010540.png]]
![[Pasted image 20250717010546.png]]
![[Pasted image 20250717010552.png]]
![[Pasted image 20250717010557.png]]
![[Pasted image 20250717010622.png]]
