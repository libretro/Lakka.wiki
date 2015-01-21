Accessing Lakka command line interface is usefull if you want to debug the system, or if you need to edit the configuration file manually. It is for advanced users only. For begginners, using the graphical interface should be enough.

## SSH

The easiest way to configure Lakka is to connect it via SSH. SSH is a service running on your Lakka box, it lets you run commands on your box, such as editing configuration files.

To access your Lakka box through SSH, you need to connect your box to your router by an ethernet cable. Lakka will get an IP address via DHCP, so you need DHCP enabled on your network (it should already be the case if you don't know what DHCP is).

You will need an SSH client to connect to your box. You will also need to [know the IP address of your Lakka box](Finding-the-IP-of-your-Lakka-box).

### On Linux or Mac OS X

If you're using Linux or Mac OS X, there is already an SSH client on your system. Just open a terminal, and type this command:

    ssh root@ip-of-your-box

SSH will then ask for your password, the default password is *root*.

### On Windows

On Windows, you will need an SSH client like [Putty](http://www.putty.org/)

Use putty to connect your Lakka box, enter the IP of your box in the hostname field, set SSH connection type. The username is *root* and the password is *root* too.

## Direct access

Accessing Lakka command line interface by direct access is only possible in very recent nightly builds (starting from 2014-12-22). You will need to edit the cmdline passed to the kernel by the bootloader, in order to enable tty service and disable retroarch service. You will also need to plug an USB keyboard to switch to tty3 and type commands.

### Editing the cmdline

You have to ensure that these options are present in the cmdline:

    tty retroarch=0

#### On Raspberry Pi

Edit cmdline.txt in the first partition of your SD card. This first partition is FAT32, so you can just plug the SD card in your PC to find that file. Once done, start your Lakka box with an USB keyboard.

#### On PC

Start your Lakka Box with an USB keyboard. Hit tab while on the boot screen, this will let you edit the cmdline. Then start your Lakka box with an USB keyboard.

#### On imx6 or Allwinner

Edit uEnv.txt in the first partition of your SD card. This first partition is FAT32, so you can just plug the SD card in your PC to find that file. Once done, start your Lakka box with an USB keyboard.

TODO

### Switching to tty3

Once the system is booting, you will not see RetroArch launching. It's normal, since we disabled retroarch service. You then need to switch to tty3 by hitting CTRL + ALT + F3. You will get a command prompt and be able to type commands.

## Serial

On the development boards, using an USB to TTL cable can give you access to the serial console.

TODO
