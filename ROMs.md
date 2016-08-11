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

You are free to organize your ROMs as you prefer.

Lakka supports loading ROMs from an external USB drive.

It also supports [loading ROMs from remote storage](Serving-ROMs-from-a-NAS) using network filesystems like NFS.

## ROM scanning and playlist generation

Lakka uses a ROM scanning system to generate the playlists in its horizontal menu. It is a convenient way to sort your ROMs on a per-system basis.

Each ROM stored in a folder being scanned by RetroArch is checked against a [database](https://github.com/libretro/libretro-database/tree/master/dat).

This database is based on [No-Intro](http://www.no-intro.org/) and will recognize only the good dumps. See it as a sort of ROM validator.

If you would like to generate playlists manually, or generate playlists for systems that do not have scanning support yet, [the playlist file format has been documented](Playlists).
