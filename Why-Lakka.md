We know [RetroPie](https://github.com/petrockblog/RetroPie-Setup) and [PiMAME](https://github.com/ssilverm/PiMAME). They are interesting projects and you will learn a lot through them.  However, Lakka is trying to achieve a different goal.

These projects support only the RPi, while Lakka wants to support many other boards like the Cubieboards, the Hummingboards, and the Odroids. This is what OpenELEC architecture will bring us: optimized build for a variety of platform and fast cross compilation.

RetroPie uses [EmulationStation](https://github.com/Aloshi/EmulationStation) as frontend to many emulators, while Lakka decided to support RetroArch only and bring a nice menu _inside_ RetroArch. This choice has downsides because many libretro cores are slow on the RPi 1, but it brings the following features:

 * No manual joypad configuration, we use RetroArch autoconfig feature and it works for all consoles
 * Better integration with the frontend : you can pause your game to use savestates, take screenshots, or switch PlayStation CDs and then go back to your game
 * Less code, and no effort duplication

Other projects are based on general purpose distributions like Debian or Arch. Lakka is based on OpenELEC, with this, we get:

 * A 100mb read only filesystem you cannot break even with root access
 * A rock solid update system not based on packages, the whole filesystem and kernel are downloaded and replace the actual system
 * Cross compilation. Compiling the whole project including the linux kernel takes about 2h on a good computer
 * No useless extra packages, we strictly include the dependancy tree of RetroArch
 * We can version the entire distro under a single git repository, containing all our package recipies, patchsets, kernel configs, etc
 * The build system will bootstrap istself on a project basis, we compile our specific version of the cross compilers for each project
