## Arduino development using QtCreator

### Installing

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
  * this seems to be a bug int QtCreator 3.3.0 which crashes on any import project: see http://download.qt.io/snapshots/qtcreator/master/latest/ 
  * downloaded latest development snapshot from http://download.qt.io/snapshots/qtcreator/master/latest/ and installed it
  * => worked ok
  * Note: 
   * manual add qt version in options -> Build & Run -> Qt version : browse to /home/pj/Qt/5.4/gcc_64/bin/qmake 
   * in kits: in Desktop select the added Qt version
* Note: with the generated project, need to change the build directory in Projects tab to MyProjectNAme/src since all sources are put in the src directory by the wizard
* Note: change Run option in the Projects tab according to the instructions in the link above 
 * Executable: make
 * Arguments: upload
 * Note: Run in terminal is optional, will be in Application output otherwise

### HowTo create a arduino sketch that can be edited in QtCreator and Arduino IDE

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
  * you may need to close and reopen the project once before highlighting takes effect

### Alternatives

* http://www.jayway.com/2011/09/22/using-qtcreator-for-arduino-development/
 * -> not tried yet
* http://www.geekbraindump.com/2014/08/18/arduino-development-using-qtcreator-ide-in-linux/
 * -> not tried yet
