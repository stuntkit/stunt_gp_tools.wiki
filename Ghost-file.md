Ghost saved in time trial mode

Each level has 8 save slots, each slot is stored in different `save/CardXX` folder. In each level each separate map ghost is saved in `ghostYY.bin` file, where YY is the id of the map


|Offset|Size|Description|
|-|-|-|
|0x1C|0x4|Lap time, in thirds (seconds/60)|
|-|-|-|
|0x20|0x4|car ID, doubled for some reason (both 2 bytes)|
|0x2C|0x4|Player name, 3 chars and \0|