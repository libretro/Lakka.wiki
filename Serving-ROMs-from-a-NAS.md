This process requires [access to the Lakka commandline](http://www.lakka.tv/doc/Accessing-Lakka-command-line-interface/) and is also only recommended for those comfortable working in a Linux shell environment.

#### Mounting a Windows/CIFS/Samba share

1. Create the mount point folder: `mkdir /storage/roms/nas`
2. Create a script called **autostart.sh**: `nano /storage/.config/autostart.sh`
3. Save and exit: `CTRL+O` then `Enter` to save, then `CTRL+X` to exit
4. Add this content, replacing placeholders with your share and login information:

Content of autostart.sh:

    #!/bin/sh
    (sleep 5;
    mount -t cifs -o username=myusername,password=mypassword,rw //<IP Address>/<NameofShare> /storage/roms/nas;
    )&

5. Make the script executable: `chmod +x /storage/.config/autostart.sh`
6. Execute the script `/storage/.config/autostart.sh` then wait 5 seconds
7. Check that the mount was successful: `mount | grep cifs`
8. If the mount was successful, the volume will be mounted automatically from now on at boot.

#### Mounting an NFS share

1. Create the mount point folder: `mkdir /storage/roms/nas`
2. Create a script called **autostart.sh**: `nano /storage/.config/autostart.sh`
3. Save and exit: `CTRL+O` then `Enter` to save, then `CTRL+X` to exit
4. Add this content, replacing placeholders with your share and login information:

Content of autostart.sh:

    #!/bin/sh  
    (sleep 5;   
    mount -t nfs <IP Address>:/roms /storage/roms/nas -o nolock; 
    )&

5. Make the script executable: `chmod +x /storage/.config/autostart.sh`
6. Execute the script `/storage/.config/autostart.sh` then wait 5 seconds
7. Check that the mount was successful: `mount | grep nfs`
8. If the mount was successful, the volume will be mounted automatically from now on at boot.