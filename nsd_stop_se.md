# Function Reference: `nsd_stop_se()`

## Define
``` C
    void    __fastcall__    nsd_stop_se(void );
```

---
## Inputs
No inputs

---
## Outputs
No outputs

---
## Contents
Sound driver will stop the se.

---
## Notes
- If the se data is in another bank outside real memory area, User MUST allocate the se data to the real memory area with the bank change before call this function.
