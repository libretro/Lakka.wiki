Accessing Lakka filesystem is useful to send content like ROMs or BIOSes to your Lakka box, or download contents like screeshonts or savefiles from your box.

## Using SAMBA
SAMBA is a service running on Lakka, using the network sharing protocol of Windows (but works also on Linux and Mac OS). It's the easier way to access Lakka files, but it will let you access only some folders, not all. Also, it can be slow. Your box needs to be connected to your network using an ethernet cable.

The procedure depends on what OS you're using on your own computer, and is described on the installation guide here: <http://www.lakka.tv/get/>

The SAMBA service will let you access the following folders:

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

## Mounting Lakka filesystem on your computer
This method consists of plugging your SD card or Live USB in your PC and copy the files directly. It is not convenient if you have installed Lakka on PC, since you would have to connect the hard drive to another PC. But it works well for ARM boards, where the storage media is an SD card most of the time. It also works well for the Live USB.

### On Linux
If you're on Linux, you can mount the second partition of your SD card/USB pendrive, and access the files on this partition. This way, you don't need network connection, and you can access all files on your drive, including RetroArch configuration files located in `.config/retroarch/`.

### On Windows
Windows doesn't support reading or writing ext4 partitions natively. You need to use a driver or an external program to copy the files.

This page talks about 3 ways to accomplish that <http://www.howtogeek.com/112888/3-ways-to-access-your-linux-partitions-from-windows/>.

We have not tested any of these yet.

### On Mac OS X
Mac OS X does not allow users to mount ext4 partitions natively. So here you have two choices:

* The paid [Paragon's ExtFS driver](http://www.paragon-software.com/home/extfs-mac/)
* The free [OSXFuse](http://osxdaily.com/2014/03/20/mount-ext-linux-file-system-mac/)

We have not tested any of these yet.

## Using SCP
This method requires that SSH be enabled in Lakka, but it is faster than SAMBA. It will also require that you have and be familiar with operating SCP-enabled file transfer software or an SSH client capable of managing SCP file transfers.

First, you need to [find the IP of your Lakka box](Finding-the-IP-of-your-Lakka-box).
The credentials for SCP are the same as for SSH: username **root** and password **root**.

### On Linux or Mac OS X
In a terminal, copy the files over network using the scp command:

    scp -r roms/* root@ip-of-your-lakka:roms/
    scp -r bios/* root@ip-of-your-lakka:system/

### On Windows
Download the free software Filezilla, and connect to Lakka using the SCP protocol. Filezilla will expose the directories of Lakka, you can transfer files by dragging and dropping.

## Serving your ROMs from a NAS

###Windows sharing (CIFS) 
First of all create the mount point folder : 

`mkdir /storage/roms/nas`

Create and save (CTRL+O then Enter to save then CTRL+X to exit) a script called **autostart.sh**  

`nano /storage/.config/autostart.sh`

Add this content with your information

    #!/bin/sh  
    (sleep 5;   
    mount -t cifs -o username=myusername,password=mypassword,rw //<IP Address>/<NameofShare> /storage/roms/nas;  
    )&

Make the script executable

`chmod +x /storage/.config/autostart.sh`

Test it

`/storage/.config/autostart.sh`

Check it by typing (wait 5 seconds)

`mount | grep cifs`

If it's ok, it will be mounted automatically when you reboot.

## Using an external USB drive
Your USB drive must be formatted as FAT, NTFS or ext2/3/4. Store some ROMs on it, and plug it in your Lakka Box. The partition will be mounted automatically in a new folder under `/storage/roms/`, and your ROMs will appear in the menu.

If you are using Lakka for PC in live USB mode, you should be able to access the hard drives of the host computer.