# Function Reference: `nsd_main()`

## Define
``` C
    void    __fastcall__    nsd_main(void );
```

---
## Inputs
No inputs

---
## Outputs
No outputs

---
## Contents
This is main routine of sound driver.  
User application should call this function `nsd_main()` every flame or 1/60 sec.  

---
## Notes
Usually, this function are called from  V-Blank (NMI) interrupt.  
However; MUSTNOT written directly the pointer of function `nsd_main()` to interrupt vector of 6502.  
This function `nsd_main()` does not keep each register (A X Y).  

This function will play the BGM and SE.  
Therefore, data of BGM and SE must be load to real memory area of CPU.  
If there is bank (mapper LSI), user application can call BGM and SE separately.  
Please refer `nsd_main_bgm()` and `nsd_main_se()`  
