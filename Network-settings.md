## Wired

Lakka uses DHCP, so if you plug an ethernet wire in your board, it should automatically connect.

## Wifi

For now, the graphical interface of RetroArch does not allow to change the network settings, you will have to use the [command line interface](Accessing-Lakka-command-line-interface).

Scanning the network requires the `conmannctl` command.
```
$ connmanctl scan wifi
```

Once done, your Lakka Box should automatically connect on startup. If not, you way have to mark the service as *prefered*.