# Writing programs
Right now the only supported language is assembly
## Assembly
There is a file in the repository called `z80.inc`. This file contains addresses for all of the subroutines built into the on-board EEPROM which you can call from your program.
### Basic program structure
A program needs at least these lines of code to perform normally.  
  
    #include "inc/z80.inc"
    <Your program>
    jp _Exit

### Writing assembly
In the [z80 CPU Manual](https://www.zilog.com/docs/z80/um0080.pdf) you can find extensive documentation about every assembly instruction and the features of the CPU

## z80.inc
The include file contains addresses for all of the subroutines, memory addresses and useful values. This section documents each of these.

### _Exit
This subroutine prints a message on screen saying the program is done and then halts the CPU

### _PrintS
This subroutine copies an ASCII string located at hl into VRAM using the current font, the string needs to end with a null byte.
Example:

    #include "inc/z80.inc"
    ld hl,HelloWorld
    call _PrintS
    halt
    HelloWorld:
    .db "Hello World!",0

This example prints "Hello World!" on the screen using the default font and then halts the CPU

### _PrintB
This subroutine prints a singe ASCII byte stored in a to VRAM using the current font.

### _MoveToNextChar
This subroutine moves the cursor to the next position matching the current font size, calling this subroutine is the same as printing a space

### _ClearVRAM


## Code examples