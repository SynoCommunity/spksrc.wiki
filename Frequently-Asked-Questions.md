## How do I add the SynoCommunity repository to my NAS?

Follow the instructions on https://synocommunity.com.



## I'm getting `Invalid location` when trying to add the repository?

Try again at a later time. If the issue persists, here are some troubleshooting suggestions:
- Are you running DSM version older than 6.2.4-25556 Update 2 
    - From the Changelog: *10. Updated the OpenSSL setting in response to new rules of Let's Encrypt certificates*
    - Please update the DSM to update the Certificate trust store.
    - Alternatively run `sudo mv /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt.bak && sudo curl -Lko /etc/ssl/certs/ca-certificates.crt https://curl.se/ca/cacert.pem`
- Are you connected via a VPN? Use a direct/local connection instead.
- Is your NAS able to successfully resolve `packages.synocommunity.com` to an IP address?
    - Log in to your NAS via SSH;
    - Run `nslookup packages.synocommunity.com`. You should get an IP address back (e.g. `104.31.95.179`)
- What is the DNS server configured on your NAS? A possible workaround is to set one or two public DNS servers in your Synology:
    - Open `Control Panel`>`Network`;
    - On the `General` tab, activate the checkbox called `Manually configure DNS server`;
    - Add in one or two of the DNS servers you want to use. (Google: `8.8.8.8`/`8.8.4.4`, OpenDNS: `208.67.222.222`/`208.67.220.220`);
    - Click `Apply`.

## I'm seeing a `400 Bad Request, The browser (or proxy) sent a request that this server could not understand`

https://packages.synocommunity.com is the repository URL, and is meant for your NAS only.

Visit https://synocommunity.com for details about the repository and the available packages.

## How can I check if a package is available for my model?

* Look up the architecture for your model with [Architecture per Synology model](https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model);
* Look up the package on [the package overview](https://synocommunity.com/packages), and check if your architecture is mentioned in the package details.

## My architecture is not listed in the package details. Can it be made available?

If an architecture is not listed, that is probably on purpose. Some packages cannot be compiled for certain architectures. PPC-based architectures (ppc* and qoriq) are known for this.

A second reason is new models. See [I have a new nas model. What has to be done to provide packages for it?](https://github.com/SynoCommunity/spksrc/wiki/Frequently-Asked-Questions#i-have-a-new-nas-model-what-has-to-be-done-to-provide-packages-for-it).

Search open and closed issues on [the bugtracker](https://github.com/SynoCommunity/spksrc/issues) to verify the question has not been asked before. If not, open an issue. Follow the instructions in [CONTRIBUTING](https://github.com/SynoCommunity/spksrc/blob/master/CONTRIBUTING.md).

## I have a new NAS model. What has to be done to provide packages for it?

A number of things need to happen before we can provide packages for a new model or a new architecture:
* A toolchain and kernel source must be available for that model;

Synology does not provide any public information on release dates of toolchains, kernel sources and other associated files. They generally state that it can take up to several months before those are made available.

Synology publishes the files on Sourceforge: https://sourceforge.net/projects/dsgpl/files/. Use [Architecture per Synology model](https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model) to look up the relation between a model and an architecture.
* The toolchain and kernel source has to be included in spksrc;

At this point, anyone can build packages for that model.
* The packages have to be built and published on the repository.

For x25 models available packages are documented in [#6584](https://github.com/SynoCommunity/spksrc/issues/6584)

## Which DSM versions do you support?

* spksrc can build packages for DSM4.0 and newer. However, due to the age of the toolchains, not all software can be compiled anymore.
* By default we publish the latest supported major DSM version in the SynoCommunity package repository; our latest supported version is currently DSM 7.
* Upon request, and based on best effort, we can publish packages for the previous DSM major version (currently DSM 5) on the SynoCommunity repository.
* For DSM4.2 and older, we might not be able to provide packages. You can try to build the packages yourself.

## A package should be available for my model and DSM version, but I can't find it in Package Center. What do I do?

* If the package is listed as a `beta` package on https://synocommunity.com/packages, make sure you have turned on `Yes, I want to see beta versions` in the Package Center settings;
* If you're using the search bar in Package Center, then select the drop-down arrow next to the magnifying glass, and set the value to `Community`.

## Do you provide direct/manual downloads for packages?

Yes, at https://synocommunity.com/packages

## I tried to install a package, and I get `Failed to install {package}`. What do I do?

Set the trust level in the Package Center settings to `Synology Inc. and trusted publishers`. See [How do I add the SynoCommunity repository to my NAS](https://github.com/SynoCommunity/spksrc/wiki/Frequently-Asked-Questions#how-do-i-add-the-synocommunity-repository-to-my-nas).

## A package does not start. What do I do?

Follow the instructions here: [CONTRIBUTING](https://github.com/SynoCommunity/spksrc/blob/master/CONTRIBUTING.md).

## A package does not show an icon in the DSM menu. How can I fix this?

The icon is shown to the user `admin` by default. To show it for other users, log in as a user with administrator privileges. Then choose one of the following methods:
* Open Control Panel > Privileges. Select the application and activate the checkbox for the users who should see the icon;
* Open Control Panel > User. Select the correct user, click `Edit` and open the tab Applications. Activate the checkbox for the application for which the icon should be shown.

Notes: 
* The icon does not affect access permissions;
* Packages that are command-line only will not show an icon.

## I'm trying to use a command-line only package, but I'm seeing `-ash {command} : not found`. Help?

Make sure you have set the path correctly, or use the full path to the binary. For some packages, we add a symlink to the most-used binary in `/usr/local/bin`, which is on $PATH by default.
Examples:
* `PATH=/usr/local/git/bin:$PATH git`
* `/usr/local/git/bin/git`


## How to query package status or start it from command line?

Only tested option is `synopkg status packagename` and `synopkg start packagename`

If you find `status` too slow to answer, here is a more technical work-around as `root`:

```
SYNOPKG_PKGNAME="packagename"
SYNOPKG_PKGDEST=/var/packages/${SYNOPKG_PKGNAME}/target
SYNOPKG_DSM_VERSION_MAJOR=6
export SYNOPKG_PKGNAME SYNOPKG_PKGDEST SYNOPKG_DSM_VERSION_MAJOR
/var/packages/${SYNOPKG_PKGNAME}/scripts/start-stop-status status
```
Notice that because of use of non-privileged service account for most DSM 6 packages, `start` and `stop` cannot be used to same way with `start-stop-status` package script.


## Packages from the Package Center Download but Won't Install. What Can I Do?

Sometimes, when trying to install a package from the Package Center, the process appears to stall without any errors or progress. If this happens, follow these steps to troubleshoot:

1. **Check Package Compatibility**: First, verify if your [architecture](https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model) is supported. Visit the [package overview](https://synocommunity.com/packages) and check the package details for compatibility with your system.

2. **Try a Manual Installation**: Download the package manually from the SynoCommunity page. When installing manually, errors may become visible that aren't shown during automated installation.

For example, in the case below, a conflict with another package (Emby Server) is causing the installation to fail:

![ezgif-1-a304ef0f0a](https://github.com/user-attachments/assets/b4cff845-7098-48aa-b591-338000a78d67)

**Solution**: Uninstall the conflicting package (in this case, Emby Server) before proceeding. This issue is known to Synology, and they are working on a fix.


## Where are the firewall rule files (`*.sc`) located and what are there for (Advanced, requires ssh)?

The rules show up in the firewall service picker. It allows easier management of firewall rules as it attaches a service name to a port number. It also ensures that the port cannot be used by a different service.

They are located in `/usr/local/etc/services.d/[Package_Name].sc` and can easily be removed via this command: `sudo servicetool --remove-configure-file --package [Package_Name].sc` This might be necessary if you cannot install a package because the file was left behind after an incomplete uninstallation.

<img src="https://user-images.githubusercontent.com/1246923/104807240-70f9c600-57d5-11eb-89dc-7571ea4096ce.png" alt="Port 9091 configured for this package is either used by another service or reserved for system use. Please disable or modify the conflicting service, or contact the developer to modify their package configuration." width="500"/>

## Downgrade a package without uninstalling (Advanced)

Instead of uninstalling the (higher) version, you can fake a lower version number by modification of the INFO file of the installed package.

   1. SSH into the disk station
   2. `sudo vi /var/packages/[Package_Name]/INFO`
   3. Modify version from e.g "5.20.1.34" to "1.0" and save the file
   4. Then it will display as 1.0 in DSM package center, and you can manually downgrade to an older version of the package.

## Download development and pre-release Packages created by github build action

***PREREQUISITE:*** you must have a github account (and sign in) to download artifacts.<br/>
***REMARKS:*** Build workflows expire and artifacts (and logs) are removed 90 days after the workflow was run.

Github build workflows are triggered when new commits of PRs (Pull Requests) are pushed and when PRs are merged.

Successsfully created packages in the ***Build*** workflow are added to artifacts files (zip archives) per ARCH-DSM-Version.
You find all workflows unter "Actions" in the top menu list. 

On a PR you find the latest Action under "Checks":

![grafik](https://github.com/user-attachments/assets/df3d8ba2-63da-49f7-afb0-c3d97ec1538d)

Or you navigate to "Checks" > "Build" to see the whole workflow and Artifacts:

![grafik](https://github.com/user-attachments/assets/6b476c60-12ef-4afd-b9e3-fc1cf096e720)

Continue to download the artifacts file for your model and DSM version.
You can find the ARCH for your model under [Package Archs](https://github.com/SynoCommunity/spksrc/wiki/Synology-and-SynoCommunity-Package-Architectures) in the wiki. Use the Generic Arch (x64 for x86_64, or armv7, aarch64) where available. For DSM 6 we provide packages for Version >= 6.2.4 and for DSM 7 for Version >= 7.1 (or Version >= 7.2 when 7.1 is not supported). Packages for SRM 1.x and DSM 5 are not available by github build actions.<br/>
Some packages are architecture independent and have `noarch` Artifacts for different DSM versions.

For manual installation in DSM Package Center, you first need to extract the spk file from the downloaded Artifacts zip archive.<br/>
In DSM Package Center choose "Manual Installation" to upload and install the package (*.spk file).

To verify whether a specific package is successfully built and added to the artifacts file, you can inspect the details of the build without prior download.<br>
Select the build job for your arch-version (like `Build (x64-7.1)`) and expand the `Build Status` Section. You find a list of the spk files created, and see packages that succeeded, failed or are skipped (unsupported for arch or version, or disable as BROKEN).

![grafik](https://github.com/user-attachments/assets/fd98a213-2d26-4d57-869f-dd6bb339f1ac)

You can always manually install packages without breaking integrated updates.<br/>And you can manually downgrade without uninstall (documented under `Downgrade a package without uninstalling (Advanced)` on this page) - if the package update does not irreversibly migrate its data.

<!--
More topics to document:
    ### Why you should not press the repair button in DSM 7?
    ### Where are packages installed to (and why do we prefer /var/packages/ as reference)?
--!>