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

 [1]: irc://irc.freenode.net/bumblebee
 [2]: http://www.acpi.info/spec.htm
