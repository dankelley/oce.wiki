Parent: [[Developer]]

This page outlines procedures for a CRAN release.

As a matter of policy, CRAN releases cannot be made in rapid succession.  Two or three releases a year seems to be an upper limit, but oce has traditionally tried for a slower pace, except when the timetable is dictated by changes in other packages or in R itself.

But the CRAN policies are not the only reason that oce takes a conservative approach to releases. Another benefit is that it lets users focus on their own work, without spending time rewriting their code to keep up with changes to the package.  After all, users who want to try out new features can always install from github.

It is important to wait a reasonable time after making any changes to oce. Keeping in mind that the next release is likely 4 to 6 months away, surely it is reasonable to wait a day to let even the most minor improvements to documentation "cool off".  A week may be appropriate for small additions to functionality, or a month for significant additions.  This is partly a matter of waiting to see if problems arise, but another factor is that changes that "feel right" at first might prove to be inelegant or even counterproductive on second thought.

After the developers (and bug-reporters who are involved in the development) are happy with a change, there are several more technical steps that need attention, in the run-up to a release.  These include the following.

1. Ensure that the `NEWS` file is up-to-date.

2. Ensure that the web pages build correctly.

3. Ensure that a local build/check works cleanly. This *should* to be done before every commit, but it *must* be done in the runup to a submission.

4. Ensure that external checks done by the github action are all clean. Click
https://github.com/dankelley/oce/actions to check, and pay particular attention to R-CMD-check.  You may be able to ignore the test-coverage action, which as of 2021 Jan fails because of a problem with another package (sf). (Again, this shoiuld be done for every commit.)

5. Use `devtools::check()`.  Fix any problems, and then repeat steps 1 and 2 (after a suitable waiting period, if suitable).

6. Use `release()` to submit the package.  This almost always turns up new problems, and so it can take a few hours even if things go well. And, if there are major problems, then it's back to the start, with a waiting period, and then steps 1 through 5.

