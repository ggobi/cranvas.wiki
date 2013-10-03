## Building qtbase

1.	Install R and Rtools. Add the following items to your PATH.

2.	Install cmake 2.8.11 from http://www.cmake.org/files/v2.8/cmake-2.8.11-win32-x86.exe.
	Then add it to PATH. (For example, C:\Program Files\CMake 2.8\bin;)

3.	Download MinGW from http://sourceforge.net/projects/mingwbuilds/ 
	but I cannot install it so I copied the MinGW folder from Robert.
	Then add it to PATH. (For example, C:\MinGW\bin;)

4.	Download Qt from 
	http://download.qt-project.org/archive/qt/4.8/4.8.4/qt-everywhere-opensource-src-4.8.4.zip
	and extract it somewhere, for example, C:\Qt\4.8.4\. Add its bin folder to PATH. (C:\Qt\4.8.4\bin;)

5.	Open C:/Qt/4.8.4/mkspecs/win32-g++/qmake.conf and set QMAKE_CFLAGS and QMAKE_LFLAGS to "-m64". 
	Also, add "-F pe-x86-64" to QMAKE_RC. (QMAKE_RC		= $${CROSS_COMPILE}windres -F pe-x86-64)

	In C:/Qt/4.8.4/qmake/Makefile.win32-g++-sh, add "-m64" to CFLAGS (CFLAGS	    =	-c -o$@ -O -m64 \)
	and change LFLAGS in that file to "-s -m64". (LFLAGS	    = -s -m64)

6.	Run the following two lines (one by one) in the command prompt under the Qt directory (C:/Qt/4.8.4/).
	This Qt compiling step may take 3-4 hours.	
		configure -release -opensource -nomake examples -nomake demos -no-qt3support
		mingw32-make

7.	If you get an error like: __cpuid(info, 1) was not declared in this scope,
	then open C:/Qt/4.8.4/src/corelib/tools/qsimd.cpp, add #include <intrin.h> on top.

8.	Create the CMAKE environment variable and set it to point to your cmake.exe. 
	(in my computer, variable value is C:\Program Files\CMake 2.8\bin\cmake.exe)

9.	Set QMAKE environment variable to point to qmake.exe. 
	(variable value is C:\Qt\4.8.4\bin\qmake.exe)

10.	Set RC_COMPILER environment variable to point to windres.exe from Rtools. 
	Make sure to change the backslash(\) to slash(/) here.
	(variable value is C:/Program Files/Rtools/gcc-4.6.3/bin/windres.exe)

11.	Set QTBASE_QT_PATH to the directory containing qmake.exe.
	(variable value is C:\Qt\4.8.4\bin)

12.	Make sure perl, cmake, Qt, R-64bit, Rtools, Rtools-gcc, MinGW are on your PATH.
	Example PATH to build qtbase (better to put these before others):
		C:\MinGW\bin;
		C:\Program Files\Rtools\bin;
		C:\Program Files\Rtools\gcc-4.6.3\bin;
		C:\Program Files\R\bin\x64;
		C:\Qt\4.8.4\bin;
		C:\Perl\strawberry\perl\bin\;
		C:\Program Files\CMake 2.8\bin;
		[... other directories ...]

13.	Download qtbase from https://github.com/ggobi/qtbase/archive/master.zip and unzip it.
	It does not matter where you unzip it. Change the folder name from "qtbase-master" to "qtbase".

14.	(This should be fixed in code) Check qtbase/src/mkdef.sh
	Change sed -n $1 tmp >> qtbase.def to
	sed -n 's/^.* [BCDRT] / /p' tmp >> qtbase.def

	Not required: You can also run
		grep –r "SYMPAT" C:\"Program Files"\R\etc 
	in the command line to copy the regular expression 's/^.* [BCDRT] / /p' for 64-bit
	Note that the directory above includes the path you install R.

15.	Make a copy of the whole qtbase folder. Put it in another directory, or just rename it.
	Don't delete this clean copy until you successfully install qtbase after step 16.

16.	Start the command shell, go to the directory containing qtbase (i.e., the parent directory of qtbase). Run: 
		R CMD INSTALL --build qtbase
	Please make sure the folder qtbase is completely clean (i.e., has never been built).
	If not, get the clean copy from step 15.
