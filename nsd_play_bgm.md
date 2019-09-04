# Function Reference: `nsd_play_bgm(void* bgm )`

## Define
``` C
    void    __fastcall__    nsd_play_bgm(void* bgm );
```

---
## Inputs
- `void* bgm`: Please set the pointer of music data.

---
## Outputs
No outputs

---
## Contents
Sound driver will start the playing music that was set to `void* bgm`.

---
## Notes
- If the bgm data is in another bank outside real memory area, User MUST allocate the music data to the real memory area with the bank change before call this function.
- User SHOULD NOT call the function [[nsd_stop_bgm()|nsd_stop_bgm]].
- User MUST NOT set the other pointer to the void* bgm.
