First, due to hardware differences, not all machines may be suitable for a setup
with multiple monitors. This article tries to describe pointers to get started
and tries to help troubleshooting specific issues with dual monitor setups on
*Optimus laptops*. Your mileage may vary.

## Wiring
Optimus laptops have two video chips: an integrated Intel and a discrete nVidia
one. If the port (DisplayPort / HDMI / VGA) is wired to the Intel chip, you
do not need to do anything special to get external monitors to work.

When the port is wired into the nvidia chip, you can currently not expand the
screen over monitors. The monitor may still be used as extra screen (with no
desktop running on it) or to run the full desktop on it (with no output on the
Intel LVDS output, a.k.a. "the laptop display").

## Getting started with the nvidia chip
In order to use an external monitor through the nvidia chip, power management
must be disabled for this. Edit `/etc/bumblebee/bumblebee.conf` and change
`PmMethod=auto` to `PmMethod=none` (twice).

### extra screen
(blob only) In `/etc/bumblebee/bumblebee.conf`, change `KeepUnusedXServer=false`
to `KeepUnusedXServer=true`. Remove the `UseEDID` and
`Option "AutoAddDevices" "false"` lines in `/etc/bumblebee/xorg.conf.nvidia`.
Trigger a start of the X server with `optirun true`.

Before running an application on the external monitor, adjust the library
path if necessary (or remove it for `nouveau`) and run:
```
export DISPLAY=:8 LD_LIBRARY_PATH=/usr/lib/nvidia-current:$LD_LIBRARY_PATH
```
Then start your program at your choice (without optirun), it should show up on
the external monitor.
**TODO**

### Desktop on external monitor
When getting the desktop on the external monitor through the nvidia chip, the
laptop display will be unused. Because everything is rendered through the nvidia
chip, the nvidia card must stay on (see above for disabling PM) and the OpenGL
library path must be set to nvidia' libGL.so directory. Alternatively,
uninstall Bumblebee as it does currently not fully support external monitors.

Create `/etc/X11/xorg.conf` containing:
```
Section "ServerLayout"
    Identifier "Layout0"
EndSection

Section "Device"
    Identifier "Device1"
    Driver "nvidia"
    VendorName "NVIDIA Corporation"
    Option "NoLogo" "true"
    Option "ConnectedMonitor" "DFP"
EndSection
```
Change `DFP` to something else if necessary (e.g. `CRT`). For more details on
DFP/CRT, see https://github.com/Bumblebee-Project/Bumblebee/issues/21.

After creating the file, restart the X server or reboot. **Note for novice
users**: you may get a black screen which indicated failure, reboot into
recovery mode and remove configuration with `rm /etc/X11/xorg.conf`. Check
`/var/log/Xorg.0.log` or `/var/log/Xorg.0.log.old` for details.

## Troubleshooting
### Low resolution
* Make sure you do _not_ have Option "UseEDID" "false" in your bumblebee-xorg.conf

TODO
<!--...80.chars..............................................................-->

## Related
- https://github.com/Bumblebee-Project/Bumblebee/issues/122