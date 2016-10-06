Warning: THIS GUIDE IS STILL UNDER DEVELOPMENT

This Wii Remote guide is based on the [Wireless DualShock guide](Wireless-Dualshock) which may also be useful until the Wii Remote guide is complete.

## Enabling bluetooth

You can enable bluetooth in **Settings → Services**. If it doesn't work, you can use the command line interface:

Enable and start bluetooth service

    touch /storage/.cache/services/bluez.conf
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
