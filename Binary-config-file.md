Binary config file is described in Okteta structures directory

* music volume is always set to 100 on save, other volumes just gets copied from config.cfg file
* place for path is 200 bytes long, it's ASCII string (unicode might work, probably not made with that in mind) terminated by "\0".
    * Windows reads PATH from registy in Unicode 16 and writes it to this place and later converts it in-place to ASCII, leaving some garbage after string terminator
        * Considering that, is maximum path length 99 characters then?

Everything is in little endian

|Offset|Size|Description|
|-|-|-|
|0x0|0xC8 (200)|Path, read from registry|
||||
||||
||||
||||
||||
||||