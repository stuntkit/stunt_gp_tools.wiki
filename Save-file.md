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
|0xF20|0xB00|**Championship**, array with 8 elements|
|0x1A20|???|???, address right after that table|
|-|-|-|
|0x1DFC|0x320|**Stunts mode**, sorted array with 100 elements|


Championship (offsets for 1st slot, each slot is 0x160 bytes long):

|Offset|Size|Description|
|-|-|-|
|0xF20|0x4|Player name, 3chars + \0|
|-|-|-|
|0xF28|0x4|Money|
|-|-|-|

Stunts mode (offsets for 1st element, each element is 0x8 bytes long):

|Offset|Size|Description|
|-|-|-|
|0x1DFC|0x4|Score, set to 0 for empty scores|
|0x1E00|0x4|Player name, 3chars + \0, set to `\x2E\x2E\x2E\x00` for empty scores|
