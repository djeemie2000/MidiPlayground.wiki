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
* extract the archive
* the templates/wizard stuff is in ~/Qt/Tools/QtCreator/share/qtcreator/templates/wizards/ , not in /usr/share/... 
* read the install.txt in the extracted archive:
 * copy the following file:  sudo cp 60-avrisp.rules /etc/udev/rules.d/ 
 * and do not forget to execute this: sudo service udev restart
 * execute on copied atmega and arduino dirs: sudo chmod -R 755 /arduino /atmega
* -> works on development pc
* -> crashes on virtual machine
* ...

* http://www.jayway.com/2011/09/22/using-qtcreator-for-arduino-development/

* http://www.geekbraindump.com/2014/08/18/arduino-development-using-qtcreator-ide-in-linux/
### Arduino Uno timings

* AnalogRead x 10000 = 1120 msec => 1.1 mSec
* DigitalRead x 10000 = 50 msec => 5 uSec
* DigitalWrite x 10000 = 53 msec => 5 uSec
* Serial.print(int) x 100 = 12 mSec @115200 Baud => 0.12 mSec
* Serial.print(int) x 100 = 163 mSec @9600 Baud => 1.63 mSec
