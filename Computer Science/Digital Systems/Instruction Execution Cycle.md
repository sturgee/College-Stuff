The process follows a simple set of steps as follows:
Fetch -> Decode -> Execute -> Fetch (next instruction)

## 1. Fetch
The CPU fetches the instructions (of the program) from the main memory by referring to the PC (Program Counter) that contains the address of the next instruction. The address is copied into the MAR (Memory Address Register) and the main memory sends the instruction to the MDR (Memory Data Register). This instruction is moved into the IR (Instruction Register).
The PC is incremented.

## 2. Decode
The CU (Control Unit) interprets the instruction from the IR to determine which operation needs to be done.

## 3. Execute
The CPU executes the instruction using the ALU (Arithmetic and Logic Unit), moves data, reads or writes data or updates program counter if it is a jump operation.