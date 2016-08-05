## THIS GUIDE IS STILL UNDER DEVELOPMENT ##
This Wii Remote guide is based on the [Wireless DualShock guide](Wireless-Dualshock) which may also be useful until the Wii Remote guide is complete.

**Note:** Under most circumstances, the only steps required are:

1. Start bluetooth in the **`Lakka Services`** menu 
2. Plug and unplug your controller
3. Lakka should now pair the controller automatically.

If automatic pairing does not succeed, please follow the following guide. All the following commands have to be executed on your Lakka box using the [Command Line Interface](Accessing-Lakka-command-line-interface)

## Enabling bluetooth

Enable and start bluetooth service

    systemctl enable bluetooth
    systemctl start bluetooth

Check that the service is **active**

    systemctl status bluetooth

    ● bluetooth.service - Bluetooth service
       Loaded: loaded (/usr/lib/systemd/system/bluetooth.service; enabled; vendor preset: enabled)
       Active: active (running) since Tue 2015-04-07 19:37:50 UTC; 1s ago
     Main PID: 489 (bluetoothd)
       Status: "Running"
       CGroup: /system.slice/bluetooth.service
               └─489 /usr/lib/bluetooth/bluetoothd

If you get this message

    ● bluetooth.service - Bluetooth service
       Loaded: loaded (/usr/lib/systemd/system/bluetooth.service; enabled; vendor preset: enabled)
       Active: inactive (dead)
    Condition: start condition failed at Tue 2015-04-07 19:35:48 UTC; 1min 59s ago
               ConditionPathExists=/storage/.cache/services/bluez.conf was not met

it means you have to create the config file, and restart the service

    touch /storage/.cache/services/bluez.conf
    systemctl start bluetooth

## Pairing the controller

Launch ``bluetoothctl``

    bluetoothctl

A bluetooth prompt will appear. Type the following: 

    agent on
    default-agent
    power on
    discoverable on
    pairable on
    scan on
## Common issues

  * Make sure the battery on the controller is charged.

## Configuring the controller

If the autoconfiguration does not work, you can manually configure your Wii controller. 

## Make changes survive a reboot

If you had to type **power on** in bluetoothctl earlier, you will have to do this every time you reboot the system.

A simple way to avoid this is to write a udev rule. Create a file:

    nano .config/udev.rules.d/bluetooth.rules

Then put

    # Set bluetooth power up
    ACTION=="add", KERNEL=="hci0", RUN+="/usr/bin/hciconfig hci0 up"

Also, you should add the MAC address of each of your remote controllers in **/storage/.cache/services/bluez.conf**:

    HIDD_OPTIONS="--connect xx:xx:xx:xx:xx:xx --connect xx:xx:xx:xx:xx:xx"

This causes bluez to always try to connect to those controllers.

# Using a Wii Remote via a Mayflash DolphinBar

TODO