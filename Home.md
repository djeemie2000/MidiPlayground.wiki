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

