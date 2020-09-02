Windows 10 have some problems running this game, some ideas how to fix that below (still won't fix problem for everyone):

* First of all, run configure.exe, try to run the game before you edit game.cfg manually
    * Setting resolution above 19200x1200 will crash the game on start
* use [dgVoodoo](http://www.dege.freeweb.hu/) and the game in Glide mode
    * when you download it, copy `dgVoodoo.conf`, `dgVoodooCpl.exe`, and `3Dfx/x86/Glide3x.dll` (copy only file, not the folder structure)
    files to SGP folder
    * You can run `dgVoodooCpl.exe` to configure some options of dgVoodoo, like resolution
    * Run Stunt GP config and change Rendering from `DirectX` to `Glide`
* It might not start with gamepad or driving wheel connected
    * Potential fix: https://stackoverflow.com/a/43323140/14059174
* Enable DirectPlay (and hopefully DirectDraw)
    * `Win+R`, type in `appwiz.cpl` to enter `Programs and Features`
    * There should be `DirectPlay` under something like "older version features"
* `Win+R`, type in `dxdiag` and check on screen tab if DirectDraw acceleration is on
* When in doubt, https://stackoverflow.com/a/43323140/14059174 and search for "StuntGP_D3D.exe"/"StuntGP_Glide.exe"