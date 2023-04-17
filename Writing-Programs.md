# Writing programs
Right now the only supported language is assembly
## Assembly
There is a file in the repository called `z80.inc`. This file contains addresses for all of the subroutines built into the on-board EEPROM which you can call from your program.
### Basic program structure
A program consists of at least these lines of code to perform normally.  
  
    .include "z80.inc"  
    .byte $80  
    <Your program>  
    jp _Exit  