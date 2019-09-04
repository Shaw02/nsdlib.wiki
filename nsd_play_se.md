# Function Reference: `nsd_play_bgm(void* se )`

## Define
``` C
    void    __fastcall__    nsd_play_bgm(void* se );
```

---
## Inputs
- `void* se`: Please set the pointer of se data.

---
## Outputs
No outputs

---
## Contents
Sound driver will start the playing music that was set to `void* se`.

---
## Notes
- If the se data is in another bank outside real memory area, User MUST allocate the se data to the real memory area with the bank change before call this function.
