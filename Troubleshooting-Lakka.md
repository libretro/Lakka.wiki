When problems arise during the operation of Lakka, it can be helpful for the developers and other volunteers to have system log information in order to find a solution.

When requesting help with a Lakka issue, please include:

1. A description of the problem
2. The hardware that you are using
3. A system log recorded when the problem occurs (if possible) along with any other logs that are relevant
3. If the issue involves emulator or ROM performance, the name of [the DAT which your ROM has been validated against](ROMs-and-BIOSes#rom-and-bios-requirements-table).

# Introduction to Lakka logs
The information found in [Accessing the Lakka Command Line Interface](Accessing-Lakka-command-line-interface) can be very helpful during this process as well. The following procedures assume that the user has logged into Lakka via SSH.

## Lakka system logs

Option A: Stop the `retroarch` service then restart it with this command: `systemctl stop retroarch.service ; retroarch -v`. The log will begin appearing via stdout in the terminal window where it can be copy-pasted to another location.

## Audio device logs
`aplay-L` delineates audio devices which have been detected by Lakka.

## Input device logs
Todo