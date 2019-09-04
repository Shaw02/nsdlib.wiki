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
- Do not need to stop the music because function [[nsd_stop_se()|nsd_stop_se]] are called by this function.
- User MUST NOT set the other pointer to the void* se.

- If the se data is in another bank outside real memory area, User MUST allocate the se data to the real memory area with the bank change before call this function.
- User SHOULD NOT call the function [[nsd_stop_se()|nsd_stop_se]].
- User MUST NOT set the other pointer to the void* se.


