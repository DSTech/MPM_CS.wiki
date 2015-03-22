## Table of Contents
1. [Summary](#summary)
2. [Command Line Interface](#command-line-interface) 
3. [Package Structure](#package-structure)
 * [Installation Scripts](#installation-scripts)
 * [Interfaces](#interfaces)
 * [Dependencies](#dependencies)
 * [Conflict Detection & Resolution](#conflict-detection-resolution)
4. [Repositories](#repositories)
 * [Repository API](#repository-api)
5. [Hash Stores](#hash-stores)
 * [Archive Structure](#archive-structure)

# Summary

Minecraft Package Manager (mpm) is a package manager designed to assist with installation and configuration tasks that arise in modded Minecraft.

MPM can be divided into two halves - a back end, implemented as a library, and one or more front ends utilizing the library that the user interacts with. For our first iteration we will be using a simple CLI (command line interface) that users can interact with, in a fashion similar to pacman, apt-get, or npm. In the future we may design a GUI, web interface, or automated tool as additional front ends.

Primarily, mpm deals with the installation, removal, upgrading and downgrading of _packages_. Typically, each mod will consist of one or more packages that the user will install. An individual version of a package is called a _build_, which contains information not applicable to all versions of a package.


# Command Line Interface

By default, an installation of MPM comes with mpm, a front-end to MPM that can be interacted with via a shell or command prompt.

On Linux, you can run mpm by typing the following in a shell of your choice:

`mpm command`

On Windows, you can run mpm by typing the following into a command prompt:

`mpm.exe command`

On all commands which may be given an instance parameter, a path may be substituted. If the current directory or one of its parents is an instance, it will be chosen as the default for the instance argument unless overridden. The user may _use_ an instance by name in order to register it as the default instance to affect from any non-mpm directory, but such an instance must be registered with mpm via _integrate_ in order to support this.

The following options are valid commands:

`init [--arch=latest] [--side=client] [--platform=current] [instancePath=.]`

* Creates a new instance 

`register [--name=<arch+side(e.g. 1.8client)>] [instancePath=.]`

* Loads an instance into the working set

`deregister [--name=<arch+side(e.g. 1.8client)>] [instancePath=.]`

* Unloads an instance from the working set

`deinit [instanceName]`

* Destroys an instance and removes it from the working set, requires an exact instance name and confirmation

`install [--instance=instanceName || -i instanceName] <packageName> [... || --version=(semver)]`

* Install a package at its newest compatible or specified version, or install multiple packages at their newest compatible versions

`uninstall [--instance=instanceName || -i instanceName] <packageName> [...]`

* Uninstall one or more packages

`purge [--instance=instanceName || -i instanceName] <packageName> [...]`

* Uninstall one or more packages and remove their configuration files

`update` / `sync`

* Refresh the cache of repository information on packages

`upgrade [--instance=instanceName || -i instanceName] [packageName] [... || --version=(semver)]`

* Updates a package to its newest or the specified version, or upgrade multiple packages to their newest versions

`dist-upgrade [--instance=instanceName || -i instanceName] arch`

* Updates all packages to the specified arch

# Package Structure

A package definition consists of:

*   Package Name
*   List of Authors allowed to maintain the repository metadata
*   A listing of available builds for the package
*   A 'last modified' timestamp accurate to the nearest millisecond.

*   Updated when anything related to the package is changed (e.g. new builds are added).

Similarly, a build definition consists of:

*   [Semantic Version](http://semver.org/)
*   Given Version
*   Arch (the version of Minecraft the mod is compatible with; e.g. 1.7.10)
*   Side (Client/Server/Universal)
*   Platform (Operating System and Bitness, e.g. Windows x64)
*   Interfaces this build provides
*   Interfaces required by this build
*   Dependencies upon other packages, optionally including a side specifier
**   Side specifiers mean that the dependency is only required on the specified side

*   Conflicts with other packages specific to this or several builds
*   Whether or not the build is tagged as _stable_
*   An ordered list of hashes identifying chunks for packages, in the order they should be concatenated to yield the package file.

Finally, a package file is a [gzipped](http://en.wikipedia.org/wiki/Gzip) tarball (e.g. package.tar.gz) consisting of:

*   A package definition file, "package.json", containing the build definition sans the Recommended tag and the hash list, as well as the _installation script_ for the package
*   An optional Readme.md for the package in question
*   All files referenced by the installation script
*   No files which are not mentioned either here or by the installation script

A semantic version is used to ease the creation of dependencies and conflicts between packages. A given version is the version of a mod that the authors have assigned to it, which may or may not be the same as the semantic version. In the case that the given version is not a semantic version, the maintainer must choose a semantic version appropriately based on the compatibility of that version of the mod with previous versions of the mod. If the author does not provide compatibility information upon changes of a module, a breaking change will be assumed: the major stride of the version number will be incremented and all others will be reset to zero. Any combination of semantic version, arch, platform, and dependencies must be unique, in that the same dependency set may be required by multiple versions, or the same version may be published to support alternate dependency sets, and that each platform can receive all sides and arches.

## Installation Scripts

Packages must define a process for installation through a declarative format. Files that will be placed by the installation procedure or removed by its reversal are to be named by the installation script with their paths both in the archive and in the resulting installation. Files that may be generated by the installed package, such as configuration files, may be defined as such in a separate manner. If these files are flagged as _configuration_ files, they will be preserved past removal of the package as long as their parent directory persists. A _purge_ operation will remove all files from a package, including configuration files. A client _must_ delete any files not currently accounted for by any installed package previous to launching an instance.

### File Declarations

```javascript
{
    source: "<URI>",
    hash: "<Hash of sourced file>",
    target: "<Path relative to instance root wherein the file will reside>",
}
```

File declarations are required for any file to be installed by mpm.

*   _source_: The path of the file (relative to the root of the package) to be installed (e.g. "BetterStorage-1.6.4-0.8.0.45.jar").

*   Optionally, a protocol can be specified for installing files located outside of packages, allowing URLs (e.g. "[](https://s3.amazonaws.com/Minecraft.Download/versions/1.8.3/minecraft_server.1.8.3.jar)https://s3.amazonaws.com/Minecraft.Download/versions/1.8.3/minecraft_server.1.8.3.jar") and other such sources to be specified. "file://" URIs are not permissible.

*   _hash_: A SHA-256 hash of the source file, used to ensure the integrity of a file.

*   Optional if _source_ names a file in the package. Clients _may_ choose to verify the integrity of the file if a hash is provided.
*   Required if _source_ utilizes a protocol (e.g. http:// or [](https://))https://). Clients _must_ verify the hash of files retrieved in this fashion.

*   _target_: The full file-path of the file to install, relative to the instance root (e.g. "mods/BetterStorage-1.6.4-0.8.0.45.jar").

Any file which is not targeted by an existing mod will be removed on launch or configuration operations. Files flagged as type _cache_ will be cleared on modifications to the package configuration. Any targeted as _configuration_ are cleared only on purge operations.

Wildcard Targets are a valid option for situations where file paths of items a package may create are unpredictable. These may be most useful in _extract_ definitions. Wildcard targets may only have the wildcard asterisk (*) at the end of their target path. Do not use wildcard paths in areas another package may modify, the changes will go unmonitored.

Multiple target combinations are possible by specification of an array of strings "targets" in place of the "target" attribute. Any file declaration may optionally specify a hash to help with instance file integrity validation.

Sourceless targets may be created for covering files created by the package at runtime. These files _must_ be of types of either _configuration_ or _cache_.  Configuration files are preserved across uninstallation and reinstallation, but destroyed on purge, while cache files are destroyed upon any operation that changes the package selection. Optional files, unlike standard file declarations, can be specified with wildcard paths through the use of the asterisk (*) character.

```javascript
{
    type: "configuration",
    targets: [
        "config/ic2_addons/*",
        "ic2.cfg"
    ]
}
```

Extraction file declarations are possible through specification of an _extract_ attribute. This attribute is an array of standard File Declarations, but does not support further extract operations. In a situation where this is necessitated, an alternative model should be instated which uses dependencies. In the internal file declaration, sources are relative to the source archive, and protocol modifiers are not available. The source file must be of a supported filetype (tar.gz, zip). Extract definitions may not be mixed with other types, and- for example- may not be directly claimed as _configuration_ or _cache_; this behavior should instead be directed to the definitions sequence internal to the _extract_ attribute.

```javascript
{
    source: "minecraft://1.7.4",
    hash: "Hash of the file to be downloaded",
    extract: [
        ...
    ]
}
```

_Hash Store_ files are accessible via the "hashstore://" URI modifier, wherein a descriptive name for the file will substitute for the URI. For example:

```javascript
{
    source: "hashstore://<SHA256 of the file>",
    description: "Forge .2078 for 1.7.10",
    target: "forge.jar",
}
```

If a mod author does not permit mpm hosting of their project, Hash Store file declarations are useful for allowing dependencies on such mods to exist. If, for example, a user required a file the author did not allow redistribution of, the hash stores would not be able to provide for the hash request. The user would be informed of the file they must locate manually via the description given after the "hashstore:" modifier, as well as the hash of the file required. If this situation is common enough, it may be useful for "stub" packages to be registered to the repository, containing dependency and interface information for the non-distributable mod, a link to the author's download page, and an up to date file declaration for the version specified.

Importantly, files brought in from external sources should still specify what files they may cause to be created, such as configuration files, or these may be deleted in an unexpected or unwanted manner.

## Interfaces

Interfaces are analogous to the notion of  an interface in programming languages, whereas packages are analogous to  classes. A package can provide (or “implement”) 0-to-many interfaces,  and can require 0-to-many interfaces.

Interfaces consist of:
*   Name
*   Semantic Version

The semantic version for an interface is of the form “x.y”, where x is the major version and y is the minor version.



## Dependencies

A package can list 0-to-many dependent packages and specify what versions of the package are acceptable. A dependency uses the following format: 

<name@version[@side=Universal]>

Here are some examples (Omitting side specifiers):

* `<BuildCraft@1.3.2>`
 * **Requires:** 1.3.2 (strict)
* `<BuildCraft@~1.3.2>`
 * **Requires:** [1.3.2, 1.4.0)
* `<BuildCraft@^1.3.2>`
 * **Requires:** [1.3.2, 2.0.0)
* `<BuildCraft@+1.3.2>`
 * **Requires:** >=1.3.2 (dangerous)

The _side_ parameter of dependencies is optional, and will default to the current side if available, or universal otherwise. If neither are available on a package that has not specified this value, an error will be raised; as an example, a server-only mod cannot be installed on a client, and if a dependency lists the server-only mod as a standard dependency, the mod will be uninstallable. Tagging that dependency with a "server" side specifier will cause it to only request installation while on a server.

The parameter is not meant to force a dependency to install, but rather to only request installation of the package when the instance shares the same Side configuration. This allows a single package to have dependencies specifically for installation upon servers, clients, or both at once, and is the core component in allowing "modpack" package groups to be installed on both a client and a server without having a special version for each side. On the _universal_ setting, the specifier is essentially ignored, and the current side will be preferred to a hybrid option, but no filtering will take place and resolution will continue as expected for universal or side-specific packages.



## Conflict Detection & Resolution

A _conflict_ is an issue that arises when a user attempts to install a set of incompatible packages alongside one another.

MPM handles both the _detection_ of conflicts and (if a fix exists) the _resolution_ of said conflicts.


### Automatic Conflicts

MPM is capable of automatically detecting and resolving certain types of conflicts between packages.

One such conflict occurs when two packages attempt to install the same file. For example: Let A and B be two different packages, where both A and B share one or more file declarations with the same target (e.g. "config/betterstorage.cfg"). If B depends upon A, the files installed by B will take precedence over the files installed by A. Otherwise, A and B are said to be in conflict, and installation shall not proceed.
### Manual Conflicts

Certain conflicts are outside of the scope of MPM and cannot be automatically detected. For conflicts such as these, packages _may_ manually specify the presence of a conflict with other packages. The _condition_ attribute must contain a pattern which holds true only under conflict circumstances. All conditions in a specified set must be true, but a condition may contain an _or_ attribute of an array of further conditions; this attribute _must_ contain further conditions, if it exists, or it will always return vacuously false. A similar _and_ attribute is supported, and will return vacuously true for empty sequences.

Resolutions are a set of rules on dependencies that may force and/or decline specific dependencies. This acts as a filter upon dependency resolution, requiring builds that are dependent upon specified packages/interfaces or refusing any that are dependent on the specified packages/interfaces. If a conflict does not specify a resolution, any configuration that introduces the unresolvable conflict will fail to apply. If a package is targeted by a conflict, the inverse condition ([a, b]=>c >> [c, b]=>a) on the targeted package resolving as true will allow a package to submit resolution to the original package's unresolvable conflict, allowing the maintainer of either package to submit fixes to their interactions.

```javascript
...
conflicts: [{
    condition: {
        and: [{
            interface: {name: "bukkit", version: "*"}
        }, {
            interface: {name: "forge"}//Excluded _version_ attribute implies _all_
        }]
    },
    resolution: {
        dependencies: {
            force: [{
                interfaces: ["forge"]
            }],
            decline: [{
                packages: ["bukkit"]
            }]
        },
        install: {
            packages: [ "dynmap-cb-bridge" ]
        }
    }
}]
...
```

# Repositories

Packages are tracked by _repositories_. An mpm user will choose one or more repositories to install packages from. A database in the repository is used to store information on tracked packages. MPM will sync with these databases, storing a local copy of all package listings and their versions. The client _should_  include a "LastSync" parameter with a request for the list of all packages. The client should also be able to store a cache of package metadata such that bandwidth of the repository is conserved.

## Repository API

### Routes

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

# Hash Stores

As a means for providing files in a trustworthy but expandable form, repositories do not provide the contents of files themselves, but instead merely a list of hashes. These hashes are to be calculated utilizing the SHA256  algorithm on a compressed and, optionally, split archive of the package.

## Archive Structure

An  archive is comprised of a leading hash and the binary content of the  package. The leading hash is to be a UTF8 representation of the hexadecimal SHA256 hash of the binary content of the package.

For an archive that is split into chunks, all portions are to be reassembled by concatenation in the order specified by the repository. Chunks are to be symmetrically encrypted from last to first using Rijndael with the hash of the as-of-yet-unencrypted contents of the preceding chunk in the file, while the first chunk in a file is to be encrypted with the name of the package to which it belongs, encoded in UTF8 representation. Each chunk is individually hashed to generate the identity that will be uploaded to the hash store(s). A hash store _must_ verify identities of individual chunks on upload.

The reassembly and verification sequence from chunks is as follows:

1.  Download the requisite chunks from any hash store that responds positively to a request for the given hash
 1.  Verify the hash for each chunk after downloading; if it does not match, try another hash store
 2.  Downloads need not occur in order, and _should_ be cached locally

2.  In the order specified by the build's details, decrypt each chunk
 1.  The encryption key for the initial chunk is the name of the package in UTF8
 2.  Hash the decrypted chunk from each step to determine the key for each following chunk

3.  Concatenate all the decrypted chunks into one file
4.  Verify the leading hash against the resulting file

 1.  If this fails to verify, the build metadata the repository provided is inaccurate
 2.  Failure here means that an alternative build should be suggested to the user, if possible

### Technical details

Before splitting into chunks, a _leading hash_ is applied. This hash is prepended to the content as a header, with a 16-bit integer at its beginning used to signify its length in bytes.

The first two bytes of an encrypted archive chunk are a 16-bit integer specifying the length of the IV used to encrypt it. The following bytes N bytes where N is the value of the previous 16-bit integer are the value of the IV. IVs are generated using `RijndaelManaged.GenerateIV` with default parameters. The remaining bytes of the chunk are its encrypted body. 32-byte encryption keys are derived from the given key using PBKDF2 (`Rfc2898DeriveBytes`) with 1000 iterations, salted by the IV.
