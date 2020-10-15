You have installed the game and launched config.exe. If everything is working you could manually edit game.cfg in text editor
* `GAMELOCATION` can be set to `.` for portable isntallation
* max resolution is 1920x1200
    * The game will be stretched when resolution is not in 4:3 aspect ratio
    * you could fix this with [widescreen fix](https://github.com/SuiMachine/StuntGP-Widescreen-Fix), however menus will still be stretched
* `DISPLAY_BOOT_GFX = 0` will skip Team17 and Eon logos at start
* If the game runs way too fast/slow make sure `DISABLE_FRAMERATE_CORRECTION` is set to `0`