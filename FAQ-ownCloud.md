# ownCloud FAQ (SynoCommunity Package)

## Default Login Credentials

* **Username**: admin
* **Password**: admin

## Using the occ Command

ownCloud’s `occ` command (ownCloud console) is ownCloud’s command-line interface. You can perform many common server operations with `occ`. To get started, use the following steps:

1. Enable [SSH](https://github.com/SynoCommunity/spksrc/wiki/FAQ-ssh) (if needed) and connect to your DiskStation.
2. Set up the following shortcuts:
```
oc_php=/usr/local/bin/php74
```
**For DSM 6:**
> ```
> oc_occ=/var/services/web/owncloud/occ
> oc_usr=http
> ```
**For DSM 7:**
> ```
> oc_occ=/var/services/web_packages/owncloud/occ
> oc_usr=sc-owncloud
> ```

Once those shortcuts are set up, you can execute an `occ` command like this:
```
sudo -u $oc_usr $oc_php $oc_occ --version
```

## My files are not in sync

If you are updating your ownCloud files outside of the web interface (e.g. [Accessing ownCloud Files Using WebDAV](https://doc.owncloud.com/server/10.15/classic_ui/files/access_webdav.html)) the **Files** view may not reflect your latest changes. To fix this, you can [Define how often filesystem changes are detected](https://doc.owncloud.com/server/10.15/admin_manual/configuration/server/config_sample_php_parameters.html#define-how-often-filesystem-changes-are-detected) using the following commands:

1. Enable maintenance mode.
```
sudo -u $oc_usr $oc_php $oc_occ maintenance:mode --on
```
2. Enable filesystem check.
```
sudo -u $oc_usr $oc_php $oc_occ config:system:set --type=integer filesystem_check_changes --value 1
```
3. Disable maintenance mode.
```
sudo -u $oc_usr $oc_php $oc_occ maintenance:mode --off
```