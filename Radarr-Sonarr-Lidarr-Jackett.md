## Introduction for Radarr/Sonarr/Lidarr/Jackett

The newer .NET packages provide many benefits but unfortunately not all architectures are supported.
Please follow the following instructions to find the latest working version for your package/NAS combination.
If you are unsure what architecture your NAS is running you can look it up here: https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model

## rtd1296 (armv8)

Radarr/Lidarr/Jackett .NET core versions should work correctly.

In case of Sonarr, that still requires Mono, please install mono version `5.8.0.108-11` from https://synocommunity.com/package/mono
Newer Mono versions have bug [related with https/ssl](https://github.com/mono/mono/issues/8648) and Sonarr will not work correctly with them.

## aarch64 Docker alternative

Warning - Experimental: If you don't know what you are doing this may cause data loss or damage your device:

https://wiki.servarr.com/Docker_ARM_Synology