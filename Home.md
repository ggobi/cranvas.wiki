# `cranvas` Wiki

## Installation

* Instructions on installing Qt under different operating systems.
  * [[installation under Ubuntu]]
  * [[installation under Mac OS X]]
* Install the `cranvas` package
  * Users with R >= 2.14.0 can install `qtbase` and `qtpaint` from Bioconductor
```r
source("http://www.bioconductor.org/biocLite.R")
biocLite(c('qtbase', 'qtpaint'))
```
  * otherwise just use the code below
```r
## use devtools to install other dependencies from GitHub
if (!require('devtools')) install.packages('devtools')  # needs Curl for RCurl
library(devtools)
## it takes a few minutes to install qtbase, but you do not need to reinstall it every time
install_github('qtbase', 'ggobi'); install_github('qtpaint', 'ggobi')

## install dependencies from CRAN
install.packages(c('scales', 'tourr', 'objectSignals', 'objectProperties', 'plumbr', 'maps'))

pkgs <- list(hadley = c('productplots', 'densityvis'), ggobi = c('cranvas'))
for (repo in names(pkgs)) {
  for (pkg in pkgs[[repo]]) install_github(pkg, repo)
}
```

## Common Features

* [[(global) graphical parameters]]
* [[color palette]]
* [[point glyphs]]
* [[selection calculus]]
* [[data selector]]
* [[brushing]]

## Specific Functions

* [[parallel coordinates plot]]

## For Developers

* [[utilities]]
* [[meta data]]
* [[how to rotate a view]]

## Misc

* [[http://imgur.com]] is a nice place to upload images
* [[http://vimeo.com]] for videos (Hadley has a pro account if you need to upload something big)
