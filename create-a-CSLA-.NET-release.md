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
1. IF ONLY DOING A NUGET RELEASE STOP HERE
1. Open the source\csladocs\csladocs.sln
 1. Build the solution in release mode
1. 