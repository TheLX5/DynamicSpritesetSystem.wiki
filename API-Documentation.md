## Contents
1. [Routines](https://github.com/TheLX5/DynamicSpritesetSystem/wiki/API-Documentation#Routines)
2. [RAM](https://github.com/TheLX5/DynamicSpritesetSystem/wiki/API-Documentation#RAM)

## Routines

### find_and_queue_gfx
This routine handles finding the tile number data of a given ExGFX ID OR queueing 

**Input**
| Item | Size | Description |
|:-:|:-:|:--|
| A | 8-bit | ExGFX ID in the range you want to use. By default it's `D00-DFF`.<br>If it's `$FF` it will be considered as NULL and the routine will end prematurely. |

**Output**
| Item | Size | Description |
|:-:|:-:|:--|
| Carry | 1 bit | Flag to determine if the sprite has its graphics on VRAM. Useful to know if the sprite ready to be drawn on screen. <ul><li>**Set**: Sprite is ready.</li><li>**Clear**: Sprite is not ready. It just put its graphics into queue or something failed (not enough unused tiles, invalid tile length, null ID).</li></ul> |
| `!dss_tile_buffer` | 1-20 bytes&nbsp; | This table will hold the tile numbers of the loaded ExGFX and is filled **from first to last index (0-19)**. <br>Do note that this table is **never cleared between calls**, as this allows the user rearrange the data to fit several ExGFXs tile data (see how Chucks were handled).|
| $0D-$0F | 24 bit | Pointer to the tile number data in the `!dss_tile_buffer_complete` table. |

**Other info**
| Item | Description |
|:-:|:--|
| A | Will contain garbage. |
| X/Y | They will retain their original values and sizes. |
| DB | Preserved. |
| DP | Unchanged. |
| $00-$0F | Will contain garbage. |
| $313A-$313F | Will contain garbage. |

## RAM

| Name | Size | Description |
|:-:|:-:|:--|
| <div id="dss_map"></div>!dss_map | 64 bytes | Map of used 16x16 tiles in SP3-SP4.<br>Each entry has an 8-bit ID, useful to quickly compare data. |
| <div id="dss_list"></div>!dss_list | 32 bytes | List of IDs of the currently loaded GFX files. Each entry is 8-bits.<br>ID `$FF` is treated as an invalid GFX | 
| !dss_list_timer | 32 bytes | Timer to mark as unused each GFX file.<br>Each GFX is marked as unused after 16 frames of being unused. This is customizable in a global basis. |
| !dss_gfx_size | 32 bytes | Amount of tiles used by each loaded GFX. |
| !dss_list_usage | 32 bytes | GFX usage map.<br>How many times each GFX was searched within a frame, if zero, the timer will start to tick down. |
| !dss_list_queue_index | 64 bytes | 16-bit table which contains the last queue index written to for the current GFX. |
| !dss_list_gfx_loaded | 32 bytes | List of flags for each item in the GFX list to determine wheter the GFX has been loaded or not |
| !dss_tile_buffer | 32 bytes | Array containing tile number for the latest loaded/searched ExGFX file. |
| !dss_tile_buffer_complete | 1024 bytes | Array of arrays containing tile numbers for each GFX loaded. |
| !dss_ram_buffer_index | 1 byte | Index used to determine which RAM buffer will be used to decompress GFX. Only the lower 3 bits are used. |
| !dss_maximum_tiles | 1 byte | Maximum amount of tiles that can be loaded via DSS in SP3/SP4. Only set during level load. |
| !dss_loaded_tiles | 1 byte | Current amount of tiles that were loaded via DSS in SP3/SP4. It can't exceed `!dss_maximum_tiles`. |
| !dss_gfx_queue | 256 bytes | Queue of pending graphics to be uploaded to VRAM.<br>The values need to be VRAM locations for each 16x16 tile needed to be uploaded to VRAM.<br>Up to 64 tiles can be put in queue, but only a certain amount will be uploaded each frame which is determined by `!dss_queue_tiles`.<br>Format:<br><ul><li>**Byte 1-2**: VRAM destination</li><li>**Byte 3-4**: RAM GFX buffer location</li></ul> This system can be used for other purposes if desired. |
| !dss_gfx_queue_index_nmi | 2 bytes | Index for `!dss_gfx_queue` **during V-Blank**. |
| !dss_gfx_queue_index_game | 2 bytes | Index for `!dss_gfx_queue` **outside V-Blank**. |
| !dss_vram_dest | 64 bytes | Map of possible VRAM destinations for sprite tiles.<br>`$FF` is treated as invalid. |
| !dss_regular_sprite_copy | 22 bytes | Copy of the regular sprite number table ($9E). |
| !dss_custom_sprite_copy | 22 bytes | Copy of the custom sprite number table ($7FAB10). |
| !dss_extended_sprite_copy | 10 bytes | Copy of the extended sprite number table ($170B). |
| !dss_cluster_sprite_copy | 20 bytes | Copy of the cluster sprite table ($1892). |