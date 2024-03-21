## Designing a RISCv Processor that performs basic operations.

**1. simple implementation of RISC-V subset. This simple implementation covers loadword (ld), storeword (sd), branch if equal (beq), and the    arithmetic-logical instructions add, sub, and, and or operations**
    
<img src="https://github.com/dhanasekarp03/RISCV/assets/126143349/ba1df79b-eb5d-46a2-ac5f-6fb089f256d4" width=40% height=40%>
                 
                          RISCv subset



2.  We modified the design as per our specification that performs basic operations 
* Addition 
* Subtraction
* logical or
* logical and
* bitwise xor
* less than 


 <img src="https://github.com/dhanasekarp03/RISCV/assets/126143349/43a843ce-8e66-469c-940e-b78e0dff8c06" width=50% height=50%>
  
                             Simple RISCv PROCESSOR design





**Designing a Processor using ALU unit to perform different operations by dividing it into different cycles.**

* Firstly the program counter(PC) supplies the address of an instruction to be executed and points to the memory location where the next instruction is stored.

* The processor fetches the instruction from memory based on the address and then stores it in a special register within the processor.

* Then the processor decodes it to determine the operation to be performed and the operands involved.

* These operands could be stored in registers, memory locations, or immediate values within the instruction itself after reading.

* Lastly the processor executes the operation specified by the instruction.

* For example, in the case of an ADD operation, the processor reads the values from the specified registers or memory locations, adds the values of the operands together and executes.