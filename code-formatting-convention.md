Contributors are asked to adhere to the following code conventions.  But, before showing the long list, here's the simple rule: make your code look like the rest of the code, especially the code in whichever file you are editing.

* Make your code look similar to the code in the file you're editing.
* Do not end lines with space characters.
* Do not end files with blank lines.
* Avoid long lines (say over 120 characters).
* Avoid using `<<-` unless there is no practical alternative.
* Do not define variables you don't use.
* Do not call variables `T` or `F`.
* Name parameters in function calls, i.e. do not rely on parameter position.
* Define variables in `camelCase`, not `snakeCase`.
* Use base graphics, not `ggplot()`.
* Use base functions, not tidy functions.
* Do not use magrittr pipes or other operations.
* Do not use `|>` pipes until the year 2024, by which time we assume users will have a sufficiently new R to have these pipes.
* Indent with spaces, not tabs.
* Indent in increments of 4 spaces.
* Put the opening brace of `if` and `for` blocks on the same line as the keyword.
* Use your judgement in deciding whether to use braces for single-statement blocks. Clarity is the goal. If either the true or false branch is embraced, embrace both branches.  Favour braces for nested blocks.
* Do not put spaces before and after equals signs in function calls, e.g. write `fcn(x=1, y=2)`.
* Put a space after a comma, as in the previous illustration, and in e.g. `x[i, j]`.
* If you are documenting an argument that is listed in a template found in `man-roxygen`, try to ensure that your meaning is the same, and use the template rather than writing new text.
* Do not add dependencies on other packages unless the developers approve.
* Avoid importing functions unless necessary.
* Document functions using Roxygen2, but do not use `@export` in the documentation.
* If you add a new function, add it to `NAMESPACE` (see previous rule). Put it in the right spot, alphabetically.
* Use `oceDebug()` to help trace the action of your code. Study the existing code for conventions.
* In Roxygen documentation, refer to classes as e.g. `[ctd-class]`, to functions as e.g. `[fcn()]`, etc.
* Indent multi-line function arguments with 4 spaces, e.g.
```R
fcn <- function(arg1,
    arg2, ...)
```
* Put the opening brace of a function on a line by itself, in the first column, e.g.
```R
fcn <- function(arg)
{
...
}
```
