Virtual memory is a memory management technique used by operating system to give the appearance of a large, continuous memory to an application, even when the available physical memory (RAM) is not large enough and not necessarily allocated in a continuous manner.
The process is usually divided into pages that are individually loaded into the main memory when required and move those out when done.

During execution of a large program, the entirety of the program is not loaded into the main memory. Instead, only the portion required is loaded for execution. 

This technique is also used to efficiently manage memory while other processes are running in the background that need space in the main memory.

### The following implementation of virtual memory are relevant:
1. Overlaying
2. Paging
3. Segmentation
4. Page Segmentation
5. Segmented Paging