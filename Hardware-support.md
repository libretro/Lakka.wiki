## Computers

### Raspberry Pi (VideoCore)

Works well, but poor performance. Means less cores can run at full speed. Non playable cores are removed from the build. Lakka on Raspberry is very straightforward to setup, you just have to flash a SD card and boot.

### Raspberry Pi 2 (VideoCore)

Works well, can run PlayStation games and SNES games at full speed most of the time. Some CPS3 arcade games are slow. A good choice for beginners who want a cheap hardware and a lot of documentation.

### Generic PC (Intel/Nvidia/Radeon)

Works well too, performance depends on your hardware. Nvidia and Intel 
graphic cards should work. If you have to choose, choose Intel HD graphics for now. **We have a big bug with ATI cards, please avoid it for now.**
On PC, you will have to flash a USB drive. This drive
can be used as a live environment, allowing you to try Lakka on your hardware 
without installing it. The drive can also be used to install Lakka on your PC, 
but does not support dual boot so you'd better use a dedicated machine like a 
NUC.

### Allwinner 20 : Cubieboard2, Cubietruck and Banana Pi (Mali-400)

RetroArch works on the Cubieboard2, Cubietruck and Banana Pi. However, the bad 
quality of MALI GLES userspace drivers provided by sunxi make it a bad
choice for gaming. The kernel is also stuck at 3.4, version not supported by 
systemd. Lakka is being ported to these boards anyway and games are playable.

### i.MX6: WandBoard, Hummingboard and Cubox-i (Vivante)

Very good ARM boards. Their price is higher than RPi2 and Odroid-C1, but Lakka runs very well on them. Runs full speed PSX games, and some PSP games are playable. No vsync bugs. However, only two USB ports.

### Amlogic: Odroid-C1 (Mali-450)

A very powerfull board for its price. It can even run some PSP games. However, the monitor resolution is not detected automatically, and there are some vsync issues that cause tearing on some cores.

## Which systems are supported?

This table shows which systems can be emulated on each of our supported hardware.  
Please note that the hardware of a PC can vary a lot, and performance accordingly.

|                 |RPi 1 |PC |A20              |i.MX6 i2ex       |
|-----------------|------|---|-----------------|-----------------|
|Atari 2600       |A     |A  |Full speed       |Full speed       |
|Atari 7800       |F     |A  |tbd              |tbd              |
|Vectrex          |A     |A  |Full speed       |Full speed       |
|Dinothawr        |A     |A  |Full speed       |Full speed       |
|Doom             |A     |A  |Full speed       |Full speed       |
|NES              |B     |A  |Full speed       |Full speed       |
|SuperNES         |B     |A  |Almost full speed|Full speed       |
|PCEngine         |A     |A  |Full speed       |Full speed       |
|PCEngine CD      |B     |A  |Full speed       |Full speed       |
|Atari Lynx       |A     |A  |Full speed       |Full speed       |
|Master System    |A     |A  |Full speed       |Full speed       |
|Game Gear        |?     |-  |tbd              |tbd              |
|Mega Drive       |A     |A  |Full speed       |Full speed       |
|Sega 32X         |?     |-  |tbd              |Full speed       |
|Sega CD          |?     |?  |tbd              |tbd              |
|Game Boy         |A     |A  |Full speed       |Full speed       |
|Game Boy Color   |A     |A  |Full speed       |Full speed       |
|Game Boy Advance |B     |A  |Full speed       |Full speed       |
|Nintendo DS      |-     |A  |tbd              |tbd              |
|MAME             |-     |-  |tbd              |tbd              |
|FB Alpha         |C     |A  |Full speed       |Full speed       |
|FFmpeg           |D     |B  |tbd              |tbd              |
|DOS              |-     |-  |tbd              |tbd              |
|Virtual Boy      |-     |?  |tbd              |tbd              |
|WonderSwan Color |-     |?  |tbd              |tbd              |
|Neo Geo Pocket   |-     |A  |tbd              |Full speed       |
|PC-FX            |-     |A  |tbd              |Too slow         |
|PlayStation      |-     |Full speed       |Full speed       |Full speed       |
|Nintendo 64      |-     |Full speed       |Slow             |Slow             |
|Cave Story       |B     |Full speed       |Full speed       |Full speed       |
|PSP              |-     |Full speed       |tbd              |Slow             |
|3DO              |-     |Full speed       |Too slow         |Too slow         |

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