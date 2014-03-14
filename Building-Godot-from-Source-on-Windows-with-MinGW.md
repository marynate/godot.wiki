
#### Required resources

* Minimalist GNU for Windows (MinGW)
http://sourceforge.net/projects/mingw-w64/files/
 
* Python 2.7.x 32 bit for Windows (x86 version)
http://www.python.org/download/releases/2.7.6/
 
* SCons Software Constructor
http://www.scons.org/
 
* 7-zip 9.20
http://www.7-zip.org/
 
* Godot Master GitHub
https://github.com/okamstudio/godot/
 
####Prepare Initial Environment
 
#####Install MinGW
Go to the MinGW site and choose either "Toolchains targeting Win32" or "Toolchains targeting Win64" with the choice being whether you want a 32 or 64 bit compiler.  Then within either of those go into "Personal Builds" and then go into "mingw-builds" and then choose "4.8.2," "threads-win32" then either "sjlj" if in Win32 OR "seh" if Win64. Get the latest 7z archive and use 7-zip to unzip it somewhere on your hard drive like "C:\" (all the files are in a common folder so it won't spray your root of the drive). The following paths assume you have placed the unarchived files in "C:\"
 
_* seh exceptions are faster and produce smaller executables than sjlj exceptions do but because of a patent only 64 bit builds can freely use seh.  On 32 bit systems sjlj does not violate the patent.  On Windows 32 bit avoid dwarf exceptions as they have issues interacting with various Windows components._
 
#####Install Python and SCons
Install Python 2.7.6 32 bit (x86) to its default location (C:\Python27\) and install SCons (the Godot build program)
 
#####Acquire latest Godot Master sources from GitHub
Download the zip of Godot from GitHub, unarchive that and then in a command prompt change to the root of that folder.
 
####Build Godot
 
Type this in your command prompt to properly set up the paths for building Godot:
 
PATH=C:\mingw64\bin;C:\Python27\Scripts;%PATH%
 
Replace "64" with "32" if using the 32 bit compiler.
 
Build Godot with SCons by executing the following command in your prompt:
 
scons bin/godot.exe target=release_debug
 
After building Godot do:
 
strip bin\godot.exe
 
to make the executable smaller.
 
_* There are three targets for building: release, release_debug, and the default, debug.  Debug produces very large executables (like 140MB) because all the debugging symbols are included, release produces a small executable but does not do some necessary checks that keep that from crashing with 2D projects, and release_debug produces a fairly small executable which does checking that avoid the application crashes of release._
 
####Use your self-compiled Godot
 
Move godot.exe in the bin folder in the source files anywhere you like. In the C:\mingwXX\bin folder you will need to copy a few .dll files to the same folder you put your godot.exe file. Just run godot.exe and note which missing .dll files it complains about. Copy them as needed until it doesn't complain any more at which time it will run without errors.
 
In the Godot source folders there is a demos folder, optionally save and scan that folder in Godot to use the demos.
 
If you leave the MinGW bin folder permanently in your path then your self-compiled godot.exe will not complain about missing .dll files, because they are in your path, until you put it on another computer without those .dll files. So, don't have the MinGW bin folder permanently in your path so your godot.exe file will complain and make you copy the right .dll files to its folder.

***

original source: http://pastebin.com/X3w9QYPP

original author: headkase@reddit
