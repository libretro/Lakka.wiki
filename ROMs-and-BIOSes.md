# ROM scanning
###Please note: Roms have to be placed in the **roms** folder.
The latest versions of Lakka feature a ROM scanning system to produce the playlists in the horizontal menu of Lakka. Each ROM will be checked against our local database. For consoles, this database is provided by the [No-Intro](http://www.no-intro.org/) and can be browsed [here](http://datomatic.no-intro.org/).

We recommand you to use ROMs from the **No-intro 2016-01-03 Fixed ROMset** to make sure that all your ROMs match an entry in our database. All the dumps listed by No-Intro are good tested dumps and are recommended for use with Lakka over other console ROM sets when available. You can keep your ROMs zipped.

The following emulators doesn't support scanning yet:
 
 * PCE-CD
 * Sega CD
 * MAME

# Disc Images
Our emulators prefer the format **BIN+CUE** for the CD Images. CD images shouldn't be zipped.

# Arcade Cores and ROM Sets
We recommend the **FBA v0.2.97.38 (Final Burn Alpha)** core and ROM set, as it is currently the only arcade ROM set supported by Lakka's playlist generator. MAME cores and ROM sets are not yet supported by the playlist generator, requiring the user to generate one manually or by using a third-party tool. Arcade ROMs need to stay zipped.

As with libretro/Retroarch, Lakka currently supports the following MAME cores in addition to the latest stable MAME release from the git repository:
mame2000  		MAME 0.37b5
mame2003 		MAME 0.78
mame2010 		MAME 0.139
mame2014		MAME 0.159

The RetroPie wiki includes [a more in-depth article on these standardized MAME profiles](https://github.com/RetroPie/RetroPie-Setup/wiki/Managing-ROMs) and how to use the ClrMamePro tool to check ROM set integrity against the corresponding MAME .dat file.

# Bios images
Some libretro cores require a BIOS to work. You need to find those BIOSes by yourself as it is illegal to provide them. Those BIOSes must be placed in the **system** folder on your Lakka Box. To know how to access the Lakka filesystem, check [this link](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/).

**BIOS table**

This table lists all the required BIOSes. If a system is not listed here, it means that it requires no BIOS.

Remember, since Linux is a case sensitive system, you have to rename the BIOS files according to this table, so Lakka will be able to find the BIOS.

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
