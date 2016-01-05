# Assumptions #

* The latest revision in the master branch is ready for release and all unit tests pass
* Build steps are performed on Windows 7, 8.1, or 10
* All issues that will be included in the release are marked with a milestone and closed

# Build #

  1. `git clone` the [master branch](https://github.com/SwensenSoftware/unquote.git) to get a fresh copy of the latest
  1. Update version numbers (`<monumental>.<significant>.<minor or bug fix>`) and commit changes (`git add -u` followed by `git commit -m "increment version number to <version> in prep for release"`)
    * `AssemblyVersion` and `AssemblyFileVersion` in `\Unquote\AssemblyInfo.fs`, `\Unquote.Profile259\AssemblyInfo.fs`, and `\Unquote.Net40\AssemblyInfo.fs`
  1. Run `build.bat` using `cmd.exe`
    1. Enter the version number when prompted
    1. Check output for any errors
    1. The NuGet package and Downloads zip will be located at `\builds\Unquote-<version>\Unquote.<version>.nupkg` and `\builds\Unquote-<version>\Unquote-<version>.zip` respectively
  1. Perform quality assurance
    * Deploy `Unquote.<version>.nupkg` to a local NuGet repository and insure everything works properly through the VS 2010 and VS 2013 NuGet Package Managers
    * Unzip and test binaries in `Unquote-<version>.zip` for both F# interactive and normal F# projects.
  1. Repeat steps 3 and 4 as needed then `git push` version number commits and any other final tweaks.

# Release #
  * Update the ReleaseNotes
    1. Create a new heading and summary description of the release
    1. Link to to the list of issue in the release (e.g. using an issue filter like `is:issue milestone:3.1.0 is:closed`). n.b. this is a departure from the Google Code practice of listing each issue inline within the Release Notes.
  * Update any documentation
  * Upload zip to the Swensen Software hosted [downloads](http://www.swensensoftware.com/unquote)
  * Publish the NuGet package
    * Go to https://nuget.org/packages/upload and follow instructions.

# Finalize #

 * Tag the release using `git tag <version number>` followed by `git push --tags`
 * Manually close the milestone via the [Milestones](https://github.com/swensensoftware/unquote/milestones) page

# Process Improvement #

The following issues have been created for improving the build and release process
  * [Issue 74](../issues/74)
  * [Issue 75](../issues/75)

Other ideas
  * Improve scripting downloads to Swensen Software host
  * Script NuGet package publication.