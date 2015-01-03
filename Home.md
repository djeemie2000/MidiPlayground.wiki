Welcome to the MidiPlayground wiki!


### HowTo put arduino code in a git repository

* create a local clone of the repository
* edit the arduino config file
 * windows: C:\Users\<usernam>\AppData\Roaming\Arduino\preferences.txt
 * linux: 
 * change sketchbook.path=... to the path to the git repo directory
* make sure repo has a /libraries subdirectory
* use the standard arduino convention of 1 subdir per project, containing 1 *.ino file and optionally multiple *.h and *.cpp file for 'libraries'
 * Make sure the *.ino file has the same name as the subdir

### Install arduino on Linux

* LinuxMint 17.1:
 * sudo apt-get install arduino
 * -> done!

### Arduino development using QtCreator

#### Installing

* [http://lucidarme.me/?p=3282](http://lucidarme.me/?p=3282)
* extract the archive
* the templates/wizard stuff is in ~/Qt/Tools/QtCreator/share/qtcreator/templates/wizards/ , not in /usr/share/... 
* read the install.txt in the extracted archive:
 * copy the following file:  sudo cp 60-avrisp.rules /etc/udev/rules.d/ 
 * and do not forget to execute this: sudo service udev restart
 * execute on copied atmega and arduino dirs: sudo chmod -R 755 /arduino /atmega
* result:
 * -> works on development pc
 * -> crashes on virtual machine (why?)
* Note: with the generated project, need to change the build directory in Projects tab to MyProjectNAme/src since all sources are put in the src directory by the wizard
* Note: change Run option in the Projects tab according to the instructions in the link above 
 * Executable: make
 * Arguments: upload
 * Note: Run in terminal is optional, will be in Application output otherwise

* http://www.jayway.com/2011/09/22/using-qtcreator-for-arduino-development/
 * -> not tried yet

* http://www.geekbraindump.com/2014/08/18/arduino-development-using-qtcreator-ide-in-linux/
 * -> not tried yet

#### HowTo create a arduino sketch that can be edited in QtCreator and Arduino IDE

* Arduino requires
 * subdir with sketch name
 * in the subdir, one *.ino file with same name as subdir 
 * optionally, multiple  .h and .cpp files in the subdir
* generated project using qt creator wizard contains
 * SketchName.config file
 * SketchName.files file, enumerating the sources
 * SketchName.includes file, containing all includes 
 * src subdir with makefile and sources
* => move all sources from src into sketch dir
* => adjust .files file
* => add a SketchName.ino file 
 * optionally, this file can simply contain an include to a .h file which contains the setup(), loop() and other definitions. 
  * in this case, need to add #include <Arduino.h> (uppercase!) to this .h file
* as a result, 
 * both IDE's can be used
 * highlighting and code completion will work in QtCreator

### Arduino Uno timings

* AnalogRead x 10000 = 1120 msec => 1.1 mSec
* DigitalRead x 10000 = 50 msec => 5 uSec
* DigitalWrite x 10000 = 53 msec => 5 uSec
* Serial.print(int) x 100 = 12 mSec @115200 Baud => 0.12 mSec
* Serial.print(int) x 100 = 163 mSec @9600 Baud => 1.63 mSec
