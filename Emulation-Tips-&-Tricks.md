So, we finally installed Lakka and is up and running... but wait... ¿how the emulators works?

The emulators included on Lakka requires two things, one is the BIOS from the system what we want emulate. The other one is the ROM which contain the program or game itself.

To know how to access the Lakka filesystem via Windows or via Linux, check this link: [http://www.lakka.tv/doc/Accessing-Lakka-filesystem/](http://www.lakka.tv/doc/Accessing-Lakka-filesystem/)

After you successfully access to the Lakka filesystem (Samba) you can see the next directory content:

    ROMs - to store content like ROMs, films, music
    Savefiles - RetroArch will save here the state of the games
    Savestates - RetroArch will save here the quicksave states
    Screenshots - RetroArch will save here the screenshots
    Shaders - Unused yet, to store shaders
    System - to store BIOSes
    Update - put your update files here, to update the system

For now lets focus only on ROMs and System. As you can see in the brief description, ROMs is where you have to copy all your roms files, example: .nes, .gba, .z64, .zip (mame), etc. SYSTEM is where you have to copy the bios files of the emulator, example: For the PSX emulator, the filename of the bios can be scph5500.bin. For the NES emulator the filename is disksys.rom.

You have to find and search each ROM and BIOS on internet. Lakka does not include any BIOS or Commercial ROMs.

Next you can find a table order by SYSTEM to know what bios file is needed by Lakka to run the roms that you want to emulate. Maybe you will find the bios but with different name, you just have to rename it to the name that appear on the next table and finally copy it to the System directory of Lakka.

# BIOS TABLE

| System        | Model                  | Bios needed by Lakka | Additional info                    |
| ------------- |:-----------------------|:--------------------:|------------------------------------|
| 3DO           | 3DO (4DO)              | panafz10.bin         |                                    |
| Atari         | Atari ST/STE/TT/Falcon | tos.img              |                                    |
| Atari         | Atari 7800 (ProSystem) | ProSystem.dat        | Atari 7800 Database                |
| Atari         | Atari 7800 (ProSystem) | 7800 BIOS (U).rom    | Atari 7800 BIOS                    |
| Atari         | Lynx (Handy)           | lynxboot.img         | (Lynx Boot Image)                  |
| Atari         | ST/STE/TT/Falcon       | tos.img              | (TOS image file)                   |
| MSX           | MSX (fMSX)             | MSX.ROM              | (MSX BIOS)                         |
| MSX           | MSX (fMSX)             | MSX2.ROM             | (MSX2 BIOS)                        |
| MSX           | MSX (fMSX)             | MSX2EXT.ROM          | (MSX2 ExtROM)                      |
| MSX           | MSX (fMSX)             | MSX2P.ROM            | (MSX2+ BIOS)                       |
| MSX           | MSX (fMSX)             | MSX2PEXT.ROM         | (MSX2+ ExtROM)                     |
| Magnavox      | Odyssey2               | o2rom.bin            | (Odyssey 2 BIOS)                   |
| NEC           | PC-FX                  | pcfx.bios            |                                    |
| NEC           | PC Engine/PCE-CD       | syscard3.pce         | (PCE-CD BIOS)                      |
| Nintendo      | SNES / Super Famicom   | dsp1.data.rom        | (DSP1 DATA)                        |
| Nintendo      | SNES / Super Famicom   | dsp1.program.rom     | (DSP1 PROGRAM)                     |
| Nintendo      | SNES / Super Famicom   | dsp1b.data.rom       | (DSP1B DATA)                       |
| Nintendo      | SNES / Super Famicom   | dsp1b.program.rom    | (DSP1B PROGRAM)                    |
| Nintendo      | SNES / Super Famicom   | dsp2.data.rom        | (DSP2 DATA)                        |
| Nintendo      | SNES / Super Famicom   | dsp2.data.rom        | (DSP2 DATA)                        |
| Nintendo      | SNES / Super Famicom   | dsp2.program.rom     | (DSP2 PROGRAM)                     |
| Nintendo      | SNES / Super Famicom   | dsp3.data.rom        | (DSP3 DATA)                        |
| Nintendo      | SNES / Super Famicom   | dsp3.program.rom     | (DSP3 PROGRAM)                     |
| Nintendo      | SNES / Super Famicom   | dsp4.data.rom        | (DSP4 DATA)                        |
| Nintendo      | SNES / Super Famicom   | dsp4.program.rom     | (DSP4 PROGRAM)                     |
| Nintendo      | SNES / Super Famicom   | cx4.data.rom         | (Cx4 DATA)                         |
| Nintendo      | SNES / Super Famicom   | st010.data.rom       | (ST-0010 DATA)                     |
| Nintendo      | SNES / Super Famicom   | st010.program.rom    | (ST-0010 PROGRAM)                  |
| Nintendo      | SNES / Super Famicom   | st011.data.rom       | (ST-0011 DATA)                     |
| Nintendo      | SNES / Super Famicom   | st011.program.rom    | (ST-0011 PROGRAM)                  |
| Nintendo      | SNES / Super Famicom   | st018.data.rom       | (ST-0018 DATA)                     |
| Nintendo      | SNES / Super Famicom   | st018.program.rom    | (ST-0018 PROGRAM)                  |
| Nintendo      | SNES / Super Famicom   | sgb.boot.rom         | (SGB BOOT)                         |
| Nintendo      | NES / Famicom (FCEUmm) | disksys.rom          | (Famicom Disk System BIOS)         |
| Nintendo      | Game Boy Advance       | gba_bios.bin         | (GBA BIOS)                         |
| PSX           | PS (Beetle PSX)        | scph5500.bin         | (PS1 JP BIOS)                      |
| PSX           | PS (Beetle PSX)        | scph5501.bin         | (PS1 US BIOS)                      |
| PSX           | PS (Beetle PSX)        | scph5502.bin         | (PS1 EU BIOS)                      |
| Sega          | MS/GG/MD/CD +GX        | bios_CD_E.bin        | (MegaCD EU BIOS)                   |
| Sega          | MS/GG/MD/CD +GX        | bios_CD_U.bin        | (SegaCD US BIOS)                   |
| Sega          | MS/GG/MD/CD +GX        | bios_CD_J.bin        | (MegaCD JP BIOS)                   |
| Sega          | MS/GG/MD/CD +GX        | bios_E.sms           | (MasterSystem EU BIOS)             |
| Sega          | MS/GG/MD/CD +GX        | bios_U.sms           | (MasterSystem US BIOS)             |
| Sega          | MS/GG/MD/CD +GX        | bios_J.sms           | (MasterSystem JP BIOS)             |
| Sega          | MS/GG/MD/CD +GX        | bios.gg              | (GameGear BIOS)                    |
| Sega          | MS/GG/MD/CD +GX        | sk.bin               | (Sonic & Knuckles (2 MiB) ROM)     |
| Sega          | MS/GG/MD/CD +GX        | sk2chip.bin          | (Sonic & ... UPMEM (256 KiB) ROM)  |
| Sega          | MS/GG/MD/CD +GX        | areplay.bin          | (Action Replay (Pro) ROM)          |
| Sega          | MS/GG/MD/CD +GX        | ggenie.bin           | (Game Genie ROM)                   |
| Sega          | Sega Saturn            | saturn_bios.bin      | (Saturn BIOS)                      |
|SNK            | NeoGeo                 | neogeo.zip           | (NeoGeo BIOS) MUST BE PLACED IN ROMS FOLDER|

Remember, this is a Case-Sensitive system (linux), you have to rename the bios files according to this table, so Lakka will be able to find the bios.

In order to organize your roms, on the next table you will find, order by SYSTEM name the file extension used for the emulators: 

# ROM EXTENSION TABLE

| System        | Model                  | Filename Extension                             | Additional info |
| ------------- |:-----------------------|:----------------------------------------------:|-----------------|
| 3DO           | 3DO (4DO)              | .iso .cue                                      |                 |
| Atari         | Atari ST/STE/TT/Falcon | .st .msa .zip                                  |                 |
| Atari         | Atari 7800 (ProSystem) | .a78 .bin                                      |                 |
| Atari         | Lynx (Handy)           | .lnx                                           |                 |
| MSX           | MSX (fMSX)             | .rom .mx1 .mx2                                 |                 |
| Magnavox      | Odyssey2               | .bin                                           |                 |
| NEC           | PC-FX                  | .cue .ccd .toc                                 |                 |
| NEC           | PC Engine/PCE-CD       | .pce .cue .ccd                                 |                 |
| Nintendo      | SNES / Super Famicom   | .sfc .smc .bml                                 |                 |
| Nintendo      | NES / Famicom (FCEUmm) | .fds .nes .unif                                |                 |
| Nintendo      | Game Boy Advance       | .gba .agb .bin                                 |                 |
| PSX           | PS (Beetle PSX)        | .bin .cue .toc .m3u .ccd .exe .mdf .cbn .pbp   |                 |
| Sega          | MS/GG/MD/CD +GX        | .mdx .md .smd .gen .bin .cue .iso .sms .gg .sg |                 |
| Sega          | Sega Saturn            | .bin .cue .iso                                 |                 |