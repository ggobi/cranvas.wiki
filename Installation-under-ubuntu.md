# Install qtbase/qtpaint/... under Ubuntu

## Getting the required versions of Qt, qmake, R, ... 

#### For Ubuntu 10.10 

* (Optional but recommended) Add the CRAN Ubuntu repository to your `/etc/apt/sources.list` file as per the [instructions on CRAN](http://cran.r-project.org/bin/linux/ubuntu/)

* Then run
       
      sudo apt-get update

* Followed by 

      sudo apt-get install libqt4-dev qt4-qmake git r-base-core r-base-dev

which will install all required packages, including current R versions.

* That is all. Now install the R package
 
#### For older Ubuntu releases
 
* `cmake` (>=2.8.1): [[http://www.cmake.org]] Lucid Lynx comes with 2.8.0, which is not enough (you need download the source and compile manually); Maverick Meerkat (Ubuntu 10.10) has 2.8.2.
* Qt 4.7 (default in 10.10; Qt 4.6 under Ubuntu 10.04 might still work): run `sudo apt-get install qt4-qmake libqt4-dev` and install all the dependencies, or use Synaptic Package Manager
* Current R versions can always be obtained as pre-built packages from the [CRAN repositories](http://cran.r-project.org/bin/linux/ubuntu) and there *absolutely no need* to manually build R; but if you insist note that you need `./configure --enable-R-shlib` if you want to install `qtutils`

## Installing the R packages

* check out the source packages at: [[http://github.com/ggobi/qtbase]] and [[http://github.com/ggobi/qtpaint]]
* run `R CMD build qtbase --binary` then `R CMD install` the binary package, or directly `R CMD INSTALL qtbase --preclean`; similar for `qtpaint`
* the cranvas packages needs to be processed by roxygen first; then install from the roxygen'ed sources.