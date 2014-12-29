Welcome to the MidiPlayground wiki!


### HowTo put arduino code in a git repository

* create a local clone of the repository
* edit the arduino config file
 * windows: C:\Users\<usernam>\AppData\Roaming\Arduino\preferences.txt
 * linux: 
 * change sketchbook.path=... to the path to the git repo directory
* make sure repo has a /libraries subdirectory
* use the standard arduino convention of 1 subdir per project, containing 1 *.ino file and optionally multiple *.h and *.cpp file for 'libraries'

### Install arduino on Linux

* LinuxMint 17.1
* ...

### Arduino development using QtCreator

* [http://lucidarme.me/?p=3282](http://lucidarme.me/?p=3282)
* the templates/wizard stuff is in ~/Qt/Tools/QtCreator/share/qtcreator/templates/wizards/ nd not in /usr/share/... 
* ...

### Arduino Uno timings

* AnalogRead x 10000 = 1120 msec => 1.1 mSec
* DigitalRead x 10000 = 50 msec => 5 uSec
* DigitalWrite x 10000 = 53 msec => 5 uSec
