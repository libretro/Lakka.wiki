The bootloader is the software that will boot the Linux kernel, the core component of Lakka.
Lakka uses the following bootloaders:

  * **syslinux** - on the generic build
  * **bcm2835-bootloader** - on RPi 1 and RPi 2
  * **u-boot** - on other ARM boards

The booloader configuration file is generally present on the first partition of Lakka. It contains some usefull settings that will be passed to the kernel. The name of this file differs depending on the platform:

  * **On RPi1 and RPi2** - it's named cmdline.txt
  * **On a20** - it's named uEnv.cb2 for the Cubieboard2, and uEnv.ct for the Cubietruck
  * **On Bananapi** - it's nammed uEnv.txt
  * **On imx6** - it's nammed uEnv.txt
  * **On Odroid-C1** - it's nammed uEnv.txt
  * **On the Generic PC** - you'd better hit tab at boot

The name of the argument passed from the bootloader to the Linux kernel is called the **cmdline**.

## Editing the cmdline

### On Raspberry Pi 1 & 2

Edit cmdline.txt in the first partition of your SD card. This first partition is FAT32, so you can just plug the SD card in your PC to find that file.

The cmdline on RPi looks like this:

    boot=/dev/mmcblk0p1 disk=/dev/mmcblk0p2 quiet ssh vt.global_cursor_default=0 loglevel=2

### On Generic PC

Start your Lakka Box with an USB keyboard. Hit tab while on the boot screen, this will let you edit the cmdline.

### On imx6

Edit uEnv.txt in the first partition of your SD card. This first partition is FAT32, so you can just plug the SD card in your PC to find that file. Once done, start your Lakka box with an USB keyboard.

The content of uEnv.txt looks like this:

    zImage=/KERNEL
    bootfile=/KERNEL
    mmcargs=setenv bootargs 'boot=/dev/mmcblk0p1 disk=/dev/mmcblk0p2 quiet video=mxcfb0:dev=hdmi,1920x1080M@60,if=RGB24,bpp=32 dmfc=3 consoleblank=0 loglevel=2 vt.global_cursor_default=0 ssh'