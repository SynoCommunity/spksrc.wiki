# Radarr/Sonarr/Lidarr/Jackett

The newer .NET packages provide many benefits but unfortunately not all architectures are supported.
Please follow the following instructions to find the latest working version for your package/NAS combination
If you are unsure what architecture your NAS is running you can look it up here: https://github.com/SynoCommunity/spksrc/wiki/Architecture-per-Synology-model

## rtd1296

Your NAS won't support the latest Mono version. Please install mono version 5.8.0.108-11 from https://synocommunity.com/package/mono


## aarch64 Docker alternative

Warning - Experimental: If you don't know what you are doing this may cause data loss or damage your device:

https://wiki.servarr.com/Docker_ARM_Synology