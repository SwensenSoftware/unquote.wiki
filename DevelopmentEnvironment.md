***

## Visual Studio and F# ##

Development is primarily done in VS 2013 using the Unquote.sln solution. But VS 2010 is also used for maintaining .NET 4.0 support using the Unquote.v10.sln solution.

We support three different framework targets (note: Silverlight 4 support was dropped as of Unquote 3.0.0) and utilize source file linking and compilation symbols
* .NET 4.5
 * Solution: Unquote.sln
 * Project: Unquote.fsproj (contains all the actual source files)
 * Test Project: UnquoteTests.fsproj (contains all the actual test source files)
 * Compilation Symbol: n/a
* PCL Profile 259
 * Solution: Unquote.sln
 * Project: Unquote.Profile259 (links to source files in the Unquote.fsproj directory)
 * Test Project: UnquoteTests.Profile259.fsproj (links to test source files in the UnquoteTests.fsproj directory)
 * Compilation Symbol: PORTABLE
* .NET 4.0
 * Solution: Unquote.v10.sln
 * Project: Unquote.Net40 (links to source files in the Unquote.fsproj directory)
 * Test Project: UnquoteTests.Net40.fsproj (links to test source files in the UnquoteTests.fsproj directory)
 * Compilation Symbol: NET40

n.b. mono is also supported.

## Tests ##

Tests are self-hosted and use xUnit.net. The UnquoteTests.fsproj and UnquoteTests.Profile359.fsproj tests can be run in VS 2013 using the xUnit.net visual studio runner (there is a NuGet dependencies which should auto-wire this into Visual Studio). The UnquoteTests.Net40.fsproj needs to be run by some other means such as the xUnit.net desktop runner. Tests can be run in mono using `run-mono-tests.sh` (it uses a MONO compilation symbol).

## Verify ##

The verify projects typically contain failing tests that should be run in order to verify e.g. clean stack traces. Each verify project is meant to "verify" support for specific frameworks (like NUnit, Fuchu, xUnit.net, etc.).

## Dependencies ##

Unquote itself has no non-framework dependencies. But the Unquote test and verify projects do have some dependencies (e.g. xunit.net) which are managed by NuGet.

## Continuous Integration ##

TeamCity continuous integration server is hosted at http://teamcity.codebetter.com/project.html?projectId=project223&tab=projectOverview. Work needs to be done to make this truly functional. For now, all we have is build-ci.bat which compiles the code and packages artifacts. In fact, this CI server is long neglected and we should re-evaluate our options (e.g. AppVeyor and / or Travis). Our ultimate goal is to have a build server which can build, run tests, package artifacts, and possibly deploy releases.