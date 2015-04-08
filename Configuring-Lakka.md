You can configure Lakka using the graphical interface. Please note that some settings (such as menu driver switching) needs a restart of Retroarch. To restart RetroArch, you can just use the *Quit RetroArch* entry in the menu. There is a service in Lakka that will restart RetroArch automatically.

Or you can also edit the configuration file by hand, while connected using SSH. To edit the configuration file, you need to stop the service first:

    systemctl stop retroarch

Then edit the config file:

    nano .config/retroarch/retroarch.cfg

Then start retroarch using the service:

    systemctl start retroarch

Or launch it manually (usefull to get a log):

    retroarch

Finally, you can also configure Lakka by mounting your SD card or USB key on your PC, and editing the configuration file with a text editor.

## Menu driver

RetroArch has more than one graphical interface. These are refered as *menu drivers*. You can switch to alternate menu drivers. The historical one is called *rgui* and is the most full featured when it comes to edit the configuration options.
