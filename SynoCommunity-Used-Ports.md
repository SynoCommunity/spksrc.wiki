### How to choose a port
* Take the default port if possible
* Take some common used port (for example another common SSH port is 2222)
* Use something in range 8xyz
 * x as low as possible
 * y unique per package
 * z=0 for HTTP
 * z=1 for HTTPS
* Prefix port number with protocol (tcp/_port_, udp/port)

Example: ZNC
### Applications on port 80
Application/Protocol | Port | URL
---------------------|------|----    
Adminer | 80 | /adminer
Bicbucstriim | 80 | /bbs
COPS | 80 | /cops
Fengoffice | 80 | /fengoffice
Full-text-rss | 80 | /full-text-rss
Horde | 80 | /horde
Jappix | 80 | /jappix
MantisBT | 80 | /mantisbt
Memcached | 80 | /phpMemcachedAdmin
Newznab | 80 | /newznab/www
Owncloud | 80 | /owncloud
Roundcube | 80 | /roundcube
ruTorrent | 80 | /rutorrent
Selfoss | 80 | /selfoss
Stockfish | 80 | /stockfish
Tiny Tiny RSS | 80 | /tt-rss
Wallabag | 80 | /wallabag/web

### Applications on other ports
Application/Protocol | Port
---------------------|----- 
Dnscrypt Proxy | 53 (10053 if DHCP server enabled), 8153 (monitoring dashboard)
Oscam (obsolete) | 83
DarkStat | 667
dante-sockd | tcp/1080 (default, different port can be defined in install wizard)
Node-RED | tcp/1880
Mosquitto | tcp/1883
go2rtc | tcp/1984 (API, HTTP)
Museek-plus (obsolete) | 2240, 2242
Monit | 2812
ntopng | 3000
Uptime Kuma | 3001
FirebirdSQL | 3050
squidguard | tcp/3128 (http proxy), tcp/563 (snews proxy)
OwnTone (forked-daapd) | 3689
subversion | 3691
Garage | 3900-3904
Salt Master | 4505, 4506
navidrome | 4533
Couchpotatoserver | 5050
Couchpotatoserver Custom | 5053  **(❗reserved on SRM for `Safe Access`)**
Nzbhydra | 5075
OpenList | 5244
Ejabberd | tcp/5280 (http webgui)
PostgreSQL | 5433
Kavita | 5500
Python Matter Server | 5580
plexivity | 6060
redis | 6379
mpd | 6600 (daemon) 6680 (http stream)
BitlBee | 6667 (irc)
Bazarr | 6767
Nzbget | 6789
Aria2 | 6800 (RPC), 6885-6999 (UDP)
Icecast | 8000  **(❗reserved on SRM for `Download Station`)**
Matrix Synapse | 8008
PlexPy Custom | 8010
ruTorrent | 8050 (rtorrent)
SABnzbd | 8080
SickChill | 8081
Lazylibrarian | 8082
Sickbeard Custom | 8083
Domoticz | 8084
Xdm | 8085
Nzbmegasearch | 8086
HTPC-Manager | 8087
OctoPrint | 8088
Sabnzbd-testing (obsolete) | 8089
Mylar | 8090
FileBrowser | 8091
Kiwix | 8092
Mylar3 | 8093
ntfy | 8094
qBittorrent | 8095
Jellyfin | 8096 (http webgui)
Beszel Hub | 8098
Deluge | 8112 (http webgui), 6881-6891 (incoming)
Home Assistant (hass.io as well as [HA Core](https://github.com/SynoCommunity/spksrc/wiki/FAQ-HomeAssistant)) | 8123
Firefox Sync Server 1.1 (obsolete) | 8130
Firefox Sync Server 1.5 | 8132
Vaultwarden | 8180
Headphones | 8181
Headphones Custom | 8182
ympd | 8184
myMPD | 8185
pyLoad | 8190
ffsync | tcp/8192
Znc | tcp/8250 (http webgui), tcp/8251 (https webgui)
Maraschino | 8260
Gateone | 8271
Haproxy | 8280 (stats), 8281 (dashboard)
Salt Master | 8282 (API)
SaltPad | 8283
Flexget | 8290
Stockfish | 8300
Shairport Sync | tcp/8303, udp/8304-8313
Radarr | tcp/8310
[Syncthing](https://docs.syncthing.net/users/firewall.html) | tcp/8384 (http gui), tcp/22000, udp/21027
Gitea | 8418
restic-rest-server | 8500
go2rtc | tcp/8554 (RTSP)
go2rtc | 8555 (WebRTC)
Forgejo | 8620
Lidarr | 8686
Readarr | 8787
SickRage | 8899
Sonarr (Nzbdrone) | 8989
Minio | tcp/9000 (API), tcp/9001 (Console)
Cockpit | 9090 (http webgui)
Transmission | tcp/9091, udp/9091 (bittorrent)
Node Exporter | tcp/9100
Jackett | 9117
Prowlarr | 9696
ActiveBackup Prometheus Exporter | 9763
ddns-go | 9876 (http, web config)
Tvheadend | 9981 (http), 9982 (https)
Zabbix Agent | 10050
Zabbix Server | 10051
Memcached | 11211
Ps3netsrv | 14167 (38008 until 1.47.37-7 - used by Synology Calendar CalDAV port http)
RabbitMQ | 15672 (http webgui)
go2rtc | udp/18443 (SRTP)
Demoservice | 18888
Demowebservice | 18889
rustdesk-server | 21115-21119
Beszel Agent | 45876
Kopia | 51515
UrBackup | 55414
uMurmur (µMurmur) | tcp/64738 (server), udp/64738 (voip)

