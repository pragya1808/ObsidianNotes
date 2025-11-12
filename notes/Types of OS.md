### 1. **Batch Operating System**

- Oldest type (used in 1960s).
- Jobs (programs) with similar requirements are grouped (batched) and executed one after another.
- No direct user interaction.
- Example: Early IBM mainframe systems.
---
### 2. **Time-Sharing Operating System (Multitasking OS)**
- CPU time is divided among multiple users/programs (each gets a **time slice**).
- Users interact directly with the system via terminals. 
- If one program waits (e.g., for I/O), CPU switches to another.
- Examples: UNIX, modern Linux, Windows (when multitasking).

---

### 3. **Multiprogramming OS**
- Multiple programs are loaded into memory and CPU switches among them to keep itself busy.
- Increases CPU utilization.
- Example: Early UNIX, IBM OS/360.
---
### 4. **Real-Time Operating System (RTOS)**
- Used where **time deadlines are critical** (embedded systems, robots, aircraft control, medical devices).
- Types:
    - **Hard real-time**: Deadlines **must** be met (miss = system failure).  
        Example: Airbag system in cars.
    - **Soft real-time**: Deadlines are important but not fatal if missed.  
        Example: Video streaming.
---
### 5. **Distributed Operating System**
- A collection of independent computers connected via a network that appear as a single coherent system to users.
- Resources and computation are shared.
- Example: LOCUS, Amoeba, modern cluster/cloud systems.
---
### 6. **Network Operating System**
- Provides services to computers connected in a network (file sharing, printer access, communication).
- Each computer has its own OS, but they can interact.
- Example: Novell NetWare, early Windows Server versions.
---
### 7. **Mobile Operating System**

- Designed for smartphones, tablets, handheld devices.
- Combines features of personal computers + real-time needs.
- Examples: Android, iOS, Windows Phone.
---

### 8. **Single-user vs Multi-user OS**

- **Single-user**: Only one user at a time. (e.g., MS-DOS, Windows for personal PCs).
- **Multi-user**: Supports many users at once. (e.g., UNIX/Linux).
---

### 9. **Single-tasking vs Multi-tasking OS**
- **Single-tasking**: Runs one process at a time (MS-DOS).
- **Multi-tasking**: Runs multiple processes at the same time (Linux, Windows).