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

Launch bluetoothctl

    bluetoothctl

A bluetooth prompt will appear.

Press the playstation button and watch for connection and disconnection messages and copy the device address (something like 38:C0:96:56:4D:AA)

Wait for the lights stop blinking.

Now, type the following: 

    agent on
    default-agent
    discoverable on
    pairable on

If you get an error, you may have to type

    power on

and try again.

Hit the playstation button again and while it blinks type the following

    connect <device_addr>

Keep trying this command if you see device not available (it will loop between connected and disconnected) until you see something like the following

I usually keep pressing up + enter (repeating the last command)

    [CHG] Device <device_addr> Modalias: usb:v054Cp0268d0100
    [CHG] Device <device_addr> UUIDs:
           00001124-0000-1000-8000-00805f9b34fb
           00001200-0000-1000-8000-00805f9b34fb

Now trust the device

    trust <device_addr>

You're done

Next time you hit the Playstation button it will connect without asking anything else. 

## Configuring the controller

If the autoconfiguration does not work, you can manually configure your PS3 controller. You need to use the *rgui* menu driver to do this configuration for now. You can then switch back to *lakka*.

## Make changes survive a reboot

If you had to type `power on` in bluetoothctl earlier, you will have to do this every time you reboot the system.

A simple way to avoid this is to write a udev rule. Create a file:

    nano /etc/udev/rules.d/10-local.rules

Then put

    # Set bluetooth power up
    ACTION=="add", KERNEL=="hci0", RUN+="/usr/bin/hciconfig hci0 up"