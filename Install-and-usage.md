Here you will find instructions in many ways to install, test and use Bumblebee.

# Install
The best an recommended way to install Bumblebee is through your distribution repositories. If not such packages exist, then you can still install Bumblebee from git.
## Install from packages
### ArchLinux
AUR Package: https://aur.archlinux.org/packages.php?ID=52210

ArchWiki: https://wiki.archlinux.org/index.php/Bumblebee

### Ubuntu

PPA: https://launchpad.net/~bumblebee/+archive/stable

Ubuntu Wiki: 

## Install from Git
Here are some instructions on how to build the Bumblebee daemon (`bumblebeed`) and client (`optirun`). Whenever you see a command preceded by `#` means it must be run as root (i.e. with `sudo`).

### Prerequisites

##### Build Requirements

- git for fetching the code
- pkg-config
- autotools (2.68+ recommended)
- libX11 and developer headers
- libbsd and developer headers

##### Runtime Requirements

- VirtualGL software (www.virtualgl.org)
- [bbswitch][bbswitch] (optional for [[Power Management]])
- nvidia driver if you want to use it. Please note that you have to install it in a way its library files won't replace intel one in Xorg.

### Build and install
Now go to a directory of your liking, clone the repository and configure.

````Shell
$ git clone git://github.com/Bumblebee-Project/bumblebeed.git
$ cd bumblebeed
$ autoreconf -fi
$ ./configure
````

To set your default driver to `nvidia` you need to pass some configuration flags to `./configure` step:

````Shell
$ ./configure CONF_DRIVER=nvidia CONF_DRIVER_MODULE_NVIDIA=nvidia-current \
  CONF_LDPATH_NVIDIA=/usr/lib/nvidia-current:/usr/lib32/nvidia-current \
  CONF_MODPATH_NVIDIA=/usr/lib/nvidia-current/xorg,/usr/lib/xorg/modules
````

_**Note:** Those settings are intended for Ubuntu users, your paths may differ. (See the Warning under Using Nvidia header in [[Supported Drivers]] and [[Configuration]] for more information)_

_**Note:** for system-wide installations, additional arguments must be passed to `./configure` script. Most times `$ ./configure --prefix=/usr --sysconfdir=/etc` is enough. Run `$ ./configure --help` for more information_

Once configuration is ready make the binaries:

````Shell
$ make
````

To install just run

````Shell
# make install
````

### Post-installation
Then you must create group `bumblebee` on your system and add yourself to it

````Shell
# groupadd bumblebee
# usermod -a -G bumblebee $USER
````

Log out and in again to apply changes.

Optionally you can use an init script to start the daemon at boot time.

WIP: Add init options

***

# Usage
First you would like to take a look at [[Configuration]] to tweak Bumblebee to your liking.
Then you must run the Bumblebee daemon

````Shell
# bumblebeed -vv --daemon
````

Run `$ bumblebeed --help` for more options.

To run a program you just run 

````Shell
$ optirun <program-name>
````

Run `$ optirun --help` for options

**Example**

````Shell
$ optirun glxspheres
````

will run `glxspheres` on your dedicated GPU.

 [bbswitch]: https://github.com/Bumblebee-Project/bbswitch