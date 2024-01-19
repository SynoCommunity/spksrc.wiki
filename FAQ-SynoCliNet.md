# SynoCommunity CLI Network package specific FAQ

### Remarks:

With synocli-net >= v2.0 the fritzctl tool is not bundled anymore. The respective github project is archived and it fails to build with newer golang compilers.

---

The `synocli-net` package provides some network related tools to advanced Linux users:
- [nmap](https://nmap.org/) <br/> Nmap ("Network Mapper") is a free and open source utility for network discovery and security auditing. Tools in package: `nmap`, `ncat`, `ndiff`, `nping`. [GPLv2]

- [netcat](https://netcat.sourceforge.net/) <br/> Netcat is a featured networking utility which reads and writes data across network connections, using the TCP/IP protocol. [GPLv2]

- [tmux](http://tmux.github.io) <br/> tmux is a terminal multiplexer, it enables a number of terminals or windows to be accessed and controlled from a single terminal. tmux is intended to be a simple, modern, BSD-licensed alternative to programs such as GNU screen. [BSD]

- [screen](http://www.gnu.org/software/screen/) <br/> Screen is a full-screen window manager that multiplexes a physical terminal between several processes, typically interactive shells. [GPLv2]

- [sshfs](https://github.com/libfuse/sshfs) <br/> sshfs is a network filesystem client to connect to SSH servers. [GPLv2]

- [socat](http://www.dest-unreach.org/socat/) <br/> socat - Multipurpose relay \(SOcket CAT)\. Socat is a command line based utility that establishes two bidirectional byte streams and transfers data between them. Because the streams can be constructed from a large set of different types of data sinks and sources, and because lots of address options may be applied to the streams, socat can be used for many different purposes. [GPLv2]

- [fritzctl (removed)](https://github.com/bpicode/fritzctl) <br/> fritzctl is a command line client for the AVM FRITZ!Box primarily focused on the AVM Home Automation HTTP Interface. [MIT]
  <br/>_latest version 1.4.23 (july 2018) does not build with go >= v16_

- [ser2net](http://ser2net.sourceforge.net/) <br/> Serial port to network proxy. ser2net provides a way for a user to connect from a network connection to a serial port. [GPLv2]

- [arp-scan](http://www.royhills.co.uk/wiki/index.php/Arp-scan_User_Guide) <br/> Command-line tool for system discovery and fingerprinting. It constructs and sends ARP requests to the specified IP addresses, and displays any responses that are received.
For fingerprinting and resource updates the `Perl` package is required. [MIT]

- [links](http://links.twibright.com/) <br/> Links is a web browser running in text mode. [GPLv2]

- [imapfilter](https://github.com/lefcha/imapfilter/)<br/>  IMAPFilter is a mail filtering utility. It connects to remote mail servers
  using the Internet Message Access Protocol (IMAP), sends searching queries to
  the server and processes mailboxes based on the results. It can be used to
  delete, copy, move, flag, etc. messages residing in mailboxes at the same or
  different mail servers. The 4rev1 and 4 versions of the IMAP protocol are
  supported.
  IMAPFilter uses the Lua programming language as a configuration and extension
  language. [MIT]

- [mtr](https://www.bitwizard.nl/mtr/) <br/> `My traceroute` (mtr) combines the functionality of the 'traceroute' and 'ping' programs in a single network diagnostic tool. [GPLv2]

- [etherwake](https://linux.die.net/man/8/ether-wake) <br/> Generate and transmit a Wake-On-LAN (WOL) Magic Packet. [GPL]

- `telnet` and `whois` from [inetutils](https://www.gnu.org/software/inetutils/) <br/> GNU network utilities. [GPLv3]

- `dig`, `mdig`, `delv` and `arpaname` from [ISC](https://www.isc.org/) <br/> BIND (Berkeley Internet Name Domain) is a complete, highly portable implementation of the DNS (Domain Name System) protocol. [MPL 2.0]

- [rsync](https://rsync.samba.org/) <br/> Rsync is a fast and extraordinarily versatile file copying tool. It can copy locally, to/from another host over any remote shell, or to/from a remote rsync daemon. It offers a large number of options that control every aspect of its behavior and permit very flexible specification of the set of files to be copied. It is famous for its delta-transfer algorithm, which reduces the amount of data sent over the network by sending only the differences between the source files and the existing files in the destination. Rsync is widely used for backups and mirroring and as an improved copy command for everyday use. [GPLv3]

- [xxHash](https://xxhash.com/) <br/> xxHash is an extremely fast non-cryptographic hash algorithm, working at RAM speed limit. It is proposed in four flavors (XXH32, XXH64, XXH3_64bits and XXH3_128bits). The latest variant, XXH3, offers improved performance across the board, especially on small data. [2-Clause BSD]


As requirement, [enable SSH service](FAQ-ssh) to gain access to your system.
