Installing nucleo support on linux Mint 17.1

Required:
* toolchain: needed to convert source code into executable
* mbed HAL/ ... libraries

## ToolChain

* goto https://launchpad.net/gcc-arm-embedded 
* download latest linux tarball
* extract tarball (e.g. to home/ToolChains)
 * tar xjf gcc-arm-none-eabi-*-yyyymmdd-mac.tar.bz2 
 * or gui extract
* I prefer to copy the extracted directory into a /ToolChains/ directory
* make a symlink to /opt/local/gcc-arm (this path is used by mbed-cmake)
 * sudo ln -s /home/pj/ToolChains/gcc-arm-none-eabi-5_2-2015q4/ /opt/local/gcc-arm

## mbed stuff

### prerequisites

* make sure python is pre-installed (required by ...)
* use pip https://pip.pypa.io/en/latest/installing/ 
 * download get-pip.py and run it
 * now : sudo pip install whatever 
* => install colorama, jinja2, 

### installation

goto https://developer.mbed.org/handbook/mbed-tools and follow instructions:

* in mbed repo, in /workspace_tools create a file called private_settings.py containing GCC_ARM_PATH = "/home/pj/ToolChains/gcc-arm-none-eabi-4_9-2015q3/bin" (replace with the path to your installed toolchain)
* python build.py -m NUCLEO_F411RE -t GCC_ARM -u -d
 * -m platforms: for a list of supported platforms see https://developer.mbed.org/platforms/
 * -t toolchain: see web page above
 * -u usb support
 * -d dsp support
* wait (approx 10 seconds) until it is finished
 * the resulting deliverables will be in the /build directory
  * /mbed contains (common + platform specific) headers and libs
  * /usb contains (common + platform dependent) USB header and libs
  * /dsp idem
* check if tests are building: 
 * python workspace_tools/make.py -m NUCLEO_F411RE -t GCC_ARM -p 0 
  * -p indicates which test to be build 
   * python project.py -L lists all projects
 * deliverables in /build/test/NUCLEO_F411RE/GCC_ARM/
* export a test: 
 *  python workspace_tools/project.py -m NUCLEO_F411RE -i gcc_arm -p 0
   * -p 0 -> project 0
   * -m platform
   * -i exporter toolchain 
 * deliverables in build/export/MBED_A1_gcc_arm_NUCLEO_F411RE.zip 

### Contents of an exported project

* ...
* ...


   


