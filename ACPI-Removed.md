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
([webchat][2])

    Enverex      | Ah. I'm still wondering how much difference it'll make to my 
                   battery life...
    Beta___      | Lekensteyn: great :) but what is acpi_call doing wrong at this 
                   moment?
    Beta___      | I know there are some issues with the card after suspend, and 
                   it is not always working
    Beta___      | But do are they using not all the corrent parameters?
    Lekensteyn   | okay, let's assume a buildng with windows
    Lekensteyn   | those windows are dirty and needs to be cleaned, otherwise you 
                   won't see the sun
    Lekensteyn   | now, someone decided to use a rock to clean the window
    Lekensteyn   | different things may happen:
    Lekensteyn   | 1. the window gets scratched and it even gets more darky
    Lekensteyn   | 2. the window breaks and the sun can shine
    Lekensteyn   | in the first case, you'll notice it. That's the "Module not 
                   found" horror and suspend / locking issues
    Lekensteyn   | in the second case, you won't guess that anything is wrong 
                   because you achieved your goal: the sun shines
    Beta___      | :D
    Beta___      | Oke thanks the info :)
    Lekensteyn   | anyway, the right solution is obviously cleaning the window 
                   with a cloth
    Lekensteyn   | but not before the window is repaired
    Lekensteyn   | that's our current task
    Beta___      | So from what I understand, acpi_call doesnt know what's doing
    Beta___      | and simply inject something in the acpi?
    Samsagax     | Beta___: excactly
    Samsagax     | acpi_call is a messenger nothing more
    Samsagax     | it will do what we tell it to
    Beta___      | Hmm, so it was just designed as test project?
    Lekensteyn   | Beta___: no, it was someone who was assigned with cleaning the 
                   window
    Lekensteyn   | i mean, with getting the sun shine brightier
    Beta___      | Samsagax: Oke, I understand now. acpi_call and switcheroo are 
                   doing the same, inject something in the acpi area


 [1]: irc://irc.freenode.net/bumblebee
 [2]: http://webchat.freenode.net/?channels=#bumblebee
