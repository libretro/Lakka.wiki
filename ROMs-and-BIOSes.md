####In general, two types of files must be added to a Lakka installation: ROMs and BIOS images.\*
* Game ROMs must be placed in subfolders within the **roms** folder. Generally, ROMs should be zipped. Exceptions are noted below.
* Game system images (BIOS images) must be placed in the **system** folder.

\*Some of the consoles and arcade systems that can be emulated by Lakka have built-in support and do not require a system image.

# ROM scanning and playlist generation

The latest versions of Lakka feature a ROM scanning system to produce the playlists Lakka horizontal menu. Each ROM that is in a folder being scanned by the playlist generator is checked against a database of checksums of ROMs that are known to be good copies. [Read more about the playlist file format](http://www.lakka.tv/doc/Playlists/).

Console ROMs from the **No-intro 2016-01-03 Fixed ROMset** are best supported by the Lakka playlist generator. [No-Intro](http://www.no-intro.org/) When a No-Intro ROM set is available for a particular console that Lakka emulates, the No-Intro set is the one recommended for use.

Automatic playlist generation is not yet available for the following emulators:
* PCE-CD
* Sega CD
* MAME

## Disc Images
Lakka's emulators prefer the format **BIN+CUE** for CD images. CD images should not be zipped.

# Arcade Cores and ROM Sets
Lakka supports several MAME and Final Burn Alpha libretro arcade emulation cores. The RetroPie wiki includes [a more in-depth article on how to compile the correct ROM sets to match these cores](https://github.com/RetroPie/RetroPie-Setup/wiki/Managing-ROMs) and how to use the ClrMamePro tool to check your ROM set integrity against a .dat file.

Arcade ROMs need to stay zipped.

###Final Burn Alpha
The **FBA v0.2.97.38 (Final Burn Alpha)** core and ROM set are supported by Lakka's playlist generator. [A corresponding DAT file](https://drive.google.com/file/d/0B2TMeZ6iEFvHamozOVVZQkpUVHM/view?usp=sharing) is available from the RetroPie github wiki.

###MAME
MAME cores and ROM sets are not yet supported by the playlist generator, requiring the user to generate one manually or by using a third-party tool.

Lakka supports the following MAME profiles and their corresponding libretro cores:

|Core Name (MAME Profile) |Core Filename |MAME ROM Set |.DAT File |
| :-: | :-: | :-: | :-: |
|MAME 2000 |mame2000-libretro.so |[MAME 0.37b5](https://archive.org/details/MAME0.37b5-MAME2000-ROMSet) |[.DAT](https://drive.google.com/file/d/0B2TMeZ6iEFvHQnJqS19JRUhzSmM/view?usp=sharing) |
|MAME 2000 |mame2003-libretro.so |[MAME 0.78](https://archive.org/details/MAME0.78-MAME2003-ROMs-CHDs-Samples) |[.DAT](https://drive.google.com/file/d/0B2TMeZ6iEFvHTkc2TXZOOFhCRzQ/view?usp=sharing) |
|MAME 2010|mame2010-libretro.so|MAME 0.139|[.DAT](https://drive.google.com/file/d/0B2TMeZ6iEFvHUFdCc04zZ3o4dnM/view?usp=sharing)|
|MAME 2014|mame2014-libretro.so|MAME 0.159|[.DAT](https://drive.google.com/file/d/0B2TMeZ6iEFvHa2E5Rzl4ZEdMdjQ/view?usp=sharing)|[List](https://docs.google.com/spreadsheets/d/1AEQ94buG0rvbW0xdnYKeuEhHeCbuZlRfRJQCb1Dt8fw/edit?usp=sharing)|

# BIOS images
Some libretro cores require a system or "BIOS" image to work. BIOSes must be placed in the **system** folder on your Lakka Box. To learnhow to access the Lakka filesystem, check [this link](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/).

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
| Sony          | PlayStation Portable (PPSSPP) | [system/PPSSPP/ppge_altas.zim](https://github.com/lakkatv/libretro-ppsspp/blob/master/assets/ppge_atlas.zim) | The file [ppge_atlas.zim](https://github.com/lakkatv/libretro-ppsspp/blob/master/assets/ppge_atlas.zim) must be placed within the system folder inside a subfolder called PPSSPP. It can be found [within the libretro ppsspp assets](https://github.com/lakkatv/libretro-ppsspp/tree/master/assets). |
| Sega          | MegaCD                 | bios_CD_J.bin        | Japanese BIOS                      |
| Sega          | SegaCD                 | bios_CD_U.bin        | US BIOS                            |
| Sega          | MegaCD                 | bios_CD_E.bin        | European BIOS                      |
| Sega          | Saturn                 | saturn_bios.bin      |                                    |
| SNK           | NeoGeo                 | neogeo.zip           | Place it next to your NeoGeo ROMs  |

An exhaustive and up-to-date list of BIOSes can be found here: <https://github.com/libretro/libretro-super/tree/master/dist/info>. These files contains the name of BIOSes needed for each libretro core. It also contains the checksum, if you want to check that your BIOS is the right one. This is particulary needed for PSX BIOSes, since there are a lot of versions that will not work.
