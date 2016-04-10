OpenELEC, on which Lakka is based, provides 2 ways of upgrading the OS. The easiest way, automatic updates, is tightly integrated to Kodi. We plan to develop such automatic updates and integrate them with RetroArch. It will take a lot of time, so until it is done, you should proceed to manual updates.

You can also use an alternative method : backing up your data and reinstalling.

## Manual updates

1. Download the latest **tar** file corresponding to your hardware from [here](http://sources.lakka.tv/nightly/) (not the *-noobs.tar).
2. Place this file in your **Storage** partition, in the .update folder, either using SAMBA or by mounting it
3. Boot or reboot your hardware.

This procedure will not update your bootloader config. It will not update your retroarch.cfg either. It's good sometimes to completely reinstall Lakka, after a backup of your data.

## Manual updates from the graphical interface

Latest versions of Lakka supports upgrading to the next (or previous) versions directly from the graphical interface. For this,

1. Go to **Online Updater**
2. Go to **Update Lakka**
3. Scroll to the OS image you want to download (be careful with the dates) and hit OK
4. Once the download is finished, reboot

This procedure will not update your bootloader config. It will not update your retroarch.cfg either. It's good sometimes to comletely reinstall Lakka, after a backup of your data.

## Updating using a USB drive (PC only)

This method works only for PC.

1. Download the latest img.gz corresponding to your device from [here](http://sources.lakka.tv/nightly/)
2. Extract it
3. Flash the image to a USB drive (all data will be lost)
4. Plug the USB drive in your Lakka Box
5. Boot, and select **installer** while in the bootloader menu
6. Once in the installer, there is an **update** entry

This procedure will not update your bootloader config. It will not update your retroarch.cfg either. It's good sometimes to comletely reinstall Lakka, after a backup of your data.

## Reflash everything

The safest method to update your Lakka OS. We recommand this method when upgrading to a new major version.

1. Backup all your ROMs, Saves, Savestates, Screenshots, etc
2. Reinstall Lakka from scratch
3. Add your data back

## Upgrading using lakka-update

If you're used to connect to your Lakka box using SSH, this method will fit your needs. It downloads the latest development tar, extract it and let you reboot.

1. Connect using SSH
2. Type lakka-update, wait for the download to finish
3. Reboot

This procedure will not update your bootloader config. It will not update your retroarch.cfg either. It's good sometimes to comletely reinstall Lakka, after a backup of your data.