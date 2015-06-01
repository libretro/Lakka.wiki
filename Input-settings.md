## Joypad auto configuration

When you plug a joypad into your Lakka box, RetroArch will try to match its `vid:pid` pair or its name to one of the config files stored in `/etc/retroarch-joypad-autoconfig`.

Those config files are maintained in this git repository: <https://github.com/libretro/retroarch-joypad-autoconfig/tree/master/udev>

You should then see a yellow message with the name of your joypad appear on your screen.

## For joypads not yet supported in auto configuration

If your joypad is not recognized by Lakka, you have two choice:

One is to [switch to the rgui menu](Menu-drivers#switching-menu-drivers) to configure your joypad into the input section. It's OK to get started.

The other choice is to [generate a configuration file for your joypad](Contributing-your-joypad-config), and contribute it to the repository. This last choice is the best in long term, because your joypad will then be supported for all platforms and available to all other Lakka users.

## Wireless joypads

Two different wireless joypads have been tested with Lakka.

The **XBox360 wireless joypad and it's microsoft adapter**. It works out of the box on Lakka. You will get better results with an official adapter. We do support some chinese clones, but not all. This adapter does not use bluetooth but a proprietary infrared protocol.

The **DualShock3**. You will need a bluetooth dongle, or a computer with integrated bluetooth. You can follow the instructions [here](Wireless-Dualshock). Each bluetooth dongle having its own `vid:pid`, don't expect auto configuration to work without hassle.

## Mapping

When configuring a joypad, keep in mind that RetroArch joypad abstraction is inspired by the SNES pad for the placement of buttons ABXY:

![RetroPad](http://wiki.libretro.com/images/6/68/Retropad_360pad.png)

## Input remapping

The recent version of RetroArch can remap inputs per core, or maybe even per game.