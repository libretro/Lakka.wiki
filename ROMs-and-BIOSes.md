###In general, two types of files must be added to a Lakka installation: ROMs and BIOS images.\* 

####Please note:
* ROMs must be placed in the **roms** folder.
* BIOS images must be placed in the **system** folder.

\*Some of the consoles and arcade systems that can be emulated by Lakka have built-in support and do not require a BIOS image. You can keep generally keep ROMs zipped. 

# ROM scanning

The latest versions of Lakka feature a ROM scanning system to produce the playlists Lakka horizontal menu. Each ROM is be checked against a local database. [Read more about the playlist file format](http://www.lakka.tv/doc/Playlists/).

Console ROMs from the **No-intro 2016-01-03 Fixed ROMset** are best supported by the Lakka playlist generator. [No-Intro](http://www.no-intro.org/) ROMs are well-tested dumps and are recommended for use with Lakka over other console ROM sets when available for a console.

The following emulators doesn't support scanning yet:
* PCE-CD
* Sega CD
* MAME

## Disc Images
Lakka's emulators prefer the format **BIN+CUE** for the CD Images. CD images shouldn't be zipped.

# Arcade Cores and ROM Sets
We recommend the **FBA v0.2.97.38 (Final Burn Alpha)** core and ROM set, as it is currently the only arcade ROM set supported by Lakka's playlist generator. MAME cores and ROM sets are not yet supported by the playlist generator, requiring the user to generate one manually or by using a third-party tool. Arcade ROMs need to stay zipped.

As with libretro/Retroarch, Lakka currently supports the following MAME cores in addition to the latest stable MAME release from the git repository:

| MAME Profile | MAME ROM Set     |
|------------- |:-----------------|
|MAME 2000     | [MAME 0.37b5](https://archive.org/details/MAME0.37b5-MAME2000-ROMSet)      |
|MAME 2003     | MAME 0.78        |
|MAME 2010     | MAME 0.139       |
|MAME 2014     | MAME 0.159       |

The RetroPie wiki includes [a more in-depth article on these standardized MAME profiles](https://github.com/RetroPie/RetroPie-Setup/wiki/Managing-ROMs) and how to use the ClrMamePro tool to check ROM set integrity against the corresponding MAME .dat file.

# BIOS images
Some libretro cores require a BIOS to work. You need to find those BIOSes by yourself as it is illegal to provide them. Those BIOSes must be placed in the **system** folder on your Lakka Box. To know how to access the Lakka filesystem, check [this link](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/).

## BIOS requirements table

Note: If a system is not listed here, it means that it does not require a BIOS image file. Remember, since Linux is a case sensitive system, please name BIOS files exactly according to this table.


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
