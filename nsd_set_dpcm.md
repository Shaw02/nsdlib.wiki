# Function Reference: `nsd_set_dpcm(nsd_dpcm* dpcm)`

## Define
``` C
    void    __fastcall__    nsd_set_dpcm(nsd_dpcm* dpcm);
```

---
## Inputs
- `nsd_dpcm* dpcm`: Please set the pointer of [[delta PCM information (nsd_dpcm)|nsd_dpcm]].

---
## Outputs
No outputs

---
## Contents
Sound driver will set the delta PCM information that was set to `nsd_dpcm* dpcm`. 

---
## Notes
If you want to play the music with the delta pcm,
user MUST call this function `nsd_set_dpcm(nsd_dpcm* dpcm)` before call the [[nsd_play_bgm()|nsd_play_bgm]]`.
