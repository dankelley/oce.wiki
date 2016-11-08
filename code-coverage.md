On 2016-11-06, I set up `oce` to get code-coverage tests. This was quite simple, involving just a few changes to the `.travis.yml` file, namely adding `covr` to `r_packages` and adding a new `after_success` item with a single entry that does the code coverage test. So now, when a `git push` is done, and after `travisCI` verifies that it builds and tests ok, a code-coverage scan is done. The results of that scan are shown in the [codecov icon on the main oce webpage](https://github.com/dankelley/oce).

In terms of developers' time, it does not make sense to strive for 100% coverage, but it *does* make sense to try for high scores for base-level functions. Accordingly, I've spent a bit of time on a few .R functions, as test cases.  

Local tests
-----------

Use
```R
library(covr)
options(covr.flags=c(CFLAGS="--coverage", CXXFLAGS="--coverage", LDFLAGS="--coverage"))
package_coverage(quiet=FALSE,type="all")
```
to run the tests. Some progress (total package):

* 2016-11-07 42.43% (commit [01d335](https://github.com/dankelley/oce/commit/01d335ceb1d370e0ed773212c5d1ef7b7f35dfa1))


Tests with codecov website
--------------------------

Below, I've put some notes on the progress (NOTE: but only with the default `type="tests"`) with more recent commits put below less recent ones.

* `allClass.R`
  * 81.91% at commit [a880](https://codecov.io/gh/dankelley/oce/src/a880e7a9d526dfd5aee9bdc2480211bb8e2e6fb8/R/AllClass.R); total project at this commit: 24.88%
  * 85.32% at commit [3665](https://codecov.io/gh/dankelley/oce/src/3665825fd6ace6fd8a198952afb84ab8409ceaae/R/AllClass.R); total project at this commit: 24.91%
* `accessors.R`
  * 28.33% at commit [6c68](https://codecov.io/gh/dankelley/oce/src/6c6815451c94b9d9458c87469a3ca76c2d7e4b44/R/accessors.R); total project at this commit: 24.71%
  * 94.73% at commit [a880](https://codecov.io/gh/dankelley/oce/src/a880e7a9d526dfd5aee9bdc2480211bb8e2e6fb8/R/accessors.R); total project at this commit: 24.88%
  * 92.98% at commit [3665](https://codecov.io/gh/dankelley/oce/src/3665825fd6ace6fd8a198952afb84ab8409ceaae/R/accessors.R); total project at this commit: 24.91%
* `oce.R`
  * 27.89% at commit [3665](https://codecov.io/gh/dankelley/oce/src/3665825fd6ace6fd8a198952afb84ab8409ceaae/R/oce.R); total project at this commit: 24.91%
  * 30.79% at commit [b715](https://codecov.io/gh/dankelley/oce/src/b715a5dcb5e33aea8a0e6915c674b96e71e1c6f5/R/oce.R); total project at this commit: 25.32%