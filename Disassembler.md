# Disassembler

Moira comes with a built-in disassembler which allows to create textual representations for instructions, the program counter and the status register.

- **void configDasm(bool *hex*, bool *upper*)**

  Selects the textual representation of the disassembler output. By default, Moira mimics the output of Musashi. This means that numbers are output in hexadecimal form and mnemonics are output in lower case. In addition to this standard behaviour, Moira can be configured to output numbers in decimal format and mnemonics in upper case.

- **int disassemble(u32 *addr*, char &ast;*str*)**

  Disassembles the command at the specified address. It is the responsibility of the caller to ensure that the target string is initialized and large enough to hold the generated string. The function returns the number of bytes that the  disassembled instruction occupies in memory.  

- **void disassemblePC(u32 *pc*, char &ast;*str*)**
 
  Creates a textual representation for the program counter (PC). If the parameter *pc* is omitted, the current value of the program counter is read and passed to this function.

- **void disassembleSR(const StatusRegister &*sr*, char &ast;*str*)**

  Creates a textual representation for the status register (SR). If parameter *sr* is omitted, the current value of the status register is read and passed to this function.

## Examples

- `cpu.disassemblePC(0xfc00f0, char *str);`

  "lea&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FC00FE(PC),A5"

- `cpu.disassemblePC(0xfc00f0, char *str);`

  "FC00F0"
 
- `cpu.disassembleSR(0x8005, char *str);`

  "T-s—000—-xnZvC"