Use [clgt](https://www.npmjs.com/package/clgt) from NPM to create the release notes

    clgt -t <ver>.. -u https://github.com/richardschneider/net-ipfs-api/commit

Where **ver** is the latest published version.

This creates `CHANGELOG.md`.  Goto [Draft Release](https://github.com/richardschneider/net-ipfs-api/releases/new), then paste the file and then edit.

[Appveyor](https://ci.appveyor.com/project/richardschneider/net-ipfs-api) will then build and push the new release to [NuGet](https://www.nuget.org/packages/Ipfs.Api)
