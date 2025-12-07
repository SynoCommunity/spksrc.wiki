# SynoCommunity CLI Monitor package specific FAQ

The `synocli-monitor` package provides some monitoring related tools to advanced Linux users:
- [busybox](https://busybox.net/) <br/> 
  This package includes some process utilities provided by busybox: iostat, pgrep, pmap, watch (and pstree on DSM 5). [GPL]

- [ionice](https://github.com/karelzak/util-linux) <br/> ionice - set or get process I/O scheduling class and priority. ionice it part of util-linux, a random collection of Linux utilities. [GPLv2]

- [lsof](https://lsof.readthedocs.io/) <br/> lsof is a command listing open files. [[License](https://github.com/lsof-org/lsof/blob/master/COPYING)]

- [nmon](http://nmon.sourceforge.net/) <br/> nmon (Nigel's performance Monitor) is a performance monitoring tool for Linux. <br/>
  njmon is similar but saves data to JSON format for a new generation of online time-series databases and web-browser graphing. [GPLv3]

- [iperf2](https://sourceforge.net/projects/iperf2/) <br/> A tool for measuring TCP and UDP network performance, based on iperf 2.0.5. [BSD]

- [iperf3](https://iperf.fr/) <br/> The iperf series of tools perform active measurements to determine the maximum achievable bandwidth on IP networks. It supports tuning of various parameters related to timing, protocols, and buffers. For each test it reports the measured throughput, loss, and other parameters. [three clause BSD]

- [htop](https://hisham.hm/htop/) (you need to call this with full path, as older version of htop is included in DSM 5.1 and newer)<br/> Interactive text-mode process viewer for Unix systems. The package is intended for DSM-5.0 or earlier where it\'s not available. [GPLv2]

- [btop](https://github.com/aristocratos/btop/) Resource monitor that shows usage and stats for processor, memory, disks, network and processes. [Apache 2.0]

- [cpulimit](https://github.com/opsengine/cpulimit/)<br/> CPU usage limiter for Linux. [GPLv2+]

- [bandwhich](https://github.com/imsnif/bandwhich#readme)<br/> CLI utility for displaying current network utilization by process, connection and remote IP/hostname. [MIT]

- [btm (bottom)](https://clementtsang.github.io/bottom)<br/> A customizable cross-platform graphical process/system monitor for the terminal. [MIT]

- [procs](https://github.com/dalance/procs#readme)<br/> A modern replacement for ps written in Rust. [MIT]

- [net-snmp](http://www.net-snmp.org/)<br/> Simple Network Management Protocol (SNMP) is a widely used protocol for monitoring the health and welfare of network equipment (eg. routers), computer equipment and even devices like UPSs. Net-SNMP is a suite of applications used to implement [SNMP v1](https://www.ietf.org/rfc/rfc1157.txt), [SNMP v2c](https://www.ietf.org/rfc/rfc1901.txt) and [SNMP v3](https://www.ietf.org/rfc/rfc2571.txt) using both IPv4 and IPv6.<br/>
Only command line tools are included in synocli-monitor package. The daemon `snmpd` is provided by Synology and running on DSM when activated. Synology provides a single command line tool `snmpwalk`. That's why you have to use full qualified name if you want to run snmpwalk provided by this package. [MIT]

- [lm-sensors](https://hwmon.wiki.kernel.org/)<br/> lm-sensors provides user-space support for the hardware monitoring drivers in Linux 2.6.5 and later. [GPLv2]
