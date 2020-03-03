An international body with acrony IAGA produces formulae for the earth's magnetic field (https://www.ngdc.noaa.gov/IAGA/vmod/igrf.html) and oce tracks these changes for use in its `magdec` function.

The formulae are provided in a standalone Fortran program (https://www.ngdc.noaa.gov/IAGA/vmod/igrf13.f) and this must manipulated to get it into a form that can be used by oce.  This wiki page outlines the procedure for that manipulation.

The steps are as follows.  But, before proceeding, the reader is cautioned that these instructions are for the *developers*, or for others who are comfortable programming in Fortran and are aware of its evolution over the past 60 years, for the code has remnants that go back to 1960s style of coding.

1. In a unix shell:
    1. `git checkout develop       # switch to develop branch`
    2. `git pull                   # get the latest updates`
    3. `git checkout magneticField # switch branch`
    4. `git pull                   # get updates
    5. `git merge --no-ff develop  # now we have the "develop" updates and are ready to code`
    6. `cd src                     # got to right directory`

2. In R:
    1. `download.file("https://www.ngdc.noaa.gov/IAGA/vmod/igrf13.f", "igrf13.f")`

3. In a unix shell:
    1. `git add igrf13.f`
    2. `git commit -m "download igrf13.f"`

4. Change `igrf13.f` in stages. To make it easier to follow changes, it makes sense to store explanations in git comments, and appropriate git-commit comments are given.
    1. delete the main program, the DMDDEC subroutine, and the DDECDM subroutine.  Commit note: `"delete MAIN, DMDDEC and DDECDM"`.
    2. notice that in line 58 and many lines thereafter, there is a comment at the end. On line 58, it is ` 1900` (space, then the number). This is following an old Fortran convention that any characters appearing in columns 73 to 80 is ignored. When R tries to compile the code, a warning will be issued for every one of these lines. Since the CRAN team does not approve of warnings, these lines should all be edited.  Do *not* remove material in column 72, because that will entirely break the fortran code. Be careful, since you are editing about 500 lines, and doing this without a decent programming editor is a recipe for errors.  Commit note: `"remove column 73-80 comments"`.

5. At this stage, the code should compile without errors, but it is likely to have lots of warnings, e.g.
```
igrf13.f:670:72:

  670 |    10 m     = m + 1
      |                                                                        1
Warning: Fortran 2018 deleted feature: DO termination statement which is not END DO or CONTINUE with label 10 at (1)
igrf13.f:546:14:

  546 |       ll    = t
      |              1
Warning: Possible change of value in conversion from REAL(8) to INTEGER(4) at (1) [-Wconversion]
igrf13.f:560:15:

  560 |        ll    = 0.2*(date - 1995.0)
      |               1
Warning: Possible change of value in conversion from REAL(8) to INTEGER(4) at (1) [-Wconversion]
igrf13.f:646:0:

  646 |        three = (fn + gn)/one
      | 
Warning: 'gn' may be used uninitialized in this function [-Wmaybe-uninitialized]
igrf13.f:631:0:

  631 |        fn    = n
      | 
Warning: 'fn' may be used uninitialized in this function [-Wmaybe-uninitialized]
```
Since we want oce to build *without* warnings, these must be addressed.  




