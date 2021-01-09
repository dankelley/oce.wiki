Parent: [[Developer]]

*Release checklist*

1. Wait a reasonable time after making any changes to the code. Remember that CRAN releases cannot be made in rapid succession.  It makes sense to wait a day to let even the most minor improvements to documentation "cool off", a week for small changes to functionality, or a season for significant changes. And be sure to follow the deprecate-defunct-remove procedure.

2. Ensure that a local build/check works cleanly. This *should* to be done before every commit, but it *must* be done in the runup to a submission.

3. Ensure that external checks done by the github action are all clean. Click
https://github.com/dankelley/oce/actions to check, and pay particular attention to R-CMD-check.  You may be able to ignore the test-coverage action, which as of 2021 Jan fails because of a problem with another package (sf). (Again, this shoiuld be done for every commit.)

4. Use `devtools::check()`.