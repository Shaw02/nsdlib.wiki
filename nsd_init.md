# Function Reference: `nsd_init()`

## Define
``` C
    void    __fastcall__    nsd_init(void );
```

---
## Inputs
No inputs

---
## Outputs
No outputs

---
## Contents
This function `nsd_init()` can initialize this library.  
User application must call this function `nsd_init()` at the startup.  

---
## Notes
User application must call this function before call [[nsd_main()|nsd_main]] function.  
This function does not control the VBlank interrupt.  
If user application use the VBlank interrupt, please refer the following flow.  
1.  First, Call this function `nsd_init()`  
1.  Second, Set the enable of VBlank interrupt to PPU.  
