## Pairing the controller

Start bluetooth service

    systemctl start bluetooth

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