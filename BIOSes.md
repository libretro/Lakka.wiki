Some libretro cores require a system or "BIOS" image to work.

## BIOS storage and organization

BIOS must be placed in the [system folder](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/) although there are certain exceptions described in the table below.

## BIOS requirements table

Warning: Linux is a case sensitive system. Please name BIOS files exactly according to this table.

| System | BIOS |
|---|---|
| 3DO - 3DO | Unknown | Unknown | BIOS name:`panafz10.bin` MD5: `51f2f43ae2f3508a14d9f56597e2d3ce`|
| Atari - 7800 | BIOS name: `7800 BIOS (U).rom` MD5:`0763f1ffb006ddbe32e52d497ee848ae` |
| Atari - Lynx | BIOS name: `lynxboot.img` MD5:`FCD403DB69F54290B51035D82F835E7B` |
| Final Burn Alpha | BIOS goes next to the ROMs |
| Id Software - Doom | BIOS name: `prboom.wad` MD5: unknown Store prboom.wad next to the Doom WADs |
| Magnavox - Odyssey2 | BIOS name: `o2rom.bin` MD5: `562d5ebf9e030a40d6fabfc2f33139fd`|
| MAME 2003 | BIOS goes next to the ROMs |
| NEC - TurboGrafx 16 (PC-Engine) | Bios name:`syscard3.pce` MD5:`0754f903b52e3b3342202bdafb13efa5` |
| NEC - PC-FX | `pcfx.bios` MD5: unknown |
| Nintendo - Famicom Disk System | BIOS name: `disksys.rom` MD5: `ca30b50f880eb660a320674ed365ef7a` |
| Nintendo - Game Boy Advance | BIOS name:`gba_bios.bin` MD5:`a860e8c0b6d573d191e4ec7db1b1e4f6`|
| Phillips - Videopac+ | o2rom.bin? Same as Magnavox Oddessy2? |
| Sega - Dreamcast | Create a subfolder within Lakka's `system` folder called `dc`. Copy two Dreamcast BIOS files to the new `dc` subfolder:<ul><li>BIOS Name: `dc_boot.bin` MD5: `e10c53c2f8b90bab96ead2d368858623` <li>BIOS name: `dc_flash.bin` MD5: `0a93f7940c455905bea6e392dfde92a4` </ul> |
| Sega - Mega Drive - Genesis | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | One of three different BIOS files (depending on region) are needed for ROMs which use the system's expansion CD-ROM drive<ul><li>MegaCD Japan BIOS name:`bios_CD_J.bin` MD5:`2efd74e3232ff260e371b99f84024f7f` <li>SegaCD US BIOS name:`bios_CD_U.bin` MD5:`278a9397d192149e84e820ac621a8edd` <li>MegaCD Europe BIOS name:`bios_CD_E.bin` MD5:`e66fa1dc5820d254611fdcdba0662372`</ul> |
| Sega - Saturn | BIOS name:`saturn_bios.bin` MD5:`unknown` According to Yabuse libretro docs, "any Saturn BIOS file should be good to go." A US BIOS with an MD5 of `f273555d7d91e8a5a6bfd9bcf066331c` may be a good choice.|
| Sony - PlayStation | [Redump](http://redump.org/) | Yes | One of three different BIOS files may be required depending on the region of the ROM which is being played. <ul><li>Japan BIOS `scph5500.bin` MD5: `8dd7d5296a650fac7319bce665a6a53c` <li>US BIOS name: `scph5501.bin` MD5: `490f666e1afb15b7362b406ed1cea246` <li>Europe BIOS name:`scph5502.bin` (rename from `scph7003.bin`) MD5:`32736f17079d0b2b7024407c39bd3050`</ul> |
| Sony - PlayStation Portable | BIOS name: `ppge_atlas.zim` MD5: `a93fc411c1ce7d001a2a812643c70085` ppge_atlas.zim must be placed within the system folder inside a subfolder called PPSSPP along with two new folders named `lang` and `flash0` as well as the contents of the assets folder from [libretro's PPSSPP]( https://github.com/libretro/libretro-ppsspp) core [more info](https://wiki.libretro.com/index.php?title=PPSSPP ).|
