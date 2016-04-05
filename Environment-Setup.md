Mac OS
======
This assumes you already have [HomeBrew](http://brew.sh/) and [MacPorts](https://www.macports.org/) installed.

Install the GCC ARM toolchain (v4.9) (based on [Pixhawk instructions](https://pixhawk.org/dev/toolchain_installation_mac)):

```bash
brew tap PX4/homebrew-px4
brew update
brew install genromfs
brew install kconfig-frontends
~~brew install gcc-arm-none-eabi-49~~
```
As of March 2015, the latest version of gcc-arm-none-eabi breaks the compilation. Instead, install the last version from 2014 from [here](https://launchpad.net/gcc-arm-embedded/4.9/4.9-2014-q4-major). Unzip this to /usr/local/.

Verify installation:

```bash
arm-none-eabi-gcc --version
```

Install [Tup](http://gittup.org/tup/), the build system:

```bash
brew install tup
```

Install stlink per [these instructions](https://github.com/texane/stlink/wiki). This is the programmer.

If you encounter permissions errors while using stlink, add the following to `/etc/udev/rules.d/45-usb-stlink-v2.rules`:

```
#FT232
ATTRS{idProduct}=="6014", ATTRS{idVendor}=="0403", MODE="666", GROUP="plugdev"

#FT2232
ATTRS{idProduct}=="6010", ATTRS{idVendor}=="0403", MODE="666", GROUP="plugdev"

#FT230X
ATTRS{idProduct}=="6015", ATTRS{idVendor}=="0403", MODE="666", GROUP="plugdev"

#STLINK V1
ATTRS{idProduct}=="3744", ATTRS{idVendor}=="0483", MODE="666", GROUP="plugdev"

#STLINK V2
ATTRS{idProduct}=="3748", ATTRS{idVendor}=="0483", MODE="666", GROUP="plugdev"
```

Unplug and plug back in the stlink programmer for the change to take effect.

You are now ready to follow the build instructions in the firmware readme.


Arch Linux
==========
If you use Arch, you shouldn't need directions, but:

Install the arm-none-eabi-gcc toolchain and Tup:

```bash
pacman -S arm-none-eabi-gcc tup
```

As of April 4, 2016, I have not found a solution to the firmware hang when compiled with GCC 5.3.0 ([Issue #53](https://github.com/OSURoboticsClub/aerial_control/issues/53)). Latest working version is 4.9.2-1 from the Arch community repository. Use `downgrade` to downgrade to that version.

Install stlink:

```bash
pacman -S stlink
```