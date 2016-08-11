## ROM storage and organization

Game ROMs must be placed within the `roms` folder. It is recommanded to keep ROMs zipped, except for CD images.

Many users sort their ROMs into subfolders named after the system which the ROMs belong to. This results in hierarchy such as:

    roms/
         Atari - 2600/
              Game 1.zip
         Sega - 32X/
              Game 1.zip
              Game 2.zip
         etc.
         etc.


## ROM scanning and playlist generation

Lakka incorporates a ROM scanning system to produce the playlists in Lakka's horizontal menu.

Each ROM stored in a folder being scanned by RetroArch is checked against a database.

If you would like to generate playlists manually, or generate playlists for systems that do not have scanning support yet, [the playlist file format has been documented](Playlists).
