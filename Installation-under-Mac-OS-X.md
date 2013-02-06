1. Make sure that you have a recent version of xcode installed.
2. Install Qt from http://qt-project.org/. Use the LGPL version and the SDK complete development environment, and most people should install the **cocoa** version from http://qt-project.org/downloads that contains "**includes build and interface tools**". (Versions 4.8 and 5.1 seem to work.)
3. Install cmake (version 2.8.1 or later); obtain it from cmake.org. 
4. Check your PATH, ensuring that both are visible.

# Using homebrew

An alternative method of installing Qt and cmake is to use homebrew, though it should be noted that some of us have been unsuccessful when using brew to install Qt.

1. [install homebrew](http://mxcl.github.com/homebrew) and run `brew dr` to test it.  
2. Install cmake and qt using the command line.
<pre>
    brew install cmake
    brew install qt
</pre>