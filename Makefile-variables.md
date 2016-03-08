## Available Variables in cross/ Makefiles

Variable name|Explanation|Example
-----------------------|-----------|----
`%_TARGET `|ability to overwrite the default target values: (CONFIGURE, BUILD, INSTALL, 
PATCH, PATCH, DOWNLOAD, STRIP) also every PRE_ and POST_ state|`CONFIGURE_TARGET=myConfigure`
`GNU_CONFIGURE`|Use GNU Configure (adds --host --target flags)|`GNU_CONFIGURE = 1`
`CONFIGURE_ARGS`|add some extra flags to the configure option|`CONFIGURE_ARGS = --disable-test`
`ADDITIONAL_%_FLAGS`|add some extra flags besides the one set by spksrc values (ld, cxx, c)|`ADDITIONAL_LD_FLAGS=-L/some/path`
`DEPENDS`|package depends on those tools|`DEPENDS = cross/openssl`
`BUILD_DEPENDS`|package depends only needed for build (will not be included in spk)|`BUILD_DEPENDS = cross/ffmpeg`
`UNSUPPORTED_ARCHS`|exclude those arches from being build|`UNSUPPORTED_ARCHS=cedarview`
`REQUIRED_DSM`|define a required DSM version|`REQUIRED_DSM = 5.2`
``

## Available Variables in spk/ Makefiles
Variable name|Explanation|Example
-----------------------|-----------|----
`BETA`|Marks a Package as beta state|`BETA=1`
`ARCH`|overwrite the default arch (for web/python only packages)|`ARCH = `


