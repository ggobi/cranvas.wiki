# `cranvas` Wiki

## Installation

* Instructions on installing Qt under different operating systems.
  * [[installation under Ubuntu]]
  * [[installation under Mac OS X]]
  * [[installation under Windows 32-bit]]
  * [[installation under Windows 64-bit]]
* Install the `cranvas` package (using the `devtools` package)

```{r}
## use devtools to install other dependencies from GitHub
if (!require('devtools')) install.packages('devtools')  # needs Curl for RCurl
library(devtools)
## On Ubuntu or Mac, it takes a few minutes to install qtbase, but you do not need to reinstall it every time
## WINDOWS users, please do NOT run the next line!
install_github('qtbase', 'ggobi', ref='qt4'); install_github('qtpaint', 'ggobi')

install.packages(c('scales', 'tourr', 'objectSignals', 'objectProperties', 'plumbr','SearchTrees')) # install scales from CRAN
pkgs <- list(hadley = c('productplots', 'densityvis'))
for (repo in names(pkgs)) {
  for (pkg in pkgs[[repo]]) install_github(pkg, repo)
}
## and finally cranvas:
install_github('cranvas', 'ggobi', args="--no-multiarch")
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