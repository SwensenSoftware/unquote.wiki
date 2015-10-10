***

## Visual Studio and F# ##

Development is primarily done in VS 2013 using the Unquote.sln solution. But VS 2010 is also used for maintaining .NET 4.0 support using the Unquote.v10.sln solution.



## Dependencies ##

Unquote itself has no non-framework dependencies. But the Unquote test and verify projects do have some dependencies (e.g. xunit.net) which are managed by NuGet.

## Continuous Integration ##

TeamCity continuous integration server is hosted at http://teamcity.codebetter.com/project.html?projectId=project223&tab=projectOverview. Work needs to be done to make this truly functional. For now, all we have is build-ci.bat which compiles the code and packages artifacts. In fact, this CI server is long neglected and we should re-evaluate our options (e.g. AppVeyor and / or Travis). Our ultimate goal is to have a build server which can build, run tests, package artifacts, and possibly deploy releases.