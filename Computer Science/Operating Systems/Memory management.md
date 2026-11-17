Memory management in an [[Start | operating system]] refers to how processes are allowed access to the memory, which process can access what part of the physical memory, and how processes are allocated memory space in the first place.

## Memory Protection
One way of protecting memory is to check the requested address space against what a program should be allowed. For example if a process requests address location 200 through 400 and the allocated memory space is 300 through 500, the OS will invalidate that request.
This is implemented using two registers that hold the *base* address of memory and a *limit* integer that holds the number of bytes the process is allocated.
>[!note]
The OS itself, of course, has unrestricted access to all memory and registers.

## Address Generation
The CPU generates a logical memory address which is then routed through the Memory Management Unit that translates it to physical memory address.

