**Warning** - This page is partly obsolete. Since the release of 11/2015, you can generate autoconfig profiles using the graphical interface instead of the CLI.

## Generate the joypad config file

Log in Lakka using SSH or TTY as explained [here](Accessing-Lakka-command-line-interface).

Create a folder to store your joypad config files:

    mkdir -p joypads

Plug only one joypad at a time. Create a config file for your joypad using this command:

    retroarch-joyconfig -a joypads/randomname.cfg

You may be confused by the naming of the buttons, `B (Down)` means the down button on the right side of the pad, like the yellow B button on a SNES pad.

## Add the vid:pid

Then, use the `lsusb` command to get the **vid:pid** of your pad. You will get this kind of output:

    Bus 003 Device 003: ID 045e:028e Microsoft Corp. Xbox360 Controller

The vid:pid here are `045e:028e`. You need to convert them from hexadecimal to decimal using a tool like [this](http://www.binaryhexconverter.com/hex-to-decimal-converter).

Open your config file:

    nano joypads/randomname.cfg

And add your vid and pid converted to decimal:

    input_vendor_id = 1118
    input_product_id = 654

## Check your config file

Once your file is OK, change the retroarch setting **joypad_autoconfig_dir** to `/storage/joypads`. (You may have to stop the retroarch service to get your change not overriden).

Start RetroArch again, and you should see a yellow message with the name of your joypad. It means it is detected properly. If you can move around the menu and play games, then your config file is correct and you may contribute with it to Lakka.

## Send us the file

There are many ways to send us that file.

 * By mail at <http://www.lakka.tv/contact>
 * Using our [github issue tracker](https://github.com/libretro/Lakka/issues)
 * Pull Request on <https://github.com/libretro/retroarch-joypad-autoconfig>, the file goes in the udev folder.

We prefer pull requests, but if you don't know what it is, just use the issue tracker. And if you don't want to register on github just for that, use the mail.

## Useful tools
 * HTML5 Gamepad Tester <http://html5gamepad.com>