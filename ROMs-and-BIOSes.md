####In general, two types of files must be added to a Lakka installation: ROMs and BIOS images.\*
* Game ROMs must be placed in subfolders within the **roms** folder. Generally, ROMs should be zipped except CD images. Lakka's emulators prefer the format **BIN+CUE** for CD images.
* Game system images (BIOS images) must be placed in the **system** folder.

\*Some of the consoles and arcade systems that can be emulated by Lakka have built-in support and do not require a system image.

Generally, the most successful approach to adding ROMs to Lakka is to use ROM sets that have been validated by software like ClrMamePro or ROMVault. These programs check a collection of ROMs against a database of ROMs that are known to work with Lakka. Information about which databases to use to validate ROMs can be found in the table below.

Please note: ClrMamePro and ROMVault are powerful, but also somewhat complex and not friendly to new users. The RetroPie documentation has [a helpful guide for those getting started with ClrMamePro](https://github.com/RetroPie/RetroPie-Setup/wiki/Managing-ROMs). The Lakka forums are also a good place to learn more about how to identify and prepare ROMs for Lakka.

# ROM scanning and playlist generation
The latest versions of Lakka feature a ROM scanning system to produce the playlists Lakka horizontal menu. Each ROM that is in a folder being scanned by the playlist generator is checked against a database of checksums of ROMs that are known to be good copies. [Read more about the playlist file format](http://www.lakka.tv/doc/Playlists/).

# BIOS images
Some libretro cores require a system or "BIOS" image to work. BIOSes must be placed in the **system** folder on your Lakka Box. For information on how to access the Lakka filesystem, check [this link](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/).

## Verifying BIOS MD5 checksums
In order to ensure that you are using the correct BIOS file for a given system, we recommend verifying the MD5 checksum of a BIOS image against the official MD5 checksums listed in the directory below.

### Windows 10
Checking an MD5 checksum in Windows 10 is fairly straightforward, as Windows has integrated a checksum tool into its file property dialog.

| Action | Screenshot |
|:---|:---|
| 1. Select the BIOS file you would like to verify in Windows Explorer. This example uses a file which claims to be an Atari Lynx BIOS. | [![Select the BIOS file in question](http://i.imgur.com/f1w2aBS.png)](http://i.imgur.com/f1w2aBS.png) |
| 2. Right-click and then select `Properties`. Generally this option appears at the bottom of the right-click context menu. | [![Right-click context menu in Windows 10 explorer](http://i.imgur.com/6hsEVMx.png)](http://i.imgur.com/6hsEVMx.png) |
| 3. Select the `Checksums` tab and locate the MD5 checksum. In this case the checksum of `fcd403db69f54290b51035d82f835e7b` is a match. | [![Windows 10 checksum calcuation](http://i.imgur.com/t0RnhGU.png)] (http://i.imgur.com/t0RnhGU.png) |
| 4. Rename the BIOS file to match the table below, being sure to match the case. Sometimes Windows makes it difficult to see or change the file extension -- be sure that the extension is also correct. | [![renaming BIOS to match the table](http://i.imgur.com/mHKriov.png)](http://i.imgur.com/mHKriov.png)|
| 5. Transfer the BIOS image into the Lakka `system` folder so it can be used to load the corresponding libretro emulator core. | [![copy BIOS images to the system folder](http://i.imgur.com/DOBSwZA.png)](http://i.imgur.com/DOBSwZA.png) |

### Linux
TODO

### Mac
TODO

## ROM and BIOS requirements table
**Remember: Linux is a case sensitive system. Please name BIOS files and ROM folders exactly according to this table.**

The table uses the same "Manufacturer - Model" format that should be used as the folder name for the corresponding game ROMs for the system, as a subfolder within Lakka's primary `roms` folder. [Read more about the filesystem and how to access it](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/) in order to transfer BIOS or ROM files to Lakka.

| Manufacturer - Model | Validated set | BIOS | Playlist generator? | Additional information |
|---|---|---|---|---|
| 2048   | Unknown | None | Unknown | - |
| 3DO - 3DO | Unknown | panafz10.bin | Unknown | - |
| Atari - Atari 2600 | Unknown | None | Unknown | - |
| Atari - Atari 7800 | No-Intro 2016-01-03| ProSystem.dat & 7800 BIOS (U).rom | No* | * The playlist generator for Atari 7800 is malfunctioning as of 6/23/16 |
| Atari - Jaguar |No-Intro 2016-01-03 | None | Yes | - |
| Atari - Lynx | No-Intro 2016-01-03 | lynxboot.img | Yes | BIOS MD5sum: `fcd403db69f54290b51035d82f835e7b` |
| Atari - Atari ST | No-Intro 2016-01-03 | None | Yes | - |
| Bandai - WonderSwan | No-Intro 2016-01-03 | Yes | - |
| Bandai - WonderSwan Color | No-Intro 2016-01-03 | Yes | - |
| Cave Story | Unknown | None | Unknown | - |
| Commodore - Amiga | No-Intro 2016-01-03 | Yes | - |
| Dinothawr  | Unknown | None | Unknown | - |
| DOS | N/A | None | No | DOSBox libretro core |
| FFmpeg  | N/A | None | No | - |
| Final Burn Alpha | [FB Alpha 0.2.97.38](https://drive.google.com/file/d/0B2TMeZ6iEFvHamozOVVZQkpUVHM/view?usp=sharing) | None | Yes | - |
| GCE - Vectrex | No-Intro 2016-01-03 | None | Yes | - |
| Id Software - Doom | Unknown | prboom.wad | Unknown | Store prboom.wad next to your Doom WADs    |
|Lutro  | Unknown | None | Unknown | - |
| Magnavox - Odyssey2 | No-Intro 2016-01-03 | o2rom.bin | Yes | - |
| [MAME 2003](https://archive.org/details/MAME0.78-MAME2003-ROMs-CHDs-Samples) | [Progetto-SNAPS MAME 0.78](https://archive.org/details/MAME0.78-MAME2003-ROMs-CHDs-Samples) | None | No* | * [A playlist generator and pre-compiled playlists are available in the forums](http://libretro.com/forums/showthread.php?t=5923).
| Microsoft - MSX | No-Intro 2016-01-03 | None | Yes | - |
| Microsoft - MSX 2 | No-Intro 2016-01-03 | None | Yes | - |
| NEC - PC Engine - TurboGrafx 16 |No-Intro 2016-01-03 | syscard.pce| Yes | - |
| NEC - Super Grafx |No-Intro 2016-01-03 | Unknown | Yes | - |
| NEC - PC-FX | Unknown | pcfx.bios | Unknown | - |
| NEC - PCE-CD | syscard3.pce | PCE-CD BIOS | Unknown | - |
| Nintendo - Famicom Disk System |No-Intro 2016-01-03 | Unknown | Yes | - |
| Nintendo - Nintendo DS |No-Intro 2016-01-03 | None | Yes | - |      
| Nintendo - Game Boy |No-Intro 2016-01-03 | None | Yes | - |
| Nintendo - Game Boy Advance | No Intro 2016-01-03 | gba_bios.bin | Yes | |
| Nintendo - Game Boy Color | No Intro 2016-01-03 | None | Yes | - |
| Nintendo - Nintendo 64 |No-Intro 2016-01-03 | None | Yes | - |
| Nintendo - Nintendo Entertainment System | No-Intro 2016-01-03 | disksys.rom | Yes | |
| Nintendo - Super Nintendo Entertainment System | No-Intro 2016-01-03 | Yes | - |
| Nintendo - Virtual Boy  | No-Intro 2016-01-03 | Yes | - |
| Quake | Unknown | None | Unknown | - |
| Phillips - Videopac+ | No-Intro 2016-01-03 | o2rom.bin? | Yes | Same as Magnavox Oddessy2? |
| Sega - 32X | No-Intro 2016-01-03 | None | Yes | - |
| Sega - Game Gear | No-Intro 2016-01-013 | None | Yes | - |
| Sega - Master System - Mark III  | No-Intro 2016-01-013 | None | Yes | - |
| Sega - Mega Drive - Genesis | No-Intro 2016-01-03 | None | Yes | - |
| Sega - MegaCD (Japan) | Unknown |  bios_CD_J.bin | Unknown | - |
| Sega - SegaCD (US) | Unknown |  bios_CD_U.bin | Unknown | -|
| Sega - MegaCD (Europe) | Unknown |  bios_CD_E.bin | Unknown | - |
| Sega - Saturn | Unknown | saturn_bios.bin | Unknown | - |
| SNK - Neo Geo Pocket | No-Intro 2016-01-013 | None | Yes | - |
| SNK - Neo Geo Pocket Color | No-Intro 2016-01-013| None | Yes | - | 
| Sony - PlayStation (Japan) | Unknown | scph5500.bin | Unknown | BIOS MD5sum: `8dd7d5296a650fac7319bce665a6a53c` |
| Sony - PlayStation (US) | Unknown | scph5501.bin | Unknown | BIOS MD5sum: `490f666e1afb15b7362b406ed1cea246` - rename from scph5001.bin |
| Sony - PlayStation (Europe) | Unknown | scph5502.bin | Unknown | BIOS MD5sum: `32736f17079d0b2b7024407c39bd3050` rename from scph7003.bin |
| Sony - PlayStation Portable | Unknown | [ppge_altas.zim](https://github.com/lakkatv/libretro-ppsspp/blob/master/assets/ppge_atlas.zim) | Unknown | [ppge_atlas.zim](https://github.com/lakkatv/libretro-ppsspp/blob/master/assets/ppge_atlas.zim) must be placed within the system folder inside a subfolder called PPSSPP.|

