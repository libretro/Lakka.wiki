Some libretro cores require a BIOS to work. You need to find those BIOSes by yourself as it is illegal to provide them. Those BIOSes must be placed in the **system** folder on your Lakka Box. To know how to access the Lakka filesystem, check [this link](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/).

# BIOS table

Next you can find a table order by SYSTEM to know what BIOS file is needed by RetroArch to run the ROMs that you want to emulate.

Remember, this is a Case-Sensitive system (linux), you have to rename the bios files according to this table, so Lakka will be able to find the BIOS.

| System        | Model                  | BIOS                 | Additional info                    |
| ------------- |:-----------------------|:---------------------|------------------------------------|
| 3DO           | 3DO (4DO)              | panafz10.bin         |                                    |
| Atari         | Atari 2600 (Stella)    | 'not needed'         |                                    |
| Atari         | Atari 7800 (ProSystem) | ProSystem.dat        | Atari 7800 Database                |
| Atari         | Atari 7800 (ProSystem) | 7800 BIOS (U).rom    | Atari 7800 BIOS                    |
| Atari         | Lynx (Handy)           | lynxboot.img         | (Lynx Boot Image)                  |
| Id Software   | Doom (PrBoom)          | prboom.wad           | (PrBoom WAD) Need to be near your Doom wads                  |
| Magnavox      | Odyssey2               | o2rom.bin            | (Odyssey 2 BIOS)                   |
| NEC           | PC-FX                  | pcfx.bios            |                                    |
| NEC           | PC Engine/PCE-CD       | syscard3.pce         | (PCE-CD BIOS)                      |
| Nintendo      | NES (Nestopia)         | disksys.rom          | (Famicom Disk System BIOS)         |
| Nintendo      | N64 (Mupen64Plus)      | 'not needed'         |                                    |
| Nintendo      | Game Boy Advance       | gba_bios.bin         | (GBA BIOS)                         |
| PSX           | PS (Beetle PSX)        | scph5500.bin         | (PS1 JP BIOS)                      |
| PSX           | PS (Beetle PSX)        | scph5501.bin         | (PS1 US BIOS)                      |
| PSX           | PS (Beetle PSX)        | scph5502.bin         | (PS1 EU BIOS)                      |
| Sega          | MegaCD                 | bios_CD_E.bin        | (MegaCD EU BIOS)                   |
| Sega          | SegaCD                 | bios_CD_U.bin        | (SegaCD US BIOS)                   |
| Sega          | MegaCD                 | bios_CD_J.bin        | (MegaCD JP BIOS)                   |
| Sega          | Saturn                 | saturn_bios.bin      | (Saturn BIOS)                      |
| SNK           | NeoGeo                 | neogeo.zip           | (NeoGeo BIOS) MUST BE PLACED IN ROMS FOLDER|

**Note:** PPSSPP, the PSP emulator, will need the file ppge_atlas.zim to be placed at system/PPSSPP/ppge_altas.zim  
This file can be found there <https://github.com/lakkatv/libretro-ppsspp/tree/master/assets>

A full and up-to-date list of BIOSes can be found here: <https://github.com/libretro/libretro-super/tree/master/dist/info>. These files contains the name of BIOSes needed for each libretro core. It also contains the checksum, if you want to check that your BIOS is the right one. This is particulary needed for PSX BIOSes, since there are a lot of versions that will not work.

# ROM extentions table

In order to organize your ROMs, on the next table you will find, ordered by SYSTEM name the file extension used for the emulators: 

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
