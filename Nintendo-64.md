We are using two cores to emulate N64:

 * [Mupen64plus](https://wiki.libretro.com/index.php?title=Mupen64Plus)
 * Glupen64

Glupen64 is faster, and Mupen64plus is more accurate. Depending on the platform, we set one or the other as default.

## GFX plugins

Mupen64plus have many GFX plugins. It will default to glide64

 - glide64: hardware rendered, medium accuracy, medium speed
 - rice: hardware rendered, low accuracy, high speed (use this on RPi)
 - gln64: hardware rendered, low accuracy, high speed (broken on GLES2)
 - angrylion: software rendered, high accuracy, low speed

Switching the gfx plugin requires a content restart.

## HD

You can increase the internal and external resolution of the games in the core options. This also requires a content restart.