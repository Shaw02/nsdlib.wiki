# Developer's Guide

This libraly is made for [cc65](https://github.com/cc65/cc65).  
This document are witten for [cc65](https://github.com/cc65/cc65).


## Coding guide
User source code SHOULD include the following code.  
In these include file, there is the prototype declaration for control function and structure define of this library.

***For C language***
``` C
#include	"nsd.h"
```

***For Assembly language***
``` Assembly
	.include	"nsd.inc"
```


## Linking guide
User SHOULD link the `nsd.lib` as object libraly to your project with the `ld65.exe`.


## Reference

### Using segment

This libraly is used the following segment.

- "`CODE`" for main program.
- "`RDATA`" for const dat.
- "`BSS`" for control works on RAM. (Not on Zeropage)
- "`ZEROPAGE`" for control works on Zeropage.

As abobe, this library is using the `ZEROPAGE` area.  
Therefore, when assemble `.s` file with the `ca65.exe` and when compile `.c` file with the `cl65.exe`,
user MUST set the option `-t none`.  
Moreover, when link the object files with the `ld65.exe`, 
user MUST set the option `-C` with the config file that reserved `ZEROPAGE` for `nsd.lib`.  


### Using label

In the label with extern define, this label names are started with `_nsd_`.
(First `_` is for the calling conversion of C language.)  
If C language, these label names start with `nsd_`.


### Functions

#### Calling conversion

The calling conversion of nsd.lib is [\_\_fastcall\_\_](https://github.com/cc65/wiki/wiki/Parameter-passing-and-calling-conventions#The_fastcall_calling_convention) of cc65.


| Return value | Name | Contents |
|----|----|----|
| void | [[nsd_init]]      | Initraize the driver. |
| void | [[nsd_set_dpcm]]  | Set the dpcm information. |
| void | [[nsd_main]]      | Driver main routine. Please call by one V-blank. |
| void |   nsd_main_bgm    | Driver main routine(BGM). Please call by one V-blank |
| void |   nsd_main_se     | Driver main routine(SE). Please call by one V-blank. |
| void | [[nsd_play_bgm]]  | Start the BGM. |
| void | [[nsd_stop_bgm]]  | Stop the BGM. |
| void | [[nsd_play_se]]   | Start the SE. |
| void | [[nsd_stop_se]]   | Stop the BGM. |
| void |   nsd_pause_bgm   | Pause the BGM. |
| void |   nsd_resume_bgm  | Resume the BGM. |
| void |   nsd_save        | Save the control work. |
| void |    nsd_load       | Load the control work. |


---
# MML compiler `nsc.exe`

MML compiler can convert to the aasembly source code for `ca65.exe`.


### About the label and segment name

You can include the command to define label and segment name for assembly with the following command to the MML file:

- `#label` command defines the starting name for the label.  
If you do not declaration, MML compiler will name "`_nsd_`".  
The MML compiler adds the following string and number to this starting name:
    - "`DPCM`" for the delta pcm information struct ([[nsd_dpcm]]).
    - "`BGM`" for the BGM data.
    - "`SE`" for the SE data.
- `#segment` command defines the name for the segment of the song data.  
If you do not declaration, MML compiler will name "`RODATA`".
- `#segmentPCM` command defines the name for the segment of Delta PCM data.  
If you do not declaration, MML compiler will name "`PCMDATA`".

Thers label will be declared extern.  
Therefore, your source code can access this song data.


---
## Samples

***testmus.mml***
``` C
#title	"Test"
#Label	"_Test_"	//'_' is need for calling conversion of C langage.
#bgm	1

#offsetPCM	$C000	//Address of Delta PCM. This is the same address as config file setting of ld65.exe

DPCM{
	b1,	"../dmc/bd.dmc",14,0,64
	c2,	"../dmc/bd.dmc",15,0,64
	d2,	"../dmc/sd.dmc",15,0,64
	e2,	"../dmc/sd.dmc",14,0,64
	f+2,	"../dmc/hhc.dmc",15,0,64
	a+2,	"../dmc/hho.dmc",15,0,64
	c+3,	"../dmc/cymbal.dmc",15,0,64

	f2,	"../dmc/tom.dmc",10,0,64
	g2,	"../dmc/tom.dmc",11,0,64
	a2,	"../dmc/tom.dmc",12,0,64
	b2,	"../dmc/tom.dmc",13,0,64
	c3,	"../dmc/tom.dmc",14,0,64
	d3,	"../dmc/tom.dmc",15,0,64
}

Envelop( 0){15	L	12	R	10	8	7	6	D0	5	D1	4	D2	3	D3	L	2	}
Envelop(100){	0	D36	L	1	2	3	2	1	0	-1	-2	-3	-2	-1	}
Envelop(300){	3	2	L	0	}

Sub(0){	l4o4u8.	E@300	Em100	Ev0	cdefgab > c1,2.	}

BGM(0){
	TR1	v12		S0
	TR2	v8	r-8.	S0
	TR5	o2l16	[2	c8f+f+	d8f+f+	c8f+f+	d8f+f+	]	`c+1
}
```

***test.c***
``` C
#define	__NES__

#include	<nes.h>
#include	<conio.h>
#include	"..\..\include\nsd.h"

//Music Data
extern	const	char		Test_BGM0[];		//Ｃ言語なので、シンボル先頭の'_'は不要。
extern	const	nsd_dpcm	Test_DPCMinfo[];	//Ｃ言語なので、シンボル先頭の'_'は不要。

//Main routine
void	main()
{

	nsd_init();						//音源ドライバの初期化。必ず呼ぶ。
	nsd_set_dpcm(Test_DPCMinfo);	//⊿PCM制御構造体のセット

	nsd_play_bgm(Test_BGM0);		//Start music

	while(1){
		waitvblank();
		nsd_main();		//V-Blank毎に呼び出す。（ここに書かなくても、NMI割り込みでやっても良い。）
	}

}
```

***config.cfg***
``` Makefile
MEMORY {
    # INES Cartridge Header
    HEADER:   start = $0,    size = $10,   file = %O ,fill = yes;
    # PRG-ROM (32kByte)
    ROM0:     start = $8000, size = $4000, file = %O ,fill = yes, define = yes;
    ROM1:     start = $C000, size = $3ff4, file = %O ,fill = yes, define = yes;
    ROMV:     start = $fff6, size = $c,    file = %O, fill = yes;
    # CHR-ROM ( 8kByte)
    ROM2:     start = $0000, size = $2000, file = %O, fill = yes;
    # RAM     ( 2kByte)
    ZP:       start = $02,   size = $60,   type = rw,             define = yes;
    SRAM:     start = $0500, size = $0300,                        define = yes;
    RAM:      start = $6000, size = $2000,                        define = yes;
}

SEGMENTS {
    HEADER:   load = HEADER,          type = ro;
    STARTUP:  load = ROM0,            type = ro,  define = yes;
    LOWCODE:  load = ROM0,            type = ro,                optional = yes;
    INIT:     load = ROM0,            type = ro,  define = yes, optional = yes;
    CODE:     load = ROM0,            type = ro,  define = yes;
    RODATA:   load = ROM0,            type = ro,  define = yes;
    DATA:     load = ROM0, run = RAM, type = rw,  define = yes;
    PCMDATA:  load = ROM1,            type = ro,  define = yes;
    VECTORS:  load = ROMV,            type = rw;
    CHARS:    load = ROM2,            type = rw;
    ZEROPAGE: load = ZP,              type = zp;
    BSS:      load = RAM,             type = bss, define = yes;
    HEAP:     load = RAM,             type = bss,               optional = yes;
}

FEATURES {
    CONDES: segment = INIT,
	    type = constructor,
	    label = __CONSTRUCTOR_TABLE__,
	    count = __CONSTRUCTOR_COUNT__;
    CONDES: segment = RODATA,
	    type = destructor,
	    label = __DESTRUCTOR_TABLE__,
	    count = __DESTRUCTOR_COUNT__;
    CONDES: type = interruptor,
	    segment = RODATA,
	    label = __INTERRUPTOR_TABLE__,
	    count = __INTERRUPTOR_COUNT__;
}

SYMBOLS {
	# 3 pages stack
#   __STACKSIZE__ = $0300;                          for cc65 version 2.13.3
    __STACKSIZE__: type = weak, value = $0300;      for cc65 version 2.14
```

***make.bat***
``` Batchfile
cl65 -t none -Oi -Os -Or -c -o test.o test.c
nsc -a testmus.mml
ca65 -t none testmus.s
ld65 -C config.cfg -v -o test.nes test.o testmus.o nsd.lib nes.lib
```

