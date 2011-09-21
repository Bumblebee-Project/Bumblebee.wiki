Bumblebee was originally designed as a workaround to use the nvidia graphics card on Optimus laptops.

## Features

- Allow the use of the graphics card through VirtualGL (stable)
- Power saving by disabling the discrete card when not needed (unstable) (see [[ACPI Removed]])

## Current goals

1. Stability. Our users may not always have enough time to debug a broken system, major changes should be discussed before applying. We should avoid Bumblebee breaking the whole system which may lead to unsatisfied users which move away from Bumblebee or even their OS.
2. Support as many **Optimus** laptops as possible. Current issues:

   - New cards which are unsupported (nvidia drivers support: ftp://download.nvidia.com/XFree86/Linux-x86_64/280.11/README/supportedchips.html; nouveau: http://nouveau.freedesktop.org/wiki/FeatureMatrix)
   - ACPI methods (needs research, see [[ACPI]])
   - Multiple cards (?)
