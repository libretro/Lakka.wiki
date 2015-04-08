The bootloader is the software that will boot the Linux kernel, the core component of Lakka.
Lakka uses the following bootloaders:

  * **syslinux** - on the generic build
  * **bcm2835-bootloader** - on RPi 1 and RPi 2
  * **u-boot** - on other ARM boards

The booloader configuration file is generally present on the first partition of Lakka. It contains some usefull settings that will be passed to the kernel.