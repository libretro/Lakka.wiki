Some libretro cores require a BIOS to work. You need to find those BIOSes by yourself as it is illegal to provide them. Those BIOSes must be placed in the **system** folder on your Lakka Box. To know how to access the Lakka filesystem, check [this link](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/).

# BIOS table

This table lists all the required BIOSes. If a system is not listed here, it means that it requires no BIOS.

Remember, since Linux is a Case-Sensitive system, you have to rename the bios files according to this table, so Lakka will be able to find the BIOS.

| Manufacturer  | Model                  | BIOS                 | Additional info                    |
| ------------- |:-----------------------|:---------------------|------------------------------------|
| 3DO           | 3DO (4DO)              | panafz10.bin         |                                    |
| Atari         | Atari 7800 (ProSystem) | ProSystem.dat        | A database                         |
| Atari         | Atari 7800 (ProSystem) | 7800 BIOS (U).rom    |                                    |
| Atari         | Lynx (Handy)           | lynxboot.img         |                                    |
| Id Software   | Doom (PrBoom)          | prboom.wad           | Store it next to your Doom WADs    |
| Magnavox      | Odyssey2               | o2rom.bin            |                                    |
| NEC           | PC-FX                  | pcfx.bios            |                                    |
| NEC           | PC Engine/PCE-CD       | syscard3.pce         | PCE-CD BIOS                        |
| Nintendo      | NES (Nestopia)         | disksys.rom          | Famicom Disk System BIOS           |
| Nintendo      | Game Boy Advance       | gba_bios.bin         |                                    |
| Sony          | PS (Beetle PSX)        | scph5500.bin         | Japanese BIOS                      |
| Sony          | PS (Beetle PSX)        | scph5501.bin         | US BIOS                            |
| Sony          | PS (Beetle PSX)        | scph5502.bin         | European BIOS                      |
| Sega          | MegaCD                 | bios_CD_J.bin        | Japanese BIOS                      |
| Sega          | SegaCD                 | bios_CD_U.bin        | US BIOS                            |
| Sega          | MegaCD                 | bios_CD_E.bin        | European BIOS                      |
| Sega          | Saturn                 | saturn_bios.bin      |                                    |
| SNK           | NeoGeo                 | neogeo.zip           | Place it next to your NeoGeo ROMs  |

**Note:** PPSSPP, the PSP emulator, will need the file ppge_atlas.zim to be placed at system/PPSSPP/ppge_altas.zim  
This file can be found there <https://github.com/lakkatv/libretro-ppsspp/tree/master/assets>

An exhaustive and up-to-date list of BIOSes can be found here: <https://github.com/libretro/libretro-super/tree/master/dist/info>. These files contains the name of BIOSes needed for each libretro core. It also contains the checksum, if you want to check that your BIOS is the right one. This is particulary needed for PSX BIOSes, since there are a lot of versions that will not work.

# ROM extentions table

In order to organize your ROMs, on the next table you will find, ordered by SYSTEM name the file extension used for each emulator: 

| System        | Model                  | Filename Extension                             | Additional info |
| ------------- |:-----------------------|:-----------------------------------------------|-----------------|
| 3DO           | 3DO (4DO)              | .iso .cue                                      |                 |
| Atari         | Atari ST/STE/TT/Falcon | .st .msa .zip                                  |                 |
| Atari         | Atari 2600             | .a26 .bin                                      |                 |
| Atari         | Atari 7800 (ProSystem) | .a78 .bin                                      |                 |
| Atari         | Lynx (Handy)           | .lnx                                           |                 |
| Id Software   | Quake                  | .pak                                           |                 |
| MSX           | MSX (fMSX)             | .rom .mx1 .mx2                                 |                 |
| Magnavox      | Odyssey2               | .bin                                           |                 |
| NEC           | PC-FX                  | .cue .ccd .toc                                 |                 |
| NEC           | PC Engine/PCE-CD       | .pce .cue .ccd                                 |                 |
| Nintendo      | SNES / Super Famicom   | .sfc .smc .bml                                 |                 |
| Nintendo      | NES / Famicom (FCEUmm) | .fds .nes .unif                                |                 |
| Nintendo      | N64                    | .n64 .v64 .z64 .bin .u1                        |                 |
| Nintendo      | Game Boy Advance       | .gba .agb .bin                                 |                 |
| PSX           | PS (Beetle PSX)        | .bin .cue .toc .m3u .ccd .exe .mdf .cbn .pbp   |                 |
| Sega          | MS/GG/MD/CD +GX        | .mdx .md .smd .gen .bin .cue .iso .sms .gg .sg |                 |
| Sega          | Sega Saturn            | .bin .cue .iso                                 |                 |
| Sega          | Sega Saturn            | .bin .cue .iso                                 |                 |

# ROM scanning

The latest development versions of Lakka feature a ROM scanning system to produce the playlists in the horizontal menu of Lakka. Each ROM will be checked against our local database. This database is provided by the [No-Intro](http://www.no-intro.org/) and can be browsed [here](http://datomatic.no-intro.org/).

We recommand you to use ROMs from the No-Intro sets to make sure that all your ROMs match an entry in our database. Also, all the dumps listed by No-Intro are good tested dumps.