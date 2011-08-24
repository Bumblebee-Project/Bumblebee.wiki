Work in progress... soon will be ready.

We now have a configurable installer that can be used as stand-alone installer for Bumblebee and also can be used to package bumblebee for distribution.

## About the installer and it's usage

The installer is divided into steps and has several configurable variables to make it as flexible as possible. Each stage is grouped into categories according to their task. Some stages can be skipped. For a description of each stage see "Stages" below.

##### Stages and their groups

- setvars
- checkprivileges [precheck]
- builddir [build]
- determinedistro [precheck, build, install, postconfig]
- DISTRO/setvars [precheck, build, install, postconfig]
- detectoldversion [precheck]
- welcome
- DISTRO/checkdependencies [precheck]
- uninstall
- buildfiles [build]
- copyfiles [install]
- createuninstaller [installuninst]
- configure [postconfig]
- DISTRO/configure [postconfig]
- finish

Variables like paths are fully configurable giving arguments to the installer, but be aware that the stage "DISTRO/setvars" may overwrite them. See Varaibles below.

## Stages

The installer has several stages, each stage performs specific tasks. This is a list of those stages and a brief explanation of what they do:

#### setvars

This is the most important task and can't be skipped. Here the installer sets variables to be used in the rest of the install process (see Variables for variables description). It will also parse the command line arguments passed to the main script.

#### checkprivileges

Here the installer checks if it's run by a privileged user (root). You may skip this stage for packaging or when installing on non-system directories.

#### builddir

This step creates and cleans the BUILDDIR directory used for buildfiles. You may not skip this stage unless there is a good reason and you know what you are doing.

#### DISTRO/setvars

This stage is optional and may not exist for all GNU/Linux distributions. It will set distribution-specific variables for the installer such as paths. If skipped the installer will assume the defaults in the "setvars" stage. If a variable is set by command argument, this stage may override it.

#### detectoldversion

Detect if cleanup is needed. Bumblebee 1.7.10 (MrMEEE/bumblebee) or 2.2.0 (ppa:mj-casalogic/bumblebee) and before abused /etc/bumblebee for storing the version. In current versions (Bumblebee-Project/Bumblebee), this is a directory for configuration files. If an old version is detected the installation will fail and warn about this condition.

#### welcome

Prints a welcome message. You may want to skip this on packaging.

#### DISTRO/checkdependencies

Here a dependency check is run. If there are dependency packages missing or conflicting packages, the installer will fail but will warn about that condition.

#### uninstall

This will run an uninstaller from previous version for cleanup before install. If your package manager already does that, you may want to skip this stage.

#### buildfiles

This is one of the most important stages. Here the files of bumblebee are changed to fit your settings. Paths and file locations are commited here. Don't skip this stage unless you really know what you are doing.

#### copyfiles

Here is where files get copied to their destinations.

#### createuninstaller

Every file copied is tracked and put on a list. That list is used by the uninstaller to erase them and get your system bumblebee-free (maybe because you don't love us )':). Skip this stage if your package manager already does it.

#### configure

Here all the configuration that is specific to your machine is done.

#### finish

Prints a nice thanks message.

## Variables

There are some variables that can be overriden by command arguments. Here is a list of them and the arguments used for setting them.

--driver=DRIVER

  --driver DRIVER

    Use DRIVER as graphics driver. Currently, the only valid driver is nvidia.
    If not specified, nvidia is assumed

  --bindir=DIR

  --bindir DIR

    Install binary files to this directory. Defaults to /usr/local/bin

  --sbindir=DIR

  --sbindir DIR

    Install system binary files to this directory. Defaults to /usr/local/sbin

  --libdir=DIR

  --libdir DIR

    Install library files to this directory. Defaults to
    /usr/local/lib/bumblebee

  --initdir=DIR

  --initdir DIR

    Install handler file to this directory. Defaults to
    /etc/init.d

  --dest-dir=DESTDIR

  --dest-dir DESTDIR

    Use DESTDIR as root folder instead. Useful for chroot installations. Set it
    to an empty value if you do not want to use a different root directory. The
    contents of this directory are not cleared before use.

  --build-dir=PATH

  --build-dir PATH

    Use PATH instead of '.build' for storing files built by the installer. PATH
    must exist to avoid accidentally overwritting directories. The entries
    PATH/stages and PATH/install-files are removed.