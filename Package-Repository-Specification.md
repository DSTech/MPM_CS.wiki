# Package Repository API


## Routes


MPM's API will include a variety of routes for the various means of fetching package information.

Many multi-return routes will use a specialized short version for identifying their subjects, with the primary purpose being to minimize server work where it is not necessary to retrieve the full set of information. These shortened versions contain only specific identifying information to that subject instance. As an example, the full listing of packages will only contain the package's ID, Version, Arch, Platform, and Side, along with the last updated time for that particular package.

Collection routes will be returned as a JSON Collection, which is an object containing the *Items* and *Data* properties, with the former containing the contents of the collection and the latter containing any additional data the particular route may send for that route.

Non-collection routes will return a similar construct with the *Items* property replaced with *Item*, which contains the direct value of the object. Data may still be added by the route for that object in the *Data* property.

| Route Types | Property | Type | Notes
| ------------|----------|------|------
| Collection | Items | T[] | The subject items
| Single | Item | T | The subject item
| Collection &amp; Single | Data | Object | Properties containing route-specific data that is not part of the subject object or pertains to the entire collection


### Packages


#### `[]` `/Packages`

| Routes | Type
| -------|-----
| `/packages` | PackageListing[]

| Parameters | Type | Default | Purpose
| -----------|------|---------|--------
| `?After` | Integer (Timestamp) | 0 (Unix Epoch) | Timestamp indicating when a package must have changed to be a returned subject item.

| Data Key | Value
| ---------|------
| `Arch` | All
| `Platform` | All
| `Side` | All
| `After` | `?After`

Provides listings for all registered packages.


#### `[]` `/Packages/...`

| Routes | Type
| -------|-----
| `/packages/<Arch>` | PackageListing[]
| `/packages/<Arch>/<Platform>` | PackageListing[]
| `/packages/<Arch>/<Platform>/<Side>` | PackageListing[]

| Parameters | Type | Default | Purpose
| -----------|------|---------|--------
| `Arch` | String (Arch) | All | Arch by which to select packages
| `Platform` | String (Platform) | All | Platform by which to select packages
| `Side` | String (Side) | All | Side by which to select packages
| `ID` | String (ID) | All | Package ID by which to select packages
| `Version` | String (Version) | All | Version by which to select packages
| `?After` | Integer (Timestamp) | 0 (Unix Epoch) | Timestamp indicating when a package must have changed to be a returned subject item.

| Data Key | Value
| ---------|------
| `Arch` | `Arch`
| `Platform` | `Platform`
| `Side` | `Side`
| `ID` | `ID`
| `Version` | `Version`
| `After` | `?After`

Provides listings for all registered packages meeting the specified filters. If no parameters are defaulted, left unspecified, or "All", the similarly-named Single route will be used instead.

#### `#` `/Packages/<Arch>/<Platform>/<Side>/<ID>/<Version>`

| Routes | Type
| -------|-----
| `/packages/<Arch>/<Platform>/<Side>/<ID>/<Version>` | Package

| Parameters | Type | Default | Purpose
| -----------|------|---------|--------
| `Arch` | String (Arch) | N/A | Arch by which to select packages
| `Platform` | String (Platform) | N/A | Platform by which to select packages
| `Side` | String (Side) | N/A | Side by which to select packages
| `ID` | String (ID) | N/A | Package ID by which to select packages
| `Version` | String (Version) | N/A | Version by which to select packages

| Data Key | Value
| ---------|------
| `Updated` | The time the entry was added or last changed on the repository

Provides the particular package or null if the package complying the filters does not exist.