# Instruction set

### Instruction table with affected flags
| Instruction mnemonic | Operands | Opcode | `C Z S O B` |
| -------------------- |:-------- |:------:|:--------- |
| **ADD** *destination*, *source* | *mem/reg*, *mem/reg/imm* | 0x02 | `X X X X  -` |
| **AND** *destination*, *source* | *mem/reg*, *mem/reg/imm* | 0x04 | `0 X X 0  -` |
| **BRK** | *None* | 0x00 |`- - - - 1` |
| **CALL** *target* | *mem/reg/imm* | 0x15 |`- - - - -` |
| **CMP** *destination*, *source* | *mem/reg*, *mem/reg/imm* | 0x0C |`X X X X -` |
| **DIV** *source* | *mem/reg/imm* |  0x18 |`- - - - -` |
| **HWI** *source* | *mem/reg/imm* | 0x09 |`- - - - -` |
| **HWQ** *source* | *mem/reg/imm* | 0x1C |`- - - - -` |
| **JC** *target* | *mem/reg/imm* | 0x21 |`- - - - -` |
| **JG** *target* | *mem/reg/imm* | 0x0F |`- - - - -` |
| **JGE** *target* | *mem/reg/imm* | 0x10 |`- - - - -` |
| **JL** *target* | *mem/reg/imm* |  0x11 |`- - - - -` |
| **JLE** *target* | *mem/reg/imm* |  0x12 |`- - - - -` |
| **JMP** *target* | *mem/reg/imm* |  0x0A |`- - - - -` |
| **JNC** *target* | *mem/reg/imm* | 0x22 |`- - - - -` |
| **JNO** *target* | *mem/reg/imm* | 0x25 |`- - - - -` |
| **JNS** *target* | *mem/reg/imm* | 0x1B |`- - - - -` |
| **JNZ** *target* | *mem/reg/imm* | 0x0D |`- - - - -` |
| **JO** *target* | *mem/reg/imm* | 0x24 |`- - - - -` |
| **JS** *target* | *mem/reg/imm* | 0x1A |`- - - - -` |
| **JZ** *target* | *mem/reg/imm* |  0x0E |`- - - - -` |
| **MOV** *destination*, *source* | *mem/reg*, *mem/reg/imm* |0x01 |`- - - - -` |
| **MUL** *source* | *mem/reg/imm* |  0x17 |`X - - X -` |
| **NEG** *destination* | *mem/reg* |  0x19 |`1 X X X -`* |
| **NOP**  | *None* |  0x3F |`- - - - -` |
| **NOT** *destination* | *mem/reg* |  0x1D |`- - - - -` |
| **OR** *destination*, *source* | *mem/reg*, *mem/reg/imm* | 0x05 |`0 X X 0 -` |
| **POP** *destination* | *mem/reg* | 0x14 |`- - - - -` |
| **PUSH** *source* | *mem/reg/imm* | 0x13 |`- - - - -` |
| **RCL** *destination*, *count* | *mem/reg*, *mem/reg/imm* | 0x27 |`X - - X -` |
| **RCR** *destination*, *count* | *mem/reg*, *mem/reg/imm* | 0x28 |`X - - X -` |
| **RET** *optional-pop-value* | *imm/None* |  0x16 |`- - - - -` |
| **ROL** *destination*, *count* | *mem/reg*, *mem/reg/imm* | 0x23 |`X - - X -` |
| **ROR** *destination*, *count* | *mem/reg*, *mem/reg/imm* | 0x20 |`X - - X -` |
| **SHL** *destination*, *count* | *mem/reg*, *mem/reg/imm* | 0x06 |`X - - X -` |
| **SHR** *destination*, *count* | *mem/reg*, *mem/reg/imm* | 0x07 |`X - - X -` |
| **SUB** *destination*, *source* | *mem/reg*, *mem/reg/imm* |  0x03 |`X X X X -` |
| **TEST** *destination*, *source* | *mem/reg*, *mem/reg/imm* |  0x0B |`0 X X 0 -` |
| **XCHG** *destination*, *source* | *mem/reg*, *mem/reg* | 0x1F |`- - - - -` |
| **XOR** *destination*, *source* | *mem/reg*, *mem/reg/imm* | 0x26 |`0 X X 0 -` |

*NEG instruction: CF is set to 0 if destination=0

### Instruction encoding
Instructions are 1-3 words long and are fully defined by the first word.
In a basic instruction, the lower 6 bits of the first word of the instruction
are the opcode, and the remaining 12 bits are split into a 5 bit destination operand
and a 5 bit source operand.
In bits, a basic instruction has the format: `sssssdddddoooooo`

Operand value:  

| Description | Value |  
| --- | --- |  
| Invalid or none | `00000` |  
| Immediate value at IP+1 | `11111` |  
| [Immediate value at IP+1] | `11110` |  
| Register | `00001`-`01000` |
| [Register]  | `01001`-`10000` |
| Register + Immediate value at IP+1 | `10001`-`11000` |