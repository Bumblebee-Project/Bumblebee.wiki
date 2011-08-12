## Why was power management (ACPI calls) removed?
Power management has temporary been removed because Bumblebee did the wrong ACPI
calls in order to turn the card off and on. This had some side-effects:

- "FATAL: Error inserting nvidia_current (.../nvidia-current.ko): No such device"
  errors on loading the nvidia module
- Hang during booting, shutdown or suspend
- BIOS settings which appears to be modified
- Other operating systems not recognizing the graphics card anymore

In a future release, Power Managament might be added back again after some research.

Below is a story which may make you understand better why our ACPI calls were
wrong. It has been copied from a conversation on [#bumblebee on Freenode][1].
As one of the developers said about the present state of power management under bumblebee:

**Lekensteyn**

> Okay, let's assume a building with windows, those windows are dirty and needs to be cleaned, otherwise you won't see the sun. Now, someone decided to use a rock to clean the window, different things may happen:

> * the window gets scratched and it even gets more darky
> * the window breaks and the sun can shine

> In the first case, you'll notice it. That's the "Module not found" horror and suspend/locking issues. In the second case, you won't guess that anything is wrong because you achieved your goal: the sun shines. Anyway, the right solution is obviously cleaning the window with a cloth but not before the window is repaired, that's our current task...
</blockquote>

The current acpi_call methods are using a rock

 [1]: irc://irc.freenode.net/bumblebee