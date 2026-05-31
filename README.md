# Operating System Interview Sheet

Brief revision of the top 100 OS interview questions.

## 1. OS Fundamentals

1. What is Operating System?
   Software that manages hardware and software resources.
2. Main Functions of OS?
   Process, Memory, File, Device, and Security Management.
3. Examples of OS?
   Windows, Linux, macOS, Android.
4. What is Kernel?
   Core part of Operating System.
5. Types of OS?
   Batch, Time Sharing, Distributed, Real-Time.
6. What is System Call?
   Interface between user program and OS.
7. What is Multiprogramming?
   Multiple programs kept in memory simultaneously.
8. What is Multitasking?
   Running multiple tasks concurrently.
9. What is Multiuser OS?
   Supports multiple users.
10. What is Multiprocessing?
    Using multiple CPUs.

## 2. Process Management

11. What is Process?
    Program in execution.
12. What is PCB?
    Process Control Block.
13. Process States?
    New, Ready, Running, Waiting, Terminated.
14. What is Context Switching?
    Switching CPU from one process to another.
15. What is Process Scheduling?
    Selecting process for CPU execution.
16. What is CPU Burst?
    Time process uses CPU.
17. What is I/O Burst?
    Time process waits for I/O.
18. What is Throughput?
    Processes completed per unit time.
19. What is Turnaround Time?
    Completion Time - Arrival Time.
20. What is Response Time?
    First Response - Arrival Time.

## 3. Threads

21. What is Thread?
    Smallest unit of execution.
22. Process vs Thread?
    Process has separate memory; threads share memory.
23. Benefits of Threads?
    Faster execution and resource sharing.
24. User-Level Thread?
    Managed by user library.
25. Kernel-Level Thread?
    Managed by OS.
26. Multithreading?
    Multiple threads in one process.
27. Thread Lifecycle?
    New, Runnable, Running, Blocked, Terminated.
28. Advantages of Multithreading?
    Responsiveness and performance.
29. What is Concurrency?
    Multiple tasks progress simultaneously.
30. What is Parallelism?
    Tasks execute simultaneously.

## 4. CPU Scheduling

31. What is Scheduling?
    Selecting process for execution.
32. FCFS?
    First Come First Serve.
33. SJF?
    Shortest Job First.
34. SRTF?
    Shortest Remaining Time First.
35. Round Robin?
    Each process gets fixed time quantum.
36. Priority Scheduling?
    Higher priority executes first.
37. Preemptive Scheduling?
    CPU can be taken away.
38. Non-Preemptive Scheduling?
    Process keeps CPU until completion.
39. What is Starvation?
    Low priority process never executes.
40. What is Aging?
    Increasing priority to avoid starvation.

## 5. Synchronization

41. What is Critical Section?
    Code accessing shared resources.
42. What is Race Condition?
    Multiple processes access shared data.
43. What is Synchronization?
    Coordinating process execution.
44. What is Mutex?
    Mutual exclusion lock.
45. What is Semaphore?
    Synchronization mechanism.
46. Types of Semaphore?
    Binary and Counting.
47. What is Monitor?
    High-level synchronization construct.
48. Producer Consumer Problem?
    Classic synchronization problem.
49. Reader Writer Problem?
    Multiple readers and writers.
50. Dining Philosophers Problem?
    Deadlock synchronization problem.

## 6. Deadlock

51. What is Deadlock?
    Processes wait forever for resources.
52. Conditions for Deadlock?
    Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait.
53. What is Deadlock Prevention?
    Eliminate one condition.
54. What is Deadlock Avoidance?
    Avoid unsafe state.
55. What is Banker's Algorithm?
    Deadlock avoidance algorithm.
56. What is Safe State?
    Deadlock-free state.
57. What is Unsafe State?
    May lead to deadlock.
58. What is Deadlock Detection?
    Finding deadlock occurrence.
59. What is Deadlock Recovery?
    Breaking deadlock.
60. How to Prevent Deadlock?
    Resource ordering.

## 7. Memory Management

61. What is Memory Management?
    Managing main memory.
62. What is Paging?
    Fixed-size memory blocks.
63. What is Page?
    Fixed-size memory unit.
64. What is Frame?
    Physical memory block.
65. What is Segmentation?
    Variable-size memory allocation.
66. Paging vs Segmentation?
    Fixed size vs Variable size.
67. What is Fragmentation?
    Unused memory space.
68. Internal Fragmentation?
    Unused space inside allocated block.
69. External Fragmentation?
    Free memory scattered.
70. What is Compaction?
    Combining fragmented memory.

## 8. Virtual Memory

71. What is Virtual Memory?
    Uses disk as extension of RAM.
72. Why Virtual Memory?
    Run larger programs.
73. What is Demand Paging?
    Pages loaded when needed.
74. What is Page Fault?
    Page not found in memory.
75. What is Thrashing?
    Excessive page swapping.
76. What is TLB?
    Translation Lookaside Buffer.
77. FIFO Page Replacement?
    Replace oldest page.
78. LRU Page Replacement?
    Replace least recently used page.
79. Optimal Page Replacement?
    Replace page used farthest in future.
80. Best Page Replacement?
    Optimal (theoretical).

## 9. File System

81. What is File?
    Collection of related data.
82. What is File System?
    Organizes files on storage.
83. Types of File Access?
    Sequential and Direct.
84. What is Directory?
    Stores file information.
85. What is Inode?
    Stores file metadata in Linux.
86. What is File Descriptor?
    Unique file identifier.
87. What is Disk Scheduling?
    Order of disk access requests.
88. FCFS Disk Scheduling?
    First request served first.
89. SSTF Disk Scheduling?
    Shortest Seek Time First.
90. SCAN Algorithm?
    Elevator disk scheduling.

## 10. Most Asked Interview Questions

91. What is OS?
92. What is Kernel?
93. Process vs Thread?
94. What is Context Switching?
95. What is Scheduling?
96. FCFS vs Round Robin?
97. What is Deadlock?
98. What is Semaphore?
99. What is Paging?
100. What is Virtual Memory?

## Advanced Operating System Interview

Top 100 advanced questions.

### 1. Advanced Process Management

1. What is PCB?
   Process Control Block stores process information.
2. Contents of PCB?
   PID, State, Program Counter, Registers, Memory Info.
3. What is Process Image?
   Code + Data + Stack + Heap.
4. What is Process Creation?
   Creating a new process using `fork()`.
5. What is `fork()`?
   Creates child process.
6. What is `exec()`?
   Replaces current process image.
7. What is Zombie Process?
   Terminated process whose PCB still exists.
8. What is Orphan Process?
   Child process whose parent terminates.
9. How to remove Zombie Process?
   Parent calls `wait()`.
10. Difference between `fork()` and `exec()`?
    `fork` creates process, `exec` replaces process.

### 2. Advanced Threading

11. What is Thread Pool?
    Collection of reusable threads.
12. Why Thread Pool?
    Reduce thread creation overhead.
13. User-Level Thread Advantages?
    Fast creation and switching.
14. Kernel-Level Thread Advantages?
    True parallelism.
15. What is Multicore Processing?
    Using multiple CPU cores.
16. What is Hyperthreading?
    Single core behaves as multiple logical cores.
17. What is Thread Starvation?
    Thread never gets CPU.
18. What is Thread Synchronization?
    Coordinating thread execution.
19. What is Join()?
    Wait for thread completion.
20. What is Daemon Thread?
    Background service thread.

### 3. Advanced CPU Scheduling

21. What is Dispatcher?
    Transfers CPU control.
22. What is Dispatch Latency?
    Time to switch process.
23. What is Convoy Effect?
    Short jobs wait behind long job.
24. Which Scheduling Gives Minimum Waiting Time?
    SJF.
25. Why SJF Not Practical?
    Future burst time unknown.
26. What is Real-Time Scheduling?
    Deadline-based scheduling.
27. Hard Real-Time System?
    Missing deadline unacceptable.
28. Soft Real-Time System?
    Occasional deadline miss allowed.
29. What is Load Balancing?
    Distributing workload.
30. What is CPU Affinity?
    Binding process to CPU.

### 4. Advanced Synchronization

31. What is Spinlock?
    Busy waiting lock.
32. What is Busy Waiting?
    Repeatedly checking condition.
33. Why Busy Waiting Bad?
    Wastes CPU cycles.
34. What is Atomic Operation?
    Executes completely or not at all.
35. What is Compare and Swap?
    Atomic synchronization instruction.
36. What is Test and Set?
    Hardware synchronization primitive.
37. What is Bounded Buffer Problem?
    Producer Consumer Problem.
38. What is Readers Preference?
    Readers get priority.
39. What is Writers Preference?
    Writers get priority.
40. What is Priority Inversion?
    Low priority blocks high priority.

### 5. Deadlock Advanced

41. Resource Allocation Graph?
    Graph showing resource ownership.
42. Wait-for Graph?
    Deadlock detection graph.
43. Deadlock Prevention?
    Break one Coffman condition.
44. Deadlock Avoidance?
    Stay in safe state.
45. Deadlock Detection?
    Find existing deadlock.
46. Deadlock Recovery?
    Terminate processes.
47. Resource Preemption?
    Force resource release.
48. Coffman Conditions?
    Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait.
49. Safe Sequence?
    Order avoiding deadlock.
50. Banker's Algorithm Purpose?
    Avoid deadlock.

### 6. Advanced Memory Management

51. What is Logical Address?
    Generated by CPU.
52. What is Physical Address?
    Actual RAM address.
53. What is Address Binding?
    Mapping logical to physical.
54. What is MMU?
    Memory Management Unit.
55. What is Relocation?
    Adjust addresses during loading.
56. What is Overlay?
    Execute large programs in small memory.
57. What is Swapping?
    Move processes between RAM and disk.
58. What is Contiguous Allocation?
    Single continuous memory block.
59. What is Non-Contiguous Allocation?
    Memory spread across locations.
60. First Fit?
    Allocate first available block.
61. Best Fit?
    Allocate smallest sufficient block.
62. Worst Fit?
    Allocate largest available block.
63. Buddy System?
    Power-of-two memory allocation.
64. Slab Allocation?
    Kernel memory allocation method.
65. What is Memory Leak?
    Unused allocated memory not released.

### 7. Virtual Memory Advanced

66. What is Working Set?
    Active pages of process.
67. What is Locality of Reference?
    Recently used pages reused.
68. Types of Locality?
    Temporal and Spatial.
69. What is Page Table?
    Maps pages to frames.
70. Multi-Level Page Table?
    Hierarchical page table.
71. Inverted Page Table?
    One entry per frame.
72. What is Copy-On-Write?
    Duplicate page only when modified.
73. What is Huge Page?
    Large memory page.
74. What is Demand Segmentation?
    Segment loaded when needed.
75. What causes Thrashing?
    Too many page faults.

### 8. File System Advanced

76. What is Journaling?
    Logs changes before applying.
77. Why Journaling?
    Crash recovery.
78. What is FAT?
    File Allocation Table.
79. What is NTFS?
    Windows file system.
80. What is EXT4?
    Linux file system.
81. What is RAID?
    Multiple disk storage system.
82. RAID 0?
    Striping.
83. RAID 1?
    Mirroring.
84. RAID 5?
    Parity-based fault tolerance.
85. What is Mounting?
    Making file system accessible.

### 9. Operating System Security

86. What is Authentication?
    Verifying identity.
87. What is Authorization?
    Granting permissions.
88. What is Access Control Matrix?
    Permission table.
89. What is ACL?
    Access Control List.
90. What is Privilege Escalation?
    Gaining higher permissions.
91. What is Kernel Mode?
    Full hardware access.
92. What is User Mode?
    Restricted access.
93. Difference Between User and Kernel Mode?
    Privilege level.
94. What is Secure Boot?
    Verifies trusted startup.
95. What is Sandboxing?
    Running programs in isolation.

### 10. Most Asked Advanced Interview Questions

96. Process vs Thread
97. `fork()` vs `exec()`
98. Zombie vs Orphan Process
99. Semaphore vs Mutex
100. Paging vs Segmentation
101. Virtual Memory vs Physical Memory
102. Deadlock Prevention vs Avoidance
103. User Thread vs Kernel Thread
104. RAID Levels
105. User Mode vs Kernel Mode

### OS Interview Master Checklist

- [ ] Process
- [ ] Thread
- [ ] PCB
- [ ] `fork()`
- [ ] `exec()`
- [ ] Zombie Process
- [ ] Orphan Process
- [ ] Scheduling
- [ ] Context Switching
- [ ] Semaphore
- [ ] Mutex
- [ ] Critical Section
- [ ] Deadlock
- [ ] Banker's Algorithm
- [ ] Paging
- [ ] Segmentation
- [ ] TLB
- [ ] Virtual Memory
- [ ] Thrashing
- [ ] Copy-On-Write
- [ ] File Systems
- [ ] RAID
- [ ] User Mode
- [ ] Kernel Mode
- [ ] System Calls
