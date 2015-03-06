## BitTorrent Sync 2
There is an official package provided by BitTorrent: http://help.getsync.com/customer/portal/articles/1888507-synology

**Question about it in the BitTorrent forum:** http://forum.bittorrent.com/


## Create sc-btsync group, for easy folder permissions

**What you need:**
* **BitTorrent Sync Beta installed over SynoCommunity** (https://synocommunity.com/)
* SSH must be activated (http://forum.synology.com/wiki/index.php/Enabling_the_Command_Line_Interface)
* A SSH client (Putty: http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)

**Short explanation:**

We create a group, which member will be the BitTorrent Sync user. So you can easily give permissions over the DSM.
 
**What to do:**

1. Stop the btsync package.

2. Connect with SSH to your Synology, login as root and use the admin password.

3. Run this two commands:

 `synogroup --add sc-btsync btsync`

 `synogroup --descset sc-btsync "SynoCommunity's BitTorrent Sync group"`

4. Start the btsync package.

5. Now you can give permissions via Control Panel -> Group.


## Change rescan interval, to let your DS sleep again

**What you need:**
* **BitTorrent Sync Beta installed over SynoCommunity** (https://synocommunity.com/)
* SSH must be activated (http://forum.synology.com/wiki/index.php/Enabling_the_Command_Line_Interface)
* A SCP client (WinSCP: http://winscp.net/eng/download.php)

**Short explanation:**

We will change the rescan interval and other options so does BitTorrent Sync doesn't wake the DS every 10 minutes. We also deactivate the debug output, which write every little change (peer connects, ...) to a file on disk.

**What to do:**

1. Stop the btsync package.

2. Go to folder `/usr/local/btsync/var`.

3. Create the file `debug.txt` containing `0000`.

4. Edit file `sync.conf` and add this after `  "pid_file" : "/usr/local/btsync/var/syncapp.pid",`:

  `  "folder_rescan_interval" : 86400,`
  
  `  "config_refresh_interval" : 86400,`

  `  "config_save_interval" : 86400,`

  You can change the interval, the unit are seconds. 86400 is one day, 604800 a week. When you never directly copy files to the DS and changes only come from clients or DS has only read-only folders you probably can choose a higher value.

5. Start the btsync package.


## Deactivate update message on WebGui

**What you need:**
* **BitTorrent Sync Beta installed over SynoCommunity** (https://synocommunity.com/)
* SSH must be activated (http://forum.synology.com/wiki/index.php/Enabling_the_Command_Line_Interface)
* A SCP client (WinSCP: http://winscp.net/eng/download.php)

**What to do:**

1. Stop the btsync package.

2. Go to folder `/usr/local/btsync/var`.

3. Edit file `sync.conf` and add this after `  "pid_file" : "/usr/local/btsync/var/syncapp.pid",`:

  `  "display_new_version" : false,`

4. Start the btsync package.