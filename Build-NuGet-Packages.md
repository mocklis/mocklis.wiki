# How to build Mocklis NuGet Packages

Currently there is no automated build process to create NuGet packages for Mocklis. The steps to do it manually are as follows:

## Make sure all tests pass and that the code builds cleanly

That should pretty much go without saying...

## Make sure that versions are correct

The NuGet.msbuild should have the version for the libraries that we want to release. There should be overrides for the Experimental package so that it's a pre-release version.

Note that we need to update the version number in Mocklis.nuspec as well.

## Make sure that references between projects are correct

If a project is not to be released, make sure that other projects referencing it use a nuget reference to the oldest supported version instead of a direct project reference.

## Update Mocklis.nuspec

Make sure that the Mocklis package references the right versions of Mocklis.BaseApi and Mocklis.MockGenerator.

## Make sure that the code is committed

Mocklis uses SourceLink and the Git Repository to find source code to step through while debugging. Therefore it embeds the SHA of the actual commit in the NuGet package.

## Build everything in release mode

Note that the release mode build still uses debug for all code projects, i.e. Mocklis.BaseApi, Mocklis.Core, Mocklis.Serilog2 and Mocklis.Experimental.

## Test the packages

Copy the packages to a local nuget share:
* Mocklis
* Mocklis.Core
* Mocklis.BaseApi
* Mocklis.Serilog2
* Mocklis.Experimental

Then run up a new project, reference packages, and try out a few scenarios.

You can also unzip the nupkg files and see that they contain the right references.

## Upload the packages to NuGet.org

Log on to NuGet.org, upload the packages and see that they've been indexed correctly.

## Add a tag to the commit

Add a new tag, with the version prefixed with a single 'v'. (There are existing tags so just look at one of them...)
Push the tag.

## Add a new release in GitHub

Use the pushed tag to create a new release with relevant release notes in GitHub.




