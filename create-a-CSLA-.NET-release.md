Prerequisites
-------------
You must have:

1. PC
 1. Visual Studio 2013 with the latest updates
 1. Xamarin
 1. Sandcastle installed
 1. WixToolkit installed
1. Mac
 1. Xamarin build server

NuGet release
-------------
1. Pull the latest code from MarimerLLC/csla
1. Open the csla.sln
 1. Do a solution search/replace of the previous version number to the new version number
 1. Build the solution in release mode
1. Open the csla android solution
 1. Do a solution search/replace of the previous version number to the new version number
 1. Build the solution in release mode
1. Open the csla ios solution
 1. Do a solution search/replace of the previous version number to the new version number
 1. Build the solution in release mode
1. Do NuGet release
 1. Open a powershell window
 1. Run the `nuget\Build All.ps1` script (add /prerelease:Beta for beta release)
 1. Make sure you have Rocky's NuGet key installed (see Nuget.org)
 1. Run the `nuget\Push All.ps1` script
1. IF ONLY DOING A NUGET RELEASE SKIP TO THE 'FINALIZE RELEASE' SECTION

Release with installer
----------------------
1. Open the source\csladocs\csladocs.sln
 1. Build the solution in release mode
1. Open a command prompt window
 1. cd to the WixSetup folder
 1. Run the `CopyDependencies.bat` script
1. Commit all changes into git 
1. Open a command prompt window
 1. Run the `cslarelease.bat` script
1. Open the wixsetup.sln
 1. Build the solution in release mode
 1. Rename `bin\release\wixsetup.msi` to `csla-4.5.700.msi` (use real version number)

Finalize Release
----------------
1. Update GitHub
 1. Commit all changes to git
 1. Add a tag for the release (i.e. `4.5.700`)
 1. Push to GitHub, including tags
1. In the GitHub releases web page create the release
 1. Attach the release to the tag
 1. Mark the release as pre-release or release
 1. If you created a setup msi, upload that into the release
