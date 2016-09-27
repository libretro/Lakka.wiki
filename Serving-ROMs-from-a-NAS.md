This process requires [access to the Lakka commandline](http://www.lakka.tv/doc/Accessing-Lakka-command-line-interface/) and is also only recommended for those comfortable working in a Linux shell environment.

## Mounting a Windows/CIFS/Samba share

Create the mount point folder:

    mkdir /storage/roms/nas

Create a script called **autostart.sh**

    nano /storage/.config/autostart.sh

Save and exit: `CTRL+O` then `Enter` to save, then `CTRL+X` to exit

Add this content, replacing placeholders with your share and login information:

    #!/bin/sh
    (sleep 5;
    mount -t cifs -o username=myusername,password=mypassword,rw //<IP Address>/<NameofShare> /storage/roms/nas;
    )&

Make the script executable:

    chmod +x /storage/.config/autostart.sh

Execute the script

    /storage/.config/autostart.sh

then wait 5 seconds

Check that the mount was successful:

    mount | grep cifs

If the mount was successful, the volume will be mounted automatically from now on at boot.

## Mounting an NFS share

Create the mount point folder:

    mkdir /storage/roms/nas

Create a script called **autostart.sh**:

    nano /storage/.config/autostart.sh

Save and exit: `CTRL+O` then `Enter` to save, then `CTRL+X` to exit

Add this content, replacing placeholders with your share and login information:

    #!/bin/sh  
    (sleep 5;   
    mount -t nfs <IP Address>:/roms /storage/roms/nas -o nolock; 
    )&

Make the script executable:

    chmod +x /storage/.config/autostart.sh

Execute the script

    /storage/.config/autostart.sh

then wait 5 seconds

Check that the mount was successful:

    mount | grep nfs

If the mount was successful, the volume will be mounted automatically from now on at boot.