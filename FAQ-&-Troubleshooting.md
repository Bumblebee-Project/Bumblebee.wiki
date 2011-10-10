Work in progress. 

Developers: please add all you want and consider relevant, please use references whenever possible.

### What is Bumblebee?

Bumblebee is a effort to make [Nvidia Optimus][1] enabled laptops work in GNU/Linux systems. Such feature involves two graphics cards with two different power consumption profiles plugged in a layered way sharing a single framebuffer.
[1]: http://www.nvidia.com/object/optimus_technology.html

#### Where the name comes from?

### How it works?

### I have a laptop with Nvidia card and an integrated graphics card, how can Bumblebee help me?

### How to know if my graphics card is supported?

### What can Bumblebee do for me?

### Ok, I'm sold, how can I install Bumblebee?

### I didn't like it, how can I uninstall Bumblebee?

# TroubleShooting

## I got this message: "X server not available..."
This error means the second X server was unable to run. You need to check the Xorg log file `/var/log/Xorg.$DISPLAY.log`, where `$DISPLAY` is the display number assigned to Bumblebee (`8` by default).

#### Invalid ConnectedMonitor request
Checking the Xorg log file you may come across lines like this:

````
XX.XXX NVIDIA(GPU-0): Invalid ConnectedMonitor request; request was for 'DFP-0', but
XX.XXX NVIDIA(GPU-0): the valid display devices are 'CRT-0'.
````

This one is known and is machine specific. Note that both `DFP-0` and `CRT-0` strings may vary. Long story short: You need to change the 'fake' monitor in your bumblebee xorg configuration file (`/etc/bumblebee/xorg.conf.nvidia`). To do so run:

````Shell
$ sudo gedit /etc/bumblebee/xorg.conf.nvidia
````

Then Look for a line like:

````
...
Section "Device"
...
    Option "ConnectedMonitor" "DFP"
...
EndSection
````

And change it to:

````
...
Section "Device"
...
    Option "ConnectedMonitor" "CRT"
...
EndSection
````