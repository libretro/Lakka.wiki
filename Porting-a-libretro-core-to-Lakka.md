Most of the existing libretro cores are listed [here](https://github.com/libretro/libretro-super/tree/master/dist/info).
The libretro cores we already ported are listed [here](https://github.com/Niouby/Lakka/tree/lakka/packages/RPi-Lakka).

You have to read this before porting cores to Lakka : https://github.com/lakkatv/Lakka/wiki/Compiling%20Lakka

This [commit](https://github.com/lakkatv/Lakka/commit/ebf0843ecddb2312d562e3e6eb75852c663faa10) is a showcase. It adds the mednafen_pce core to Lakka.

Reading the other packages should give you enough knowledge to start porting cores.

If you need to rebuild a certain package, you have to remove it from:
* sources/packagename
* build*/packagename*
* build*/.stamps/packagename