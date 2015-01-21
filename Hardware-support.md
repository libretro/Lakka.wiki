## Computers

### Raspberry Pi (VideoCore)

Works well, but poor performance. Means less cores can run at full speed. Non playable cores are removed from the build. Lakka on Raspberry is very straightforward to setup, you just have to flash a SD card and boot.

### Generic PC (Intel/Nvidia/Radeon)

Works well too, performance depends on your hardware. ATI, Nvidia and Intel 
graphic cards should work. If you have to choose, choose Intel HD graphics for now. 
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

Support for Vivante GPU has been added very recently. We have ported Lakka to 
WandBoard Quad, but this port is abandonned for now. However, the Hummingboard 
and the Cubox-i are well supported. It can play PS1, Arcade and GBA games at 
full speed.

### Amlogic: ODROID-C1 (Mali-450)

Comming soon.

## Which systems are supported?

This table shows which platforms can be emulated on each of our supported hardware.  
Please note that the hardware of a PC can vary a lot, and performance accordingly.

|                 |Raspberry Pi     |Generic (PC)     |A20              |i.MX6 i2ex       |
|-----------------|-----------------|-----------------|-----------------|-----------------|
|Atari 2600       |Full speed       |Full speed       |Full speed       |Full speed       |
|Atari 7800       |Too slow         |Full speed       |tbd              |tbd              |
|Vectrex          |Full speed       |Full speed       |Full speed       |Full speed       |
|Dinothawr        |Full speed       |Full speed       |Full speed       |Full speed       |
|Doom             |Full speed       |Full speed       |Full speed       |Full speed       |
|NES              |Full speed       |Full speed       |Full speed       |Full speed       |
|SuperNES         |Almost full speed|Full speed       |Almost full speed|Full speed       |
|PCEngine         |Full speed       |Full speed       |Full speed       |Full speed       |
|PCEngine CD      |Almost full speed|Full speed       |Full speed       |Full speed       |
|Atari Lynx       |Full speed       |Full speed       |Full speed       |Full speed       |
|Master System    |Full speed       |Full speed       |Full speed       |Full speed       |
|Game Gear        |tbd              |tbd              |tbd              |tbd              |
|Mega Drive       |Full speed       |Full speed       |Full speed       |Full speed       |
|Sega 32X         |tbd              |Not supported    |tbd              |Full speed       |
|Sega CD          |tbd              |tbd              |tbd              |tbd              |
|Game Boy         |Full speed       |Full speed       |Full speed       |Full speed       |
|Game Boy Color   |Full speed       |Full speed       |Full speed       |Full speed       |
|Game Boy Advance |Almost full speed|Full speed       |Full speed       |Full speed       |
|Nintendo DS      |Not supported    |Full speed       |tbd              |tbd              |
|MAME             |Too slow         |Full speed       |tbd              |tbd              |
|FB Alpha         |Slow             |Full speed       |Full speed       |Full speed       |
|FFmpeg           |Can play music   |Can play video   |tbd              |tbd              |
|DOS              |Not supported    |Full speed       |tbd              |tbd              |
|Virtual Boy      |Not supported    |tbd              |tbd              |tbd              |
|WonderSwan Color |Not supported    |tbd              |tbd              |tbd              |
|Neo Geo Pocket   |Not supported    |Full speed       |tbd              |Full speed       |
|PC-FX            |Not supported    |Full speed       |tbd              |Too slow         |
|PlayStation      |Not supported    |Full speed       |Full speed       |Full speed       |
|Nintendo 64      |Not supported    |Full speed       |Slow             |Slow             |
|Cave Story       |Full speed       |Full speed       |Full speed       |Full speed       |
|PSP              |tdb              |Full speed       |tbd              |Slow             |
|3DO              |Too slow         |Full speed       |Too slow         |Too slow         |

## Joypads

This is the list of joypads supported by Lakka. These joypads will be 
automatically configured when plugged. Other joypads may work, but you will have
to do the input configuration yourself.

This list may be outdated, please refer to this page for the most up-to-date
information
<https://github.com/libretro/retroarch-joypad-autoconfig/tree/master/udev>

If your joypad is not in this list, you can use `retroarch-joyconfig -a` in an
ssh session to generate a configuration file and send it to us by mail or pull
request.

|       | Name                          | Comment |
|-------|-------------------------------|---------|
| ![photo](http://fr.titaninteractif.com/wp-content/uploads/2009/07/xbox360controller.jpg) | Wired Microsoft X-Box 360 pad | The wireless version require a proprietary dongle |
| ![photo](http://i.walmartimages.com/i/p/00/71/17/19/80/0071171980500_300X300.jpg) | Sony PS3 Controller | You need to press the central button once before it starts working |
| ![photo](http://blogosquare.com/wp-content/uploads/2012/03/gamepad.png) | DraginRise Generic USB Joystick (Freebox) | No central button |
| ![photo](http://ecx.images-amazon.com/images/I/41UHdJhFJLL._SY300_.jpg) | Thrustmaster Dual Trigger 3-in-1 | No central button |
| ![photo](http://ecx.images-amazon.com/images/I/31MBWFP42ZL._SY300_.jpg) | Logitech Dual Action | No central button |
| ![photo](http://prohardver.hu/dl/upc/2009-10/235284_1.jpg) | SAITEK P880 | |
| ![photo](http://media.ldlc.com/ld3/300/2002/LD0000451440.jpg) | THRUSTMASTER FireStorm Dual Analog 2  | No central button |

Joypads with no central button can use a L3+R3 combo to trigger the menu.