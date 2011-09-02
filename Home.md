# `cranvas` Wiki

## Installation

* Instructions on installing `qtbase` and `qtpaint` under different operating systems.
  * [[installation under Ubuntu]]
  * [[installation under Mac OS X]]
* Install the cranvas package

```r
if (!require('devtools')) install.packages('devtools')
library(devtools)
pkgs <- list(cwickham = 'munsell', hadley = c('productplots', 'scales', 'densityvis'),
             ggobi = c('objectSignals', 'plumbr', 'qtpaint', 'tourr', 'cranvas'))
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
