## Why was power management (ACPI calls) initially removed?
Power management was temporary removed because Bumblebee was using wrong ACPI
calls in order to turn the card off and on. This had some side-effects:

- "FATAL: Error inserting nvidia_current (.../nvidia-current.ko): No such device"
  errors on loading the nvidia module
- Hang during booting, shutdown or suspend
- BIOS settings which appears to be modified
- Other operating systems not recognizing the graphics card anymore

Below is a story which may make you understand better why our ACPI calls were
wrong. It has been copied from a conversation on [#bumblebee on Freenode][1].
As one of the developers said about the present state of power management under bumblebee:

**Lekensteyn**

> Okay, let's assume a building with dirty windows. You'd like to see more sun
> and therefore asks a worker to hire someone to get that job done. The worker
> has never learnt how to clean a dirty window properly, but guess that a rock
> might be the right way to do it. He asks a kid to try cleaning the window
> with a rock. Now, different things may happen:
>
> * the window gets scratched and it even gets more darky
> * the window breaks and nothing blocks the sun anymore
>
> In the first case, it has gotten worse. That's the "Module not found" horror
> and suspend/ lock up issues. In the second case, you won't guess that something
> is wrong because you achieved your goal: the sunshine is better. Anyway, the
> right solution is obviously cleaning the window with a cloth but not before the
> window is repaired, which is our current task.

The ACPI call methods are rocks and "you" is you (surprise!). The kid is just a
messenger, the `acpi_call` module. That worker is the Bumblebee developer team.

We need to learn about ACPI which can be done by reading the [ACPI spec][2]
(731 pages) and analysing .dsl files.

## What about now ?

Starting with 2.4, we added back support for Power Management. But it is still a potential risk, and we will not give support if you experience problem with it at the moment.
All above problems can still occur, although we make things more secure, so unless you're using very bad calls, that should be quite OK.
If you understand all the above and still want to enable Power Management, then follow this guide.

### Install `acpi_call` kernel module
You will need to install `acpi_call` module for your system.

**Ubuntu:** available on the PPA. To install it, run:  
`sudo apt-get install acpi-call-tools`

**Arch Linux:** AUR package: https://aur.archlinux.org/packages.php?ID=39470

### Set the calls
In the bumblebee configuration directory (i.e. `/etc/bumblebee/`), create `cardon` and `cardoff` files (i.e. `/etc/bumblebee/cardon` and `/etc/bumblebee/cardoff`) which should contain the calls to enable and disable the card, respectively. Each line should contain one call only, comments are not allowed.

Write your calls like that in those files (one per line) and nothing else or you will face errors :
###### Example `cardon`
````
\_SB.PCI0.PEG0.GFX0_ON
````
###### Example `cardoff`
````
\_SB.PCI0.RP00.VGA._DSM {0x01,0x02} 0x03 0x04 {0x1,0x0,0x0,0x3}  
\_SB.PCI0.RP00.VGA._PS3
````
_**Note:** These calls are example ones and are not expected to work on any device_
After inserting these calls, you need to enable power management by replacing `ENABLE_POWER_MANAGEMENT=N` with `ENABLE_POWER_MANAGEMENT=Y` in `/etc/bumblebee/bumblebee.conf`.

You may found some calls here (untested and untrusted):  
http://hybrid-graphics-linux.tuxfamily.org/index.php?title=ACPI_calls

### Bumblebee configuration
Edit the file `bumblebee.conf` and set `ENABLE_POWER_MANAGEMENT=Y`. You should also set `STOP_SERVICE_ON_EXIT=Y`.

See [[ACPI]] and [[ACPI for Developers]] for more information.

After that, reboot (or restart daemon) to apply changes.

 [1]: irc://irc.freenode.net/bumblebee
 [2]: http://www.acpi.info/spec.htm
