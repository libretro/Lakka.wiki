It is necessary to access the Lakka filesystem in order to accomplish tasks such as adding ROMs or BIOSes. Access to the filesystem also makes it possible to content like screenshots or savefiles from Lakka. **There are two overall approaches to gaining access to the Lakka filesystem:**

     * Network access
     * Attaching the Lakka drive to a host system running Windows, Linux, or OS X

Accessing the Lakka filesystem, for example to transfer [BIOS and ROM images](ROMs-and-BIOSes), occurs in two overall phases: 1) access and 2) file transfer.

Lakka can be configured to use ROMs that are stored on a NAS server instead. This process requires [access to the Lakka commandline](http://www.lakka.tv/doc/Accessing-Lakka-command-line-interface/) and is also only recommended for those comfortable working in a Linux shell environment.

## Filesystem layout
The editable portions of the Lakka system can be found in the following folders. Note that these the only folders which are made accessible via SAMBA -- accessing other areas of the filesystem requires a different approach.

 * **roms** - to store content like ROMs, films, music
 * **savefiles** - RetroArch will save here the state of the games
 * **savestates** - RetroArch will save here the quicksave states
 * **screenshots** - RetroArch will save here the screenshots
 * **shaders** - Unused yet, to store shaders
 * **system** - to store BIOSes
 * **update** - put your update files here, to update the system
 * **playlists** - to edit the lists of games
 * **joypad** - to store your personnal joypad autoconfiguration profiles
 * **thumbnails** - RetroArch will read images in this directory and display them in the menu

## Network access options
There are three routes available to access Lakka over a network connection. In order of complexity:
* Connecting the Lakka system to a router via a network patch cable
* Connecting the Lakka system directly to a workstation running Windows, Linux, or OS X
* Connecting the Lakka system to a router via a wifi in the Lakka system ([only recommended for those comfortable in the Linux commandline environment](http://www.lakka.tv/doc/Accessing-Lakka-command-line-interface/)).

### Connecting the Lakka system to a router via a network patch cable
Generally speaking, Lakka will be able to connect to any home or small business network through wired ethernet without any necessary configuration. Lakka will request an IP via DHCP and announces itself as "Lakka" via DNS on its host network. Lakka can then be accessed via Samba by typing `\\lakka\` in the address bar of Windows Explorer, OS X Finder, and many Linux file browsers.
![Entering the lakka address in Windows Explorer](http://i.imgur.com/kYaammP.png)

### Network the Lakka system directly to a host PC
#### Network Lakka to a Windows host
*Note: This guide assumes that the host machine is running Windows 10 and has wifi access to a network with internet routing. It also assumes that the host has a wired Ethernet port and that an Ethernet patch cable is available. Variations on this scenario have not been tested yet, but readers are invited to edit this page with more comprehensive information.*

1. Connect to the wifi network, if not already connected
1. Open `Network & Internet` in the Settings console
![Settings console](http://i.imgur.com/j9FCAd1.png)
1. Select `Change adapter options`
![Change adapter settings](http://i.imgur.com/L5INQmS.png)
1. Right-click on the wireless adapter which was connected to an access point in the first step and select `Properties`. This step will likely require administrative access to proceed.
![Selecting the active wireless adapter](http://i.imgur.com/8MrV6UO.png)
1. Select the properties tab labeled `Sharing` (note: this tab only appears if there is another network interface available, such as the Ethernet interface this process requires). Check 'Allow other computers to connect through this computer's Internet connection.`
![Enabling internet sharing](http://i.imgur.com/mtnEXgH.png)
1. Connect the Ethernet cable between the Lakka system and the Windows 10 host
![ethernet cable ends](https://upload.wikimedia.org/wikipedia/commons/b/ba/Cat_5.jpg)
1. After a moment, you should be able to access the Lakka system via Samba by typing `\\lakka\` in the address bar in Windows Explorer
![Entering the lakka address in Windows Explorer](http://i.imgur.com/kYaammP.png)

**Please note: we strongly recommend disabling internet connection sharing once you have finished interfacing with the Lakka system.**

#### Network Lakka to a Linux host 
Coming soon.

#### Network Lakka to a OS X host
Coming soon.

#### Connecting the Lakka system to a router via a wireless interface in the Lakka system
[Learn more about activating Lakka's wifi support.](http://www.lakka.tv/doc/Network-settings/) Please note that this method is the most complex and is only recommended for those comfortable in the Linux commandline environment.

## Transferring files via a network connection
### File transfer via Samba
Sambais a service running on Lakka which allows other systems on the local network to add and remove files from Lakka via the CIFS/SMB protocol.  Only some folders are accessible via Samba. 

Windows, OS X, and many Unix/Linux distributions should be able to navigate directly to Lakka's Samba share by entering `\\lakka\` into their file browser. If you cannot reach the Lakka system by name, it may be possible to reach it by IP. [Once you have determined Lakka's IP](Finding-the-IP-of-your-Lakka-box), enter that address in the file browser as with the Lakka name earlier, such as `\\FULL.IP.ADDRESS.HERE\`.

### File transfer via SCP
This method requires that SSH be enabled in Lakka, but it is faster than SAMBA. It will also require that you have and be familiar with operating SCP-enabled file transfer software or an SSH client capable of managing SCP file transfers.

First, you need to [find the IP of your Lakka box](Finding-the-IP-of-your-Lakka-box).
The credentials for SCP are the same as for SSH: username **root** and password **root**.

#### SCP on Linux and Mac OS X hosts
In a terminal, copy the files over network using the scp command:

    scp -r roms/* root@ip-of-your-lakka:roms/
    scp -r bios/* root@ip-of-your-lakka:system/

#### SCP on Windows hosts
Download the free software Filezilla, and connect to Lakka using the SCP protocol. Filezilla will expose the directories of Lakka, you can transfer files by dragging and dropping.

## Direct drive access
This method consists of mounting the SD card, flash drive, or hard drive where Lakka is installed on a host workstation running Windows, Linux, or OS X. It is not convenient if you have installed Lakka on a device with internal storage, since you would have to connect the drive to another PC. But it works well for ARM boards, where the storage media is an SD card most of the time.

#### Direct drive access on a Linux host
If you're on Linux, you can mount the second partition of your SD card/USB pendrive, and access the files on this partition. This way, you don't need network connection, and you can access all files on your drive, including RetroArch configuration files located in `.config/retroarch/`.

### Direct drive access on a Windows host
Windows doesn't support reading or writing ext4 partitions natively. You need to use a driver or an external program to copy the files. This page talks about 3 ways to accomplish that <http://www.howtogeek.com/112888/3-ways-to-access-your-linux-partitions-from-windows/>. We have not tested any of these yet.

### Direct drive access on an OS X host
Mac OS X does not allow users to mount ext4 partitions natively. [Paragon's ExtFS driver](http://www.paragon-software.com/home/extfs-mac/) is paid software. [OSXFuse](http://osxdaily.com/2014/03/20/mount-ext-linux-file-system-mac/) is free software. We have not tested either of these yet.

### Using an external USB drive
Your USB drive must be formatted as FAT, NTFS or ext2/3/4. Store some ROMs on it, and plug it in your Lakka Box. The partition will be mounted automatically in a new folder under `/storage/roms/`, and your ROMs will appear in the menu. Please note that installing Lakka itself to an external USB hard drive is also an option.

If you are using Lakka for PC in live USB mode, you should be able to access the hard drives of the host computer.

## Serving your ROMs from a NAS
This process requires [access to the Lakka commandline](http://www.lakka.tv/doc/Accessing-Lakka-command-line-interface/).

#### Mounting a Windows/CIFS/Samba share

1. Create the mount point folder: `mkdir /storage/roms/nas`
1. Create a script called **autostart.sh**: `nano /storage/.config/autostart.sh`
1. Save and exit: `CTRL+O` then `Enter` to save, then `CTRL+X` to exit
1. Add this content, replacing placeholders with your share and login information:

         \#!/bin/sh  
         (sleep 5;   
         mount -t cifs -o username=myusername,password=mypassword,rw //<IP Address>/<NameofShare> /storage/roms/nas;  
         )&

1. Make the script executable: `chmod +x /storage/.config/autostart.sh`
1. Execute the script `/storage/.config/autostart.sh` then wait 5 seconds
1. Check that the mount was successful: `mount | grep cifs`
1. If the mount was successful, the volume will be mounted automatically from now on at boot.

#### Mounting an NFS share
1. Create the mount point folder: `mkdir /storage/roms/nas`
1. Create a script called **autostart.sh**: `nano /storage/.config/autostart.sh`
1. Save and exit: `CTRL+O` then `Enter` to save, then `CTRL+X` to exit
1. Add this content, replacing placeholders with your share and login information:

         \#!/bin/sh  
         (sleep 5;   
         mount -t nfs <IP Address>:/roms /storage/roms/nas -o nolock; 
         )&

1. Make the script executable: `chmod +x /storage/.config/autostart.sh`
1. Execute the script `/storage/.config/autostart.sh` then wait 5 seconds
1. Check that the mount was successful: `mount | grep nfs`
1. If the mount was successful, the volume will be mounted automatically from now on at boot.