![pc drawio](https://github.com/dhanasekarp03/RISCV/assets/108125369/8c0cf366-ea0e-48c2-b344-1c51d3f28df7)

**Program Counter(PC):** is a register which points to the memory location where the next instruction is stored.

**Instruction memory(IM):** It is a component where the instruction from memory based on the address stored in PC is stored.

![Untitled Diagram2 drawio (1)](https://github.com/dhanasekarp03/RISCV/assets/108125369/123a6769-a2cc-4f74-b267-fcdafb98e86a)

**Data path:** is the hardware that performs all the required operations.

**Controller:** is responsible for telling the datapath what to do according to the instructions in the executing program.

* Hence the processor decodes the instruction to determine the operation to be performed and the operands involved and are stored in registers, memory locations within the instruction itself after reading with the help of this datapath and controller.

![Untitled Diagram4 drawio (1)](https://github.com/dhanasekarp03/RISCV/assets/108125369/52c7dbef-1f04-4b4a-888b-506ddcd125df)

* Based on the instruction, the processor reads the required operands from the specified registers or memory locations and thus performs the required operation accordingly and is executed.

**ALU:** performs arithmetic and logical operations as part of the CPU.

![Untitled Diagram5 drawio (1)](https://github.com/dhanasekarp03/RISCV/assets/108125369/f96865cc-05ac-4867-a1b4-aa1256c41f41)

**Adder:** is used to increment the PC so that it can point to the next instruction.

Again the whole process continues the same way.
