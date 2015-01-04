Welcome to the MidiPlayground wiki!

## Install arduino on Linux

* LinuxMint 17.1:
 * sudo apt-get install arduino
 * -> done!

## HowTo put arduino code in a git repository

* create a local clone of the repository
* edit the arduino config file
 * windows: C:\Users\<usernam>\AppData\Roaming\Arduino\preferences.txt
 * linux: 
 * change sketchbook.path=... to the path to the git repo directory
* make sure repo has a /libraries subdirectory
* use the standard arduino convention:
 * 1 subdir per project
 * containing 1 *.ino file
 * Make sure the *.ino file has the same name as the subdir
 * optionally containing multiple *.h and *.cpp files
 
