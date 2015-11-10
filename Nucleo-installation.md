Installing nucleo support on linux Mint 17.1

* toolchain: needed to convert source code into executable
* mbed HAL/ ... libraries
* ...

## ToolChain

* goto https://launchpad.net/gcc-arm-embedded 
* download latest linux tarball
* extract tarball (e.g. to home/ToolChains)
 * tar xjf gcc-arm-none-eabi-*-yyyymmdd-mac.tar.bz2 
 * or gui extract

## mbed stuff

### prerequisites

* make sure python is pre-installed (required by ...)
* install colorama:
 * https://pypi.python.org/pypi/colorama -> download -> extract -> python setup.py install
* use pip https://pip.pypa.io/en/latest/installing/ 
 * download get-pip.py and run it
 * now : sudo pip install whatever 
* => install colorama, jinja2, 

### installation

* goto https://developer.mbed.org/handbook/mbed-tools
* follow instructions:
* in mbed repo, in /workspace_tools create a file called private_settings.py containing GCC_ARM_PATH = "/home/pj/ToolChains/gcc-arm-none-eabi-4_9-2015q3/bin" 
* python build.py -m NUCLEO_F411RE -t GCC_ARM -u -d
 * -m platforms: see ??
 * -t toolchain: see web page above
 * -u usb support
 * -d dsp support
* wait (approx 10 seconds) untill it is finished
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


   


