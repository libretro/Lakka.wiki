## Computers

### Raspberry Pi (VideoCore)

The first version of the RPi. It works well, but have poor performance. It means less cores can run at full speed. Non playable cores are removed from the build. Lakka on Raspberry is very straightforward to setup, you just have to flash a SD card and boot.

**Pros:** Silent with no fan, cheap like $35, very good compatibility with TVs, open source video api. Hype. Well documented. Uses the normal HDMI cable. Powered with micro USB.

**Cons:** Weak, can't even run snes9x_next at full spead. Obsolete since the RPi2 is out.

### Raspberry Pi 2 (VideoCore)

The new version of the RPi. It works well and can run PlayStation games with pcsx_rearmed and SNES games with snes9x_next at full speed most of the time. Some CPS3 arcade games are slow. A good choice for beginners who want a cheap hardware and a lot of documentation.

**Pros:** Silent with no fan, cheap like $35, very good compatibility with TVs, open source video api. Hype. Well documented. Uses the normal HDMI cable. Powered with micro USB.

**Cons:** Still weak, can't run mupen64plus at full speed.

### Generic PC (Intel/Nvidia/Radeon)

Works well too, performance depends on your hardware. Nvidia and Intel 
graphic cards should work. If you have to choose, choose Intel HD graphics for now.
On PC, you will have to flash a USB drive. This drive
can be used as a live environment, allowing you to try Lakka on your hardware 
without installing it. The drive can also be used to install Lakka on your PC, 
but does not support dual boot so you'd better use a dedicated machine like a 
NUC.

### Allwinner 10 : Cubieboard (Mali-400)

More powerful than a RPi1, but still weak. Lakka works well on it. Can run some SNES games, some arcade games. Suffers from the same issues as Allwinner 20, see below.

### Allwinner 20 : Cubieboard2, Cubietruck and Banana Pi (Mali-400)

RetroArch works on the Cubieboard2, Cubietruck and Banana Pi. However, the bad 
quality of MALI GLES userspace drivers provided by sunxi make it a bad
choice for gaming. The kernel is also stuck at 3.4, version not supported by 
systemd. Lakka is being ported to these boards anyway and games are playable.

### i.MX6: Hummingboard and Cubox-i (Vivante)

Very good ARM boards. Their price is higher than RPi2 and Odroid-C1, but Lakka runs very well on them. Runs full speed PSX games, and some PSP games are playable. No vsync bugs. However, only two USB ports.

### Amlogic: Odroid-C1 (Mali-450)

A very powerful board for its price. It can even run some PSP games. However, the monitor resolution is not detected automatically, and there is a tilling issue that causes the top right corner of the screen to be not synced correctly. The board supports eMMC.

### Exynos: Odroid-XU3 (Mali-T628)

Very powerful. Can run most PSP games. No vsync issue, no tearing. However, the FPS is capped at 55 instead of 60, we don't know yet why. The board supports eMMC. The fan is noisy.

## Which systems are supported?

This table shows which systems can be emulated on each of our supported hardware.  
Please note that the hardware of a PC can vary a lot, and performance accordingly.

|                 |RPi |RPi2 |a10 |a20 |imx6 |C1 |PC |
|-----------------|----|-----|----|----|-----|---|---|
|2048             |A   |A    |A   |A   |A    |A  |A  |
|3DO              |-   |-    |-   |-   |-    |-  |A  |
|Atari 2600       |A   |A    |A   |A   |A    |A  |A  |
|Atari 7800       |-   |-    |-   |-   |-    |-  |A  |
|Atari Jaguar     |?   |?    |?   |?   |?    |?  |?  |
|Atari Lynx       |A   |A    |A   |A   |A    |A  |A  |
|Cave Story       |B   |A    |?   |A   |A    |A  |A  |
|Dinothawr        |A   |A    |A   |A   |A    |A  |A  |
|Doom             |A   |A    |A   |A   |A    |A  |A  |
|FB Alpha         |C   |B    |?   |B   |A    |A  |A  |
|FFmpeg           |D   |?    |?   |?   |C    |C  |B  |
|Game Boy         |A   |A    |A   |A   |A    |A  |A  |
|Game Boy Advance |B   |B    |?   |B   |A    |A  |A  |
|Game Boy Color   |A   |A    |A   |A   |A    |A  |A  |
|Game Gear        |?   |?    |?   |?   |?    |?  |?  |
|Lutro            |?   |?    |?   |?   |?    |?  |?  |
|Master System    |A   |A    |A   |A   |A    |A  |A  |
|Mega Drive       |A   |A    |A   |A   |A    |A  |A  |
|NES              |B   |A    |A   |A   |A    |A  |A  |
|Neo Geo Pocket   |-   |A    |?   |A   |A    |A  |A  |
|Nintendo 64      |-   |C    |?   |-   |C    |-  |A  |
|Nintendo DS      |-   |-    |-   |-   |-    |-  |A  |
|PCEngine         |A   |A    |?   |A   |A    |A  |A  |
|PCEngine CD      |B   |A    |?   |A   |A    |A  |A  |
|PC-FX            |-   |-    |-   |-   |-    |-  |A  |
|PlayStation      |-   |B    |?   |A   |A    |A  |A  |
|PSP              |-   |-    |-   |-   |C    |C  |A  |
|Quake            |?   |?    |?   |?   |?    |?  |?  |
|Sega 32X         |?   |A    |?   |?   |A    |A  |-  |
|Sega CD          |?   |?    |?   |?   |?    |?  |?  |
|SuperNES         |C   |B    |B   |B   |A    |A  |A  |
|Vectrex          |A   |A    |A   |A   |A    |A  |A  |
|Virtual Boy      |-   |?    |?   |?   |?    |?  |A  |
|WonderSwan Color |-   |?    |?   |?   |?    |?  |A  |

Please note that Nintendo 64 fails on 32 bit PC for now.

Meaning of grades:
    
    A = Most games are playable at full speed
    B = Sometimes lag, or can need overclocking, or need a little frameskipping
    C = Slow, but some games are playable, could be improved in the future
    D = Very slow, but at least one game is playable
    - = Not packaged, or will never be playable, or have a huge bug preventing playing

## Joypads

All USB joypads can be configured with some efforts.

The most common USB joypads are pre configured, and you will just need to plug them and they will work automatically.

Here is the list of auto configured joypads so far:

<https://github.com/libretro/retroarch-joypad-autoconfig/tree/master/udev>

Joypads with no central button can use a L3+R3 combo to trigger the menu.

The best joypads to use with Lakka are, in descending order:

- XBox 360 wired controller
- XBox 360 wireless controller + its microsoft adapter
- Wired Dualshock 3 controller