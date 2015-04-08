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
