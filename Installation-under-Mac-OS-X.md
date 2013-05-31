1. Make sure that you have a recent version of xcode installed.
2. Install Qt from http://qt-project.org/. Use the LGPL version and the SDK complete development environment, and most people should install the **cocoa** version from http://qt-project.org/downloads that contains "**includes build and interface tools**". (2/5/2013 the Qt web site seems to have removed this link, may be possible to find from archived versions.) (Versions 4.8 and 5.1 seem to work.)
3. Install cmake (version 2.8.1 or later); obtain it from cmake.org. 
4. Check your PATH, ensuring that both are visible.
5. Install the dependent packages qtbase (https://github.com/ggobi/qtbase), qtpaint (https://github.com/ggobi/qtpaint), objectSignals (on CRAN), objectProperties (on CRAN), ObjectWidgets (https://github.com/ggobi/objectWidgets), qtutils (https://github.com/ggobi/qtutils), plumbr (https://github.com/ggobi/plumbr), SearchTrees (from CRAN). If you get errors like "smokedata.cpp:6646: error: ‘QDBusServer’ was not declared in this scope" switch to RStudio and build from there. It works! Using R (Good Sport) and the latest RStudio version 0.97.449.


Material below may be old. 
# Using homebrew

An alternative method of installing Qt and cmake is to use homebrew, though it should be noted that some of us have been unsuccessful when using brew to install Qt.

1. [install homebrew](http://mxcl.github.com/homebrew) and run `brew dr` to test it.  
2. Install cmake and qt using the command line.
<pre>
    brew install cmake
    brew install qt
</pre>