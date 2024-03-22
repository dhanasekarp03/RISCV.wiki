## 1.INTRODUCTION
## 2.PROJECT GOAL
 
Goal is to design a RISCv processor that performs basic arithmetic , logical and comparison operations.

Instruction given : 
* ADD 
* SUB 
* LOGICAL OR 
* LOGICAL AND 
* XOR 
* SLT

## 3.DESIGN OVERVIEW

This simple implementation covers how loadword (ld), storeword (sd), branch if equal (beq), and the    arithmetic-logical instructions add, sub, and, and or operations

   <img src="https://github.com/dhanasekarp03/RISCV/assets/126143349/ba1df79b-eb5d-46a2-ac5f-6fb089f256d4" width=50% height=50%>

                              Simple implementation of RISC-V subset design 
                 
We modified above design as per our specification given to us. 
 
   <img src="https://github.com/dhanasekarp03/RISCV/assets/126143349/43a843ce-8e66-469c-940e-b78e0dff8c06" width=65% height=65%>
  
                               Simple RISCv PROCESSOR design


 **PC (Program Counter) :** this will basically points to the instruction set that has to get executed based on address.
 
 **Adder :** to increment the PC value 4 times.

 **Instruction memory :** consists of instruction set in binary format. 

 **Register file :** consists of 32 general purpose registers & holds value in each register.

 **ALU :** Gets input from registers performs the operation based on ALU control signal.

 **Control path :** control the flow of data and instructions through the processor. includes  instruction decoder, control unit, and program counter.

  **Data path :** in processor is responsible for performing arithmetic and logical operations on data.

## 4.IMPLEMENTATION STEPS

1. selecting the type of instruction to perform given operations.

2. converting the assembly code of RISCv into machine code which is of 32 bits.

3. we stored those machine code INSTRUCTION MEMEORY.

    <img src="https://github.com/dhanasekarp03/RISCV/assets/126143349/f77fb7cb-22fc-4cda-8612-c25fde21882b" width=60% height=60%>

                                      R FORMAT INSTRUCTION SET

4. Example for ADD INSTRUCTION 

 <img src="https://github.com/dhanasekarp03/RISCV/assets/103250421/c36cd9d3-8395-4e05-b87f-442881c47237" width=95% height=95%>

5. We designed processor using verilog code.

   **program counter :** 
```verilog
  always @(posedge clock or posedge reset) 
  begin
    if (reset == 1) begin
        PC <= 0;  // clears the PC
    end
    else if (count > 0) begin
        PC <= PC + 4; increment PC on posedge clk
    end
    else begin
        PC <= PC;
        count <= count + 1;
    end
  end
 
```
 **INSTRUCTION MEMORY**
```verilog
 // Setting 32-bit instruction: add t1, s0, s1 => 0x00940333 
            Memory[3] = 8'h00;
            Memory[2] = 8'h94;
            Memory[1] = 8'h03;
            Memory[0] = 8'h33;

            // Setting 32-bit instruction: sub t2, s3, s2 => 0x412983b3
            Memory[7] = 8'h41;
            Memory[6] = 8'h29;
            Memory[5] = 8'h83;
            Memory[4] = 8'hb3;
```
 **Register file**
```verilog
    for (int i = 0; i < 32; i++)
         reg_memory[i] = i;   //initialize registers with some values
    

    assign read_data1 = reg_memory[read_reg_num1]; //// The register file will always output the values corresponding to read register numbers
    assign read_data2 = reg_memory[read_reg_num2];
```
 **ALU**
```verilog
case(alu_control)

        4'b0000: alu_result = in1+in2;
        4'b0001: alu_result = in1-in2;
        4'b0010: alu_result = in1 || in2;
        4'b0011: alu_result = in1 &&in2;
        4'b0100: alu_result = in1^in2;
        4'b0101: begin 
            if(in1<in2)
            alu_result = 1;
            else
            alu_result = 0;
        end
endcase

```
 **Controlpath**
```verilog
always @(funct3 or funct7 or opcode)
    begin
        if (opcode == 7'b0110011) begin // R-type instructions

            regwrite_control = 1;

            case (funct3)
                0: begin
                    if(funct7 == 0)
                    alu_control = 4'b0000; // ADD
                    else if(funct7 == 32)
                    alu_control = 4'b0001; // SUB
                    end
              
                6: alu_control = 4'b0010; // logical OR
                7: alu_control = 4'b0011; // logicalAND
                4: alu_control = 4'b0100; // XOR
	        2: alu_control = 4'b0101; // SLT
```
 **Datapath**
```verilog
`include "REG_FILE.v"
`include "ALU.v"

 instantiate both alu and reg file module
```

                                   


6. Verified the design using test bench code

## 5.SIMULATION RESULT

![image](https://github.com/dhanasekarp03/RISCV/assets/126799964/95af5b0d-7170-4932-839d-cd8438e04db8)



https://github.com/dhanasekarp03/RISCV/assets/126143349/b382ae3f-707b-4dcc-82c8-b5935217b272





 

