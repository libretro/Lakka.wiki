Lakka is a linux distribution aimed to transform a small computer into a retro emulation console.
It is based on [OpenELEC](http://openelec.tv/) and [RetroArch](http://www.libretro.com/).
The project is in its early stages, but can already be used on a Raspberry Pi to play most old roms of the 8bit 16bit era.

## Project Goals

### Short term goals

* Support Raspberry Pi
* Fast boot
* Nice bootsplash, no flickering
* [Joypad autoconfiguration](https://github.com/libretro/RetroArch/wiki/RGUI#joypad-autoconfiguration) working for most common joypads - [joypad configs repo](https://github.com/lakkatv/retroarch-joypad-autoconfig)
* Support some libretro cores
* Use [OpenELEC build system](http://wiki.openelec.tv/index.php?title=Building_and_Installing_OpenELEC_for_Raspberry_Pi#Cross_Compiling_and_Build_Systems)

### Mid term goals

* Nice and responsive PS3 like menu - [prototype code](https://github.com/lakkatv/lakka-menu) - [prototype video](http://www.youtube.com/watch?v=vtTnCXayrzs) - [integration effort](https://github.com/lakkatv/RetroArch)
* Support more ARM and Intel devices - [Cubox-i](http://cubox-i.com) - [Cubietruck](http://www.cubietruck.com/) - [Radxa](http://radxa.com/)
* Use [OpenELEC update system](http://wiki.openelec.tv/index.php/Updating_OpenELEC)
* Support more libretro cores

### Long term goals

* Support personnal ROM repos
* Add profiles functionnality to the menu
* Savestates in the cloud
* twitch.tv integration
* Friendlist + Netplay

## Why another retro emulation distribution?

We know [RetroPie](https://github.com/petrockblog/RetroPie-Setup) and [PiMAME](https://github.com/ssilverm/PiMAME). They are interesting projects and you will learn a lot through them. However, Lakka is trying to achieve a different goal.

These projects support only the RPi, while Lakka wants to support many other boards like the CubieTruck or the Radxa. This is what OpenELEC architecture will bring us: optimized build for a variety of platform and fast cross compilation.

RetroPie uses [EmulationStation](https://github.com/Aloshi/EmulationStation) as frontend to many emulators, while Lakka decided to support RetroArch only and bring a nice menu _inside_ RetroArch. This choice has downsides because many libretro cores are slow on the Pi, but it brings the following features:

* No joypad configuration, we use RetroArch autoconfig feature and it works for all consoles
* You can pause your game and use savestates, take screenshots, swtich psx CD
* Less code

Other projects are based on general purpose distributions like Debian or Arch. Lakka is based on OpenELEC, with this, we get:

* A 85mb read only filesystem you cannot break even with root access
* A rock solid update system not based on packages, the whole filesystem and kernel are downloaded and replace the actual system
* Fast compilation. Compiling the whole project including the linux kernel takes about 2h on a good computer
* Cross compilation. Compile on Intel and get ARM binaries.
* No useless extra packages

## Getting started

* [Downloading and installing a prebuilt image](http://www.lakka.tv/get)
* [Compiling Lakka](wiki/Compiling Lakka)
* [Upgrading Lakka](wiki/Upgrading Lakka)
* [Using Lakka](wiki/Using Lakka)

## Contributing

You can contribute to Lakka but as the project is still very young, please get in touch with us before so efforts don't get wasted. We hang on the IRC chans #retroarch and #lakkatv on Freenode.

* [Fix an issue](https://github.com/lakkatv/Lakka/issues)
* [Contributing your joypad config]
* [Contributing to the menu]
* [Setting up a development environment]
* [Porting a libretro core to Lakka](wiki/Porting a libretro core to Lakka)
* [Updating a package]
* [Keeping Lakka up to date with upstream OpenELEC master]
* [Porting Lakka to another device]

## Support

* [FAQ](wiki/FAQ)
* [IRC](irc://irc.freenode.org/#lakkatv)
* [Contact form](http://www.lakka.tv/contact)

## Credits

Lakka is just a small distribution built by a bunch of friend. All the real work is done by the RetroArch and the OpenELEC teams. Without their efforts Lakka would not be possible.
