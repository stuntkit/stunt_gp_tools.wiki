Ghost saved in time trial mode

|Offset|Size|Description|
|-|-|-|
|-|-|-|
|0x4|0x4|`14 00 00 00`|
|-|-|-|
|0xC|0x4|`AB AA AA 3E`|
|-|-|-|
|0x14|0x4|`01 00 00 00`|
|0x18|0x4|`00 00 00 00`|
|0x1C|0x4|Lap time, in thirds (seconds/60)|
|0x20|0x4|car ID, doubled for some reason (both 2 bytes)|
|-|-|-|
|0x2C|0x4|Player name, 3 chars and \0, `AAA` in .rpl files|
|0x30|0xC|Zeroes|
|-|-|-|
|0x40|0x40|Zeroes|
|0x80|till EOF| binary data pf some kind|



# Additionally recognised data in .rpl files (rest should be the same as in ghost file)

|Offset|Size|Description|
|-|-|-|
|0x3C|0x4|Size of whole .rpl file, in ghost file it's either in middle of the file or beyond EOF|

* Each level has 8 save slots, each slot is stored in different `save/CardXX` folder. In each level each separate map ghost is saved in `ghostYY.bin` file, where YY is the id of the map
* .rpl files seems to be similar/identical, some stuff doesn't make sense yet.
* All ghost files are 0x7530 (30000) bytes long