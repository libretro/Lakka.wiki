Log in Lakka using SSH or TTY.

Create a folder to store your joypad config files:

    mkdir joyconfigs

Plug only one joypad at a time. Create a config file for your joypad using this command:

    retroarch-joyconfig -a joyconfigs/randomname.cfg

You may be confused by the naming of the buttons, `B (Down)` means the down button on the right side of the pad, like the yellow B button on a SNES pad.

Then, use the `lsusb` command to get the **vid:pid** of your pad. You will get this kind of output:

    Bus 003 Device 003: ID 045e:028e Microsoft Corp. Xbox360 Controller

The vid:pid here are `045e:028e`. You need to convert them from hexadecimal to decimal using a tool like [this](http://www.binaryhexconverter.com/hex-to-decimal-converter).

Once your file is created, change the retroarch setting **joypad_autoconfig_dir** to `/storage/joyconfigs`. (You may have to stop the retroarch service to get your change not overriden).