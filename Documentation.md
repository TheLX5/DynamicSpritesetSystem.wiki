## Contents
* [Routines](#Routines)
  * [find_and_queue_gfx](#find_and_queue_gfx)
    * [Input](#find_and_queue_gfx-input)
    * [Output](#find_and_queue_gfx-output)
    * [Other info](#find_and_queue_gfx-other)
    * [Example of usage](#find_and_queue_gfx-example)
  * [dynamic_spriteset_queue](#dynamic_spriteset_queue)
    * [Input](#dynamic_spriteset_queue-input)
    * [Output](#dynamic_spriteset_queue-output)
    * [Other info](#dynamic_spriteset_queue-other)
    * [Example of usage](#dynamic_spriteset_queue-example)
  * [dynamic_spriteset_init](#dynamic_spriteset_init)
    * [Input](#dynamic_spriteset_init-input)
    * [Output](#dynamic_spriteset_init-output)
    * [Other info](#dynamic_spriteset_init-other)
    * [Example of usage](#dynamic_spriteset_init-example)
* [RAM](#RAM)
  * [!dss_map](#dss_map)
  * [!dss_list](#dss_list)
  * [!dss_list_timer](#dss_list_timer)
  * [!dss_gfx_size](#dss_gfx_size)
  * [!dss_list_usage](#dss_list_usage)
  * [!dss_list_queue_index](#dss_list_queue_index)
  * [!dss_list_gfx_loaded](#dss_list_gfx_loaded)
  * [!dss_tile_buffer](#dss_tile_buffer)
  * [!dss_tile_buffer_complete](#dss_tile_buffer_complete)
  * [!dss_ram_buffer_index](#dss_ram_buffer_index)
  * [!dss_maximum_tiles](#dss_maximum_tiles)
  * [!dss_loaded_tiles](#dss_map)
  * [!dss_gfx_queue](#dss_map)
  * [!dss_gfx_queue_index_nmi](#dss_map)
  * [!dss_gfx_queue_index_game](#dss_map)
  * [!dss_vram_dest](#dss_vram_dest)
  * [!dss_regular_sprite_copy](#dss_regular_sprite_copy)
  * [!dss_custom_sprite_copy](#dss_custom_sprite_copy)
  * [!dss_extended_sprite_copy](#dss_extended_sprite_copy)
  * [!dss_cluster_sprite_copy](#dss_cluster_sprite_copy)
* [Code examples](#code-examples)
  * [Using `!dss_tile_buffer`](#using-dss_tile_buffer)
  * [Simple GFX routine](#simple-gfx-routine)
  * [Handling 8x8 tiles](#handling-8x8-tiles)
  * [Loading multiple ExGFX](#loading-multiple-exgfx)
  * [Limit amount of tiles modified by DSS](#limit-amount-of-tiles-modified-by-dss)

***

## Routines

### find_and_queue_gfx
This routine handles finding the tile number data of a given ExGFX ID OR queueing a ExGFX file to be uploaded to VRAM during the next frames.

For usage in custom sprites, use `%FindAndQueueGFX()` instead of `find_and_queue_gfx`.

**Input**<a id="find_and_queue_gfx-input"/>
| Item | Size | Description |
|:-:|:-:|:--|
| A | 8-bit | ExGFX ID in the range you want to use. By default it's `D00-DFF`.<br>If it's `$FF` it will be considered as NULL and the routine will end prematurely. |

**Output**<a id="find_and_queue_gfx-output"/>
| Item | Size | Description |
|:-:|:-:|:--|
| Carry | 1 bit | Flag to determine if the sprite has its graphics on VRAM. Useful to know if the sprite ready to be drawn on screen. <ul><li>**Set**: Sprite is ready.</li><li>**Clear**: Sprite is not ready. It just put its graphics into queue or something failed (not enough unused tiles, invalid tile length, null ID).</li></ul> |
| `!dss_tile_buffer` | 1-32 bytes&nbsp; | This table will hold the tile numbers of the loaded ExGFX and is filled **from first to last index (0-19)**. <br>Do note that this table is **never cleared between calls**, as this allows the user rearrange the data to fit several ExGFXs tile data (see how Chucks were handled).|
| $0D-$0F | 24 bit | Pointer to the tile number data in the `!dss_tile_buffer_complete` table. |

**Other info**<a id="find_and_queue_gfx-other"/>
| Item | Description |
|:-:|:--|
| A | Will contain garbage. |
| X/Y | They will retain their original values and sizes. |
| DB | Preserved. |
| DP | Unchanged. |
| $00-$0F | Will contain garbage. |
| $313A-$313F | Will contain garbage. |

**Example of usage**<a id="find_and_queue_gfx-example"/>

When using this routine you'd most likely want to call it at the **very start** of your graphics routine, as it corrupts everything GetDrawInfo sets for you in $00 and $01, or you could preserve the data, your choice.

~~~
graphics_routine:
   lda.b #<exgfx_id>       ; here goes the ExGFX ID you want to find
   %FindAndQueueGFX()
   bcs .graphics_loaded
.graphics_not_loaded
   ; do whatever if the graphics haven't been loaded
   ; usually you want to abort drawing the graphics
   rts

.graphics_loaded
   ; continue your graphics routine here
   ; !dss_tile_buffer will contain the tile numbers for the loaded ExGFX
   rts
~~~

### dynamic_spriteset_queue
This routine handles uploading graphics to VRAM in small chunks to avoid overextending the V-Blank period. You can **only** call this routine within UberASM and should **only** be called under a `nmi` label.

When a 16x16 tile gets uploaded, its corresponding VRAM value is set to zero, this is how the VRAM queue routine detects if there are any GFX pending to be uploaded. Also the queue index is increased by 4 for each uploaded tile.

**Input**<a id="dynamic_spriteset_queue-input"/>

N/A

**Output**<a id="dynamic_spriteset_queue-output"/>

N/A

**Other info**<a id="dynamic_spriteset_queue-other"/>
| Item | Description |
|:-:|:--|
| A | Should be 8-bit. |
| X/Y | Should be 8-bit. |
| DB | Not modified. |
| DP | Modified with `$4300`, restored with `$3000`. |
| $00-$0F | Not used. |

**Example of usage**<a id="dynamic_spriteset_queue-example"/>

As it was explained at the intro, this routine is meant to be used with UberASM under a `nmi` label. The included files already take care of this, so you really don't have to call this at any other point.

~~~
nmi:
    jml dynamic_spriteset_queue    ; change it to JSL if you have more routines here
~~~

### dynamic_spriteset_init
This routine takes care of initializing RAM used by the system to its required values.

**Input**<a id="dynamic_spriteset_queue-input"/>

N/A

**Output**<a id="dynamic_spriteset_queue-output"/>

N/A

**Other info**<a id="dynamic_spriteset_queue-other"/>
| Item | Description |
|:-:|:--|
| A | Returned as 8-bit. |
| X/Y | Returned as 8-bit. |
| DB | Modified with $40. Returns with $00. |
| DP | Not modified. |
| $00-$0F | Not used. |

**Example of usage**<a id="dynamic_spriteset_init-example"/>

As it was explained at the intro, this routine is meant to be used with UberASM under a `init` label. The included files already take care of this, so you really don't have to call this at any other point.

~~~
init:
    jml dynamic_spriteset_init    ; change it to JSL if you have more routines here
~~~

***

## RAM

| Name | Size | Description |
|:-:|:-:|:--|
| `!dss_map` | 64 bytes | <a id="dss_map"/>Map of used 16x16 tiles in SP3-SP4.<br>Each entry has an 8-bit ID, useful to quickly compare data. |
| `!dss_list` | 32 bytes | <a id="dss_list"/>List of IDs of the currently loaded GFX files. Each entry is 8-bits.<br>ID `$FF` is treated as an invalid GFX | 
| `!dss_list_timer` | 32 bytes | <a id="dss_list_timer"/>Timer to mark as unused each GFX file.<br>Each GFX is marked as unused after 16 frames of being unused. This is customizable in a global basis. |
| `!dss_gfx_size` | 32 bytes | <a id="dss_gfx_size"/>Amount of tiles used by each loaded GFX. |
| `!dss_list_usage` | 32 bytes | <a id="dss_list_usage"/>GFX usage map.<br>How many times each GFX was searched within a frame, if zero, the timer will start to tick down. |
| `!dss_list_queue_index` | 64 bytes | <a id="dss_list_queue_index"/>16-bit table which contains the last queue index written to for the current GFX. |
| `!dss_list_gfx_loaded` | 32 bytes | <a id="dss_list_gfx_loaded"/>List of flags for each item in the GFX list to determine wheter the GFX has been loaded or not |
| `!dss_tile_buffer` | 32 bytes | <a id="dss_tile_buffer"/>Array containing tile number for the latest loaded/searched ExGFX file. |
| `!dss_tile_buffer_complete` | 1024 bytes | <a id="dss_tile_buffer_complete"/>Array of arrays containing tile numbers for each GFX loaded. |
| `!dss_ram_buffer_index` | 1 byte | <a id="dss_ram_buffer_index"/>Index used to determine which RAM buffer will be used to decompress GFX. Only the lower 3 bits are used. |
| `!dss_maximum_tiles` | 1 byte | <a id="dss_maximum_tiles"/>Maximum amount of tiles that can be loaded via DSS in SP3/SP4. Only set during level load. |
| `!dss_loaded_tiles` | 1 byte | <a id="dss_loaded_tiles"/>Current amount of tiles that were loaded via DSS in SP3/SP4. It can't exceed `!dss_maximum_tiles`. |
| `!dss_gfx_queue` | 256 bytes | <a id="dss_gfx_queue"/>Queue of pending graphics to be uploaded to VRAM.<br>The values need to be VRAM locations for each 16x16 tile needed to be uploaded to VRAM.<br>Up to 64 tiles can be put in queue, but only a certain amount will be uploaded each frame which is determined by `!dss_queue_tiles`.<br>Format:<br><ul><li>**Byte 1-2**: VRAM destination</li><li>**Byte 3-4**: RAM GFX buffer location</li></ul> This system can be used for other purposes if desired. |
| `!dss_gfx_queue_index_nmi` | 2 bytes | <a id="dss_gfx_queue_index_nmi"/>Index for `!dss_gfx_queue` **during V-Blank**. |
| `!dss_gfx_queue_index_game` | 2 bytes | <a id="dss_gfx_queue_index_game"/>Index for `!dss_gfx_queue` **outside V-Blank**. |
| `!dss_vram_dest` | 64 bytes | <a id="dss_vram_dest"/>Map of possible VRAM destinations for sprite tiles.<br>`$FF` is treated as invalid.<br>Only updated during level load. |
| `!dss_regular_sprite_copy` | 22 bytes | <a id="dss_regular_sprite_copy"/>Copy of the regular sprite number table ($9E). |
| `!dss_custom_sprite_copy` | 22 bytes | <a id="dss_custom_sprite_copy"/>Copy of the custom sprite number table ($7FAB10). |
| `!dss_extended_sprite_copy` | 10 bytes | <a id="dss_extended_sprite_copy"/>Copy of the extended sprite number table ($170B). |
| `!dss_cluster_sprite_copy` | 20 bytes | <a id="dss_cluster_sprite_copy"/>Copy of the cluster sprite table ($1892). |

***

## Code examples

This section includes several ways that you have to work with this system. More will be added later.

### Using `!dss_tile_buffer`

This is basically what I like to call the "standard" way of interacting with a recently found ExGFX via `find_and_queue_gfx`. This is only valid for 16x16 tiles.

If you want to use a single tile, you can use the following approach:

~~~
   lda !dss_tile_buffer+$00    ; this will draw the first tile from the ExGFX file
   sta $6302,y
   lda !dss_tile_buffer+$06    ; this will draw the seventh tile from the ExGFX file
   sta $6306,y
   lda !dss_tile_buffer+$0F    ; this will draw the fifteenth tile from the ExGFX file
   sta $630A,y
~~~

If you're drawing tiles with a loop you could opt for this other approach:

~~~
   phx                      ; remember to preserve X if you're using it for other things!
   lda tile_indices,x       ; use a table which holds the index for each tile you want from the buffer
   tax                      ; transfer it to X, X is preferred because it supports long addressing
   lda !dss_tile_buffer,x   ; load the tile data from !dss_tile_buffer
   plx                      ; get back your previous X
~~~

### Simple GFX routine

This is the most basic routine you can write with DSS, feel free to use it as a base or a way to study the structure required for your graphics routines.

~~~
graphics_routine:
   lda #$59                 ; find or queue ExGFX D59
   %FindAndQueueGFX()
   bcs .gfx_loaded
   rts                      ; don't draw gfx if ExGFX D59 isn't ready
.gfx_loaded
   %GetDrawInfo()
   lda $00
   sta $6300,y
   lda $01
   sta $6301,y
   lda !dss_tile_buffer+$00 ; load the first tile in the buffer
   sta $6302,y
   lda #$15                 ; remember to use the second page!
   sta $6303,y
   lda #$00
   ldy #$02
   jsl $01B7B3
   rts
~~~

### Handling 8x8 tiles

WIP

### Loading multiple ExGFX 

WIP

### Limit amount of tiles modified by DSS

WIP