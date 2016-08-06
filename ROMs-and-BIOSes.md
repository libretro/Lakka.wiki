# Introduction to ROMs and BIOSes
In general, two types of files must be copied to the Lakka system in order for RetroArch emulate a game or other software: ROMs and BIOS images. Note that some of the consoles and arcade systems that can be emulated by Lakka have built-in support and do not require a BIOS image.

Lakka are default folders for storing ROMs and system BIOSes. To change these settings, visit the configuration menu:  

### ROM storage and organization
Game ROMs must be placed in subfolders within the `roms` folder unless a custom folder has been selected manually. Generally, ROMs should be zipped, except for CD images which vary based on the database used to validate the particular system. Please see the ROMs and BIOSes table below for more information.

Many users sort their ROMs into subfolders named after the system which the ROMs belong to. This results in a subfolder system such as:

    roms/
         Atari - 2600/
              Individual Atari 2600 ROM1.zip
         Sega - 32X/
              Individual Sega 32X ROM1.zip
              Individual Sega 32X ROM.zip
         etc.
         etc.

### BIOS storage and organization
Generally, system images (BIOS images) must be placed in the `system` folder although there are certain exceptions described in the table below. The location of the `system` folder may also be customized within the Directory configuration menu.

# ROM scanning and playlist generation
Lakka incorporates a ROM scanning system to produce the playlists in Lakka's horizontal menu. Each ROM stored in a folder being scanned by the playlist generator is checked against a database of ROMs that are known to be good copies. If you would like to generate playlists without the aid of the generator, or generate playlists for systems that do not have generator support yet, [the playlist file format has been documented](Playlists).

-------
**Important Note**: The most successful approach for adding ROMs to Lakka is to use ROM sets that have been validated by software like ClrMamePro or ROMVault. These programs check your collection of ROMs against the same database of ROMs that are used by the playlist generator. **Information about which databases to use to validate ROMs can be found in the table below.**

-------

Please note: ClrMamePro and ROMVault are powerful, but also complex and not friendly to new users. The RetroPie documentation has [a helpful guide for those getting started with ClrMamePro](https://github.com/RetroPie/RetroPie-Setup/wiki/Managing-ROMs) that is focused on MAME ROMs but is applicable to other kinds of ROMs as well. The Lakka forums are also a good place to learn more about how to identify and prepare ROMs for Lakka.

# BIOS images
Some libretro cores require a system or "BIOS" image to work. [BIOS images must be placed in the `system` folder of your Lakka installation](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/). The **BIOS and other notes** column [in the table below](ROMs-and-BIOSes#rom-and-bios-requirements-table) includes information about how to configure systems which require BIOS images for emulation.

## ROM and BIOS requirements table
**Remember: Linux is a case sensitive system. Please name BIOS files exactly according to this table.** [Read more about the filesystem and how to access it](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/) in order to transfer BIOS or ROM files to Lakka.

| System | Validated DAT | Playlist support | BIOS and other notes |
|---|---|---|---|---|
| 2048   | Unknown | Unknown | N/A |
| 3DO - 3DO | Unknown | Unknown | BIOS name:`panafz10.bin` MD5: `51f2f43ae2f3508a14d9f56597e2d3ce`|
| Atari - 2600 | [Atarimania \(ROM Hunter v11\)](https://github.com/libretro/libretro-database/files/400677/Atari.2600.-.Rom.Hunter.V11.TorrentZipped.Original.ROMs.zip) | No* | * The Atarimania ROM Hunter Atari 2600 VCS ROM Collection is not currently supported by Lakka's playlist generator, but support will arrive in a forthcoming update. [Meanwhile, a pre-compiled playlist is available in the forums](http://libretro.com/forums/showthread.php?t=6329&p=42736).|
| Atari - 7800 | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | BIOS name: `7800 BIOS (U).rom` MD5:`0763f1ffb006ddbe32e52d497ee848ae` |
| Atari - Jaguar |[No-Intro 2016-01-03](http://datomatic.no-intro.org/)  for cartridge titles, [Redump](http://redump.org/) for CD-ROM titles | Yes | N/A |
| Atari - Lynx | [No-Intro 2016-01-03](http://datomatic.no-intro.org/)  | Yes | BIOS name: `lynxboot.img` MD5:`FCD403DB69F54290B51035D82F835E7B` |
| Bandai - WonderSwan | [No-Intro 2016-01-03](http://datomatic.no-intro.org/)  | Yes | N/A |
| Bandai - WonderSwan Color | [No-Intro 2016-01-03](http://datomatic.no-intro.org/)  | Yes | N/A |
| Cave Story | Unknown | Unknown | N/A |
| Dinothawr  | Unknown | Unknown | N/A |
| FFmpeg  | N/A | No | N/A |
| Final Burn Alpha 0.2.97.38 Non-Merged | [FB Alpha 0.2.97.38 Non-Merged](https://drive.google.com/file/d/0B2TMeZ6iEFvHamozOVVZQkpUVHM/view?usp=sharing) | Yes | Copy the `roms` folder from the FB Alpha ROM set to the Lakka `roms` folder. Rename this new FB Alpha folder `FB Alpha 0.2.97.38` |
| GCE - Vectrex | [No-Intro 2016-01-03](http://datomatic.no-intro.org/)  | Yes | N/A |
| Id Software - Doom | Unknown | Unknown | BIOS name: `prboom.wad` MD5: unknown Store prboom.wad next to the Doom WADs |
|Lutro  | Unknown | Unknown | N/A |
| Magnavox - Odyssey2 | [No-Intro 2016-01-03](http://datomatic.no-intro.org/)  | Yes | BIOS name: `o2rom.bin` MD5: `562d5ebf9e030a40d6fabfc2f33139fd`|
| MAME 2003 | [Progetto-SNAPS MAME 0.78](https://drive.google.com/file/d/0B2TMeZ6iEFvHTkc2TXZOOFhCRzQ/view?usp=sharing) | No* | * [A playlist generator and pre-compiled playlists are available in the forums](http://libretro.com/forums/showthread.php?t=5923).
| Microsoft - MSX | [No-Intro 2016-01-03](http://datomatic.no-intro.org/)  | Yes | N/A |
| Microsoft - MSX 2 | [No-Intro 2016-01-03](http://datomatic.no-intro.org/)  | Yes | N/A |
| NEC - TurboGrafx 16 (PC-Engine) | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) for cartridge titles, [Redump](http://redump.org/) for CD-ROM titles | Yes | Bios name:`syscard3.pce` MD5:`0754f903b52e3b3342202bdafb13efa5` |
| NEC - SuperGrafx | [No-Intro 2016-01-03](http://datomatic.no-intro.org/)  | Yes | N/A |
| NEC - PC-FX | Unknown | Unknown | BIOS name: `pcfx.bios` MD5: unknown |
| Nintendo - Famicom Disk System | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | BIOS name: `disksys.rom` MD5: `ca30b50f880eb660a320674ed365ef7a` |
| Nintendo - Nintendo DS | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |      
| Nintendo - Game Boy |[No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |
| Nintendo - Game Boy Advance | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | BIOS name:`gba_bios.bin` MD5:`a860e8c0b6d573d191e4ec7db1b1e4f6`|
| Nintendo - Game Boy Color | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |
| Nintendo - Nintendo 64 | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |
| Nintendo - Nintendo Entertainment System | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |
| Nintendo - Super Nintendo Entertainment System | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |
| Nintendo - Virtual Boy  | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |
| Quake | Unknown | Unknown | N/A |
| Phillips - Videopac+ | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) ? | Yes | o2rom.bin? Same as Magnavox Oddessy2? |
| ScummVM | None | No | N\A |
| Sega - 32X | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |
| Sega - Dreamcast | [Redump](http://redump.org/) | Unknown | Create a subfolder within Lakka's `system` folder called `dc`. Copy two Dreamcast BIOS files to the new `dc` subfolder:<ul><li>BIOS Name: `dc_boot.bin` MD5: `e10c53c2f8b90bab96ead2d368858623` <li>BIOS name: `dc_flash.bin` MD5: `0a93f7940c455905bea6e392dfde92a4` </ul> |
| Sega - Game Gear | No-Intro 2016-01-013 | Yes | N/A |
| Sega - Master System - Mark III  | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |
| Sega - Mega Drive - Genesis | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | One of three different BIOS files (depending on region) are needed for ROMs which use the system's expansion CD-ROM drive<ul><li>MegaCD Japan BIOS name:`bios_CD_J.bin` MD5:`2efd74e3232ff260e371b99f84024f7f` <li>SegaCD US BIOS name:`bios_CD_U.bin` MD5:`278a9397d192149e84e820ac621a8edd` <li>MegaCD Europe BIOS name:`bios_CD_E.bin` MD5:`e66fa1dc5820d254611fdcdba0662372`</ul> |
| Sega - Saturn | Unknown | No | BIOS name:`saturn_bios.bin` MD5:`unknown` According to Yabuse libretro docs, "any Saturn BIOS file should be good to go." A US BIOS with an MD5 of `f273555d7d91e8a5a6bfd9bcf066331c` may be a good choice.|
| Sega - SG-1000 | No-Intro | Yes | N\A |
| Sony - PlayStation | [Redump](http://redump.org/) | Yes | One of three different BIOS files may be required depending on the region of the ROM which is being played. <ul><li>Japan BIOS `scph5500.bin` MD5: `8dd7d5296a650fac7319bce665a6a53c` <li>US BIOS name: `scph5501.bin` MD5: `490f666e1afb15b7362b406ed1cea246` <li>Europe BIOS name:`scph5502.bin` (rename from `scph7003.bin`) MD5:`32736f17079d0b2b7024407c39bd3050`</ul> |
| Sony - PlayStation Portable | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | BIOS name: `ppge_atlas.zim` MD5: `a93fc411c1ce7d001a2a812643c70085` ppge_atlas.zim must be placed within the system folder inside a subfolder called PPSSPP along with two new folders named `lang` and `flash0` as well as the contents of the assets folder from [libretro's PPSSPP]( https://github.com/libretro/libretro-ppsspp) core [more info](https://wiki.libretro.com/index.php?title=PPSSPP ).|
| SNK - Neo Geo Pocket | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A |
| SNK - Neo Geo Pocket Color | [No-Intro 2016-01-03](http://datomatic.no-intro.org/) | Yes | N/A | 

