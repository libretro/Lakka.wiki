## Foxconn Intel Nettop
This may apply to other small pc's with multiple video outputs as well. This atom powered nettop has both a VGA and an HDMI port. However, it defaults to using the HDMI port. This must be changed if you want to use the VGA port.

Log in via ssh or console and run this command to list the available video outputs:

    for p in /sys/class/drm/*/status; do con=${p%/status}; echo -n "${con#*/card?-}: "; cat $p; done

On my system, this outputs the following:

    LVDS-1: connected
    VGA-1: connected

The LVDS-1 output is the HDMI, but it shows connected even though it's unplugged. The solution is to disable the output via a kernel cmdline option.

Remount the /flash mount r/w:

    mount -o remount,rw /flash

Edit the file /flash/extlinux.conf with nano:

    nano /flash/extlinux.conf

Find the line that starts with "APPEND" and add "video=LVDS-1:d" to the end. Replace LVDS-1 with whichever video output you want to disable. It should look something like this:

    DEFAULT linux
    PROMPT 0
    
    LABEL linux
     KERNEL /KERNEL
     APPEND boot=LABEL=System disk=LABEL=Storage  ssh vt.global_cursor_default=0 loglevel=2 video=LVDS-1:d

Save the file, then remount /flash r/o:

    mount -o remount,ro /flash

Then reboot.