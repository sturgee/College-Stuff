A program in execution is called process.

Process execution must proceed in a sequential order.

The OS assigns an unique ID to every process.

For a process to take place the program must be brought into the main memory and other allocation (such as ALU register allocation) must be done.

A process also contains metadata apart from the process ID which is called the Process Control Block. This metadata allows for [[Context Switching|switching of context]]. This PCB includes information such as:

- Program Counter
- Stack
- CPU registers
- Memory Management information
- Execution state (running/ready/etc)
- Scheduling Info (priority levels)
- etc