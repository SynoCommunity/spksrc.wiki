## Available Variables in cross/ Makefiles

Variable name|Explanation|Example
-----------------------|-----------|----
`%_TARGET `|ability to overwrite the default target values: (CONFIGURE, BUILD, INSTALL, PATCH, PATCH, DOWNLOAD, STRIP) also every PRE_ and POST_ state|`CONFIGURE_TARGET=myConfigure`
`GNU_CONFIGURE`|Use GNU Configure (adds --host --target flags)|`GNU_CONFIGURE = 1`
`CONFIGURE_ARGS`|add some extra flags to the configure option|`CONFIGURE_ARGS = --disable-test`
`ADDITIONAL_%_FLAGS`|add some extra flags besides the one set by spksrc values (ld, cxx, c)|`ADDITIONAL_LD_FLAGS=-L/some/path`
`DEPENDS`|package depends on those tools|`DEPENDS = cross/openssl`
`BUILD_DEPENDS`|package depends only needed for build (will not be included in spk)|`BUILD_DEPENDS = cross/ffmpeg`
`UNSUPPORTED_ARCHS`|exclude those arches from being build|`UNSUPPORTED_ARCHS=cedarview`
`REQUIRED_DSM`|The build process will exit when a lower than required DSM toolchain is used.|`REQUIRED_DSM = 5.2`
`PKG_DIST_FILE`|Provide a custom Name for the downloaded source file|`PKG_DIST_FILE = $(PKG_NAME)-$(PKG_VERS)`


## Available Variables in native/ Makefiles
Variable name|Explanation|Example
-----------------------|-----------|----
`%_TARGET `|ability to overwrite the default target values: (CONFIGURE, BUILD, INSTALL, PATCH, PATCH, DOWNLOAD, STRIP) also every PRE_ and POST_ state|`CONFIGURE_TARGET=myConfigure`
`GNU_CONFIGURE`|Use GNU Configure (adds --host --target flags)|`GNU_CONFIGURE = 1`
`CONFIGURE_ARGS`|add some extra flags to the configure option|`CONFIGURE_ARGS = --disable-test`
`NATIVE_%_FLAGS`|add some extra flags besides the one set by spksrc values (ld, cxx, c)|`NATIVE_LD_FLAGS=-L/some/path`
`DEPENDS`|package depends on those tools|`DEPENDS = cross/openssl`
`BUILD_DEPENDS`|package depends only needed for build (will not be included in spk)|`BUILD_DEPENDS = cross/ffmpeg`
`PKG_DIST_FILE`|Provide a custom Name for the downloaded source file|`PKG_DIST_FILE = $(PKG_NAME)-$(PKG_VERS)`


## Available Variables in spk/ Makefiles
Variable name|Explanation|Example
-----------------------|-----------|----
`SPK_NAME`|Package name|`SPK_NAME = deluge`
`SPK_VERS`|Software version|`SPK_VERS = 1.3.12`
`SPK_REV`|Package Revision number. Starts at `1`, goes up 1 for every subsequent release|`SPK_REV = 5`
`SPK_ICON`|Icon to be used in DSM|`SPK_ICON = src/deluge.png`
`DSM_UI_DIR`|DSM UI directory location, relative to `/var/packages/$PACKAGE/target/`|`DSM_UI_DIR = app`
`BETA`|Marks a package as beta|`BETA=1`
`ARCH`|Sets the arch to the specified value. Omitting a value sets `noarch`|`ARCH = `
`BUILD_DEPENDS`|Dependencies declared here are used during the build process, but are not included in the final package.|`BUILD_DEPENDS = cross/python cross/setuptools cross/pip cross/wheel`
`DEPENDS`|Requirements to compile and/or run the software after packaging|`DEPENDS  = cross/libtorrent cross/$(SPK_NAME)`
`WHEELS`|See [Using Python wheels](https://github.com/SynoCommunity/spksrc/wiki/Using-wheels-to-distribute-Python-solutions)|`WHEELS = characteristic chardet pyasn1-modules python_libtorrent pyxdg Mako service-identity`
`SPK_DEPENDS`|Packages that must be installed before installation of this package is allowed|`SPK_DEPENDS = "python>=2.7.6-8"`
`REQUIRED_DSM`|The build process will exit when a lower than required DSM toolchain is used.|`REQUIRED_DSM = 5.0`
`FIRMWARE`|The minimum DSM version|`FIRMWARE = 4.3-3776`
`UNSUPPORTED_ARCHS`|Exclude these arches from being built|`UNSUPPORTED_ARCHS=cedarview`
`MAINTAINER`|The creator of the package or current maintainer|`MAINTAINER = Diaoul`
`DESCRIPTION`|Package description shown in Package Center. Multiple languages are supported. Quotes and parentheses must be escaped by backslash. |`DESCRIPTION = It\'s a \"great\" package`, `DESCRIPTION_FRE = C\'est un \"super\" package in French`
`ADMIN_PORT`|Port for web based management interface of package|`ADMIN_PORT = 9091`
`RELOAD_UI`| |`RELOAD_UI = yes`
`DISPLAY_NAME`|The name displayed in Package Center|`DISPLAY_NAME = Transmission`
`CHANGELOG`|For every SPK_REV, a changelog is added|`CHANGELOG = "Enable sc-download group"`, `CHANGELOG = "1. First entry<br>2. Second entry"`
`HOMEPAGE`|Software homepage|`HOMEPAGE = http://www.transmissionbt.com`
`LICENSE`|Software license|`LICENSE  = GPLv2/GPLv3`
`WIZARDS_DIR`|Location of the wizard files|`WIZARDS_DIR = src/wizard`
`INSTALLER_SCRIPT`|Location of the installer script|`INSTALLER_SCRIPT = src/installer.sh`
`SSS_SCRIPT`|Location of the start-stop-script|`SSS_SCRIPT = src/dsm-control.sh`
`FWPORTS`|Location of service configure file. Allows user to create firewall rules for this package. See [SynoCommunity Ports](https://github.com/SynoCommunity/spksrc/wiki/SynoCommunity-Used-Ports)|`FWPORTS = src/${SPK_NAME}.sc`
`INSTALL_PREFIX`| |`INSTALL_PREFIX = /usr/local/$(SPK_NAME)`
`POST_STRIP_TARGET`| |`POST_STRIP_TARGET = deluge_extra_install`
`include`| |`include ../../mk/spksrc.spk.mk`

