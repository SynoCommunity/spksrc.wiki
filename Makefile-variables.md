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
`REQUIRED_DSM`|define a required DSM version|`REQUIRED_DSM = 5.2`


## Available Variables in spk/ Makefiles
Variable name|Explanation|Example
-----------------------|-----------|----
`BETA`|Marks a Package as beta state|`BETA=1`
`ARCH`|overwrite the default arch (for web/python only packages)|`ARCH = `
`SPK_NAME`|the name of the SPK file prefix, once it’s compiled|`SPK_NAME = deluge'
`SPK_VERS`|This is the version number that will be displayed in the DSM Package Manager|`SPK_VERS = 1.3.12`
`SPK_REV`|revision of the SPK file. Displayed in the DSM Package Manager version as a hyphenated number|`SPK_REV = 5`
`SPK_ICON`|main picture or icon to be used in DSM Manager|`SPK_ICON = src/deluge.png`
`DSM_UI_DIR`|directory to specify where the SPK will be installed.Typically “app”, ie “/volume1/@appstore/”|`DSM_UI_DIR = app`
`BETA`|Setting BETA to 1 sets the icon in the DSM Package Manager to reflect a “Beta” text overlayed on top of the SPK pkg name.This serves to let the user know that there infact maybe issues with the SPK file itself|`BETA = 1`
`BUILD_DEPENDS`|During the compiling of the SPK package, the SPK requires these cross compiled applications to be compiled to support the SPK creation process. It addtion, when installing the the SPK on the Synology platform, these dependencies will be required to be installed for the SPK package to function|`BUILD_DEPENDS = cross/python cross/setuptools cross/pip cross/wheel'
`DEPENDS`|The SPK package application requires these supporting applications to operate on the Synology.|`DEPENDS  = cross/libtorrent cross/$(SPK_NAME)`
`WHEELS`|[https://github.com/SynoCommunity/spksrc/wiki/Using-wheels-to-distribute-Python-solutions](Usage)|`WHEELS = characteristic chardet pyasn1-modules python_libtorrent pyxdg Mako service-identity`
`SPK_DEPENDS`|The SPK requires this to function once installed|`SPK_DEPENDS = "python>=2.7.6-8"`
`REQUIRED_DSM`|This is the minimum DSM operating version for the SPK to be installed|`REQUIRED_DSM = 5.0`
`UNSUPPORTED_ARCHS`|exclude those arches from being build|`UNSUPPORTED_ARCHS=cedarview`
`MAINTAINER`|This is the SynoCommunity maintainer of the SPK package|`MAINTAINER = Diaoul`
`DESCRIPTION`|This a description of the SPK in the DSM Package Manager|`DESCRIPTION = "Description of app"`
`DESCRIPTION_FRE`|Description in French. Can be used in addition to DESCRIPTION|`Transmission est un client..`
`DESCRIPTION_SPN`|Description in Spanish. Can be used in addition to DESCRIPTION|Transmission es un cliente..`
`ADMIN_PORT`|web services port used by a web browser to access the SPK packages user interface|`ADMIN_PORT = 9091`
`RELOAD_UI`| |`RELOAD_UI = yes`
`DISPLAY_NAME`|The name displayed in the DSM Package Manager|`DISPLAY_NAME = Transmission`
`CHANGELOG`| |`CHANGELOG = "Enable sc-download group"`
`HOMEPAGE`|The webpage of the applications homepage|`HOMEPAGE = http://www.transmissionbt.com`
`LICENSE`|licensing the software used to create the SPK package is compiled under|`LICENSE  = GPLv2/GPLv3`
`WIZARDS_DIR`|various setup parameters needed at time of installation of the PKG|`WIZARDS_DIR = src/wizard/`
`INSTALLER_SCRIPT`|Required to install the SPK|`INSTALLER_SCRIPT = src/installer.sh`
`SSS_SCRIPT`|Start-Stop-Status script for the SPK|`SSS_SCRIPT = src/dsm-control.sh`
`FWPORTS`|Firewall ports to be opened when the SPK is installed.[https://github.com/SynoCommunity/spksrc/wiki/SynoCommunity-Used-Ports](SynoCommunity Ports)|`FWPORTS = src/${SPK_NAME}.sc`
`INSTALL_PREFIX`| |`INSTALL_PREFIX = /usr/local/$(SPK_NAME)`
`POST_STRIP_TARGET`| |`POST_STRIP_TARGET = deluge_extra_install`
`include`| |`include ../../mk/spksrc.spk.mk`

