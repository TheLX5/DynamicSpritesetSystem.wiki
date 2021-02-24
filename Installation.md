**Disclaimer:** This installation guide assumes you know how to use each single resource listed under **Requirements**, this will **not** help you to learn how to use these!

***

Requirements:
* [SA-1 Pack 1.40 or superior](https://github.com/VitorVilela7/SA1-Pack/releases/tag/v1.40)
* [PIXI 1.31 or superior](https://www.smwcentral.net/?p=section&a=details&id=26026)
* [UberASMTool 1.4 or superior](https://www.smwcentral.net/?p=section&a=details&id=19982)

*** 

## Installation process

#### Step 1
Grab a **clean** Super Mario World USA ROM and patch it with SA-1 Pack.

**Note**: I can't guarantee it'll work fine on already edited ROMs. If you are using hex edits or patches that alter the graphics of sprites, then most likely won't play very well!

#### Step 2
Insert the included GFX files into your ROM.

#### Step 3
Copy your the contents of the `pixi` folder to your own PIXI directory.

#### Step 4
Run PIXI **every time via command line input** with the following parameters and the ROM inside the PIXI directory:

~~~
"pixi.exe" -ssc "append.ssc" -s16 "append.s16" -mwt "append.mwt" -mw2 "append.mw2" "YOUR_ROM_NAME.smc"
~~~

Of course you can alter it to match your requirements like changing the directory or making a batch/powershell/python script to install it automatically.

**Note:** Every time you require to use PIXI, you **need** to run it with the same parameters listed above. Otherwise the displays in LM will look like absolute garbage!

#### Step 5
Copy the contents of the `uberasm` folder to your own UberASMTool directory.

### Step 6
Insert the following **gamemode** codes into your UberASMTool list and then insert them into your ROM:

~~~
04	prepare_title_screen.asm
11	load_level.asm
14	level.asm
~~~

If you're using other uberasm scripts, follow a guide somewhere else about how to use multiple uberasm scripts!

### Step 7
Find `RENAME TO YOUR ROM NAME.m16` and rename it. Then place it alongside your ROM.

### Step 8
Enjoy!