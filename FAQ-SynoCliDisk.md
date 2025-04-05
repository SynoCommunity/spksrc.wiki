# SynoCommunity CLI Disk package specific FAQ

The `synocli-disk` package provides some disk related tools to advanced Linux users. <br/>
Most of the tools must be run as privileged user (root) to work or to get access to related resources.

- [e2fsprogs](http://e2fsprogs.sourceforge.net/) <br/> Ext2/3/4 filesystem userspace utilities. [GPL]

- [fuse](https://github.com/libfuse/libfuse/) <br/> The reference implementation of the Linux FUSE (Filesystem in Userspace) interface. [GPLv2, LGPLv2.1 (libfuse.so, libulockmgr.so)]

- [TestDisk](http://www.cgsecurity.org/wiki/TestDisk/) <br/> TestDisk is powerful free data recovery software. [GPLv2+]

- [ncdu](https://dev.yorhel.nl/ncdu) <br/> Ncdu is a disk usage analyzer with an ncurses interface. It is designed to find space hogs on a remote server where you don't have an entire graphical setup available, but it is a useful tool even on regular desktop systems. [MIT]

- [davfs2](http://savannah.nongnu.org/projects/davfs2) <br/> Mount a WebDAV resource as a regular file system. [GPLv3]
  
  Before you can mount webdav folders with davfs2, you have to execute once the following commands [see issue #4466](https://github.com/SynoCommunity/spksrc/issues/4466):
  
  Create links in `/usr/sbin`
  ```
  sudo ln -s /usr/local/bin/mount.davfs /usr/sbin/mount.davfs
  sudo ln -s /usr/local/bin/umount.davfs /usr/sbin/umount.davfs
  ```
  Create the user `davfs2:davfs2`:
  ```
  sudo synouser --add davfs2 "" "" 0 "" 0
  sudo synogroup --add davfs2 davfs2
  ```
- [lsscsi](http://sg.danny.cz/scsi/lsscsi.html) <br/> The lsscsi command lists information about SCSI devices in Linux. [GPLv2]

- [dar](http://dar.linux.free.fr/) <br/> DAR is a shell command that backs up from a single file to a whole filesystems, taking care of hard links, Extended Attributes, sparse files, MacOS's file forks, any inode type (including Solaris Door inodes), etc. Notes about the internals can be found [here](http://dar.linux.free.fr/doc/Notes.html). [GPLv3]

- [ddrescue](http://www.gnu.org/software/ddrescue/) <br/>GNU ddrescue is a data recovery tool. It copies data from one file or block device (hard disc, cdrom, etc) to another, trying hard to rescue data in case of read errors. [GNU GPL]

- [duf](https://github.com/muesli/duf) <br/> Disk Usage/Free Utility - a better 'df' alternative. [MIT]

- [gdu](https://github.com/dundee/gdu) <br/> Fast disk usage analyzer with console interface written in Go. [MIT]

- [dua](https://lib.rs/crates/dua-cli) <br/> A tool to conveniently learn about the disk usage of directories, fast! [MIT]

- [dutree](https://ownyourbits.com/2018/03/25/analyze-disk-usage-with-dutree/) <br/> A tool to analyze file system usage written in Rust. [GPLv3]

- [tdu](https://github.com/josephpaul0/tdu) <br/> Top Disk Usage. You want to know what is using all your disk space? This command-line tool estimates the disk space occupied by all files in a given path. It displays a sorted list of the biggest items. The estimation method is similar to the 'du -skx' command from GNU Coreutils package. [GPLv2]

- [s3backer](https://github.com/archiecobbs/s3backer/wiki/ManPage) <br/> s3backer is a FUSE/NBD single file backing store via Amazon S3. You can find a demo on how to use s3backer on [s3backer wiki](https://github.com/archiecobbs/s3backer/wiki/Running-the-Demo). [GPLv2]

- [smartmontools](https://www.smartmontools.org/) <br/> smartmontools contains two utility programs (`smartctl` and `smartd`) to control and monitor storage systems using the Self-Monitoring, Analysis and Reporting Technology System (SMART). <br/> 
When you call `smartctl` you will get the older version of Synology DSM. To call smartctl of this package, you can call `smartctl7` (or `/usr/local/bin/smartctl` or `/var/packages/synocli-disk/target/sbin/smartctl`). <br/>
To update the device database call `update-smart-drivedb`.
[GPLv2]

- [mergerfs](https://trapexit.github.io/mergerfs/) <br/> mergerfs is a [FUSE](https://en.wikipedia.org/wiki/Filesystem_in_Userspace) based [union filesystem](https://en.wikipedia.org/wiki/Union_mount) geared towards simplifying storage and management of files across numerous commodity storage devices. It is similar to mhddfs, unionfs, and aufs. <br/> 
mergerfs must be run as `root`.
[ISC]

- [disktype](https://disktype.sourceforge.net/) <br/> Detects the content format of a disk or disk image by checking for signatures of file systems, partition tables, and boot codes. [MIT]

- [gpart](https://github.com/baruch/gpart) <br/> Gpart is a small tool which tries to guess what partitions are on a PC type, MBR-partitioned hard disk in case the primary partition table was damaged. [GPLv2]
