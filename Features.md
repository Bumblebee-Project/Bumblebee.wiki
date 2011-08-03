Bumblebee was originally designed to utilise the nvidia graphics card on Optimus laptops.

## Features

- Allow the use of the graphics card through VirtualGL (stable)
- Power saving by disabling the cards when not needed (unstable)

## Current goals

1. Stability. Our users may not always have enough time to debug a broken system, major changes should be discussed before applying. We should avoid Bumblebee breaking the whole system which may lead to unsatisfied users which move away from Bumblebee or even their OS.
2. Support as many as laptops if possible. Possible factors:

   - New cards which are unsupported (nvidia drivers support: ftp://download.nvidia.com/XFree86/Linux-x86_64/280.11/README/supportedchips.html; nouveau: http://nouveau.freedesktop.org/wiki/FeatureMatrix)
   - ACPI methods (needs research, see [[ACPI]])
   - Multiple cards (?)
   - Multiple outputs (?) CRT-0 vs D???