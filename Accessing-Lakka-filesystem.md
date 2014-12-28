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

First, you need to [find the IP of your Lakka box](Finding-the-IP-of-your-Lakka-box)

TODO
