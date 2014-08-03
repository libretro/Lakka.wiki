# Computers

## Raspberry Pi

Works well, but poor performance. Means less cores can run at full speed. Non playable cores are removed from the build. Lakka on Raspberry is very straightforward to setup, you just have to flash a SD card and boot.

## Generic (PC)

Works well too, performance depends on your hardware. ATI, Nvidia and Intel graphic cards should work. On PC, you will have to flash a USB drive. This drive can be used as a live environment, allowing you to try Lakka on your hardware without installing it. The drive can also be used to install Lakka on your PC, but does not support dual boot so you'd better use a dedicated machine like a NUC.

## Cubieboard2 and Cubietruck (MALI)

RetroArch works on the Cubieboard2 and Cubietruck. However, the bad quality of MALI GLES userspace drivers provided by these platforms make it a bad choice for gaming. Lakka is being ported to these boards anyway. There is still a bug preventing to use the XMB like menu. But games are playable.

## WandBoard and Cubox-i (Vivante)

Support for Vivante GPU has been added very recently. We are currently porting Lakka to WandBoard Quad, and the result is promising. It can play PS1 games at full speed, but it's not yet the case for GBA games.

# Which systems are supported?

This table shows which platforms can be emulated on each of our supported hardware. Please note that the hardware of a PC can vary a lot.

|             |                 |Raspberry Pi     |Generic (PC)     |Cubieboard2/truck|WandBoard Quad   |
|-------------|-----------------|-----------------|-----------------|-----------------|-----------------|
|![Atari 2600](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Atari%202600.png)|Atari 2600 |Full speed       |Full speed      |Full speed       |Full speed       |
|![Vectrex](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Vectrex.png)|Vectrex |tbd              |tbd             |tbd              |tbd              |
|![Dinothawr](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Game.png)|Dinothawr |Full speed       |Full speed      |Full speed       |Full speed       |
||Doom |Full speed |Full speed |Full speed |Full speed |
|![NES](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Nintendo%20Entertainment%20System.png)|NES          |Full speed       |Full speed      |Full speed       |Full speed       |
|![SuperNES](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Super%20Nintendo%20Entertainment%20System.png)|SuperNES     |Almost full speed|Full speed      |Almost full speed|Full speed       |
|![PC Engine](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/PC%20Engine.png)|PCEngine     |Full speed       |Full speed      |Full speed       |Full speed       |
|![PC Engine PCE-CD](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/PC%20Engine%20PCE-CD.png)|PCEngine CD  |Almost full speed|Full speed      |Full speed       |Full speed       |
|![Atari Lynx](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Atari%20Lynx.png)|Atari Lynx   |Full speed       |Full speed      |Full speed       |Full speed       |
|![Master System](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Master%20System.png)|Master System|Full speed       |Full speed      |Full speed       |Full speed       |
||Game Gear    |tbd              |tbd             |tbd              |tbd              |
|![Mega Drive](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Mega%20Drive.png)|Mega Drive   |Full speed       |Full speed      |Full speed       |Full speed       |
|![Mega Drive](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Mega%20Drive.png)|Sega 32X     |tbd              |Not supported   |tbd              |Full speed       |
|![Mega Drive](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Mega%20Drive.png)|Sega CD      |tbd              |tbd             |tbd              |tbd              |
|![Game Boy](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Game%20Boy.png)|Game Boy     |Full speed       |Full speed      |Full speed       |Full speed       |
|![Game Boy Color](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Game%20Boy%20Color.png)|Game Boy Color|Full speed       |Full speed      |Full speed       |Full speed       |
|![Game Boy Advance](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Game%20Boy%20Advance.png)|Game Boy Advance|Not supported    |Full speed      |tbd              |Too slow         |
|![Nintendo DS](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Nintendo%20DS.png)|Nintendo DS |Not supported    |Full speed      |tbd              |tbd              |
||MAME         |Slow             |Full speed      |tbd              |tbd              |
||FB Alpha     |Slow             |Full speed      |Full speed       |Full speed       |
|![FFmpeg](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/FFmpeg.png)|FFmpeg       |Can play music   |Can play video  |tbd              |tbd              |
|![DOS](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/DOS.png)|DOS          |Not supported    |Full speed      |tbd              |tbd              |
|![Virtual Boy](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Virtual%20Boy.png)|Virtual Boy |Not supported    |tbd             |tbd              |tbd              |
|![WonderSwan Color](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/WonderSwan%20Color.png)|WonderSwan Color |Not supported    |tbd             |tbd              |tbd              |
||Atari ST |Not supported    |tbd             |tbd              |tbd              |
|![Neo Geo Pocket (Color)](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Neo%20Geo%20Pocket%20(Color).png)|Neo Geo Pocket|Not supported    |Full speed      |tbd              |Full speed       |
|![PC-FX](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/PC-FX.png)|PC-FX         |Not supported    |Full speed      |tbd              |Too slow         |
|![PlayStation](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/PlayStation.png)|PlayStation  |Not supported    |Full speed      |tbd              |Full speed       |
|![Nintendo 64](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Nintendo%2064.png)|Nintendo 64  |Not supported    |Full speed      |tbd              |tbd              |
|![Cave Story](https://raw.githubusercontent.com/libretro/retroarch-assets/master/lakka/flatui/64/Cave%20Story%20game%20engine.png)|Cave Story   |Full speed       |Full speed      |tbd              |Full speed       |

# Joypads

This is the list of joypads supported by Lakka. These joypads will be automatically configured when plugged. Other joypads may work, but you will have to do the input configuration yourself.

This list may be outdated, please refer to this page for the most up-to-date information https://github.com/lakkatv/retroarch-joypad-autoconfig

If your joypad is not in this list, you can use `retroarch-joyconfig -a` in an ssh session to generate a configuration file and send it to us by mail or pull request.

| Photo | Name                          | Comment |
|-------|-------------------------------|---------|
| ![photo](http://fr.titaninteractif.com/wp-content/uploads/2009/07/xbox360controller.jpg) | Wired Microsoft X-Box 360 pad | The bluetooth version is not supported, even with the wire) |
| ![photo](http://i.walmartimages.com/i/p/00/71/17/19/80/0071171980500_300X300.jpg) | Sony PS3 Controller | You need to press the central button once before it starts working |
| ![photo](http://blogosquare.com/wp-content/uploads/2012/03/gamepad.png) | DraginRise Generic USB Joystick (Freebox) | No central button |
| ![photo](http://ecx.images-amazon.com/images/I/41UHdJhFJLL._SY300_.jpg) | Thrustmaster Dual Trigger 3-in-1 | No central button |
| ![photo](http://ecx.images-amazon.com/images/I/31MBWFP42ZL._SY300_.jpg) | Logitech Dual Action | No central button |
| ![photo](http://prohardver.hu/dl/upc/2009-10/235284_1.jpg) | SAITEK P880 | |
| ![photo](http://media.ldlc.com/ld3/300/2002/LD0000451440.jpg) | THRUSTMASTER FireStorm Dual Analog 2  | No central button |

Joypads with no central button can use a L3+R3 combo to trigger the menu.