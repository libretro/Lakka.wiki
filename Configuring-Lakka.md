You can configure Lakka using the graphical interface. Please note that some settings (such as menu driver switching) needs a restart of Retroarch. To restart RetroArch, you can just use the *Quit RetroArch* entry in the menu. There is a service in Lakka that will restart RetroArch automatically.

Or you can also edit the configuration file by hand, while connected using SSH. To edit the configuration file, you need to stop the service first:

    systemctl stop retroarch

Then edit the config file:

    nano .config/retroarch/retroarch.cfg

Then start retroarch using the service:

    systemctl start retroarch

Or launch it manually (usefull to get a log):

    retroarch

Finally, you can also configure Lakka by mounting your SD card or USB key on your PC, and editing the configuration file with a text editor.

## Menu driver

RetroArch has more than one graphical interface. These are refered as *menu drivers*. You can switch to alternate menu drivers. The historical one is called *rgui* and is the most full featured when it comes to edit the configuration options.

## Input settings

When you plug a joypad into your Lakka box, RetroArch will try to match its product_id/vendor_id pair to one of the config files stored in `/etc/retroarch-joypad-autoconfig`.

Those config files are maintained in this git repository: <https://github.com/libretro/retroarch-joypad-autoconfig/tree/master/udev>

When you plug your joypad, you will see a yellow message on your TV if it is supported.

If your joypad is not recognized by Lakka, you have two choice. One is to use the *rgui* interface to configure your joypad into the input section. The other choice is to generate a configuration file for your joypad, and contribute it to the repository. This last choice is the best in long term, because your joypad will then be supported for all platforms and available to all other Lakka users.

To generate a config file for your joypad, first make sure it is recognised by the kernel:

    lsusb

Then use this command to generate the config file, and follow the instruction:

    retroarch-joyconfig -a randomname.cfg

You can add the vid/pid as base 10 intergers (convert the base 16 integers provided by lsusb)
If your joypad has a central button, you can bind it to *input_menu_toggle_btn*
See this file as example: <https://github.com/libretro/retroarch-joypad-autoconfig/blob/master/udev/Microsoft_X-Box_360_pad.cfg>

## Video settings

### Resolution

TODO

### Vsync

Vertical synchronization means that RetroArch will try to sync with your TV/monitor refresh rate. This option is usefull to reduce/suppress tearing. It is enabled by default on all Lakka images.

However, some TVs send a wrong refresh rate to Lakka, and this can result in slow video. In these special case, you will want to set *video_vsync* to false.

### Threaded video driver

Using threaded video can result in a big performance improvement on systems with more than one processor core. For this reason, it is enabled by default on all Lakka images.

## Audio settings

Configuring audio becomes tricky on devices with more than one audio cards. Some boards like  Cubieboard2, Banana Pi, Cuboxi, or Hummingboard have two or three audio cards. For example, on Cubieboard2, the first card *hw:0,0* will output through jack, while the second card *hw:0,1* will output through HDMI.

Generic PCs can have even more.

Lakka can use only one of these cards at a time. So if you get no sound, it means you need to switch to another card.

### Listing your audio cards

To list those cards, you have to connect via SSH and type one of these commands:

    aplay -L

You will get this kind of output:

    null
        Discard all samples (playback) or generate zero samples (capture)
    pulse
        PulseAudio Sound Server
    default
        Default ALSA Output (currently PulseAudio Sound Server)
    sysdefault:CARD=PCH
        HDA Intel PCH, CS4206 Analog
        Default Audio Device
    front:CARD=PCH,DEV=0
        HDA Intel PCH, CS4206 Analog
        Front speakers
    surround21:CARD=PCH,DEV=0
        HDA Intel PCH, CS4206 Analog
        2.1 Surround output to Front and Subwoofer speakers
    surround40:CARD=PCH,DEV=0
        HDA Intel PCH, CS4206 Analog
        4.0 Surround output to Front and Rear speakers
    surround41:CARD=PCH,DEV=0
        HDA Intel PCH, CS4206 Analog
        4.1 Surround output to Front, Rear and Subwoofer speakers
    surround50:CARD=PCH,DEV=0
        HDA Intel PCH, CS4206 Analog
        5.0 Surround output to Front, Center and Rear speakers
    surround51:CARD=PCH,DEV=0
        HDA Intel PCH, CS4206 Analog
        5.1 Surround output to Front, Center, Rear and Subwoofer speakers
    surround71:CARD=PCH,DEV=0
        HDA Intel PCH, CS4206 Analog
        7.1 Surround output to Front, Center, Side, Rear and Woofer speakers
    hdmi:CARD=PCH,DEV=0
        HDA Intel PCH, HDMI 0
        HDMI Audio Output
    hdmi:CARD=PCH,DEV=1
        HDA Intel PCH, HDMI 1
        HDMI Audio Output
    hdmi:CARD=PCH,DEV=2
        HDA Intel PCH, HDMI 2
        HDMI Audio Output

### Setting audio_device

The config key for the audio device is *audio_device*. You can set it manually, or use the graphical interface and a USB keyboard to set it. For example:

    audio_device = "hdmi:CARD=PCH,DEV=0"

### RPi HDMI to VGA adaptor

If you are using a HDMI to vga adaptor on a Raspberry Pi 1 or 2 and you want to use the jack output for the sound you have to write in "config.txt" on the first partition : 

    hdmi_ignore_edid_audio=1

So the board'll not use the hdmi sound output.

## Wifi

See the connmanctl tutorial here <https://wiki.archlinux.org/index.php/Connman>

## Timezone

Using command line:

    nano .config/autostart.sh

and 

    #!/bin/sh
    (sleep 20; \
    ntpdate pool.ntp.org; \
    export TZ="Europe/Helsinki" \
    )&

## Netplay

TODO
