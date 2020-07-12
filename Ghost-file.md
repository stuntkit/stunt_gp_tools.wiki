Ghost saved in time trial mode

Each level has 8 save slots, each slot is stored in different `save/CardXX` folder. In each level each separate map ghost is saved in `ghostYY.bin` file, where YY is the id of the map
* offset 0x20, 0x22, car ID, doubled for some reason (both 2 bytes)
* offset 0x2c: Player name, 4 bytes (3 chars and \0)