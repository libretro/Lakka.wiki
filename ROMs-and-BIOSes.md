####In general, two types of files must be added to a Lakka installation: ROMs and BIOS images.\*
* Game ROMs must be placed in subfolders within the **roms** folder. Generally, ROMs should be zipped except CD images. Lakka's emulators prefer the format **BIN+CUE** for CD images.
* Game system images (BIOS images) must be placed in the **system** folder.

\*Some of the consoles and arcade systems that can be emulated by Lakka have built-in support and do not require a system image.

Generally, the most successful approach to adding ROMs to Lakka is to use ROM sets that have been validated by software like ClrMamePro or ROMVault. These programs check a collection of ROMs against a database of ROMs that are known to work with Lakka. Information about which databases to use to validate ROMs can be found in the table below.

Please note: ClrMamePro and ROMVault are powerful, but also somewhat complex and not friendly to new users. The RetroPie documentation has [a helpful guide for those getting started with ClrMamePro](https://github.com/RetroPie/RetroPie-Setup/wiki/Managing-ROMs). The Lakka forums are also a good place to learn more about how to identify and prepare ROMs for Lakka.

# ROM scanning and playlist generation
The latest versions of Lakka feature a ROM scanning system to produce the playlists Lakka horizontal menu. Each ROM that is in a folder being scanned by the playlist generator is checked against a database of checksums of ROMs that are known to be good copies. [Read more about the playlist file format](http://www.lakka.tv/doc/Playlists/).

# BIOS images
Some libretro cores require a system or "BIOS" image to work. [BIOS images must be placed in the `system` folder of your Lakka installation](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/). The **BIOS and other notes** column [in the table below](ROMs-and-BIOSes#rom-and-bios-requirements-table) includes information about how to configure systems which require BIOS images for emulation.

## Verifying BIOS MD5 checksums
In order to ensure that you are using the correct BIOS file for a given system, we recommend verifying the MD5 checksum of a BIOS image against the official MD5 checksums listed in the directory below.

### Windows 10
Checking an MD5 checksum in Windows 10 is fairly straightforward, as Windows has integrated a checksum tool into its file property dialog.

| Action | Screenshot |
|:---|:---|
| 1. Select the BIOS file you would like to verify in Windows Explorer. This example uses a file which claims to be a Magnavox Oddessy2 BIOS. | [![Select the BIOS file in question](http://i.imgur.com/pcvYCl0.png)](http://i.imgur.com/pcvYCl0.png) |
| 2. Right-click and then select `Properties`. Generally this option appears at the bottom of the right-click context menu. | [![Right-click context menu in Windows 10 explorer](http://i.imgur.com/P1H5ACa.png)](http://i.imgur.com/P1H5ACa.png) |
| 3. Select the `Checksums` tab and locate the MD5 checksum. In this case the checksum of `562d5ebf9e030a40d6fabfc2f33139fd` is a match. | [![Windows 10 checksum calcuation](http://i.imgur.com/fu0XwXO.png)] (http://i.imgur.com/fu0XwXO.png) |
| 4. Rename the BIOS file to match the table below, being sure to match the case. Sometimes Windows makes it difficult to see or change the file extension -- be sure that the extension is also correct. | [![renaming BIOS to match the table](http://i.imgur.com/BMlMxR0.png)](http://i.imgur.com/BMlMxR0.png)|
| 5. Transfer the BIOS image into the Lakka `system` folder so it can be used to load the corresponding libretro emulator core. | [![copy BIOS images to the system folder](http://i.imgur.com/DOBSwZA.png)](http://i.imgur.com/DOBSwZA.png) |

### Linux
TODO

### Mac
TODO

## ROM and BIOS requirements table
**Remember: Linux is a case sensitive system. Please name BIOS files and ROM folders exactly according to this table.** [Read more about the filesystem and how to access it](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/) in order to transfer BIOS or ROM files to Lakka.

| System | Validated DAT | Playlist support | Bios and other notes |
|---|---|---|---|---|
| 2048   | Unknown | Unknown | N/A |
| 3DO - 3DO | Unknown | Unknown | BIOS name:`panafz10.bin` MD5: Unknown |
| Atari - 2600 | None | Unknown | The Atarimania "Atari 2600 VCS ROM Collection" has been shown to work well with this emulator, although there is currently no automatic playlist support in Lakka. |
| Atari - 7800 | No-Intro 2016-01-03| Yes | N/A |
| Atari - Jaguar |No-Intro 2016-01-03 | Yes | N/A |
| Atari - Lynx | No-Intro 2016-01-03 | Yes | N/A |
| Bandai - WonderSwan | No-Intro 2016-01-03 | Yes | N/A |
| Bandai - WonderSwan Color | No-Intro 2016-01-03 | Yes | N/A |
| Cave Story | Unknown | Unknown | N/A |
| Dinothawr  | Unknown | Unknown | N/A |
| FFmpeg  | N/A | No | N/A |
| Final Burn Alpha 0.2.97.38 | [FB Alpha 0.2.97.38](https://drive.google.com/file/d/0B2TMeZ6iEFvHamozOVVZQkpUVHM/view?usp=sharing) | Yes | Copy the `roms` folder from the FB Alpha ROM set to the Lakka `roms` folder. Rename this new FB Alpha folder `FB Alpha 0.2.97.38` |
| GCE - Vectrex | No-Intro 2016-01-03 | Yes | N/A |
| Id Software - Doom | Unknown | Unknown | BIOS name: `prboom.wad` MD5: unknown Store prboom.wad next to the Doom WADs |
|Lutro  | Unknown | Unknown | N/A |
| Magnavox - Odyssey2 | No-Intro 2016-01-03 | Yes | BIOS name: `o2rom.bin` MD5: `562d5ebf9e030a40d6fabfc2f33139fd`|
| [MAME 2003](https://archive.org/details/MAME0.78-MAME2003-ROMs-CHDs-Samples) | [Progetto-SNAPS MAME 0.78](https://archive.org/details/MAME0.78-MAME2003-ROMs-CHDs-Samples) | No* | * [A playlist generator and pre-compiled playlists are available in the forums](http://libretro.com/forums/showthread.php?t=5923).
| Microsoft - MSX | No-Intro 2016-01-03 | Yes | N/A |
| Microsoft - MSX 2 | No-Intro 2016-01-03 | Yes | N/A |
| NEC - PC Engine - TurboGrafx 16 | No-Intro 2016-01-03 | Yes | N/A |
| NEC - Super Grafx |No-Intro 2016-01-03 | Yes | N/A |
| NEC - PC-FX | Unknown | Unknown | BIOS name: `pcfx.bios` MD5: unknown |
| Nintendo - Famicom Disk System |No-Intro 2016-01-03 | Yes | BIOS name: `disksys.rom` MD5: `ca30b50f880eb660a320674ed365ef7a` |
| Nintendo - Nintendo DS |No-Intro 2016-01-03 | Yes | N/A |      
| Nintendo - Game Boy |No-Intro 2016-01-03 | Yes | N/A |
| Nintendo - Game Boy Advance | No Intro 2016-01-03 | Yes | N/A |
| Nintendo - Game Boy Color | No Intro 2016-01-03 | Yes | N/A |
| Nintendo - Nintendo 64 |No-Intro 2016-01-03 | Yes | N/A |
| Nintendo - Nintendo Entertainment System | No-Intro 2016-01-03 | Yes | N/A |
| Nintendo - Super Nintendo Entertainment System | No-Intro 2016-01-03 | Yes | N/A |
| Nintendo - Virtual Boy  | No-Intro 2016-01-03 | Yes | N/A |
| Quake | Unknown | Unknown | N/A |
| Phillips - Videopac+ | No-Intro 2016-01-03? | Yes | o2rom.bin? Same as Magnavox Oddessy2? |
| Sega - 32X | No-Intro 2016-01-03 | Yes | N/A |
| Sega - Game Gear | No-Intro 2016-01-013 | Yes | N/A |
| Sega - Master System - Mark III  | No-Intro 2016-01-013 | Yes | N/A |
| Sega - Mega Drive - Genesis | No-Intro 2016-01-03 | Yes | N/A |
| Sega - MegaCD (Japan) | Unknown |  Unknown | BIOS name: `bios_CD_J.bin` MD5: unknown |
| Sega - SegaCD (US) | Unknown | Unknown | BIOS name: `bios_CD_U.bin` MD5: unknown |
| Sega - MegaCD (Europe) | Unknown |  Unknown | BIOS name: `bios_CD_E.bin` MD5: unknown |
| Sega - Saturn | Unknown | Unknown | BIOS name: `saturn_bios.bin` MD5: unknown |
| SNK - Neo Geo Pocket | No-Intro 2016-01-013 | Yes | N/A |
| SNK - Neo Geo Pocket Color | No-Intro 2016-01-013| Yes | N/A | 
| Sony - PlayStation (Japan) | Unknown | Unknown | BIOS name: `scph5500.bin` MD5: `8dd7d5296a650fac7319bce665a6a53c` |
| Sony - PlayStation (US) | Unknown | Unknown | BIOS name: `scph5501.bin` MD5: `490f666e1afb15b7362b406ed1cea246` - rename from scph5001.bin |
| Sony - PlayStation (Europe) | Unknown | Unknown | BIOS name: `scph5502.bin` MD5: `32736f17079d0b2b7024407c39bd3050` rename from scph7003.bin |
| Sony - PlayStation Portable | Unknown | Unknown | BIOS name: `ppge_atlas.zim` MD5: unknown [ppge_atlas.zim](https://github.com/lakkatv/libretro-ppsspp/blob/master/assets/ppge_atlas.zim) must be placed within the system folder inside a subfolder called PPSSPP.|

