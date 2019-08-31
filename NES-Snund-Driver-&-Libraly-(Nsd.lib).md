Welcome to the nsdlib wiki!

# NES Sound Driver & Library (NSD.Lib)
This is a sound driver for the Nintendo Entertainment System (NES) and other compatible machines. You can use it to play Background Music (BGM) and Sound Effects (SE) in your game projects and demos.

## Features
- This sound driver was developed with CPU load and code size in mind. The sequence data is optimized to take up as little ROM space as possible.
- The library functions can be called from both Assembly and C.
    - See cc65's [\_\_fastcall\_\_](https://github.com/cc65/wiki/wiki/Parameter-passing-and-calling-conventions#The_fastcall_calling_convention) calling convention.
- A MML Compiler, written in C++, converts MML files into sequence data the driver can use. It can output in assembly language as well as the [NSF music format](http://www.vgmpf.com/Wiki/index.php?title=NSF).
- This driver has various effects and commands to allow for ample musical expressiveness.
