## Cross package rules

Rule name|Explanation|Example
-----------------------|-----------|----
`arch-%`|Cross-compiles a package for an individual architecture. <br>A default toolchain version, located in `local.mk`, will be appended automatically.<br><br>To list all available architectures use `ls toolchains` from within the spksrc directory. Remove the prefix `syno-` for the actual architecture.|`make arch-88f6281`<br><br>You can specify a toolchain version by appending the version:<br>`make arch-88f6281-4.3`
`all-archs`|Cross-compiles a package for all [available arches](https://github.com/SynoCommunity/spksrc/pull/1669/files#diff-03673f6b8edacbe66b58298f02036ef0R25).

## SPK rules

Rule name|Explanation|Example
----------|-------|----
`arch-%`<br>`publish-arch-%`|Builds a package for an individual architecture. <br>A default toolchain version, located in `local.mk`, will be appended automatically.<br><br>To list all available architectures use `ls toolchains` from within the spksrc directory. Remove the prefix `syno-` for the actual architecture.|`make arch-88f6281`<br><br>You can specify a toolchain version by appending the version: `make arch-88f6281-4.3`.
`all-supported`<br>`publish-all-supported`|Builds packages for all [supported architectures](https://github.com/SynoCommunity/spksrc/pull/1669/files#diff-03673f6b8edacbe66b58298f02036ef0R28), with the latest available toolchain. Currently, packages will be built for all architectures that can run DSM5.1.<br><br>For DSM5.1 and higher, if the package does not depend on kernel sources (i.e. if `REQ_KERNEL` is not set in the Makefile), an `x64` package is built instead of individual `x86-64` packages (`avoton`, `bromolow`, `cedarview` and `x86`).
`all-legacy`<br>`publish-all-legacy`|Builds packages for all [legacy architectures](https://github.com/SynoCommunity/spksrc/pull/1669/files#diff-03673f6b8edacbe66b58298f02036ef0R29), and packages for [supported architectures](https://github.com/SynoCommunity/spksrc/pull/1669/files#diff-03673f6b8edacbe66b58298f02036ef0R28) with the previous major toolchain (currently 4.3).<br><br>The legacy rule will build individual `x86-64` packages instead of an `x64` package, regardless of the setting of `REQ_KERNEL`.
`all-archs-latest`<br>`publish-archs-latest`|Builds packages for all architectures with the latest minor version of each major toolchain version.<br>This rule combines the `all-supported` and `all-legacy` rules|Example: For the Bromolow architecture, two packages will be built: one built with the Bromolow-4.3 toolchain, and one built with the Bromolow-5.1 toolchain.
`all-archs`<br>`publish-all-archs`|Builds packages for all [available architectures](https://github.com/SynoCommunity/spksrc/pull/1669/files#diff-03673f6b8edacbe66b58298f02036ef0R25)
`all-toolchain-%`<br>`publish-all-toolchain-%`|Builds packages for all architectures with the specified toolchain version. Skips architectures if the specified toolchain version does not exist.|Example: `make all-toolchain-5` will build packages for any toolchain where version 5 is available(includes 5.0 and 5.1)<br>`make all-toolchain-4.3` will build packages for any toolchain where version 4.3 is available.
`latest-arch-%`<br>`publish-latest-arch-%`|Builds packages for the latest available version of the specified architecture. This rule has no other purpose than to support other rules.|`make latest-arch-bromolow`

# Notes
- Publishing rules (where `publish-` is prepended to the rule) are used to easily publish packages on a repository after building. To use these rules, `PUBLISH_URL` and `PUBLISH_API_KEY` should be specified in `local.mk`, and publish permissions are needed on the repository.
- If an architecture is added to `UNSUPPORTED_ARCHS` in the Makefile, that architecture is skipped during compilation and building. Example: By specifying `UNSUPPORTED_ARCHS = powerpc`, spksrc will show an error when running `make arch-powerpc`.
- If `REQUIRED_DSM` is set in the Makefile, older toolchains are skipped during compilation. Example: `REQUIRED_DSM = 5.0` means that packages will not be built with toolchain version 4.3 and older. spksrc will show an error when running `make arch-bromolow-4.3`.