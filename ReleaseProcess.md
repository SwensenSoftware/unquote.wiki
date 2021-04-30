# Assumptions #

* Releases will be done from the master branch after squash-merging feature branch
* Feature-branch is thoroughly QA'd before merging to master (namely all unit tests pass)
* Release is performed with a machine that supports `make` (namely Linux) and has at least version 5.0.202 of `dotnet` installed
* All issues that will be included in the release are marked with a milestone

# Pre-release #

These pre-release steps are performed on a branch that is a candidate for release

* `make test` - all tests should pass
* `make verify` - output looks good for different test frameworks
* (optional) push release candidates by updating `src/Unquote/Unquote.nuspec` version following SemVer2.0 pattern like `<major>.<minor>.<patch>-rc.<release candidate number>` and then executing `make push`
* once all looks good, update `src/Unquote/Unquote.nuspec` version and `src/Unquote/Unquote.fsproj` Version property to final release version and Squash Merge the PR into master from the Github UI

# Release #

These release steps are performed the master branch that is ready for release

* (optional) `git clone` the [master branch](https://github.com/SwensenSoftware/unquote.git) to get a fresh copy of the latest
* Tag the release using `git tag <version number>` followed by `git push --tags`
* build, pack, and push the release to NuGet.org using `make push`

# Post-release #

* Close any issues associated with the release milestone
* Update the ReleaseNotes
    1. Create a new heading and summary description of the release
    1. Link to to the list of issue in the release (e.g. using an issue filter like `is:issue milestone:3.1.0 is:closed`).
* Manually close the milestone via the [Milestones](https://github.com/swensensoftware/unquote/milestones) page