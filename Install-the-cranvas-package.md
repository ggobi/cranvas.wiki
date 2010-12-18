Two approaches (use either one):

1. `install.packages('roxygen')`; then run `R CMD roxygen cranvas` to generate the Rd files; finally run `R CMD INSTALL cranvas.roxygen`.
2. `install.packages('Rd2roxygen')` and `library(Rd2roxygen); rab('cranvas')`

(Yihui: I recommend the second approach; `rab` cleans the generated Rd files which are not actually necessary; you can also install the package using `rab('cranvas', install=TRUE)` -- see the help page or [[the vignette|http://cran.r-project.org/web/packages/Rd2roxygen/vignettes/Rd2roxygen.pdf]])

(Hadley: why are the generated Rd files not stored in the package already?) (Yihui: I may do that later; currently the package is still messy -- lots of functions running around. For the time being, I will only focus on the R source code and run roxygen when I need to install the package.)