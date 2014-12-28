You need linux plus developper packages (base-devel on Arch, build-essential on Debian).

You will also need a local http server to host Lakka packages.

## Building Lakka the first time

First, clone Lakka

    $ git clone https://github.com/lakkatv/Lakka.git

You can now execute all the mkpkg scripts needed by Lakka. They are located in tools/mkpkg/  
These script will git clone the sources and create a tar.xz.  
You can find the list of needed packages in PKG_DEPENDS in the [meta package](https://github.com/lakkatv/Lakka/blob/lakka/packages/lakka/RPi/package.mk).  
Once done, you can move the resulting archives to your local http folder.

    $ ./Lakka/tools/mkpkg/mkpkg_retroarch
    $ ./Lakka/tools/mkpkg/mkpkg_retroarch-joypad-autoconfig
    $ ./Lakka/tools/mkpkg/mkpkg_gambatte
    $ # and so on
    $ mv *.tar.xz /ush/share/nginx/www/

You can now launch make

    $ cd Lakka
    $ PROJECT=RPi ARCH=arm make image # for the raspberry
    $ PROJECT=Generic ARCH=x86_64 make image # for 64 bits PCs
    $ PROJECT=Generic ARCH=i386 make image # for 32 bits PCs

It takes a lot of time, you can go grab a coffee or two :)  
If the build fails, try to figure out wich package is missing, install it, and make again.

You will find the result in ./target

    $ cd target
    $ ls -l

The .kernel and .system can be used to upgrade an existing Lakka system.
The .img.gz is the final result, it contains the image that can be flashed to an SD card or a USB pen drive.

Please follow this turorial to know how to flash Lakka on a drive : <http://www.lakka.tv/get>

## Upgrading your Lakka build

If some time passed and you want to rebuild from newer sources

    $ cd Lakka
    $ git pull
    $ rm -rf target build*
    $ PROJECT=RPi ARCH=arm make release -j4

But if you just want to rebuild a particular package, for example a package you are trying to port to Lakka, you can just remove it like this and rebuild.

    $ rm -rf build*/yourpackage*/ build*/.stamps/yourpackage*/
    $ PROJECT=RPi ARCH=arm make release -j4

