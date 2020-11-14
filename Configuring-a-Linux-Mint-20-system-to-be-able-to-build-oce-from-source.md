## Install the latest version of R (4.0.3 as of 2020-11-14)

From [here](https://linuxize.com/post/how-to-install-r-on-ubuntu-20-04/)

1. Install the dependencies necessary to add a new repository over HTTPS:
```
sudo apt install dirmngr gnupg apt-transport-https ca-certificates software-properties-common
```
2. Add the CRAN repository to your system sources’ list:
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
sudo add-apt-repository 'deb https://cloud.r-project.org/bin/linux/ubuntu focal-cran40/'
```
3. Install R by typing:
```
sudo apt install r-base
```
4. Check the R version:
```
R --version
```
and you should see:
```
R version 4.0.3 (2020-10-10) -- "Bunny-Wunnies Freak Out"
Copyright (C) 2020 The R Foundation for Statistical Computing
Platform: x86_64-pc-linux-gnu (64-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under the terms of the
GNU General Public License versions 2 or 3.
For more information about these matters see
https://www.gnu.org/licenses/.
```

## Install system packages required for building dependencies

The normal path to install a package at this point is to type:
```
install.packages('packageName')
```
at the R prompt. On linux, this will fetch the *source* tarball from CRAN and compile it for use. On Windows/OSX, it is often possible to install the *binary* (i.e. already compiled) package straight from CRAN, however that is not possible for Linux (this isn't entirely true, but not all packages are available as binary packages, including oce).

The oce dependencies are:
```
Depends:	R (≥ 2.15), gsw, methods, testthat, utils
Imports:	Rcpp
LinkingTo:	Rcpp
Suggests:	akima, automap, DBI, foreign, knitr, lubridate, ncdf4, ocedata, raster (≥ 1.4.3), rgeos, rgdal, rmarkdown, RSQLite, R.utils, sf, sp, tiff, XML
```

To install oce at this point, type:
```
install.packages('oce')
```
at the prompt. This will install oce with all the "Depends" packages (including their required dependencies):
```
> install.packages('oce')
Installing package into ‘/usr/local/lib/R/site-library’
(as ‘lib’ is unspecified)
Warning in install.packages("oce") :
  'lib = "/usr/local/lib/R/site-library"' is not writable
Would you like to use a personal library instead? (yes/No/cancel) yes
Would you like to create a personal library
‘~/R/x86_64-pc-linux-gnu-library/4.0’
to install packages into? (yes/No/cancel) yes
also installing the dependencies ‘utf8’, ‘backports’, ‘prettyunits’, ‘pillar’, ‘pkgconfig’, ‘vctrs’, ‘assertthat’, ‘glue’, ‘fansi’, ‘rprojroot’, ‘pkgbuild’, ‘rstudioapi’, ‘diffobj’, ‘rematch2’, ‘tibble’, ‘brio’, ‘callr’, ‘cli’, ‘crayon’, ‘desc’, ‘digest’, ‘ellipsis’, ‘evaluate’, ‘jsonlite’, ‘lifecycle’, ‘magrittr’, ‘pkgload’, ‘praise’, ‘processx’, ‘ps’, ‘R6’, ‘rlang’, ‘waldo’, ‘withr’, ‘gsw’, ‘testthat’, ‘Rcpp’
```

In order to install oce with full capabilities, we need to install all the "Suggests" packages, many of which require system libraries.