Installing nucleo support on linux Mint 17.1

* toolchain: needed to convert source code into executable
* mbed HAL/ ... libraries
* ...

## ToolChain

* goto https://launchpad.net/gcc-arm-embedded 
* download latest linux tarball
* extract tarball (e.g. to home/ToolChains)
** tar xjf gcc-arm-none-eabi-*-yyyymmdd-mac.tar.bz2 or gui extract

## mbed stuff

* goto https://developer.mbed.org/handbook/mbed-tools
* make sure python is pre-installed (required by ...)
* follow instructions:
* in mbed repo, in /workspace_tools create a file called private_settings.py containing GCC_ARM_PATH = "/home/pj/ToolChains/gcc-arm-none-eabi-4_9-2015q3/bin" 
* python builp.py -m Nucleo-F411RE -t GCC_ARM
** platforms: see README.md in repo root
** toolchain: see web page above
* ...

