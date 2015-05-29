## RetroArch has many graphical interfaces

RetroArch has more than one graphical interface. These are refered as *menu drivers*. You can switch to alternate menu drivers. The historical one is called *rgui* and is the most full featured when it comes to edit the configuration options.

The menu drivers you can find in Lakka are:

  * **rgui** - The old grey and green menu, works well on low performance devices, able to edit every settings
  * **glui** - A rewrite of rgui using GL and true fonts, able to edit every settings
  * **lakka** - Our ps3-like menu, not able to edit all settings, legacy code
  * **xmb** - A rewrite of lakka menu, trying to be feature complete, in active development

As of 08/04/2015, our latest release use an old version of RetroArch with *lakka* as default and an unusable *xmb*, our nightly builds use a recent version of RetroArch with a capable *xmb* as default.

## Switching menu drivers

Go to **Settings->Driver settings->Menu Driver**, switch to the menu driver of your choice, then **Restart RetroArch** to have this setting applied.
