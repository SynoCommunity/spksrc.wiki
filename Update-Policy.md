# Update Policy

## First class packages

Following packages are considered as update priority according to:
* user needs, because of provided features
* build chain coverage
* native language support like Python, Mono, Go...

Here is this *work-in-progress* package list:
* ffmpeg
* Transmission
* Radarr

## Publish

Following packages requires to be built and published for both DSM 5.2 and DSM
6.1 because of C++ and incompatible `libstdc++` versions:

* mono
* ffmpeg
* chromaprint
* mediainfo
* Sonarr/Radarr because of embedded mediainfo dependency
* Deluge because of Boost

## Constraints

* `openssl` 1.1 breaks API compatibility preventing `rtmpdump` to compile,
  requirement for `ffmpeg`

* `fontconfig` 2.12.91 requires `itstool` even with `--disable-docs` switch

* `x265` 2.6 `cmake` command fails unexpectedly

* `libvpx` 1.7.0 no longer support ppc architecture

* `chromaprint` 1.4.x no longer builds for `88f6281` because of toolchain GCC version
