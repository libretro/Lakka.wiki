## ROM storage and organization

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


## ROM scanning and playlist generation

The most successful approach for adding ROMs to Lakka is to use ROM sets that have been validated by software like ClrMamePro or ROMVault. These programs check your ROMs against the same database of ROMs that are used by the playlist generator. Information about which databases to use to validate ROMs can be found in the table below.

Lakka incorporates a ROM scanning system to produce the playlists in Lakka's horizontal menu. Each ROM stored in a folder being scanned by the playlist generator is checked against a database of ROMs that are known to be good copies. If you would like to generate playlists without the aid of the generator, or generate playlists for systems that do not have generator support yet, [the playlist file format has been documented](Playlists).

Please note: ClrMamePro and ROMVault are powerful, but also complex and not friendly to new users. The RetroPie documentation has [a helpful guide for those getting started with ClrMamePro](https://github.com/RetroPie/RetroPie-Setup/wiki/Managing-ROMs) that is focused on MAME ROMs but is applicable to other kinds of ROMs as well. The Lakka forums are also a good place to learn more about how to identify and prepare ROMs for Lakka.
