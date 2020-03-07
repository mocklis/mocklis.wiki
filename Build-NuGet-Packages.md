# How to build Mocklis NuGet Packages

Currently there is no automated build process to create NuGet packages for Mocklis. The steps to do it manually are as follows:

## Make sure all tests pass and that the code builds cleanly

That should pretty much go without saying...

## Make sure that the code is committed

Mocklis uses SourceLink and the Git Repository to find source code to step through while debugging. Therefore it embeds the SHA of the actual commit in the NuGet package.

## Temporarily change the version number in the NuGet.msbuild file

There is a Version, an AssemblyVersion and a FileVersion to update. Mocklis uses SemVer 2.0 for the Version, and just the three numbers from the Version followed by .0 for the others. Should look something like this:

```
<Version>1.1.0-beta.1</Version>
<AssemblyVersion>1.1.0.0</AssemblyVersion>
<FileVersion>1.1.0.0</FileVersion>
```

Note that these changes should not be committed. They are just there to create the right version identifiers for the packages.

Note also that the latest pre-release version number often sits with Mocklis.Experimental, so this is the package to look at to avoid a clash.

## If there is an update to the MockGenerator two additional steps need to be taken

### 1. Build the MockGenerator in Release Mode

Do a Release build, and copy the generated NuGet package so somewhere where your build environment can get to it. Just a folder with a reference in your machine-wide NuGet.Config works perfectly for this (this file can be found at %appdata%\NuGet\), and the relevant addition is something like `<add key="LOCAL NUGET" value="C:\NuGet" />`)

### 2. Update Mocklis.csproj to use new package

This is the PackageReference line for the mockgenerator. Update the Version number to that of this build. Note that before version 1.1.0 this change needed to happen in Mocklis.Core.csproj.

## Update Mocklis.Experimental.csproj

Mocklis.Experimental is perpetually pre-release, so if this build is for a real release of Mocklis, say 1.2.0, then Mocklis.Experimental needs to have version with a pre-release suffix such as 1.2.0-beta-3.

If this build is for a pre-release then this does not have to be done.

If it's not a pre-release consider whether this package needs to be re-published at all.

## Build packages in Debug Mode

Mocklis is targeted at people writing and debugging unit tests. When figuring out what is going on, it helps to be able to step through source code using non-optimised code.

## Test the packages

Copy the packages to a local nuget share:
* Mocklis.Core
* Mocklis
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

## Commit changes to Mocklis.Core.csproj

If this had an update to the generator, you'll need to push a commit with this change. Revoke all other changes.
This commit has the standard commit message `Reference new version of MockGenerator after release`






