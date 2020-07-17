There is one unfinished Okteta structure with some recognized values

Save file stores top scores, unlocked tracks/cars etc., sound volume (is setup.bin exists volumes from `game.cfg` is not used), current language, camera settings, but it doesn't seem to store graphics quality

Time - time/60 = seconds.miliseconds; 2181/60 = 36.35

Names written in **bold** are described in detail below the main table

|Offset|Size|Description|
|-|-|-|
|0x0|0x4|File size, 0x211C|
|0x4|0x4|**Checksum**|
|0x8|0x16|Cars???, first one is unused to have same indexes in table and car ID|
|0x1E|0x2|Zeroes, Last one could be used for next segments(track are 1-based, but arrays are 0-based, so this would be always zero)|
|0x20|0x19|Tracks???, first one is unused to have same indexes in table and track ID|
|0x39|0x2|Zeroes|
|0x3C|0x16|Cars???first one is unused to have same indexes in table and ??? ID|
|0x54|0x19|Tacks???, first one is unused to have same indexes in table and ??? ID|
|0x6D|0x3|Zeroes|
|0x70|0x4|Camera 1-4 (close/medium/chasing/auto)|
|-|-|-|
|0x78|0x4| ??? (0/1)|
|0x7C|0x4|Music volume|
|0x80|0x4|SFX volume|
|0x84|0x4|Graphics quality|
|0x88|0x8|Zeroes|
|0x90|0x4|Language id, in Polish version it's set to 1|
|-|-|-|
|0xFA|0x18|Connection between tracks in Arcade mode|
|0x112|0x2|Zeroes|
|0x114|0x260|**Arcade mode**, 19 records, first one is unused (18 tracks in arcade)|
|0x374|0x320|Arcade mode **records**, array with 100 elements|
|0x694|0x50|Time trial **records** for ??? (id ?), array with 10 elements|
|0x6e8|0x50|Time trial **records** for ??? (id ?), array with 10 elements|
|0x73C|0x50|Time trial **records** for Bank Job (id 2), array with 10 elements|
|0x790|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0x7E4|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0x838|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0x88C|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0x8E0|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0x934|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0x98C|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0x9DC|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0xA30|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0xA84|0x54|Time trial **records** for ??? (id ?), array with 10 elements|
|0xAD8|0x54|Time trial **records** for Curb City Circuit (id 13), array with 10 elements|
|0xB2C|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xB80|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xBD4|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xC28|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xC7C|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xCD0|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xD24|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xD78|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xDCC|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xE20|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xE74|0x54|Time trial **records** for ??? (id ?) (guess), array with 10 elements|
|0xEC8|0x54|???, probably should be empty, looks like space prepared for unfinished track|
|0xF1C|0xB00|**Championship**, array with 8 elements|
|0x1A1C|0x320|looks like array of sorts|
|0x1D3C|0x20|???, probably should be empty|
|0x1D5C|0x50|Championship money or score **records**, array with 10 elements|
|0x1DAC|0x50|Championship money or score **records**, array with 10 elements|
|0x1DFC|0x320|Stunts mode **records**, sorted array with 100 elements|

#### Checksum
Read whole file, set bytes 0x4-0x7 to 0 (whole checksum), then loop over all bytes `hash = int(data[i]) + ( hash >> 0x1D | ((hash << 3) % 2^32))`

#### Arcade mode (offsets for 1st element, each element is 0x8 bytes long):

|Offset|Size|Description|
|-|-|-|
|0x314|0x4|lap time, def `20 1C 00 00`|
|0x318|0x4|Player name, 3chars + \0, set to `...\x00` for empty scores|
|0x31C|0x4|total time, def `A08C0000`|
|0x320|0x4|Player name, 3chars + \0, set to `...\x00` for empty scores|
|0x324|0x4|???, def 0 |
|0x328|0x4|Player name, 3chars + \0, set to `...\x00` for empty scores|
|0x32C|0x4|Stunts score, def 0|
|0x330|0x4|Player name, 3chars + \0, set to `...\x00` for empty scores|

After first record there is empty one and after that second record. All of them are very close to records array, how it it inserted then?

#### Championship (offsets for 1st slot, each slot is 0x160 bytes long):

|Offset|Size|Description|
|-|-|-|
|0xF1C|0x4|???|
|0xF20|0x4|Player name, 3chars + \0|
|-|-|-|
|0xF28|0x4|Money|
|-|-|-|

#### Records:

|Offset|Size|Description|
|-|-|-|
|0x0|0x4|Score, set to 0 for empty scores|
|0x4|0x4|Player name, 3chars + \0, set to `...\x00` for empty scores|

#### Records for time trials
At the beginning of each table there is `00 00 00 00` spacer

|Offset|Size|Description|
|-|-|-|
|0x0|0x4|Time, something similar to time_t|
|0x4|0x4|Player name, 3chars + \0, set to `...\x00` for empty scores|

