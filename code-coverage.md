On 2016-11-06, I set up `oce` to get code-coverage tests. This was quite simple, involving just a few changes to the `.travis.yml` file, namely adding `covr` to `r_packages` and adding a new `after_success` item with a single entry that does the code coverage test. So now, when a `git push` is done, and after `travisCI` verifies that it builds and tests ok, a code-coverage scan is done. The results of that scan are shown in the [codecov icon on the main oce webpage](https://github.com/dankelley/oce). 



However, the travisCI builds are *really* slow (usually 25 minutes) and so dealing with this is not terribly easy. It will get a *lot* harder once I insert some tests that are designed for local tests only, e.g. tests involving files that are not part of oce.  I do not see how to get things working; see [[local codecov tests]]. I've spend a few hours doing web searches and have not found any advice that helps. I also made an [issue on the covr website](https://github.com/jimhester/covr/issues/231#issuecomment-258635816) but I certainly cannot expect the covr author to figure this out for me, since I'm pretty sure it is yet another funky OSX thing.

Below are some things I've tried (in RStudio):
* add `-ftest-coverage` to the R build options. (get to the build options from menu `Build/Configure Build Tools...` then box `Build and Reload`.
* add `-fprofile-arcs` to the R build options
* try both of the above, after `brew install gcovr` and also after `brew uninstall gcovr`