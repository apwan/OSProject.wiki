<div align="center">
<h1> Design Doc for Project 2 </h1>
<p> Instructed by <i>Xu Wei</i> </p>
<p> Chen Xiaoqi, Ku Lok Sun, Wu Yijie, Zhang Hanrui </p>
<p> Due on April 22, 2015 </p>
</div>

==================================================================================
## TASK I: File System

### Description
creat, open, read, write, close, and unlink, documented in syscall.h.

### Requirement
  1. Code can be placed in UserProcess.java
  2. Kill users' arguments passed to kernal. Prevent corruption of internal 
  kernal state.
  3. Prevent users' programs causing the Processor to throw an exception, the 
  process will be killed cleanly and its resources freed
  4. Only the root (first) process can involved halt().
  5. Use UserProcess.readVirtualMemory and UserProcess.writeVirtualMemory to 
  transfer memory between the user process and the kernel.
  6. Strings in virtua10. l address space are null-terminated. The maximum length 
  of for strings passed as arguments to system calls is 256 bytes. 
  7. System call return -1 for error or values documented in test/syscall.h
  8. Processes start with file descriptors 0 and 1 must refer to standard input 
  and standard output. Use UserKernel.console.openForReading() and 
  UserKernel.console.openForWriting()
  9. Standard Input and Standard Output can be closed.
  10. Examine carefully the specifications for FileSystem and StubFileSystem in
  order to determine what functionality you should provide in your syscalls, and
  what is handled by the file system
  11. Do NOT implement any file locking.
  12. Signal Error when ThreadedKernel.fileSystem.open() returns a null OpenFile.
  13. Support 16 concurrently open files per process, including stdin and stdout.
  14. Each file that a process has opened should have a unique file descriptor 
  (see syscall.h for details)
  15. File descriptor can be reused if the file associated with it is closed, 
  and that different processes can use the same file descriptor (i.e. integer) 
  to refer to different files.

### Solution


### Test Case

==================================================================================
## TASK II: Multiprogramming

### Description
make it work for multiple user processes

### Requirement
  
  1. Allocating the machine's physical memory so that different processes do not
  overlap in their memory usage.

    1. User programs effectively have no dynamic memory allocation needs (and 
    therefore, no heap).
    2. Allocate a fixed number of pages for the processe's stack; 8 pages should 
    be sufficient.
    3. Suggest maintaining a global linked list of free physical pages (perhaps 
    as part of the UserKernel class).
    4. Use synchronization where necessary when accessing the global linked list
    5. NOT acceptable to only allocate pages in a contiguous block

  2. Make UserProcess.readVirtualMemory and UserProcess.writeVirtualMemory work 
  with multiple user processes, which copy data between the kernel and the 
  user's virtual address space.

    1. The physical memory of the MIPS machine is accessed through the method 
    Machine.processor().getMemory().
    2. The total number of physical pages is Machine.processor().getNumPhysPages(). 
    3. Maintain the pageTable for each user process, which maps the user's 
    virtual addresses to physical addresses. 
    4. The TranslationEntry class represents a single virtual-to-physical page 
    translation. 
    5.  The field TranslationEntry.readOnly should be set to true if the page is 
    coming from a COFF section which is marked as read-only. You can determine 
    this using the method CoffSection.isReadOnly().  
    6. These methods must always return the number of bytes transferred (even if
     that number is zero).  
  
  3. Modify UserProcess.loadSections() so that it allocates the number of pages that it needs.
    
    1. Based on the size of the user program, using the allocation policy that you decided upon above. 
    2. Set up the pageTable structure for the process so that the process is loaded into the correct physical memory pages. 
    3. exec() should return an error, if the new user process cannot fit into physical memory. 
    4. User threads (see the UThread class) already save and restore user machine state, as well as process state, on context switches. So, you are not responsible for these details. 

### Solution

### Test Case:

==================================================================================
## TASK III: System Calls

### Description
exec, join, and exit

### Requirement
  1. Use readVirtualMemory and readVirtualMemoryString to transfer memory between the kernel and the user process.
  2. Bullet-proof syscall.
  3. The parent and child do not directly share memory or file descriptors.
  4. Only a process's parent can join to it, not grandparent.
  5. The process ID should be a globally unique positive integer.
  6. Maintain a static counter which indicates the next process ID to assign.
  7. Assume that the process ID counter will not overflow. 
  8. When a process calls exit(), it terminated and clean up any state associated 
  with it (i.e. free up memory, close open files, etc)
  9. Don't forget to call exit(), for the process exits abnormally.
  10. The exit status of the exiting process should be transferred to the 
  parent, in case the parent calls the join system call.
  11. The exit status of a process that exits abnormally is up to you.
  12. Parent can join even child process exit abnormally.
  13. The last process to call exit() should cause the machine to halt by calling 
  Kernel.kernel.terminate(). (cannot use halt())

### Solution

### Test Case
  1. Put some statement after exit(0), make sure exit(0) function normally.
==================================================================================
## TASK IV: Lottery Scheduler

### Description
extends PriorityScheduler;  must do priority donation.

### Requirement
  1. Extends PriorityScheduler.
  2. The only major difference is the mechanism used to pick a thread from a queue: a lottery is held.
  3. Waiting threads transfer tickets to threads they wait for.
  4. The owner's ticket count is the sum of its own tickets and the tickets of all waiters.
  5. Your solution should work even if there are billions of tickets in the system.
  6. When LotteryScheduler.increasePriority() is called, the number of tickets held 
  by a process should be incremented by one. Similarly, for decreasePriority(), 
  the number should be decremented by one.
  7. The total number of (real) tickets in the system is guaranteed not to exceed Integer.MAX_VALUE.
  8. The maximum individual priority is now also Integer.MAX_VALUE.
  9. The minimum individual priority is 1.

### Test Case

