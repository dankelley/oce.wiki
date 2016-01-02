The point of this page is to help developers keep track of work assignments
that come up in issues. Often, several work items will come up during issue
discussion, without their nature being made obvious by the issue title. This
wiki page prevents such work items from falling below the radar.

**DK planned tasks**

* use `callNextMethod()` to simplify the `"[["` functions in: , `gps.R`, `ladp.R`, `landsat.R`, `sealevel.R`, `section.R`, `tidem.R`, `topo.R`, `windrose.R`



* decide whether *all* oce objects should have `metadata$flags` (20151221 I
  don't think so, since this is likely to be relevant only to a subset of
objects. For example, coastline data don't need flags, probably.)



**DK completed tasks**

* use `callNextMethod()` to simplify the `"[["` functions in: `adp.R`, `adv.R`, `ctd.R`, `echosounder.R` (20160102)


* merge `units` into `develop` (20160102)

* ensure there are no remnant e.g. `temperatureUnit` arguments (20160101)

* make `summary` use `callNextMethod()`, yielding display of units and improved
  DRY status: `adp`, `adv`, `argo`, `bremen`, `cm`, `coastline`, `ctd`,
`echosounder`, `gps`, `ladp`, `landsat`, `lisst`, `lobo`, `met`, `odf`, `rsk`,
`sealevel`, `section`, `tidem`, `topo`, `windrose` (20151229)

* base-level `oce` objects now have `metadata$units` (20151222 done in the
  `units` branch, which has *extensive* code changes and will not be merged
into `develop` until it has been used by DK for several days)

* `as.ctd()` add `units` arg, remove e.g. `temperatureUnit` arg (20151211
  [issue #794](https://github.com/dankelley/oce/issues/794))

* `as.ctd()` add `flags` arg, remove e.g. `temperatureFlag` arg (20151211
  [issue #794](https://github.com/dankelley/oce/issues/794))

* add a function to guess column names, and use this in `read.met()` (20151215
  [issue #796](https://github.com/dankelley/oce/issues/796))

* `oceMagic()`: recognize met files (20151215 [issue
  799](https://github.com/dankelley/oce/issues/799)).