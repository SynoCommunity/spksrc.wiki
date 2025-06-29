# SynoCommunity OpenList package specific information

## Installation Notes

When filling in the `site_url`, it is not recommended to leave it blank, as it will affect certain functions.

> * thumbnailing LocalStorage
> * previewing site after setting web proxy
> * displaying download address after setting web proxy
> * reverse-proxying to site sub directories
> * ...

After the installation is complete, the configuration file is located at `/var/packages/openlist/var/config.json`.

To adjust the configuration, please see [OpenList Configuration File](https://docs.oplist.org/config/configuration.html) for all available options.

## Configuration of DSM folders as Local Storage in OpenList

This package runs as internal service user **sc-openlist** in DSM. If you want to configure DSM folders as OpenList Local storage, you must ensure that this user has the required permissions.

Please read [Permission Management](https://github.com/SynoCommunity/spksrc/wiki/Permission-Management) for details.


## General Notes

Full documentation of OpenList can be found at the [Official Documentation](https://docs.oplist.org/).
