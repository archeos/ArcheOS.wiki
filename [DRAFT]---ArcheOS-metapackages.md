## This page describes the next ArcheOS metapackage system

### Present

At the moment ArcheOS packages are decided by the community and 'inserted" into the ArcheOS live image using the live-build facilities.
All packages to be installed are listed into three files: **gnome-core.list**, **archeos-core.list** and **archeos-extra.list** under **debian-live/config/chroot_local-packageslist/** folder (using live-build 2.X nomenclature).

Packages are manually inserted into one of these files following this schema:

* Packages that are part of the minimal gnome subsistem are inserted into **gnome-core.list**
* Software that ArcheOS takes from the official Debian repositories are inserted into **archeos-core.list**
* Software packaged by the ArcheOS Team or in any case inserted into the ArcheOS APT repository (http://repos.archeos.eu/apt/) should go into **archeos-extras.list**

### Proposal

All packages should be inserted as dependencies into one of these metapackages:

* archeos-3d
* archeos-gps
* archeos-gis
* archeos-cad
* archeos-db 
* archeos-graphics
* archeos-photogrammetry
* archeos-publishing
* archeos-science
* archeos-other

All these metapackages are created from the **archeos-system** metapackage, on its turn created by the **archeos-meta** source package.

On the archeos/ArcheOS repository will remain only the **gnome-core.list** and **archeos-core.list** files, the latter one used to list the metapackages, plus the **archeos-system** metapackage.

This will bring some advantages:

1. Will be more simpler to add only a specific section of packages into ArcheOS, eg. only **archeos-gis** for people interested in geographical information systems. This can be also done during installation using [tasksel](http://wiki.debian.org/tasksel).
2. This will help ArcheOS Team to manage installed system, proposing upgrades and installing new software. To do this only updating the metapackages will be needed.
3. Will be more simple to upgrade the entire system from one version to another.
4. This will also mean less modification on the archeos/ArcheOS repository focusing mainly on package management.
5. Clearer division between package sections, also to address issues.