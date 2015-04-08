When you plug a joypad into your Lakka box, RetroArch will try to match its product_id/vendor_id pair to one of the config files stored in `/etc/retroarch-joypad-autoconfig`.

Those config files are maintained in this git repository: <https://github.com/libretro/retroarch-joypad-autoconfig/tree/master/udev>

When you plug your joypad, you will see a yellow message on your TV if it is supported.

If your joypad is not recognized by Lakka, you have two choice. One is to use the *rgui* interface to configure your joypad into the input section. The other choice is to [generate a configuration file for your joypad](Contributing-your-joypad-config), and contribute it to the repository. This last choice is the best in long term, because your joypad will then be supported for all platforms and available to all other Lakka users.
