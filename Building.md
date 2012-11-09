##Prerequisite
* [cmake](http://http://www.cmake.org/)
* gnu flex & bison(On Windows, you can use [GnuWin32](http://gnuwin32.sourceforge.net/))

##Building
**bintalk** uses cmake as its building system to generate makefile or project file you needed to use in your platform. The output of building would be a compiler named "bintalk" and a c++ runtime library named "bintalk_cpp".
###Unix
```
mkdir build
cd build
cmake YOUR_BINTALK_DIR
make
make install
```
###Windows
* run cmake-gui tool
* specify the source directory to YOUR_BINTALK_DIR
* specify your build directory
* configure
* generate

If no error reported, you will get the visual studio solution files in your building directory.

##Running
After building, you will get bintalk executable file, run it like:
```
bintalk [options] btk_file_name
```
Options:
<table>
 <tr>
  <td>-o dir</td>
  <td>Directory where you want to put your generated files.</td>
 </tr>
 <tr>
  <td>-i dirs</td>
  <td>Directories where bintalk used to search imported files. Multiple directories can be separated by ";".</td>
 </tr>
 <tr>
  <td>-g name</td>
  <td>The code generator name.</td>
 </tr>
<table>
