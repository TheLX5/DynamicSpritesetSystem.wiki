This section includes several ways that you can interact with this system. More will be added later.

***

## Contents
* [Using `!dss_tile_buffer`](#using-dss_tile_buffer)
* [Simple GFX routine](#simple-gfx-routine)
* [Handling 8x8 tiles](#handling-8x8-tiles)
* [Loading multiple ExGFX](#loading-multiple-exgfx)
* [Limit amount of tiles modified by DSS](#limit-amount-of-tiles-modified-by-dss)

***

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