## Joypad auto configuration

When you plug a joypad to your Lakka box, RetroArch will try to match its `vid:pid` pair or its name to one of the config files stored in `/etc/retroarch-joypad-autoconfig`.

Those config files are maintained in this git repository: <https://github.com/libretro/retroarch-joypad-autoconfig/tree/master/udev>

You should then see a yellow message with the name of your joypad appearing on the bottom part of the screen.

If your joypad is already supported, it will work out of the box.

## For joypads not yet supported by the auto configuration

If your joypad is not recognized by Lakka, you will need to bind the buttons manually.

Go to the **Input Settings** using a keyboard and bind all the keys of your joypad for the **User #1**.

Once done, you can [generate an autoconfig file for your joypad](Contributing-your-joypad-config), and contribute it to our repository. Your joypad will then be supported for all platforms after the next release, and be available to all other Lakka users.

The latest development versions of Lakka lets you generate autoconfig files directly from the Input Settings.

## Wireless joypads

These wireless joypads have been tested with Lakka:

The **XBox360 wireless joypad and it's microsoft adapter**. It works out of the box on Lakka. You will get better results with an official adapter. We do support some chinese clones, but not all. This adapter does not use bluetooth but a proprietary infrared protocol.

The **DualShock3**. You will need a bluetooth dongle, or a computer with integrated bluetooth. You can follow the instructions [here](Wireless-Dualshock). Each bluetooth dongle having its own `vid:pid`, don't expect auto configuration to work without hassle.

## Mapping

When configuring a joypad, keep in mind that RetroArch joypad abstraction is inspired by the SNES pad for the placement of the buttons ABXY:

![RetroPad](http://wiki.libretro.com/images/6/68/Retropad_360pad.png)

## Input remapping

The recent version of RetroArch can remap inputs per core, or maybe even per game.