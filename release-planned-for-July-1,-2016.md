This page stores ideas for a release-planning phone meeting between CR and DK, initially planned for early 2016, but moved to July 1, 2016, because of a high potential of solidifying some very useful new features (e.g. units and flags).

**DK discussion items**

1. We may want to drop some of the 4-star issues, e.g. a new rsk file (unless you have a solution). **CR will do**

2. I definitely want some tests of whether oce works (builds and tests) with both the official gsw and the github one. I don’t want to force people to upgrade two packages at once. And I don’t think gsw-R is ready yet. For one thing, gsw-c is still being modified (although not in last 10 days). For another, I am pretty sure gsw-c has new functions that gsw-R should be providing. **DECISION: do not update gsw before oce**

3. I think 656/UHL is going to have to wait for another release. It’s just too hard.  **DECISION: do not attempt to fix 656 for upcoming release**

4. I think #707/landsat needs attention (by you, as I read the comments).I don't have any way to plan the timing of this issue because I don't know whether CR will find that it works, or not. **DECISION: postpone a fix to another release**

5. If 707 gets closed, and if CR can do something on 713 (or we drop it) then we should really be  in a position to release quite soon. I would highly prefer a release of code that has been untouched for a few weeks, by contrast to code that has had a lot of alterations in recent days. I therefore propose a mid-Oct release, if the issues can get cleared up by the last week of Sept.

6. I just notice that ``mapZones`` and ``mapMeridians`` are marked as "deprecated" and the note states removal by end of Sept 2014 (yup a year ago) so these should be deleted. **DECISION--formally mark with Deprecated()**

7. New colormaps -- **CR will contact Kirstin**

**CR Discussion items**

1. QC flags **DECISION--start with argo**

2. Rename ``drifter`` class to ``argo`` class. **RESOLUTION: done after conversation**

3. Decide whether to do this work in a new branch (and, if so, branching off what?) Possibly follow advice at http://nvie.com/posts/a-successful-git-branching-model/ which has pic as below.
![](http://nvie.com/img/git-model@2x.png)