# 1. Immediate Addressing Mode
The data is part of the instruction (the microprocessor fetches the instruction and the data comes along with it) and thus the microprocessor does not have to search for it.
## 8085
MVI A, 40
ADI 50
SUI 70
## 8086
MOV AX, 40
ADD BX, 50
SUB CX, 10
# 2. Register Addressing Mode
The data is specified to be in a CPU register in the instruction.
## 8085
The microprocessor implicitly assumes that the other operand is present in the accumulator A.
ADD B
MOV C, D
SUB C
## 8086
ADD AX, BX
SUB CX, DX
SUB BL, CL
MUL BL
	The microprocessor implicitly assumes that the other operand is stored in the accumulator (A) register.
	16 bit numbers are multiplied and stored in DX:AX split.
# 3. Direct Addressing Mode
The data is stored in the main memory. To execute the instruction, the data has to be brought in from the main memory. For that, the microprocessor has to have the address of the data in the main memory.
## 8085
LDA 5675H
	This loads the data in 5675H memory location into the Accumulator (A).
STA 6258H
	This stores the present in Accumulator (A) in memory location 6258H.
## 8086
MOV AX, \[5000H]
MOV CX, B
	The assembler treats B as a variable that has been declared in the data segment.
MOV C, AX
ADD AX, C
ADD CX, E
# 4. Indirect Addressing Mode
The data is stored in the main memory. To execute the instruction, the data has to be brought in from the main memory. For that, the main memory address is stored in a register to be accessed by the microprocessor. This is a 2 step process.
## 8085
MOV A, M
	M is alias for memory location.
LXI H, 258AH
## 8086
LEA BX, \[A]
	Stores offset.
LEA AX, B
	Stores memory address of variable B.
MOV CX, \[BX]
	Contents of address in BX will be stored in CX.
MOV \[BX], DX
	Stores data of DX in address present in BX.