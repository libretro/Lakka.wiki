## Getting Started
At the moment there is no official release, but the nightly build seems to work very well (05-Apr-2015)

Steps to install:
* Download image (*.img.gz file) from http://sources.lakka.tv/nightly/WeTek_Play.arm/
* Unzip image
* [Install image on SD card](Install-Lakka-to-the-SD-card)
* Insert SD card in WeTek Play
* Start WeTek Play
* Wait until the resizing process has finished and the WeTek Play reboots
* After reboot you should see this:  
![Splash Screen](http://www.lakka.tv/images/lakkamenu.png)

Now you can put ROMs on WeTek Play: [Accessing Lakka filesystem](Accessing-Lakka-filesystem)

## Controls

### Keyboard

* up/down/left/right: cursor keys
* A button: X
* B button: Z
* Start: Return
* Select: Right shift
* Open RGUI ingame: F1
* Save state: F2
* Load state: F4
* Input save state decrease/increase: F6/F7
* Screenshot: F8
* Mute: F9
* Pause: P
* Reset: H
* Slow motion: E
* Record movie: O
* Restart RetroArch: Esc
* Turn off frame limiter: Space (toggle) / K (temporary)
* Change shader: N/M

### PS3 dualshock

Works.

## ROMs

* GB/GBC: seems works fine
* GBA: seems to work fine after installing bios
* (S)NES: seems to work fine
* Playstation: seems to work
* SEGA: seems to work
* others: not tested

## Known issues

* Pressing "k" sometimes freezes RetroArch while playing
* Shutdown result in restart
* WeTek logo in background while playing
  * you have a white stripes on both sides (logo itself overlain by game)
  * or if the logo was not in fullscreen last time a it is located at the upper left corner and rest of TV is black

## Enabling SSH

WeTek Play doesn't support bootloader configuration. So you can't add SHH on boot. However, you can create this file

    touch /storage/.cache/services/sshd.conf

And then SSH will start automatically on boot.