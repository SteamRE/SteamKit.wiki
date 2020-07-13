## Pre-checklist

1. Ensure all Samples run correctly
2. Ensure all unit tests pass
3. Ensure CI passes

## Update and Deployment checklist

1. Update the version number in `Directory.Build.props`.
1. Update the release notes URL (`PackageReleaseNotes`) in the csproj.
1. Add a section for the new version to the top of `changes.txt`.
1. Create and publish a GitHub Release. The corresponding tag must be a valid SemVer identifier which will be used as the NuGet package version.

## Post-checklist

1. If any other SteamRE projects (e.g. [DepotDownloader](https://github.com/SteamRE/DepotDownloader)) require the newer version, update the NuGet dependency and make any other required code changes.