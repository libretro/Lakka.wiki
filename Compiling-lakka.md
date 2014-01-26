You need linux plus developper packages (base-devel on Arch, build-essential on Debian).

You will also need a local http server to host Lakka packages.

## Building Lakka the first time

First, clone Lakka

```
$ git clone https://github.com/Niouby/Lakka.git
```

You can now execute all the mkpkg scripts needed by Lakka. They are located in tools/mkpkg/
These script will git clone the sources and create a tar.xz.
You can find the list of needed packages in PKG_DEPENDS in the [meta package](https://github.com/Niouby/Lakka/blob/lakka/packages/RPi-Lakka/meta)
Once done, you can move the resulting archives to your local http folder.

```
$ ./Lakka/tools/mkpkg/mkpkg_retroarch
$ ./Lakka/tools/mkpkg/mkpkg_retroarch-joypad-autoconfig
$ ./Lakka/tools/mkpkg/mkpkg_gambatte
$ # and so on
$ mv *.tar.xz /ush/share/nginx/www/
```

You can now launch make

```
$ cd Lakka
$ PROJECT=RPi-Lakka ARCH=arm make release -j4 # adapt -j to your cpu
```

It takes a lot of time, you can go grab a coffee or two :)  
If the build fails, try to figure out wich package is missing, install it, and make again.

You will find the result in ./target

```
$ cd target
$ tar xf OpenELEC-RPi-Lakka.arm-devel-*.tar
```

## Creating a Lakka SD card

The script create_sdcard will create the requiered partitions on your sdcard and copy the kernel and filesystem. You will need the packages *parted*, *dosfstools* and *e2fsprogs*.

```
$ cd OpenELEC-RPi-Lakka.arm-devel-*
$ sudo ./create_sdcard /dev/sdX # Where /dev/sdX is your sdcard device
```

If everything worked fine, you will see this kind of output

```
#########################################################
#                                                       #
#             OpenELEC.tv USB Installer                 #
#                                                       #
#########################################################
#                                                       #
#     This will wipe any data off your chosen drive     #
# Please read the instructions and use very carefully.. #
#                                                       #
#########################################################
checking MD5 sum...
target/KERNEL: Réussi
target/SYSTEM: Réussi
umount: /dev/sdb : non monté
umount: /dev/sdb1 : non monté
umount: /dev/sdb2 : non monté
writing new disklabel on /dev/sdb (removing all partitions)...
creating partitions on /dev/sdb...
marking partition active...
telling kernel we have a new partition table...
creating filesystem on /dev/sdb1...
mkfs.fat 3.0.24 (2013-11-23)
mkfs.fat: warning - lowercase labels might not work properly with DOS or Windows
creating filesystem on /dev/sdb2...
mke2fs 1.42.8 (20-Jun-2013)
Étiquette de système de fichiers=Storage
Type de système d'exploitation : Linux
Taille de bloc=4096 (log=2)
Taille de fragment=4096 (log=2)
« Stride » = 0 blocs, « Stripe width » = 0 blocs
111104 i-noeuds, 443648 blocs
22182 blocs (5.00%) réservés pour le super utilisateur
Premier bloc de données=0
Nombre maximum de blocs du système de fichiers=457179136
14 groupes de blocs
32768 blocs par groupe, 32768 fragments par groupe
7936 i-noeuds par groupe
Superblocs de secours stockés sur les blocs : 
	32768, 98304, 163840, 229376, 294912

Allocation des tables de groupe : complété                        
Écriture des tables d'i-noeuds : complété                        
Création du journal (8192 blocs) : complété
Écriture des superblocs et de l'information de comptabilité du système de
fichiers : complété

mounting partition /dev/sdb1 ...
creating bootloader configuration...
copying files to /tmp/openelec_install...
syncing disk...
unmounting partition /tmp/openelec_install ...
cleaning tempdir...
...installation finished
```

If not, make sure your sdcard is not physicaly locked, and retry the last step.

Once done, you can remount your sdcard partitons and create a folder called _roms_ in your _Storage_ partition and put some ROMs inside.

```
$ cd /run/media/kivutar/Storage
$ sudo mkdir roms
$ sudo cp ~/roms/* ./roms/
```

Your sdcard is ready, you can boot your RPi and enjoy Lakka :)

## Upgrading your Lakka build

If some time passed and you want to rebuild from newer sources

```
$ cd Lakka
$ git pull
$ rm -rf target build*
$ PROJECT=RPi-Lakka ARCH=arm make release -j4
```

But if you just want to rebuild a particular package, for example a package you are trying to port to Lakka, you can just remove it like this and rebuild.

```
$ rm -rf build*/yourpackage*/ build*/.stamps/yourpackage*/
$ PROJECT=RPi-Lakka ARCH=arm make release -j4
```