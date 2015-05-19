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
As of March 2015, the latest version of gcc-arm-none-eabi breaks the compilation. Instead, install the last version from 2014 from [here](https://launchpad.net/gcc-arm-embedded/4.9/4.9-2014-q4-major). Unzip this to your /usr/local/.

Verify installation:

```bash
arm-none-eabi-gcc --version
```

Install [Tup](http://gittup.org/tup/), the build system:

```bash
brew install tup
```

Install stlink per [these instructions](https://github.com/texane/stlink/wiki). This is the programmer.

You are now ready to follow the build instructions in the firmware readme.


Arch Linux
==========
If you use Arch, you shouldn't need directions, but:

Install the arm-none-eabi-gcc toolchain and Tup:

```bash
pacman -S arm-none-eabi-gcc tup
```

Install stlink:

```bash
pacman -S stlink
```