## Problem

``tidem()`` does not use phases as defined in t-tide (matlab) or as in Foreman's Fortran code. 

## Ideas

Idea: use ``tidem()`` code as a jumping-off point, on the assumption that ``webtide`` (a DFO application for tidal prediction) uses the t-tide or Foreman convention.

Idea: examine Foreman's Fortran code in some detail, in hopes of clarifying issues left vague after examination of the t-tide matlab code.

## Progress

1. Phases are defined in and around line 487 of ``R/tidem.R``.

2. An issue has been opened for this: https://github.com/dankelley/oce/issues/170