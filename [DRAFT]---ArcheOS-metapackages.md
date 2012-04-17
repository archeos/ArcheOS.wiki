## This page describes the next ArcheOS metapackage system

### Present

At the moment ArcheOS packages are decided by the community and 'inserted" into the ArcheOS live image using the live-build facilities.
All packages to be installed are listed into three files: **gnome-core.list**, **archeos-core.list** and **archeos-extra.list** under **debian-live/config/chroot_local-packageslist/** folder (using live-build 2.X nomenclature).

Packages are manually inserted into one of these files following this schema:

* Packages that are part of the minimal gnome subsistem are inserted into **gnome-core.list**
* Software that ArcheOS takes from the official Debian repositories are inserted into **archeos-core.list**
* Software packaged by the ArcheOS Team or in any case inserted into the ArcheOS APT repository (http://repos.archeos.eu/apt/) should go into **archeos-extras.list**


