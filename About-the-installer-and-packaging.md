Work in progress... soon will be ready.

We now have a configurable installer that can be used as stand-alone installer for Bumblebee and also can be used to package bumblebee for distribution. The old installer (shipped with versions <=2.4.1) is to be deprecated and it's usage is not recommended in later versions, still at the end of this article you will find the documentation for it.
## Using the installer
This documentation is intended for somewhat advanced users and packagers. Should only be followed by users whiling to test new features yet to be published or in cases when a distribution package is not available. See [issue #111][1] for reference.
### Prerequisites
Before installation you will need:

- VirtualGL
- drivers packages for your Nvidia card (Nouveau + Gallium3D or Nvidia binaries):

#### Nouveau driver
To use Bumblebee with Nouveau driver you will need the experimental Gallium3D library. To install it you will need a package providing mesa (LibGL)and xf86-video-nouveau (nouveau Xorg driver).
#### Nvidia driver
The Nvidia binaries should be installed in some way that won't interfere with mesa package. Otherwise it will break 3D acceleration on the intel card entirely. This could be accomplished by installing the binaries in a different location (like `/usr/lib/nvidia-bumblebee`) and then link the libraries via `LD_LIBRARY_PATH` environment variable. When using Bumblebee with Nvidia there are some variables needed to be set at configuration time.

The configuration is a work in progress and is completely manual for now (we are working on some autoconfiguration) but is usable.

### Configuration
There are some variables regarding installation paths that can be tweaked to fit your directory structure. Some of them are intended for nVidia driver tweaking when it's necessary.

You can install Bumblebee system-wide by changing the `--prefix` variable to `/usr`

````Shell
$ ./configure --prefix=/usr
````

#### Using Nouveau driver

No particular path setting is needed to configure Bumblebee to be used with Nouveau driver.

#### Using Nvidia driver

### Installation
After configuration is complete, you can install Bumblebee by running `make`and then `make install` as root. Optionally you can pass a `DESTDIR=<path>` variable to `make install` to install Bumblebee to a different root (useful for packagers).

````Shell
$ make
# make install
````

Or when making a package:


````Shell
$ make
# make install DESTDIR=$pkgdir
````
## About the former (deprecated) installer

_Warning:_ This installer is to be deprecated and it's usage is discouraged.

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

##### Directory tree variables

- DESTDIR
- INITDIR
- LIBDIR
- BINDIR
- SBINDIR

Those are variables where the installer will copy files into. To make a package use these variables to put the files in a directory structure that fits the one of your distribution.

The DESTDIR variable will be your "root" (/) and your start point for the directory tree. All other directories will be relative to that path. This directory must exist.

INITDIR will be the place where the handler will be copied. It defaults to `/etc/init.d/` and is where the system will find the means to start/stop the daemon automatically.

LIBDIR is the path where the `common-functions` and `common-paths` files are copied. It defaults to `/usr/local/lib/bumblebee`.

BINDIR will be the path where all executable files are copied (except the daemon binary). It defaults to `/usr/local/bin`.

SBINDIR will be the path where the daemon binary is copied. It defaults to `/usr/local/sbin`.

## Packaging

Here is a practical example of how you can package Bumblebee. Most GNU/Linux distributions need to store a directory tree in some directory to be compressed with the binaries in their final destination. All the configuration for the specific machine is made afterwards. So if your distribution is not supported yet by the installer you must skip the "determinedistro" stage and set the variables manually. Also you must skip the "checkdependencies" stage as the packages names and package query are distro-dependent, the package manager of your distro must handle that (you must specify the dependencies yourself). You might want to skip the "uninstall" stage as the package manager should handle it. Then you must set the variables.

Here is an example on ArchLinux:

- Actions to perform (groups of stages): build, install
- Stages to skip (this will skip only stages that are in the 'actions' list): uninstall, welcome, finish

Directories (the DESTDIR is set to an existent temporary directory):

- INITDIR = `etc/rc.d`
- LIBDIR = `usr/lib/bumblebee`
- BINDIR = `usr/bin`
- SBINDIR = `usr/sbin`

Then the configuration for specific user/distro should be made with the proper maintainer script. Take a look at the source of the "configure" stage for a guide on it.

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

[1]: https://github.com/Bumblebee-Project/Bumblebee/issues/111