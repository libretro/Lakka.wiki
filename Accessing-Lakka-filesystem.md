It is necessary to access the Lakka filesystem in order to accomplish tasks such as adding [ROMs or BIOSes](ROMs-and-BIOSes). Access to the filesystem also makes it possible to content like screenshots or savefiles from Lakka. **There are two overall approaches to gaining access to the Lakka filesystem:**

 * Network access
 * Attaching the Lakka drive to a host system running Windows, Linux, or OS X

Lakka can also be configured to use [ROMs that are served from a NAS](Serving-ROMs-from-a-NAS) for users who are comfortable working in a Linux shell environment.

## Filesystem layout

The editable portions of the Lakka system can be found in the following folders. Note that these the only folders which are made accessible via SAMBA -- accessing other areas of the filesystem requires a different approach.

 * **roms** - ROMs, films, music, and other content
 * **savefiles**
 * **savestates** - 'quicksave' states, as opposed to savefiles
 * **screenshots**
 * **shaders** - to override shaders
 * **system** - to store BIOSes
 * **update** - copy update files here to update Lakka
 * **playlists** - to access the playlists
 * **joypad** - joypad autoconfiguration profiles which are specific to your Lakka system
 * **thumbnails** - the place where game thumbnails are stored

## Network access options

There are three routes available to access Lakka over a network connection. In order of complexity:
* Connecting the Lakka system to a router via network patch cable
* Connecting the Lakka system directly via network patch cable to a PC running Windows, Linux, or OS X
* Connecting the Lakka system to a router via a wifi in the Lakka system ([only recommended for those comfortable in the Linux commandline environment](http://www.lakka.tv/doc/Accessing-Lakka-command-line-interface/)).

### Connecting the Lakka system to a router via a network patch cable
Generally speaking, Lakka will be able to connect to any home or small business network through wired ethernet without any necessary configuration. Lakka will request an IP via DHCP and announces itself as "Lakka" via DNS on its host network. 

| Note | Screenshot |
|:---|:---|
| If the Lakka system is connected to the local network via a wired Ethernet cable, Lakka can usually be accessed via Samba simply by typing `\\lakka\` in the address bar of Windows Explorer, OS X Finder, and many Linux file browsers. **If this is the case for your installation, proceed to [transferring files via a network connection](Accessing-Lakka-filesystem#transferring-files-via-a-network-connection)** | [![Entering the lakka address in Windows Explorer](http://i.imgur.com/kYaammP.png)](http://i.imgur.com/kYaammP.png) |

### Network the Lakka system directly to a host PC

#### Network Lakka to a Windows 10 host with internet connectivity

*Note: This guide assumes that the host machine has a wifi connection to a network with internet access. It also assumes that the host machine has a wired Ethernet port and that an Ethernet patch cable is available to connect the Windows host to the Lakka system.*

| Action | Screenshot |
|:---|:---|
| 1. Connect to the wifi network, if not already connected. Then open `Network & Internet` in the Settings console. | [![Settings console](http://i.imgur.com/j9FCAd1.png)](http://i.imgur.com/j9FCAd1.png) | 
| 2. Select `Change adapter options` | [![Change adapter settings](http://i.imgur.com/L5INQmS.png)](http://i.imgur.com/L5INQmS.png) |
| 3. Right-click on the wireless adapter which was connected to an access point in the first step and select `Properties`. This step will likely require administrative access to proceed. | [![Selecting the active wireless adapter](http://i.imgur.com/8MrV6UO.png)](http://i.imgur.com/8MrV6UO.png) | 
| 4. Select the properties tab labeled `Sharing` (note: this tab only appears if there is another network interface available, such as the Ethernet interface this process requires). Check 'Allow other computers to connect through this computer's Internet connection.` | [![Enabling internet sharing](http://i.imgur.com/mtnEXgH.png)](http://i.imgur.com/mtnEXgH.png) |
| 5. Connect the Ethernet cable between the Lakka system and the Windows 10 host | [![Ethernet cable connectors](https://upload.wikimedia.org/wikipedia/commons/b/ba/Cat_5.jpg)](https://upload.wikimedia.org/wikipedia/commons/b/ba/Cat_5.jpg) |
| 6. After a moment, you should be able to access the Lakka system via Samba by typing `\\lakka\` in the address bar in Windows Explorer | [![Entering the lakka address in Windows Explorer](http://i.imgur.com/kYaammP.png)](http://i.imgur.com/kYaammP.png) |

**Please note: we strongly recommend disabling internet connection sharing once you have finished interfacing with the Lakka system.**

#### Network Lakka to a Linux host 

Coming soon.

#### Network Lakka to a OS X host

Coming soon.

#### Connecting the Lakka system to a router via a wireless interface in the Lakka system

[Learn more about activating Lakka's wifi support.](http://www.lakka.tv/doc/Network-settings/) Please note that this method is the most complex and is only recommended for those comfortable in the Linux commandline environment.

## Transferring files via a network connection

### File transfer via Samba

Samba is a service running on Lakka which allows other systems on the local network to add and remove files from Lakka via the CIFS/SMB protocol.  Only some folders are accessible via Samba.

| Note | Screenshot |
|:---|:---|
| Windows, OS X, and many Unix/Linux distributions should be able to navigate directly to Lakka's Samba share by entering `\\lakka\` into their file browser. If you cannot reach the Lakka system by name, it may be possible to reach it by IP. [Once you have determined Lakka's IP](Finding-the-IP-of-your-Lakka-box), enter that address in the file browser as with the Lakka name earlier, such as `\\FULL.IP.ADDRESS.HERE\`. | [![Entering the lakka address in Windows Explorer](http://i.imgur.com/kYaammP.png)](http://i.imgur.com/kYaammP.png) |

### File transfer via SCP

This method requires that SSH be enabled in Lakka, but it is faster than SAMBA. It will also require that you have and be familiar with operating SCP-enabled file transfer software or an SSH client capable of managing SCP file transfers.

You may be able to connect to Lakka via the name "lakka" in your SCP client. If not, you will need to [find the IP of your Lakka box](Finding-the-IP-of-your-Lakka-box).
The credentials for SCP are the same as for SSH: username **root** and password **root**.

#### SCP on Linux and Mac OS X hosts

In a terminal, copy the files over network using the scp command:

    scp -r roms/* root@ip-of-your-lakka:roms/
    scp -r bios/* root@ip-of-your-lakka:system/

#### SCP on Windows hosts

Download the free software [FileZilla](https://filezilla-project.org) or [WinSCP](https://winscp.net), and connect to Lakka using the SCP protocol (port 22). They will expose the directories of Lakka, you can transfer files by dragging and dropping.

## Direct drive access

This method consists of mounting the SD card, flash drive, or hard drive where Lakka is installed on a host workstation running Windows, Linux, or OS X. It is not convenient if you have installed Lakka on a device with internal storage, since you would have to connect the drive to another PC. But it works well for ARM boards, where the storage media is an SD card most of the time.

### Direct drive access on a Linux host

If you're on Linux, you can mount the second partition of your SD card/USB pendrive, and access the files on this partition. This way, you don't need network connection, and you can access all files on your drive, including RetroArch configuration files located in `.config/retroarch/`.

### Direct drive access on a Windows host

Accessing `ext4` partitions from windows is not supported natively but there are some workarounds available:

1. Use a 3rd party software/driver to access the partitions (This [web article](http://www.howtogeek.com/112888/3-ways-to-access-your-linux-partitions-from-windows/) has some more information on this topic).
2. Use a complicated Linux Virtual Machine setup.
3. Use Linux.

The easiest option would be to use a 3rd party software/driver but they don't support all the features/requirements which `ext4` file system require. Its not recommended as they can corrupt the file systems.

The safest option would be to use Linux itself... Although, it does not qualify its place in this section, its the most safe/secure way to access your lakka data partition. Here are 2 ways of using Linux:
#### Live CD/USB
Create a live CD or USB and access lakka from it. Many major Linux distributions support "Live USB", One of those is Fedora, [This page](https://fedoraproject.org/wiki/FedoraLiveCD#Download_and_Create_Live_image_or_Live_USB) contains more information regarding Live CD/USB.

#### Dual Booting

Many tutorials are available on the web on "[How to dual boot windows and linux](https://lmddgtfy.net/?q=How%20to%20dual%20boot%20windows%20and%20linux)"

### Direct drive access on an OS X host

Mac OS X does not allow users to mount ext4 partitions natively. [Paragon's ExtFS driver](http://www.paragon-software.com/home/extfs-mac/) is paid software. [OSXFuse](http://osxdaily.com/2014/03/20/mount-ext-linux-file-system-mac/) is free software. We have not tested either of these yet.

## Using an external USB drive

Lakka offers the possibility to store your ROMs on an external USB drive. 

Your USB drive must be formatted as FAT, NTFS or ext2/3/4. Store some ROMs on it, and plug it in your Lakka Box. The partition will be mounted automatically in a new folder under `/storage/roms/`, and your ROMs will appear in the menu. Please note that installing Lakka itself to an external USB hard drive is also an option.

**Note:** If you are using Lakka for PC in live USB mode, you should be able to access the hard drives of the host computer.