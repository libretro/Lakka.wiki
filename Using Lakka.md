Welcome to Lakka user guide. This document is aimed at beginner users and intermediate users. You will learn here how to use your system, access its files, debug it, upgrade it, and more.

# Glossary

 * **RetroArch:** It is the main software included in Lakka, RetroArch is a frontend able to run *libretro cores*. It handles video, inputs, configuration, and more.
 * **A libretro core:** A piece of software responsible of running a content. For example, the *snes9x-next* libretro core can play Super Nintendo ROMs, the *ffmpeg* libretro core can play videos and music. Lakka is shipped with 20-30 libretro cores.
 * **The system:** The Lakka Operating System
 * **Your Lakka box:** Your hardware running the system
 * **CLI:** Command Line Interface, a terminal to type commands
 * **Development boards:** Single board computers like the Raspberry Pi
 * **The bootloader:** the software responsible of booting the kernel
 * **The kernel:** the core component of the system
 * **The init system:** the software and scripts responsible of initializing the system, and launching RetroArch
 * **The cmdline:** a list of options passed by the bootloader to the kernel and the init system

# Accessing Lakka filesystem

Accessing Lakka filesystem is usefull to send content like ROMs or BIOSes to your Lakka box, or download contents like screeshots or savefiles from your box.

## Using SAMBA

SAMBA is a service running on Lakka, using the network sharing protocol of Windows (but works also on Linux and Mac OS). It's the easier way to access Lakka files, but it will let you access only some folders, not all. Your box needs to be connected to your network using an ethernet cable.

The procedure depends on what OS you're using on your own computer, and is described on the installation guide here: <http://www.lakka.tv/get/>

The SAMBA service will let you access the following folders:

 * **ROMs** - to store content like ROMs, films, music
 * **Savefiles** - RetroArch will save here the state of the games
 * **Savestates** - RetroArch will save here the quicksave states
 * **Screenshots** - RetroArch will save here the screenshots
 * **Shaders** - Unused yet, to store shaders
 * **System** - to store BIOSes
 * **Update** - put your update files here, to update the system

## Mounting Lakka filesystem on your computer

If you're on Linux, you can mount the second partition of your SD card/USB pendrive, and access the files on this partition. This way, you don't need network connection, and you can access all files on your drive, including RetroArch configuration files located in `.config/retroarch/`.

## Using SCP or SSHFS

First, you need to [find the IP of your Lakka box](/wiki/Finding the IP of your Lakka box)

TODO

# Accessing Lakka command line interface

Accessing Lakka command line interface is usefull if you want to debug the system, or if you need to edit the configuration file manually. It is for advanced users only. For begginners, using the graphical interface should be enough.

## SSH

The easiest way to configure Lakka is to connect it via SSH. SSH is a service running on your Lakka box, it lets you run commands on your box, such as editing configuration files.

To access your Lakka box through SSH, you need to connect your box to your router by an ethernet cable. Lakka will get an IP address via DHCP, so you need DHCP enabled on your network (it should already be the case if you don't know what DHCP is).

You will need an SSH client to connect to your box. You will also need to [know the IP address of your Lakka box](Finding the IP of your Lakka box).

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

Start your Lakka Box with an USB keyboard. Hit tab while on the boot screen, this will let you edit the cmdline.

#### On Cuboxi

TODO

### Switching to tty3

Once the system is booting, you will not see RetroArch launching. It's normal, since we disabled retroarch service. You then need to switch to tty3 by hitting CTRL + ALT + F3. You will get a command prompt and be able to type commands.

## Serial

On the development boards, using an USB to TTL cable can give you access to the serial console.

TODO

# Configuring Lakka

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

If your joypad is not recognized by Lakka, you have two choice. One is to use the *rgui* interface to configure your joypad into the input section. The other choice is to generate a configuration file for your joypad, and contribute it to the repository. This last choice is the best in long term, because your joypad will then be supported for all platforms and available to all other Lakka users.

## Video settings

### Resolution

TODO

### Vsync

Vertical synchronization means that RetroArch will try to sync with your TV/monitor refresh rate. This option is usefull to reduce/suppress tearing. It is enabled by default on all Lakka images.

However, some TVs send a wrong refresh rate to Lakka, and this can result in slow video. In these special case, you will want to set *video_vsync* to false.

### Threaded video driver

Using threaded video can result in a big performance improvement on systems with more than one processor core. For this reason, it is enabled by default on all Lakka images.

## Audio settings

Configuring audio becomes tricky on devices with more than one audio cards. Some boards like  Cubieboard2, Banana Pi, Cuboxi, or Hummingboard have two or three audio cards. For example, on Cubieboard2, the first card *hw:0,0* will output through jack, while the second card *hw:0,1* will output through HDMI.

Generic PCs can have even more.

Lakka can use only one of these cards at a time. So if you get no sound, it means you need to switch to another card.

### Listing your audio cards

To list those cards, you have to connect via SSH and type one of these commands:

    aplay -l

    aplay -L

    cat /proc/asound/cards

### Setting audio_device

The config key for the audio device is *audio_device*. You can set it manually, or use the graphical interface and a USB keyboard to set it. For example:

    audio_device = "hw:0,0"

## Wifi

TODO

## Netplay

TODO