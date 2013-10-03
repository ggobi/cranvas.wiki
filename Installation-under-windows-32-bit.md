## Build qtbase

1.	Install R and Rtools. Add the following to your PATH, in which ... should be substituted by the directory that installed R and Rtools.
```
...\Rtools\bin;
...\Rtools\gcc-4.6.3\bin;
...\R\bin\i386;
```

2.	Install [cmake](http://www.cmake.org) 2.8.11 from http://www.cmake.org/files/v2.8/cmake-2.8.11-win32-x86.exe. Add `...\CMake 2.8\bin` to the PATH.

3.	Download and install the [Qt libraries (32 bit Windows)](http://download.qt-project.org/official_releases/qt/4.8/4.8.4/qt-win-opensource-4.8.4-mingw.exe). Then add `...\Qt\4.8.4\bin` to the PATH.

4.	Install Perl and add its bin to the PATH.

5.	Set the `CMAKE` environment variable to point to your `cmake.exe`. 
	(for example, `...\CMake 2.8\bin\cmake.exe`)

6.	Set `QMAKE` environment variable to point to `qmake.exe`. 
	(for example, `...\Qt\4.8.4\bin\qmake.exe`)

7.	Set `RC_COMPILER` environment variable to point to `windres.exe` from Rtools. Make sure to change the backslash(`\`) to slash(`/`) here.
	(for example, `.../Rtools/gcc-4.6.3/bin/windres.exe`)

8.	Set `QTBASE_QT_PATH` to the directory containing `qmake.exe`.
	(for example, `...\Qt\4.8.4\bin`)

9.	Make sure perl, cmake, Qt, R-32bit, Rtools, Rtools-gcc are on your PATH.
	Example PATH to build qtbase (better to put these before others):
```
C:\Program Files\Rtools\bin;
C:\Program Files\Rtools\gcc-4.6.3\bin;
C:\Program Files\R\bin\i386;
C:\Qt\4.8.4\bin;
C:\Perl\bin\;
C:\Program Files\CMake 2.8\bin;
[... other directories ...]
```

10.	Download [qtbase](https://github.com/ggobi/qtbase/archive/master.zip) and unzip it. It does not matter where you unzip it. Change the folder name from "qtbase-master" to "qtbase".

11.	(This should be fixed in code) Check `.../qtbase/src/mkdef.sh`.
	Change `sed -n $1 tmp >> qtbase.def`
	to `sed -n 's/^.* [BCDRT] _/ /p' tmp >> qtbase.def`

12.	Make a copy of the whole qtbase folder. Put it in another directory, or just rename it.
	Don't delete this clean copy until you successfully install qtbase after step 13.

13.	Start the command shell, go to the directory containing qtbase. Run: 
```
R CMD INSTALL --build qtbase
```
	Please make sure the folder qtbase is completely clean (i.e., not pre-installed).



## Build qtpaint

1.	Add the `...\qtbase\local\lib` to PATH.
	where ... is replaced by your R library path. Run `?.libPaths` in R to find out it.
	
2.	Download glext.h from http://www.opengl.org/registry/api/glext.h
	And copy it to `...\Qt\4.8.4\src\opengl\`

	Add a line to `...\Qt\4.8.4\include\QtOpenGL\qgl.h` :
```
#include "../../src/opengl/glext.h"
```

	??? An alternative way is editing `OpenGLPainter.cpp`
```
	#ifdef Q_OS_WIN
	#include "glext.h"
	#endif
```

3.	Download [qtpaint](https://github.com/ggobi/qtpaint)
	Start the command shell, go to the directory containing qtpaint. Run: 
```
	R CMD INSTALL --build qtpaint
```

# Build cranvas

```r
## use devtools to install other dependencies from GitHub
if (!require('devtools')) install.packages('devtools')  # needs Curl for RCurl
library(devtools)

install.packages(c('scales', 'tourr', 'objectSignals', 'objectProperties', 'plumbr','SearchTrees')) # install scales from CRAN
pkgs <- list(hadley = c('productplots', 'densityvis'))
for (repo in names(pkgs)) {
  for (pkg in pkgs[[repo]]) install_github(pkg, repo)
}
## and finally cranvas:
install_github('cranvas', 'ggobi', args="--no-multiarch")
```