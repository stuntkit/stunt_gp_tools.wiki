There is one unfinished Okteta structure with some recognized values

Save file stores top scores, unlocked tracks/cars etc., sound volume (is setup.bin exists volumes from `game.cfg` is not used), current language, camera settings, but it doesn't seem to store graphics quality

Names written in **bold** are described in detail below the main table

|Offset|Size|Description|
|-|-|-|
|0x4|0x1|Looks like camera setting, but it's hard to tell how it works, possibly dependent on language setting?|
|-|-|-|
|0x7C|0x4|Music volume|
|0x80|0x4|SFX volume|
|0x84|0x4|Master volume, cannot be changed in UI|
|-|-|-|
|0x90|0x4|Language id, in Polish version it's set to 1|
|-|-|-|
|0x314|???|**Arcade mode**, might begin earlier, need to investigate further|
|0x374|0x320|Arcade mode **records**, array with 100 elements|
|0x694|???|right after|
|-|-|-|
|0x740|0x50|Time trial **records** for Bank Job (id 2), array with 10 elements|
|-|-|-|
|0x740|0x50|Time trial **records** for Bank Job (id 2), array with 10 elements|
|0x740|0x50|Time trial **records** for Bank Job (id 2), array with 10 elements|
|0x740|0x50|Time trial **records** for Bank Job (id 2), array with 10 elements|
|-|-|-|
|0xADC|-|Time trial **records** for Curb City Circuit (id 13), array with 10 elements|
|-|-|-|
|0xF20|0xB00|**Championship**, array with 8 elements|
|0x1A20|???|???, address right after that table|
|-|-|-|
|0x1DFC|0x320|Stunts mode **records**, sorted array with 100 elements|


#### Arcade mode (offsets for 1st element, each element is 0x8 bytes long):

|Offset|Size|Description|
|-|-|-|
|0x314|0x4|maybe lap time, similar to time_t?, def `20 1C 00 00`|
|0x318|0x4|Player name, 3chars + \0, set to `\x2E\x2E\x2E\x00` for empty scores|
|0x31C|0x4|maybe total time, def `A08C0000`|
|0x320|0x4|Player name, 3chars + \0, set to `\x2E\x2E\x2E\x00` for empty scores|
|0x324|0x4|???, def 0 |
|0x328|0x4|Player name, 3chars + \0, set to `\x2E\x2E\x2E\x00` for empty scores|
|0x32C|0x4|Stunts score, def 0|
|0x330|0x4|Player name, 3chars + \0, set to `\x2E\x2E\x2E\x00` for empty scores|

After first record there is empty one and after that second record. All of them are very close to records array, how it it inserted then?

#### Championship (offsets for 1st slot, each slot is 0x160 bytes long):

|Offset|Size|Description|
|-|-|-|
|0xF20|0x4|Player name, 3chars + \0|
|-|-|-|
|0xF28|0x4|Money|
|-|-|-|

#### Records:

|Offset|Size|Description|
|-|-|-|
|0x0|0x4|Score, set to 0 for empty scores|
|0x4|0x4|Player name, 3chars + \0, set to `\x2E\x2E\x2E\x00` for empty scores|

#### Records for time trials

|Offset|Size|Description|
|-|-|-|
|0x0|0x4|Time, something similar to time_t|
|0x4|0x4|Player name, 3chars + \0, set to `\x2E\x2E\x2E\x00` for empty scores|

