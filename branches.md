Parent: [[Developer]]

* `master` is a stepping-stone to CRAN releases
* `prerelease` does not exist yet, but Dan and Clark have toyed with the idea of this being the branch that users select as an intermediate between the stable (but dated) CRAN release and the `develop` branch.
* `develop` is for developers and users who are able to deal with rapid changes in code that compiles but is not otherwise very stable
* `testing` is not used much, and may be deleted. In practice, `develop` plays the role of `testing`
* `kelley` is a branch used by Dan Kelley, and it often won't even build. (It tends to diverge from `develop` for only a few hours or days at a time)

In addition to these, there are some issue-related branches, with names like `issue1234` for issue number 1234 (we aren't there yet, though!), and also some topic-related branches, e.g. `rdi` is used for working on acoustic doppler profilers made by Teledyne/RD Instruments. None of these branches tends to be updated except when they are being worked on.