So, we finally installed Lakka and is up and running... but wait... ¿how the emulators works?

The emulators included on Lakka requires two things, one is the BIOS from the system what we want emulate. The other one is the ROM which contain the program or game itself.

To know how to access the Lakka filesystem via Windows or via Linux, check this link: [http://www.lakka.tv/doc/Accessing-Lakka-filesystem/](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/)

After you succefully access to the Samba filesystem you can see the next folder distribution:

    ROMs - to store content like ROMs, films, music
    Savefiles - RetroArch will save here the state of the games
    Savestates - RetroArch will save here the quicksave states
    Screenshots - RetroArch will save here the screenshots
    Shaders - Unused yet, to store shaders
    System - to store BIOSes
    Update - put your update files here, to update the system

For now let focus only on ROMs and System. As you can see in the brief description, ROMs is where you have to copy all your roms files, example: .nes, .gba, .z64, .zip (mame), etc. SYSTEM is where you have to copy the bios files of the emulator, example: For the PSX emulator, the file name of the bios can be scph5500.bin. For the NES emulator the file name is disksys.rom.

You have to find and search each ROM and BIOS on internet. Lakka does not include any BIOS or Commercial ROMS.

Next you can find a table order by SYSTEM to know what bios file is needed by Lakka to run the roms that you want to emulate. Maybe you will find the bios but with different name, you just have to rename it to the name that appear on the next table and finally copy it to the System directory of Lakka.

| System        | Model                  | Bios needed by Lakka | Additional info                    |
| ------------- |:-----------------------|:--------------------:|------------------------------------|
| Atari         | Atari ST/STE/TT/Falcon | tos.img              |                                    |
| Atari         | Atari 7800 (ProSystem) | ProSystem.dat        | Atari 7800 Database                |
| Atari         | Atari 7800 (ProSystem) | 7800 BIOS (U).rom    | Atari 7800 BIOS                    |
| NEC           | PC-FX                  | pcfx.bios            |                                    |
| MSX           | MSX (fMSX)             | MSX.ROM              |                                    |
