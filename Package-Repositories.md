Packages are tracked by _repositories_. An mpm user will choose one or more repositories to install packages from. A database in the repository is used to store information on tracked packages. MPM will sync with these databases, storing a local copy of all package listings and their versions. The client _should_  include a "LastSync" parameter with a request for the list of all packages. The client should also be able to store a cache of package metadata such that bandwidth of the repository is conserved and operations requiring the data may be sped up.

# API

The repository API provides several routes through which package metadata may be reached.

## Routes

#### Packages

    /packages
    /packages?LastSync={{UTC Timestamp}}

A list of all packages with only their names and a timestamp indicating their last update time included. If LastSync is specified, the server _may _choose to not include packages which have not been updated following the timestamp in the results. The client _must not_ rely on this behavior, and _must_ be able to tolerate receipt of a full result set without clearing the existing cache.

```javascript
[
    {
        name: “forge”,
        lastUpdated: 1424883323,
    },
    ...
]
```

    /packages/{packageName}
    /packages/{packageName1},{packageName2},{...}

A description of a specific package or list of packages with all builds included. In the second variant, an array of packages in the following format should be returned.

```javascript
{
    name: “forge”,
    authors: [ "forge@minecraftforge.net" ],
    builds: [
        {
            version: "11.14.1",
            givenVersion: "11.14.1.1328",
            interfaces: [
                { name: "forge", version: "11.14.1" },
            ],
            dependencies: {
                packages: [{
                    name: "minecraft",
                    version: "~1.8"
                }],
                interfaces: []
            },
            conflicts: [
                { name: "bukkit" }
            ],
            hashes: [
                "76C3FE6105E85C8C5A99FD65BF75DC9823F651B278C9679CDBB9BD9945DBCEB4",
            ],
        },
        {
            version: "10.13.2",
            givenVersion: "10.13.2.1291",
            interfaces: [
                { name: "forge", version: "10.13.2" },
            ],
            dependencies: {
                packages: [{
                    name: "minecraft",
                    version: "~1.7.10"
                }],
                interfaces: []
            },
            conflicts: [
                {
                    condition: {
                        package: { name: "bukkit" }
                    }
                }
            ],
            hashes: [
                "A516D1509EA509A98AA267429FA74F4B73A65ECC0FEDF1D8620DAD4498DB1FCE",
            ],
            recommended: true,
        },
    ],
}
```

    /packages/{packageName}/{buildVersion}

A description of a specific build for a package. Builds which are "unimportant" should still be available if the data is on the server for their information.

```javascript
{
    version: "11.14.1",
    givenVersion: "11.14.1.1328",
    conflicts: [ ... ],
    ...
}
```
