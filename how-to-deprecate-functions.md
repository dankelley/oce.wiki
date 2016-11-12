From the users' point of view, `oce` uses the bioconductor system for removing functions. From the developers' point of view, the steps are as follows.

1. The developers come to an agreement on whether to remove the function. This decision is not taken lightly, and it can take days to make a decision. The main arguments in favour of removing a function are that (a) it is deficient in a way that is troublesome to users and that would be difficult to rectify, (b) `oce` offers a superior alternative, (c) the function is "stale," not having been used by the developers or (as signalled by issue reports) by users and (d) the function does not match a design pattern that is favoured in `oce`. Of these, the last is the weakest argument, although it is always considered carefully, because it helps to maintain the usability of `oce`, generally.
2. The function is "deprecated". This has three components.

    a. Its documentation is altered, with the token `[deprecated]` being placed at the end of the title, with a warning being  put at the start of the description, and with a `@family` token being inserted.  (Follow the format of existing deprecated functions, which may be found by `grep`ing for `.Deprecated`.)
    b. A call to `.Deprecated()` is made at the start of the function.
    c. A not is added to the documentation item `oce-deprecated` (in `R/oce.R`). (This should include the date.)

3. After the next CRAN release, the source code moves to the "defunct" status. The steps are similar to the above; see the code for examples.