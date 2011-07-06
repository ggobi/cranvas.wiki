Both either method, first make sure that you have xcode installed.

# Mac OS X

1. Install Qt from http://qt.nokia.com/ Use the LGPL version, and the SDK complete development environment, and most people with new machines should use the cocoa version from http://qt.nokia.com/downloads/qt-for-open-sourcecpp-development-on-mac-os-x
2. cmake 2.8.1 or later needs to be installed from cmake.org Need to ensure that it makes the command line scripts
3. Might need to set PATH so that both are visible.
4. Change into the directory where you want to keep the libraries, and get a copy of qtbase and qtpaint (qtinterfaces) from http://github.com/ggobi/.
5. Install the packages:
   <pre>
   R CMD INSTALL qtbase --preclean
   R CMD INSTALL qtpaint --preclean
   </pre>
6. Similarly, install plumbr from http://github.com/ggobi/plumbr, and http://github.com/ggobi/objectSignals
7. cranvas also depends on the scales package, which for now can be found at https://github.com/hadley/scales
8. For qmosaic you'll also need to install the productplots package from http://github.com/hadley/productplots
9. Finally, install cranvas from the cranvas directory by using:
   <pre>
   R CMD INSTALL . 
   </pre>


# Mac OS X - with brew

First [install homebrew](http://mxcl.github.com/homebrew) and run `brew dr` to check everything is ok.  Then run the following from the command line:

    brew install cmake
    brew install qt
    git clone git://github.com/ggobi/qtbase.git && R CMD install qtbase
    git clone git://github.com/ggobi/qtpaint.git && R CMD install qtpaint
    git clone git://github.com/ggobi/plumbr.git && R CMD install plumbr

(Some of us have problems with getting this brew installation to work.)