Lakka takes its inspiration from projects like [RetroPie](https://github.com/petrockblog/RetroPie-Setup) and [PiMAME](https://github.com/ssilverm/PiMAME) that demonstrated the potential of tiny PC and embedded hardware platforms for vintage game emulation. While those projects only support RPi hardware, Lakka aims to support as many types of hardware as possible.

Lakka's OpenELEC architecture and fast cross-compilation makes it possible to create optimized builds for a variety of platforms. Notable examples are the Cubieboards, the Hummingboards, and the Odroids. Lakka also provides builds for standard 32-bit and 64-bit PC systems.

#### Integration with RetroArch
RetroPie uses [EmulationStation](https://github.com/Aloshi/EmulationStation) as frontend, while Lakka integrates directly with RetroArch. This choice does slow down Lakka core performance on the lowest-powered boards, but also offers the following advantages:

 * No manual joypad configuration, we use RetroArch autoconfig feature and it works for all consoles
 * Better integration with the frontend: you can pause your game to use savestates, take screenshots, or switch PlayStation CDs and then go back to your game
 * Less code, and no effort on duplication

#### Built on OpenELEC
Lakka is based on OpenELEC, which provides additional advantages:

 * A 100mb read-only filesystem you cannot break even with root access
 * A rock solid update system not based on packages, the whole filesystem and kernel are downloaded and replace the actual system
 * Cross-compilation. Compiling the whole project including the Linux kernel takes about 2 hours on a good computer
 * No useless extra packages, we strictly include the dependancy tree of RetroArch
 * We can version the entire distro under a single git repository, containing all our package recipes, patchsets, kernel configs, etc
 * The build system will bootstrap itself on a project basis, we compile our specific version of the cross compilers for each project
