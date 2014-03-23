### How to upgrade Lakka without flashing the whole SD card (if possible) ?

It is possible, see this: https://github.com/Niouby/Lakka/wiki/Upgrading-Lakka

### What are all the menu items for ?

There is a documentation for RGUI here: https://github.com/libretro/RetroArch/wiki/RGUI

### How to use the jack audio output on RPi ?

Jack audio output should work out of the box as long as you use an HDMI2DVI converter. If you're using a real HDMI wire and TV, you can plug your headphones on the TV. However, there may be a way to use configure the RPi to force Jack audio output in the config.txt file of the System partition.

### How to configure Wifi or more generally how to configure the network ?

For now OpenELEC uses Connman + a GUI tool from XBMC to generate network profiles with very complicated names containing encrypted variables. I don't know yet how to configure Wifi, or even if they provide a cli tool to ease the use of such profiles, or if we'll have to replace connman with let say netctl.

### Is it possible to access the OS with SSH ?

Yes, I use arp-scan or other tools to get the IP, ssh is enabled by default (but you can disable it by touching a file somewhere). Credentials are root:root.