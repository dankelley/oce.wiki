The point of this page is to help developers keep track of work assignments that come up in issues. Often, several work items will come up during issue discussion, without their nature being made obvious by the issue title. This wiki page prevents such work items from falling below the radar.

**DK checklist**
* add a function to guess column names, and use this in several spots, starting with `read.*` functions that are overly limited at the moment (e.g. `read.met()` only reads a subset of typical data) (20151215 issue
[796](https://github.com/dankelley/oce/issues/796))
* `as.ctd()` add `units` arg, remove e.g. `temperatureUnit` arg (20151211 [issue #794](https://github.com/dankelley/oce/issues/794))
* `as.ctd()` add `flags` arg, remove e.g. `temperatureFlag` arg (20151211 [issue #794](https://github.com/dankelley/oce/issues/794))

**DK completed checklist**

* `oceMagic()`: decide whether to recognize met files (20151215 [issue 799](https://github.com/dankelley/oce/issues/799)). (Decision: add it.)