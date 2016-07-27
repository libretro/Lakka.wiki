When problems arise during the operation of Lakka, it can be helpful for the developers and other volunteers to have system log information in order to find a solution.

This page is intended to help users access logs and copy them to the forums and the github issue tracker. The information already found in [Accessing the Lakka Command Line Interface](Accessing-Lakka-command-line-interface) can be very helpful during this process as well. The following procedures assume that the user has logged into Lakka via SSH.

## Lakka system logs

Option A: Stop the `retroarch` service then restart it with this command: `systemctl stop retroarch.service ; retroarch -v`. The log will begin appearing via stdout in the terminal window where it can be copy-pasted to another location.

## Audio device logs
`aplay-L` delineates audio devices which have been detected by Lakka.

## Input device logs
Todo