You can configure Lakka using the graphical interface. Please note that some settings (such as menu driver switching) needs a restart of Retroarch. To restart RetroArch, you can just use the *Quit RetroArch* entry in the menu. There is a service in Lakka that will restart RetroArch automatically.

Or you can also edit the configuration file by hand, while connected using SSH. To edit the configuration file, you need to stop the service first:

    systemctl stop retroarch

Then edit the config file:

    nano .config/retroarch/retroarch.cfg

Then start retroarch using the service:

    systemctl start retroarch

Or launch it manually (usefull to get a log):

    retroarch

Finally, you can also configure Lakka by mounting your SD card or USB key on your PC, and editing the configuration file with a text editor.

## Menu driver

RetroArch has more than one graphical interface. These are refered as *menu drivers*. You can switch to alternate menu drivers. The historical one is called *rgui* and is the most full featured when it comes to edit the configuration options.

## Input settings

When you plug a joypad into your Lakka box, RetroArch will try to match its product_id/vendor_id pair to one of the config files stored in `/etc/retroarch-joypad-autoconfig`.

Those config files are maintained in this git repository: <https://github.com/libretro/retroarch-joypad-autoconfig/tree/master/udev>

When you plug your joypad, you will see a yellow message on your TV if it is supported.

If your joypad is not recognized by Lakka, you have two choice. One is to use the *rgui* interface to configure your joypad into the input section. The other choice is to [generate a configuration file for your joypad](Contributing-your-joypad-config), and contribute it to the repository. This last choice is the best in long term, because your joypad will then be supported for all platforms and available to all other Lakka users.

## Video settings

### Resolution

TODO

### Vsync

Vertical synchronization means that RetroArch will try to sync with your TV/monitor refresh rate. This option is usefull to reduce/suppress tearing. It is enabled by default on all Lakka images.

However, some TVs send a wrong refresh rate to Lakka, and this can result in slow video. In these special case, you will want to set *video_vsync* to false.

### Threaded video driver

Using threaded video can result in a big performance improvement on systems with more than one processor core. For this reason, it is enabled by default on all Lakka images.

## Wifi

See the connmanctl tutorial here <https://wiki.archlinux.org/index.php/Connman>

## Timezone

Using command line:

    nano .config/autostart.sh

and 

    #!/bin/sh
    export TZ="Europe/Helsinki"

## Netplay

TODO
