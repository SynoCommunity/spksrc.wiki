# DSM 7

## Developers

Developer Guide: https://global.download.synology.com/download/Document/Software/DeveloperGuide/Firmware/DSM/7.0/enu/DSM_Developer_Guide_7_0_Beta.pdf

```
# optional (most packages are alrady on master branch)
git checkout dsm7-packages
```

build all supported arches:

```
make -j`nproc` arch-x64-7.0 arch-armv7-7.0 arch-aarch64-7.0 arch-evansport-7.0
```

noarch build:

```sh
make && make TCVERSION=7.0
```

### New makefile variables

* `SYSTEM_GROUP = http`
    * add package to a system group (e.g. http, system)
* `SPK_GROUP`
    * override group, the default is `sc-{packagename}`
    * Synology uses this to add the package to a group, if the group already exists in the GUI the group will be renamed to `{groupname}__PKG_`. Synology also uses it for the following command, during package install/upgrade.
        * `chown sc-{packagename}:{SPK_GROUP}`
* `SPK_USR_LOCAL_LINKS`
    * Allows the package to link files to `/usr/local/etc` and `/usr/local/lib`
    * e.g. `SPK_USR_LOCAL_LINKS = etc:var/foo lib:libs/bar`

### Changes

* `${SYNOPKG_PKGDEST}/var/` -> `${SYNOPKG_PKGVAR}`
    * migrate files to preserve user settings/preferences from a DSM 6 package
        * pre-DSM7, SYNOPKG_PKGVAR gets set to SYNOPKG_PKGDEST/var to keep backwards compatibility and make migrating packages easier.
    * package files are only moved to permanent storage if SYNOPKG_PKGVAR is empty
    * `/var/packages/{package}/target/var` -> `/var/packages/{package}/var`
    * Why? On dsm7 SYNOPKG_PKGDEST gets overridden during package upgrades. See the Package Filesystem Hierarchy Standard (FHS) below.
* generic uninstall script:
    * new uninstall wizard which allows the user to choice whether to remove all files in
        * `/var/packages/{package}/var`
        * `/var/packages/{package}/etc`
        * `/var/packages/{package}/home`
        * `/var/packages/{package}/tmp`
* newer GCC versions
* packages are executed with `package` permissions
* new log file location during install
    * /var/log/packages/{package}.log

### Deprecated/Unsupported

* assuming root privileges in install/startup scripts or while running service
    * inc. `chmod`, `chown`, `su`, `synouser`, `synogroup` etc.
    * `synoacltool -get` is still allowed
* package managed groups e.g `sc-download`, `sc-media`
* busybox
    * start-stop-daemon / SERVICE_EXE
    * [group migrations from DSM 5](https://github.com/SynoCommunity/spksrc/wiki/Package-Migration#service-user-transition)
* `SPK_LINKS` please use `SPK_USR_LOCAL_LINKS` instead
* the former installer created link `/usr/local/{package-name} -> /var/packages/{package-name}/target` is not supported anymore due to restricted permissions. Any package specific installation or configuration must be updated to use `/var/packages/{package-name}/target` instead of `/usr/local/{package-name}`. This does not need DSM7 specific installer code as it is backwards compatible.

### Known Issue
On `armv7` and `aarch64` the gold linker in the toolchain is broken. See [#4494](https://github.com/SynoCommunity/spksrc/pull/4494#issuecomment-817243147)

### Learnings

* package users (`sc-{packagename}`) show up as "System Internal User" for shared folder permissions
* package users (`sc-{packagename}`) can have permissions set in the file manager for more granular control
* package groups no longer show up in the GUI
* VAAPI (for hardware acceleration) with ffmpeg make sure the resource file contains:
    * conf/resource: `{"video-driver":{}}`
    * This is needed to gain access to `/dev/dri/renderD128` 
* Package Filesystem Hierarchy Standard:

|Directory|Purpose|Mode|Creation Timing|Remove Timing|Script Variable|
|-|-|-|-|-|-|
|**etc**|permanant config storage|0755|installed/upgraded|none|none|
|**var** (since 7.0-40314)|permanant data storage|0755|installed/upgraded|none|SYNOPKG_PKGVAR|
|**tmp** (since 7.0-40356)|temporary data storage|0755|installed/upgraded|uninstalled/upgrading|SYNOPKG_PKGTMP|
|**home** (since 7.0-40759)|private storage|0700|installed/upgraded|none|SYNOPKG_PKGHOME|
|**target**|data extracted from `package.tgz|0755|installed/upgraded|uninstalled/upgrading|SYNOPKG_PKGDEST|

```
/var/packages/[package_name]
├── etc -> /usr/syno/etc/packages/[package_name]
├── var -> /volume[volume_number]/@appdata/[package_name]
├── tmp -> /volume[volume_number]/@apptemp/[package_name]
├── home -> /volume[volume_number]/@apphome/[package_name]
└── target -> /volume[volume_number]/@appstore/[package_name]
```

### Package migration

* Shared folder permissions: see [Transmission package](https://github.com/SynoCommunity/spksrc/tree/dsm7-packages/spk/transmission) for an example
   * set `SERVICE_WIZARD_SHARE = wizard_download_dir` in makefile
   * update install wizard
* WebServer with php: see [Adminer package](https://github.com/SynoCommunity/spksrc/blob/dsm7-packages/spk/adminer/src/conf/resource) for an example
* Create a Database with MariaDB: see [Wallabag package](https://github.com/SynoCommunity/spksrc/tree/dsm7-packages/spk/wallabag/) for an example - [resource file](https://github.com/SynoCommunity/spksrc/tree/dsm7-packages/spk/wallabag/src/conf/resource) - [wizards](https://github.com/SynoCommunity/spksrc/tree/dsm7-packages/spk/wallabag/src/wizard)
* packages with `SPK_COMMANDS` will function with no major changes
    *  All specified files will auto link to `/usr/local/bin/`
* `SERVICE_EXE` / (start-stop-daemon) with busybox
    * must migrate using the [generic service](https://github.com/SynoCommunity/spksrc/wiki/Service-Support) script:
    * SERVICE_COMMAND=
        * SVC_BACKGROUND=y
        * SVC_WRITE_PID=y

## End users

### Permission migration

#### Option 1 - Full Shared Folder access

* `Control Panel > Shared Folder > Edit > Permissions > System internal user`

![edit-permissions](https://user-images.githubusercontent.com/5497998/113526283-0a50a100-95a9-11eb-8605-35a5f4286894.png)
![shared-folder-permissions](https://user-images.githubusercontent.com/5497998/113527738-fbb8b880-95ad-11eb-86e1-a21441b88ac3.png)

#### Option 2 - Per folder access

In DSM **File Station**, select target folder, open "Properties" with right click and open the "Permissions" tab.

![parent-folder-permissions](https://user-images.githubusercontent.com/5497998/113527739-fce9e580-95ad-11eb-8414-74f5ee672c4d.png)
![per-folder-permissions](https://user-images.githubusercontent.com/5497998/113527735-f9565e80-95ad-11eb-8bda-864be22ec7b4.png)
![apply-to-sub-permissions](https://user-images.githubusercontent.com/5497998/113527741-fe1b1280-95ad-11eb-9bb8-0c0417e5f834.png)

