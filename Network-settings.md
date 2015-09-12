## Wired

Lakka uses DHCP, so if you plug an ethernet wire in your board, it should automatically connect.

## Wifi

For now, the graphical interface of RetroArch does not allow to change the network settings, you will have to use the [command line interface](Accessing-Lakka-command-line-interface).

Connecting to the network requires the *conmannctl* command.
First enable the wifi interface:
```
# connmanctl enable wifi
```

##### Please Note
For protected access points, you will want to start interactive mode. For the remainder of the steps, omit the `connmanctl` command prefix. This should not be necessary for non-protected networks. 
```
connnmanctl
```

Start the agent (required by some wifi cards)
```
# connmanctl agent on
```

To scan the area for wifi networks run:
```
# connmanctl scan wifi
```

To list the wifi networks from the above scan run:
```
# connmanctl services
android-device-tether wifi_de65fr56325_524632863278
FBIDrone wifi_je86fe48321_532486348931
```

To connect to one of the wifi networks use the section starting with ‘wifi_’
```
# connmanctl connect wifi_de65fr56325_524632863278
```

You can now be on the network. Check it out by using *ip addr* or *connmanctl state*.

Once done, your Lakka Box should automatically connect on startup. If not, you way have to mark the service as *prefered*.