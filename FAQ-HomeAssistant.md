# SynoCommunity package Home Assistant Core

When enabling integrations, only pure-python module or cross-compiled modules
delivered in package as wheels will work.


## Available Integrations

Many integrations require additional native Python 3 modules that have to be
available as compiled wheels for the respective DSM architecture.

Here is an example of an error message visible in logs (accessible from webui or
on the system at `/var/packages/homeassistant/target/var/homeassistant.log`) when
module has to be built for architecture and requires a package upgrade to do
so:

```
2018-12-09 01:42:26 ERROR (Thread-10) [homeassistant.util.package]
Unable to install package homekit==0.10: Failed building wheel for gmpy2
Failed building wheel for py25519
```

Please submit a
[request for additonal integration](https://github.com/SynoCommunity/spksrc/issues/new)
you are
interested in. We will do our best to get it available in next version update.


This section will report "integrations" for which specific components are known
to fail or work and their current status on DSM.


## Manually edit the Configuration

Some Components are fully configurable in the Home Assistant Frontend, but others are based on manual settings in the configuration file.

To access the configuration file, you need to [enable SSH service](FAQ-ssh) to gain access to your system. 
You need a file editor like the default installed `vi` or `vim`. The installation of `nano` is recommended for beginners (contained in [SynoCli File Tools](https://synocommunity.com/package/synocli-file)). 

Then use the following command to edit the configuration according to
[application documentation](https://home-assistant.io/getting-started/configuration/)

```
sudo nano /var/packages/homeassistant/target/var/config/configuration.yaml
```


When restarting the service after configuration changes, please check the service log in the webui (or in `/var/packages/homeassistant/target/var/homeassistant.log`).

## Trouble shooting

As homeassistant has such a lot of dependent python packages, there are still incompatible packages after installation.

When an integration fails to install within homeassistant, this can often be solved by restarting homeassistant (either with restart in homeassistant or stop/run in the DSM package center).

## Related discussions

- How to give access to usb device [#4651](https://github.com/SynoCommunity/spksrc/issues/4651#issuecomment-850561562)


## State of the Default Integrations (Components)
State as of Home Assistant Package Versions
- 0.114.2-9
- 0.118.5-11
- 2021.1.5-13
- 2021.4.6 (not released as package)
- 2021.5.4 (not released as package)
- 2021.7.4 (not released as package)
- 2021.8.8-14
- 2021.9.7-15

| 🏁	| Name	| Version	| Remarks	|
| :--	| :--------	| :--	| :-----------	|
| ✔️	| 1-Wire	| 0.118.5	| 	|
| ✔️	| Abode	| 0.114.2	| 	|
| ✔️	| AccuWeather	| 0.114.2	| 	|
| ✔️	| Adax	| 2021.8.8	| 	|
| ✔️	| AdGuard Home	| 0.114.2	| 	|
| ✔️	| Advantage Air	| 0.118.5	| 	|
| ✔️	| AEMET OpenData	| 2021.4.6	| 	|
| ✔️	| Agent DVR	| 0.114.2	| 	|
| ✔️	| Airly	| 0.114.2	| 	|
| ✔️	| AirNow	| 2021.4.6	| 	|
| ✔️	| AirTouch 4	| 2021.9.7	| 	|
| ✔️	| AirVisual	| 0.114.2	| 	|
| ✔️	| AlarmDecoder	| 0.118.5	| 	|
| ✔️	| Almond	| 0.114.2	| 	|
| ✔️	| Ambee	| 2021.7.4	| 	|
| ☑️	| Ambiclimate	| 0.114.2	| needs manual configuration	|
| ❌️	| Ambient Weather Station	| 0.114.2	| 2021.9.7 No module named 'urlparse'	|
| ✔️	| Antifurto365 iAlarm	| 2021.5.4	| 	|
| ✔️	| Apple iCloud	| 0.114.2	| 	|
| ❌️	| Apple TV	| 2021.1.5	| failed to integrate dependency 'google'	|
| ✔️	| Arcam FMJ Receivers	| 0.114.2	| 	|
| ✔️	| ASUSWRT	| 2021.4.6	| 	|
| ✔️	| Atag	| 0.114.2	| 	|
| ✔️	| August	| 0.114.2	| 	|
| ✔️	| AVM FRITZ!Box Call Monitor	| 2021.4.6	| 	|
| ✔️	| AVM FRITZ!Box Tools	| 2021.5.4	| 	|
| ✔️	| AVM FRITZ!SmartHome	| 0.114.2	| 	|
| 	| Avri	| <= 0.118.5	| 	|
| ✔️	| Awair	| 0.114.2	| 	|
| ✔️	| Axis	| 0.114.2	| 	|
| ✔️	| Azure DevOps	| 0.114.2	| 	|
| ✔️	| Belkin WeMo	| 0.114.2	| 	|
| ✔️	| BleBox devices	| 0.114.2	| 	|
| ✔️	| Blink	| 0.114.2	| 	|
| ✔️	| BMW Connect Drive	| 2021.1.5	| 	|
| ✔️	| Bond	| 0.114.2	| 	|
| ✔️	| Bosh SHC	| 2021.7.4	| 	|
| ✔️	| Broadlink	| 0.118.5	| 	|
| ✔️	| Brother Printer	| 0.114.2	| 	|
| ✔️	| BSB-Lan	| 0.114.2	| 	|
| ✔️	| Buienradar	| 2021.7.4	| 	|
| ✔️	| Canary	| 0.118.5	| 	|
| ✔️	| Certificate Expiry	| 0.114.2	| 	|
| ✔️	| ClimaCell	| 2021.4.6	| 	|
| ✔️	| Cloudflare	| 0.118.5	| 	|
| ✔️	| CO2 Signal	| 2021.8.8	| 	|
| ✔️	| Coinbase	| 2021.7.4	| 	|
| ✔️	| Control4	| 0.114.2	| 	|
| ✔️	| CoolMasterNet	| 0.114.2	| 	|
| ✔️	| Coronavirus (COVID-19)	| 0.114.2	| 	|
| ✔️	| Daikin AC	| 0.114.2	| 	|
| ✔️	| deCONZ	| 0.114.2	| 	|
| ✔️	| Denon AVR Network Receivers	| 0.114.2	| 	|
| ✔️	| Denon HEOS	| 0.114.2	| 	|
| ✔️	| devolo Home Control	| 0.114.2	| 	|
| ✔️	| Dexcom	| 0.114.2	| 	|
| ✔️	| Dialogflow	| 0.114.2	| web hook	|
| ✔️	| DirecTV	| 0.114.2	| 	|
| ✔️	| DoorBird	| 0.114.2	| 	|
| ✔️	| DSMR Slimme Meter	| 2021.8.8	| 	|
| ✔️	| Dune HD	| 0.114.2	| 	|
| ✔️	| ecobee	| 0.114.2	| 	|
| ✔️	| Elexa Guardian	| 0.114.2	| 	|
| ✔️	| Elgato Light	| 0.114.2	| 	|
| ✔️	| Elk-M1 Control	| 0.114.2	| 	|
| ✔️	| Emulated Roku	| 0.114.2	| 	|
| ✔️	| EnOcean	| 0.114.2	| 	|
| ✔️	| Enphase Envoy	| 2021.5.4	| 	|
| ✔️	| Environment Agency Flood Gauges	| 0.118.5	| 	|
| ✔️	| Epson	| 0.118.5	| 	|
| ✔️	| ESPHome	| 0.114.2	| 	|
| ✔️	| Ezwiz	| 2021.5.4	| 	|
| ✔️	| FAA Delays	| 2021.4.6	| 	|
| ✔️	| FireServiceRota	| 2021.1.5	| 	|
| ❌️	| Fjäråskupan	| 2021.9.7	| No such file or directory: 'bluetoothctl'	|
| ✔️	| Flick Electric	| 0.114.2	| 	|
| ✔️	| Flipr	| 2021.8.8	| 	|
| ✔️	| Flo	| 0.118.5	| 	|
| ✔️	| Flu Near You	| 0.114.2	| 	|
| ✔️	| Flume	| 0.114.2	| 	|
| ✔️	| Forecast.Solar	| 2021.7.4	| 	|
| ✔️	| forked-daapd	| 0.114.2	| 	|
| ✔️	| Foscam	| 2021.4.6	| 	|
| ✔️	| Freebox	| 0.114.2	| 	|
| ✔️	| Freedompro	| 2021.7.4	| 	|
| ✔️	| Garages Amsterdam	| 2021.7.4	| 	|
|  	| Garmin Connect	| 0.114.2, <= 2021.7.4	| 	|
| ✔️	| Geofency	| 0.114.2	| web hook	|
| ✔️	| GeoNet NZ Quakes	| 0.114.2	| 	|
| ✔️	| GeoNet NZ Volcano	| 0.114.2	| 	|
| ✔️	| GIOŚ	| 0.114.2	| 	|
| ✔️	| Glances	| 0.114.2	| 	|
| ✔️	| Global Disaster Alert and Coordination System (GDACS)	| 0.114.2	| 	|
| ✔️	| Goal Zero Yeti	| 0.118.5	| 	|
|  	| Gogogate2	| <= 0.114.2	| 	|
| ✔️	| Gogogate2 and iSmartGate	| 0.118.5	| 	|
| ✔️	| Google Cast	| 0.114.2	| 	|
| ✔️	| Google Hangouts	| 0.114.2	| 	|
| ✔️	| Google Maps Travel Time	| 2021.5.4	| 	|
| ✔️	| GPSLogger	| 0.114.2	| web hook	|
| ✔️	| Gree Climate	| 0.118.5	| needs device	|
|  	| Griddy Power	| <= 2021.1.5	| 	|
| ✔️	| Growatt Server	| 2021.7.4	| 	|
| ✔️	| Habitica	| 2021.4.6	| 	|
| ✔️	| Hayward Omnilogic	| 0.118.5	| 	|
| ✔️	| Hi-Link HLK-SW16	| 0.114.2	| 	|
| ✔️	| Hisense AEH-W4A1	| 0.114.2	| 	|
| ✔️	| Hive	| 2021.4.6	| 	|
| ✔️	| Home Assistant iOS	| 0.114.2	| 	|
| ☑️	| Home Connect	| 0.114.2	| needs manual configuration	|
| ✔️	| HomeKit 	| 0.118.5	| 	|
|  	| HomeKit Bridge	| <= 0.114.2	| 	|
| ✔️	| HomeKit-Controller	| 0.114.2	| 	|
| ✔️	| HomematicIP Cloud	| 0.114.2	| 	|
| ☑️	| Honeywell Lyric	| 2021.4.6	| needs manual configuration	|
| ✔️	| Honeywell Total Connect Comfort (US)	| 2021.8.8	| 	|
| ✔️	| Huawei LTE	| 0.114.2	| 	|
| ✔️	| Huisbaasje	| 2021.4.6	| 	|
| ✔️	| Hunter Douglas PowerView	| 0.114.2	| 	|
| ✔️	| HVV Departures	| 0.114.2	| 	|
| ✔️	| Hyperion	| 2021.1.5	| 	|
| ✔️	| IFTTT	| 0.114.2	| web hook	|
| ✔️	| IKEA TRÅDFRI	| 0.118.5-11	| 	|
| ✔️	| Insteon	| 0.118.5	|  	|
| ✔️	| Instituto Português do Mar e Atmosfera (IPMA)	| 0.114.2	| 	|
| ✔️	| Internet Printing Protocol (IPP)	| 0.114.2	| 	|
| ✔️	| iotawatt	| 2021.9.7	| 	|
| ✔️	| IQVIA	| 0.118.5-12	| 	|
| ✔️	| iRobot Roomba	| 0.114.2	| 	|
| ✔️	| Islamic Prayer Times	| 0.114.2	| 	|
| ✔️	| Itho Daalderop Spider	| 0.114.2	| 	|
| ✔️	| iZone	| 0.114.2	| 	|
| ✔️	| Jandy iAqualink	| 0.114.2	| 	|
| ✔️	| JuiceNet	| 0.114.2	| 	|
| ✔️	| Keenetic NDMS2 Router	| 2021.4.6	| 	|
| ✔️	| KMtronic	| 2021.4.6	| 	|
| ✔️	| Kodi	| 0.118.5	| 	|
| ✔️	| Konnected.io	| 0.114.2	| 	|
| ✔️	| Kostal Plenticore Solar Inverter	| 2021.5.4	| 	|
| ✔️	| Kraken	| 2021.7.4	| 	|
| ✔️	| Kuler Sky	| 2021.1.5	| 	|
| ☑️	| Legrand Home+ Control	| 2021.8.8	| needs manual configuration	|
| ✔️	| Life360	| 0.114.2	| 	|
| ✔️	| LIFX	| 0.114.2	| 	|
| ✔️	| LiteJet	| 2021.4.6	| 	|
| ✔️	| Litter-Robot	| 2021.4.6	| 	|
| ✔️	| Local IP-Address	| 0.114.2	| 	|
| ✔️	| Locative	| 0.114.2	| web hook	|
| ☑️	| Logi Circle	| 0.114.2	| needs manual configuration	|
| ✔️	| Logitech Harmony Hub	| 0.114.2	| 	|
| ✔️	| Logitech Squeezebox	| 0.114.2	| 	|
| ✔️	| Luftdaten	| 0.114.2	| 	|
| ✔️	| Lutron Caséta	| 2021.4.6	| 	|
| ✔️	| Mailgun	| 0.114.2	| web hook	|
| ✔️	| Mazda Connected Services	| 2021.4.6	| 	|
| ✔️	| MELCloud	| 0.114.2	| 	|
| ✔️	| Météo-France	| 0.114.2	| 	|
| ✔️	| Meteorologisk institutt (Met.no)	| 0.114.2	| 	|
| ✔️	| Met Office	| 0.114.2	| 	|
| ✔️	| Met Éireann	| 2021.5.4	| 	|
| ✔️	| Meteoclimatic	| 2021.7.4	| 	|
| ✔️	| Mikrotik	| 0.114.2	| 	|
| ✔️	| Mill	| 0.114.2	| 	|
| ✔️	| Minecraft Server	| 0.114.2	| 	|
| ☑️	| Minut Point	| 0.114.2	| needs manual configuration	|
| ☑️	| Mobile App	| 0.114.2	| needs mobile App for integration	|
| ✔️	| Modern Forms	| 2021.7.4	| 	|
| ✔️	| Monoprice 6-Zone Amplifier	| 0.114.2	| 	|
| ✔️	| Motion Blinds	| 2021.1.5	| 	|
| ✔️	| motionEye	| 2021.5.4	| 	|
| ✔️	| MQTT	| 0.114.2	| 	|
| ✔️	| Mullvad VPN	| 2021.4.6	| 	|
| ✔️	| MusicCast	| 2021.7.4	| 	|
| ✔️	| mutesync	| 2021.5.4	| 	|
| ✔️	| MyQ	| 0.114.2	| 	|
| ✔️	| mysensors	| 2021.4.6	| 	|
| ✔️	| National Weather Service (NWS)	| 0.114.2	| 	|
| ☑️	| Neato Botvac	| 0.114.2	| needs manual configuration	|
| ☑️	| Nest	| 0.114.2	| needs manual configuration (x86/x64 only)	|
| ✔️	| Netatmo	| 0.114.2	| 	|
| ✔️	| Nettigo Air Monitor	| 2021.7.4	| 	|
| ✔️	| Network UPS Tools (NUT)	| 0.114.2	| 	|
| ✔️	| Nexia/American Standard/Trane	| 0.114.2	| 	|
| ✔️	| Nightscout	| 0.118.5	| 	|
| ✔️ 	| Nmap Tracker	| 2021.9.7	| 	|
| ✔️	| NOAA Aurora-Sensor	| 2021.4.6	| 	|
| ✔️	| Notifications for Android TV / Fire TV	| 2021.8.8	| 	|
| ✔️	| Notion	| 0.114.2	| 	|
| ✔️	| NuHeat	| 0.114.2	| 	|
| ✔️	| Nuki	| 2021.4.6	| 	|
| ✔️	| NZBGet	| 2021.1.5	| 	|
| ✔️	| Ondilo ICO	| 2021.4.6	| 	|
| ✔️	| ONVIF	| 0.118.5	| 	|
| ✔️	| OpenTherm Gateway	| 0.114.2	| 	|
| ✔️	| OpenUV	| 0.114.2	| 	|
| ✔️	| OpenWeatherMap	| 0.118.5	| 	|
| ☑️	| OpenZWave (beta)	| 0.114.2	| needs configured mqtt integration	|
| ✔️	| OVO Energy	| 0.114.2	| 	|
| ✔️	| OwnTracks	| 0.118.5	| 	|
| ✔️	| P1 Monitor	| 2021.9.7	| 	|
| ✔️	| Panasonic Viera	| 0.114.2	| 	|
| ✔️	| Pentair ScreenLogic	| 2021.4.6	| 	|
| ☑️	| Philips Dynalite	| 0.114.2	| needs manual configuration [see here](https://github.com/home-assistant/core/issues/38105)	|
| ✔️	| Philips Hue	| 0.114.2	| 	|
| ✔️	| Philips TV	| 2021.4.6	| 	|
| ✔️	| Pi-hole	| 0.114.2	| 	|
| ✔️	| Picnic	| 2021.5.4	| 	|
| ✔️	| Plaato	| 0.114.2	| 	|
| ✔️	| Plex Media Server	| 0.114.2	| 	|
| ✔️	| Plugwise	| 0.114.2	| 	|
| ✔️	| Plum Lightpad	| 0.114.2	| 	|
| ✔️	| PoolSense	| 0.114.2	| 	|
| ✔️	| Profiler	| 0.118.5	| 	|
| ✔️	| ProgettiHWSW Automation	| 0.118.5	| 	|
| ✔️	| Prosegur Alarm	| 2021.8.8	| 	|
| ✔️	| Rachio	| 0.114.2	| 	|
| ✔️	| Rainforest Eagle	| 2021.9.7	| 	|
| ✔️	| RainMachine	| 0.114.2	| 	|
| ✔️	| Raspberry Pi Power Supply Checker	| 0.118.5	| 	|
| ✔️	| ReCollect Waste	| 2021.1.5	| 	|
| ✔️	| Renault	| 2021.8.8	| 	|
| ✔️	| RFXCOM RFXtrx	| 0.118.5	| 	|
| ✔️	| Rheem EcoNet Products	| 2021.4.6	| 	|
| ✔️	| Ring	| 0.114.2	| 	|
| ✔️	| Risco	| 0.118.5	| 	|
| ✔️	| Rituals Perfume Genie	| 2021.4.6	| 	|
| ✔️	| Roku	| 0.114.2	| 	|
| ☑️	| Rollease Acmeda Automate	| 0.114.2	| Aborted, no new Pulse hubs discovered.	|
| ✔️	| RoonLabs music player	| 0.118.5	| 	|
| ✔️	| Ruckus Unleashed	| 0.118.5	| 	|
| ✔️	| Samsung Smart TV	| 0.114.2	| 	|
| ✔️	| Samsung SyncThru Printer	| 0.114.2	| 	|
| ✔️	| Sense	| 0.114.2	| 	|
| ✔️	| Sentry	| 0.114.2	| 	|
| ✔️	| Shark IQ	| 0.118.5	| 	|
| ✔️	| Shelly	| 0.118.5	| 	|
| ✔️	| Shopping List	| 0.114.2	| 	|
| ✔️	| SIA Alarmsystems	| 2021.7.4	| 	|
| ✔️	| SimpliSafe	| 0.114.2	| 	|
| ✔️	| SiteSage Emonitor	| 2021.5.4	| 	|
| ✔️	| SMA Solar	| 2021.5.4	| 	|
| ✔️	| Smappee	| 0.118.5	| 	|
| ✔️	| Smart Meter Texas	| 0.118.5	| 	|
| ✔️	| SmartHab	| 0.114.2	| 	|
| ☑️	| SmartThings	| 0.114.2	| needs manual configuration (invalid Webhook-URL)	|
| ✔️	| SmartTub	| 2021.4.6	| 	|
| ✔️	| SMHI	| 0.114.2	| 	|
| ❌️	| SMS notifications via GSM-modem	| 0.114.2	| cross-compile python-gammu: Failed to find Gammu!	|
| ✔️	| Solar-Log	| 0.114.2	| 	|
| ✔️	| SolarEdge	| 0.114.2	| 	|
| ✔️	| Soma Connect	| 0.114.2	| 	|
| ✔️	| Somfy	| 0.114.2	| 	|
| ✔️	| Somfy MyLink	| 2021.4.6	| 	|
| ✔️	| Sonarr	| 0.114.2	| 	|
| ✔️	| Sonos	| 0.114.2	| 	|
| ✔️	| Sony Bravia TV	| 0.114.2	| 	|
| ✔️	| Sony PlayStation 4	| 0.114.2	| 	|
| ✔️	| Sony Songpal	| 0.114.2	| 	|
| ✔️	| Spain electricity hourly pricing (PVPC)	| 0.114.2	| 	|
| ✔️	| Speedtest.net	| 0.114.2	| 	|
| ✔️	| Spotify	| 0.114.2	| 	|
| ✔️	| SRP Energy	| 2021.1.5	| 	|
| ✔️	| StarLine	| 0.114.2	| 	|
| ✔️	| Subaru	| 2021.4.6	| 	|
| ✔️	| Switcher	| 2021.8.8	| 	|
| ✔️	| Syncthing	| 2021.7.4	| 	|
| ✔️	| Synology DSM	| 0.114.2	| 	|
| ✔️	| System-Bridge	| 2021.7.4	| 	|
| ✔️	| Tado	| 0.114.2	| 	|
| ❌️	| Tasmota | 0.118.5	| >=2021.4.6 Setup failed for dependencies: mqtt	|
| ✔️	| Telldus Live	| 0.114.2	| 	|
| ✔️	| Tesla	| 0.114.2	| 	|
| ✔️	| Tesla Powerwall	| 0.114.2	| 	|
| ✔️	| Tibber	| 0.114.2	| 	|
| ✔	| Tile	| 2021.1.5	| 	|
| ☑️	| Toon	| 0.114.2	| needs manual configuration	|
| ✔️	| Total Connect	| 2021.4.6	| 	|
| ✔️	| TP-Link Kasa Smart	| 0.114.2	| 	|
| ✔️	| Traccar	| 0.114.2	| 	|
| ✔️	| Tractive	| 2021.9.7	| 	|
| ✔️	| Transmission	| 0.114.2	| 	|
| ✔️	| Tuya	| 0.114.2	| 	|
| ✔️	| Twente Milieu	| 0.114.2	| 	|
| ✔️	| Twilio	| 0.114.2	| web hook	|
| ✔️	| Twinkly	| 2021.1.5	| 	|
| ✔️	| Ubiquiti UniFi	| 0.114.2	| 	|
| ✔️	| Universal Devices ISY994	| 0.114.2	| 	|
| ✔️	| Universal Powerline Bus (UPB)	| 0.114.2	| 	|
| ✔️	| UpCloud	| 0.118.5	| 	|
| ✔️	| UPnP/IGD	| 0.114.2	| 	|
| ✔️	| Uptime Robot	| 2021.9.7	| 	|
| ✔️	| Velbus	| 0.114.2	| 	|
| ✔️	| Vera	| 0.114.2	| 	|
| ✔️	| Verisure	| 2021.4.6	| 	|
| ✔️	| VeSync	| 0.114.2	| 	|
| ✔️	| Vilfo Router	| 0.114.2	| 	|
| ✔️	| VIZIO SmartCast	| 0.114.2	| 	|
| ✔️	| Volumio	| 0.114.2	| 	|
| ✔️	| Wallbox	| 2021.7.4	| 	|
| ✔️	| Waze Travel Time	| 2021.5.4	| 	|
| ✔️	| Wiffi	| 0.114.2	| 	|
| ❌️	| WiLight	| 0.118.5	| Aborted	|
| ☑️	| Withings	| 0.114.2	| needs manual configuration	|
| ✔️	| WLED	| 0.114.2	| 	|
| ✔️	| Wolf SmartSet Service	| 0.114.2	| 	|
| ✔️	| Xbox	| 0.118.5	| 	|
| ✔️	| Xiaomi Gateway (Aqara)	| 0.118.5-11	| 	|
| ✔️	| Xiaomi Miio	| 0.118.5-11	| 	|
| ✔️	| Yale Smart Living	| 2021.8.8	| 	|
| ✔️	| Yeelight	| 0.118.5	| 	|
| ✔️	| YouLess	| 2021.8.8	| 	|
| ❌️	| Z-Wave (deprecated)	| 0.114.2	| deprecated as of 2021.4.6, failed to build homeassistant-pyozw	|
| ✔️	| Z-Wave JS	| 2021.4.6	| 	|
| ✔️	| Zerproc	| 0.114.2	| 	|
| ✔️	| Zigbee Home Automation	| 0.118.5	| 	|
