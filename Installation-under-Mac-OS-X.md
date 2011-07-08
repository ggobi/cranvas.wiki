1. Make sure that you have a recent version of xcode installed.
2. Install Qt from http://qt.nokia.com/. Use the LGPL version, and the SDK complete development environment, and most people with new machines should use the cocoa version from http://qt.nokia.com/downloads/qt-for-open-sourcecpp-development-on-mac-os-x
3. Install cmake (version 2.8.1 or later); obtain it from cmake.org. 
4. Check your PATH, ensuring that both are visible.
5. Change into the directory where you want to keep these libraries, and retrieve them:
    *     objectSignals, plumbr, qtbase, qtpaint, cranvas from http://github.com/ggobi
    *     scales, productplots from http://github.com/hadley (scales, productplots).
Note:  The "brew" section below shows one way to automate the retrieval.
6. Install the packages:
   <pre>
   R CMD INSTALL qtbase --preclean
   R CMD INSTALL qtpaint --preclean
   ... etc ...
   </pre>
7. Finally, install cranvas from the cranvas directory by using:
   <pre>
   R CMD INSTALL . 
   </pre>

Note: The retrieval and installation steps for packages can be combined following this model:
<pre>
rm -rf plumbr && git clone git://github.com/ggobi/plumbr.git && R CMD install plumbr --preclean
</pre>

# Using homebrew

An alternative method of installing Qt and cmake is to use homebrew, though it should be noted that some of us have had problems using brew to acquire Qt.

1. [install homebrew](http://mxcl.github.com/homebrew) and run `brew dr` to check everything is ok.  
2. Install cmake and qt using the command line.
<pre>
    brew install cmake
    brew install qt
</pre>
