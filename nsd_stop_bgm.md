# Function Reference: `nsd_stop_bgm()`

## Define
``` C
    void    __fastcall__    nsd_stop_bgm(void );
```

---
## Inputs
No inputs

---
## Outputs
No outputs

---
## Contents
Sound driver will stop the music.

---
## Notes
- If the bgm data is in another bank outside real memory area, User MUST allocate the music data to the real memory area with the bank change before call this function.

