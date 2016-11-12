On 2016-11-06, I set up `oce` to get code-coverage tests. This was quite simple, involving just a few changes to the `.travis.yml` file, namely adding `covr` to `r_packages` and adding a new `after_success` item with a single entry that does the code coverage test. So now, when a `git push` is done, and after `travisCI` verifies that it builds and tests ok, a code-coverage scan is done. The results of that scan are shown in the [codecov icon on the main oce webpage](https://github.com/dankelley/oce).

In terms of developers' time, it does not make sense to strive for 100% coverage, but it *does* make sense to try for high scores for base-level functions. Accordingly, I've spent a bit of time on a few .R functions, as test cases.  

Tests on codecov
----------------

Progress:
* 45.25% cca2300 Fri Nov 11 13:54:40 2016 -0400

Local tests
-----------

Use
```R
library(covr)
options(covr.flags=c(CFLAGS="--coverage", CXXFLAGS="--coverage", LDFLAGS="--coverage"))
package_coverage(quiet=FALSE,type="all")
```
to run the tests. 


