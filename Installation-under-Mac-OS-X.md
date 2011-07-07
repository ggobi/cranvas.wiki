Both either method, first make sure that you have a recent version of xcode installed.

# Manually

1. Install Qt from http://qt.nokia.com/ Use the LGPL version, and the SDK complete development environment, and most people with new machines should use the cocoa version from http://qt.nokia.com/downloads/qt-for-open-sourcecpp-development-on-mac-os-x
2. Install cmake (version 2.8.1 or later); obtain it from cmake.org. 
3. Check your PATH, ensuring that both are visible.
4. Change into the directory where you want to keep these libraries, and retrieve them:
    *     objectSignals, plumbr, qtbase, qtpaint, cranvas from http://github.com/ggobi
    *     scales, productplots from http://github.com/hadley (scales, productplots).
Note:  The "brew" section below shows one way to automate the retrieval.
5. Install the packages:
   <pre>
   R CMD INSTALL qtbase --preclean
   R CMD INSTALL qtpaint --preclean
   ... etc ...
   </pre>
6. Finally, install cranvas from the cranvas directory by using:
   <pre>
   R CMD INSTALL . 
   </pre>


# Using brew

First [install homebrew](http://mxcl.github.com/homebrew) and run `brew dr` to check everything is ok.  Then run the following from the command line:

<pre>
    brew install cmake
    brew install qt
    git clone git://github.com/ggobi/qtbase.git && R CMD install qtbase
    git clone git://github.com/ggobi/qtpaint.git && R CMD install qtpaint
    git clone git://github.com/ggobi/plumbr.git && R CMD install plumbr
    ... etc ...
</pre>

(Some of us have problems with getting qt installed using brew, but the other steps seem to work.)