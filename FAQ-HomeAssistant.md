# SynoCommunity package Home Assistant Core

When enabling integrations, only pure-python module or cross-compiled modules
delivered in package as wheels will work.



## Available Integrations

Many integrations require additional native Python 3 modules that have to be
available as compiled wheels for the respective DSM architecture.

Here is an example of an error message visible in logs (accessible from webui or
on the system at `/var/packages/homeassistant/var/homeassistant.log`) when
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
sudo nano /var/packages/homeassistant/var/config/configuration.yaml
```

When restarting the service after configuration changes, please check the service log in the webui (or in `/var/packages/homeassistant/var/homeassistant.log`).



## Manually adding python modules

To manually add python modules for integrations you need ssh access to your system.

If such modules (and their dependencies) are pure python, you will succeed to install with:

`/var/packages/homeassistant/target/env/bin/pip install {module}=={version}`

Such manually installed modules can be added to a custom requirements file to get re-installed on package updates (since 2022.10.5-19).

For that add your custom modules to the file:

`/var/packages/homeassistant/var/requirements-custom.txt`



## Trouble shooting

As homeassistant has such a lot of dependent python packages, there are still incompatible packages after installation.

When an integration fails to install within homeassistant, this can often be solved by restarting homeassistant: since Homeassistant Core 2022.10.5 the restart in homeassistant does not work anymore. You have to stop/run in the DSM package center (or `synopkg restart homeassistant` in the shell on an ssh session).

Home Assistant logs are located in the directory:
`/var/packages/homeassistant/var`
For example: homeassistant.log

 

## Related discussions

- How to give access to usb device [#4651](https://github.com/SynoCommunity/spksrc/issues/4651#issuecomment-850561562)

## State of the Default Integrations (Components)
State as of Home Assistant Package Versions
- 0.114.2-9
- 0.118.5-11
- 2021.1.5-13
- 2021.8.8-14
- 2021.9.7-15
- 2022.10.5-19


| 🏁	| Name	| HA Version	| Remarks	|
| :--	| :--------	| :--	| :-----------	|
| ✔️	| 1-Wire	| 0.118.5	| 	|
| ✔️	| 3 Day Blinds	| 2022.10.5	| 	|
| ✔️	| Abode	| 0.114.2	| 	|
| ✔️	| AccuWeather	| 0.114.2	| 	|
| ✔️	| Adax	| 2021.8.8	| 	|
| ✔️	| AdGuard Home	| 0.114.2	| 	|
| ✔️	| Advantage Air	| 0.118.5	| 	|
| ✔️	| AEMET OpenData	| 2021.4.6	| 	|
| ✔️	| Agent DVR	| 0.114.2	| 	|
| ✔️	| Airly	| 0.114.2	| 	|
| ✔️	| AirNow	| 2021.4.6	| 	|
| ✔️	| Airthings	| 2022.10.5	| 	|
| ✔️	| AirTouch 4	| 2021.9.7	| 	|
| ✔️	| AirVisual	| 0.114.2	| 	|
| ✔️	| Airzone	| 2022.10.5	| 	|
| ✔️	| Alladin Connect	| 2022.10.5	| 	|
| ✔️	| AlarmDecoder	| 0.118.5	| 	|
| ✔️	| Almond	| 0.114.2	| 	|
| ✔️	| Amazon ➜ Amazon Alexa	| 2022.10.5	| 	|
| ☑️	| Amazon ➜ Amazon Polly	| 2022.10.5	| needs manual configuration	|
| ☑️	| Amazon ➜ Amazon Web Services (AWS)	| 2022.10.5	| needs manual configuration	|
| ☑️	| Amazon ➜ Amazon AWS Route53	| 2022.10.5	| needs manual configuration	|
| 	| Ambee	| <= 2021.7.4	| 	|
| ✔️	| Amber Electirc	| 2022.10.5	| 	|
| ☑️	| Ambiclimate	| 0.114.2	| needs manual configuration	|
| ✔️	| Ambient Weather Station	| 0.114.2	| 	|
| ✔️	| AMP Motorization	| 2022.10.5	| 	|
| ✔️	| Android IP Webcam	| 2022.10.5	| 	|
| ✔️	| Android TV	| 2022.10.5	| 	|
| ✔️	| Anthem A/V Receivers	| 2022.10.5	| 	|
| ✔️	| Antifurto365 iAlarm	| 2021.5.4	| 	|
| ✔️	| APC UPS Daemon	| 2022.10.5	| 	|
| ✔️	| Apple ➜ Apple iCloud	| 0.114.2	| 	|
| ✔️	| Apple ➜ Apple TV	| 2021.1.5	| 	|
| ✔️	| Apple ➜ HomeKit	| 0.118.5	| 	|
| ✔️	| Apple ➜ HomeKit-Controller	| 0.114.2	| 	|
| ✔️	| Apple ➜ iBeacon Tracker	| 2022.10.5	| 	|
| ☑️	| Apple ➜ Apple iTunes	| 2022.10.5	| needs manual configuration	|
| ✔️	| Arcam FMJ Receivers	| 0.114.2	| 	|
| ☑️	| Aruba ➜ Aruba	| 2022.10.5	| needs manual configuration	|
| ✔️	| Aruba ➜ Aruba ClearPass	| 2022.10.5	| needs manual configuration	|
| ✔️	| Aseko Pool Live	| 2022.10.5	| 	|
| ✔️	| Asterisk ➜ Asterisk Call Detail Records	| 2022.10.5	| needs manual configuration	|
| ✔️	| Asterisk ➜ Asterisk Voicemail	| 2022.10.5	| needs manual configuration	|
| ✔️	| ASUSWRT	| 2021.4.6	| 	|
| ✔️	| Atag	| 0.114.2	| 	|
| ✔️	| Atlantic Cozytouch	| 2022.10.5	| 	|
| ✔️	| August Bluetooth	| 2022.10.5	| 	|
| ✔️	| August Home	| 2022.10.5	| 	|
| ✔️	| Aurora ABB PowerOne Solar PV	| 2022.10.5	| needs a valid RS485 device	|
| ✔️	| Aussie Broadband	| 2022.10.5	| 	|
| 	| Avri	| <= 0.118.5	| 	|
| ✔️	| Awair	| 0.114.2	| 	|
| ✔️	| Axis	| 0.114.2	| 	|
| ✔️	| Balboa Spa Client	| 2022.10.5	| 	|
| ✔️	| Belkin WeMo	| 0.114.2	| 	|
| ✔️	| Big Ass Fans	| 2022.10.5	| 	|
| ✔️	| BleBox devices	| 0.114.2	| 	|
| ✔️	| Blink	| 0.114.2	| 	|
| ✔️	| Bliss Automation	| 2022.10.5	| 	|
| ✔️	| Bloc Blinds	| 2022.10.5	| 	|
| ✔️	| BlueMaestro	| 2022.10.5	| 	|
| ✔️	| Bluetooth	| 2022.10.5	| 	|
| ✔️	| BMW Connect Drive	| 2021.1.5	| 	|
| ✔️	| Bond	| 0.114.2	| 	|
| ✔️	| Bosch SHC	| 2021.7.4	| 	|
| ✔️	| Bose SoundTouch	| 2022.10.5	| 	|
| ✔️	| Bouygues Flexom	| 2022.10.5	| 	|
| ✔️	| Brel Home	| 2022.10.5	| 	|
| ✔️	| Broadlink	| 0.118.5	| 	|
| ✔️	| Brother Printer	| 0.114.2	| 	|
| ✔️	| Brunt Blint Engine	| 2022.10.5	| 	|
| ✔️	| BSB-Lan	| 0.114.2	| 	|
| ✔️	| BSwitch	| 2022.10.5	| 	|
| ✔️	| BTHome	| 2022.10.5	| 	|
| ✔️	| BTicino	| 2022.10.5	| 	|
| ✔️	| Bubendorff	| 2022.10.5	| 	|
| ✔️	| Buienradar	| 2021.7.4	| 	|
| ✔️	| Canary	| 0.118.5	| 	|
| ✔️	| Certificate Expiry	| 0.114.2	| 	|
| ☑️	| Cisco ➜ Cisco IOS	| 2022.10.5	| needs manual configuration	|
| ☑️	| Cisco ➜ Cisco Mobility Express	| 2022.10.5	| needs manual configuration	|
| ☑️	| Cisco ➜ Cisco Webex Teams	| 2022.10.5	| needs manual configuration	|
| ☑️	| ClickSend ➜ ClickSend SMS	| 2022.10.5	| needs manual configuration	|
| ☑️	| ClickSend ➜ ClickSend TTS	| 2022.10.5	| needs manual configuration	|
| 	| ClimaCell	| 2021.4.6, < 2022.10.5	| 	|
| ✔️	| Cloudflare	| 0.118.5	| 	|
| ✔️	| CO2 Signal	| 2021.8.8	| 	|
| ✔️	| Coinbase	| 2021.7.4	| 	|
| ✔️	| Control4	| 0.114.2	| 	|
| ✔️	| CoolMasterNet	| 0.114.2	| 	|
| ✔️	| Coronavirus (COVID-19)	| 0.114.2	| 	|
| ✔️	| CPU Speed	| 2022.10.5	| 	|
| ✔️	| CrownStore	| 2022.10.5	| 	|
| ✔️	| Dacia	| 2022.10.5	| 	|
| ✔️	| Daikin AC	| 0.114.2	| 	|
| ✔️	| deCONZ	| 0.114.2	| 	|
| ✔️	| Deluge	| 2022.10.5	| 	|
| ☑️	| Denon ➜ Denon Network Receivers	| 2022.10.5	| needs manual configuration	|
| ✔️	| Denon ➜ Denon AVR Network Receivers	| 0.114.2	| 	|
| ✔️	| Denon ➜ Denon HEOS	| 0.114.2	| 	|
| ✔️	| devolo Home Control	| 0.114.2	| 	|
| ✔️	| devolo Home Network	| 2022.10.5	| Fails to open the server (500: internal server error), works after second try	|
| ✔️	| Dexcom	| 0.114.2	| 	|
| ✔️	| Digital Loggers	| 2022.10.5	| 	|
| ✔️	| DirecTV	| 0.114.2	| 	|
| ✔️	| Discord	| 2022.10.5	| 	|
| ✔️	| DLNA	| 2022.10.5	| 	|
| ✔️	| DNS IP	| 2022.10.5	| 	|
| ✔️	| DoorBird	| 0.114.2	| 	|
| ✔️	| Dooya	| 2022.10.5	| 	|
| ✔️	| DSMR Reader	| 2022.10.5	| 	|
| ✔️	| DSMR Slimme Meter	| 2021.8.8	| 	|
| ✔️	| Dune HD	| 0.114.2	| 	|
| ✔️	| ecobee	| 0.114.2	| 	|
| ✔️	| Ecowitt	| 2022.10.5	| 	|
| ✔️	| Efergy	| 2022.10.5	| 	|
| ✔️	| Eight Sleep	| 2022.10.5	| 	|
| ✔️	| Elexa Guardian	| 0.114.2	| 	|
| ☑️	| Elgato ➜ Elgato Avea	| 2022.10.5	| needs manual configuration	|
| ✔️	| Elgato ➜ Elgato Light	| 0.114.2	| 	|
| ✔️	| Elk-M1 Control	| 0.114.2	| 	|
| ✔️	| Elmax	| 2022.10.5	| 	|
| ☑️	| emoncms ➜ Emoncms	| 2022.10.5	| needs manual configuration	|
| ☑️	| emoncms ➜ Emoncms History	| 2022.10.5	| needs manual configuration	|
| ✔️	| Emulated Roku	| 0.114.2	| 	|
| ✔️	| EnOcean	| 0.114.2	| needs dongle	|
| ✔️	| Enphase Envoy	| 2021.5.4	| 	|
| ✔️	| Environment Agency Flood Gauges	| 0.118.5	| 	|
| ✔️	| Environment Canada	| 2022.10.5	| 	|
| ✔️	| Epson ➜ Epson	| 0.118.5	| 	|
| ☑️	| Epson ➜ Epson Workforce	| 2022.10.5	| needs manual configuration	|
| ☑️	| eQ-3 ➜ eQ-3 Bluetooth Smart Thermostats	| 2022.10.5	| needs manual configuration	|
| ☑️	| eQ-3 ➜ eQ-3 MAX!	| 2022.10.5	| needs manual configuration	|
| ✔️	| Escea	| 2022.10.5	| 	|
| ✔️	| ESPHome	| 0.114.2	| 	|
| ✔️	| Evil Genius Labs	| 2022.10.5	| 	|
| ✔️	| EZVIZ	| 2021.5.4	| 	|
| ✔️	| FAA Delays	| 2021.4.6	| 	|
| ☑️	| FFmpeg ➜ FFmpeg	| 2022.10.5	| needs manual configuration	|
| ☑️	| FFmpeg ➜ FFmpeg Motion	| 2022.10.5	| needs manual configuration	|
| ☑️	| FFmpeg ➜ FFmpeg Noise	| 2022.10.5	| needs manual configuration	|
| ✔️	| Fibaro	| 2022.10.5	| 	|
| ✔️	| Filesize	| 2022.10.5	| 	|
| ✔️	| FireServiceRota	| 2021.1.5	| 	|
| ✔️	| FiveM	| 2022.10.5	| 	|
| ✔️	| Fjäråskupan	| 2021.9.7	| 	|
| ✔️	| Flick Electric	| 0.114.2	| 	|
| ✔️	| Flipr	| 2021.8.8	| 	|
| ✔️	| Flo	| 0.118.5	| 	|
| 	| Flu Near You	| 0.114.2, < 2022.10.5	| 	|
| ✔️	| Flume	| 0.114.2	| 	|
| ✔️	| Forecast.Solar	| 2021.7.4	| 	|
| ✔️	| forked-daapd	| 0.114.2	| 	|
| ✔️	| Foscam	| 2021.4.6	| 	|
| ✔️	| Freebox	| 0.114.2	| 	|
| ✔️	| Freedompro	| 2021.7.4	| 	|
| ✔️	| FRITZ!Box ➜ AVM FRITZ!Box Call Monitor	| 2021.4.6	| 	|
| ✔️	| FRITZ!Box ➜ AVM FRITZ!Box Tools	| 2021.5.4	| 	|
| ✔️	| FRITZ!Box ➜ AVM FRITZ!SmartHome	| 0.114.2	| 	|
| ✔️	| Fronius	| 2022.10.5	| 	|
| ✔️	| Fully Kiosk Browser	| 2022.10.5	| 	|
| ✔️	| Garages Amsterdam	| 2021.7.4	| 	|
| ✔️	| Gaviota	| 2022.10.5	| 	|
|  	| Garmin Connect	| 0.114.2, <= 2021.7.4	| 	|
| ✔️	| Generic Camera	| 2022.10.5	| 	|
| ✔️	| Geocaching	| 2022.10.5	| 	|
| ✔️	| Geofency	| 0.114.2	| web hook	|
| ✔️	| GeoNet ➜ GeoNet NZ Quakes	| 0.114.2	| 	|
| ✔️	| GeoNet ➜ GeoNet NZ Volcano	| 0.114.2	| 	|
| ✔️	| GIOŚ	| 0.114.2	| 	|
| ✔️	| Github	| 2022.10.5	| 	|
| ✔️	| Glances	| 0.114.2	| 	|
| ☑️	| Global Caché ➜ Global Caché GC-100	| 2022.10.5	| needs manual configuration	|
| ☑️	| Global Caché ➜ Global Caché iTach TCP/IP to IR	| 2022.10.5	| needs manual configuration	|
| ✔️	| Global Disaster Alert and Coordination System (GDACS)	| 0.114.2	| 	|
| ✔️	| Goal Zero Yeti	| 0.118.5	| 	|
|  	| Gogogate2	| <= 0.114.2	| 	|
| ✔️	| Gogogate2 and ismartgate	| 0.118.5	| 	|
| ✔️	| GoodWe Inverter	| 2022.10.5	| 	|
| ☑️	| Google ➜ Google Assistant	| 2022.10.5	| needs manual configuration	|
| ☑️	| Google ➜ Google Cloud Platform	| 2022.10.5	| needs manual configuration	|
| ☑️	| Google ➜ Google Domains	| 2022.10.5	| needs manual configuration	|
| ☑️	| Google ➜ Google Maps	| 2022.10.5	| needs manual configuration	|
| ☑️	| Google ➜ Google Pub/Sub	| 2022.10.5	| needs manual configuration	|
| ✔️	| Google ➜ Google Sheets	| 2022.10.5	| 	|
| ☑️	| Google ➜ Google Translate Text-to-Speech	| 2022.10.5	| needs manual configuration	|
| ✔️	| Google ➜ Google Maps Travel Time	| 2021.5.4	| 	|
| ☑️	| Google ➜ Google WiFi	| 2022.10.5	| needs manual configuration	|
| ✔️	| Google ➜ Dialogflow	| 0.114.2	| Webhook	|
| ✔️	| Google ➜ Google Calender	| 2022.10.5	| 	|
| ✔️	| Google ➜ Google Cast	| 0.114.2	| 	|
| ✔️	| Google ➜ Google Chat	| 2022.10.5	| 	|
| ❌️	| Google ➜ Google Nest	| 0.114.2	| Error: invalid handler specified (needs cross compiled grpc package	|
| 	| Google Hangouts	| 0.114.2, <= 2021.9.7	| 	|
| ✔️	| Govee Bluetooth	| 2022.10.5	| 	|
| ✔️	| GPSLogger	| 0.114.2	| Webhook	|
| ✔️	| Gree Climate	| 0.118.5	| 	|
|  	| Griddy Power	| <= 2021.1.5	| 	|
| ✔️	| Growatt Server	| 2021.7.4	| 	|
| ✔️	| Habitica	| 2021.4.6	| 	|
| ✔️	| Hayward Omnilogic	| 0.118.5	| 	|
| ✔️	| HERE Travel Time	| 2022.10.5	| 	|
| ✔️	| Hi-Link HLK-SW16	| 0.114.2	| 	|
| ☑️	| Hikvision ➜ Hikvision	| 2022.10.5	| needs manual configuration	|
| ✔️	| Hisense AEH-W4A1	| 0.114.2	| 	|
| ✔️	| Hitachi Hi Kumo	| 2022.10.5	| Overkiz platform	|
| ✔️	| Hive	| 2021.4.6	| 	|
| ✔️	| Home Assistant iOS	| 0.114.2	| 	|
| ✔️	| Home Connect	| 0.114.2	| 	|
| ☑️	| Homematic ➜ Homematic	| 2022.10.5	| needs manual configuration	|
| ✔️	| Homematic ➜ HomematicIP Cloud	| 0.114.2	| 	|
| ✔️	| HomeWizard Energy	| 2022.10.5	| 	|
| ✔️	| Honeywell ➜ Honywell Lyric	| 2021.4.6	| 	|
| ☑️	| Honeywell ➜ Honeywell Total Connect Comfort (Europe)	| 2022.10.5	| needs manual configuration	|
| ✔️	| Honeywell ➜ Honeywell Total Connect Comfort (US)	| 2021.8.8	| 	|
| ✔️	| Huawei LTE	| 0.114.2	| 	|
| ✔️	| Huisbaasje	| 2021.4.6	| 	|
| ✔️	| Hunter Douglas PowerView	| 0.114.2	| 	|
| ✔️	| Hurrican Shutters Wholesale	| 2022.10.5	| 	|
| ✔️	| HVV Departures	| 0.114.2	| 	|
| ✔️	| Hyperion	| 2021.1.5	| 	|
| ☑️	| IBM ➜ IBM Watson IoT Platform	| 2022.10.5	| needs manual configuration	|
| ☑️	| IBM ➜ IBM Watson TTS	| 2022.10.5	| needs manual configuration	|
| ✔️	| IFTTT	| 0.114.2	| Webhook	|
| ❌️	| IKEA TRÅDFRI	| 0.118.5-11	| Error: invalid handler specified	|
| ✔️	| INKBIRD	| 2022.10.5	| 	|
| ☑️	| Inovelli ➜ Add Zigbee device	| 2022.10.5	| Requires Zigbee integration	|
| ☑️	| Inovelli ➜ Add Z-Wave device	| 2022.10.5	| Requires Z-Wave integration	|
| ✔️	| Insteon	| 0.118.5	|  	|
| ✔️	| Instituto Português do Mar e Atmosfera (IPMA)	| 0.114.2	| 	|
| ✔️	| IntelliFire	| 2022.10.5	| 	|
| ✔️	| International Space Station (ISS)	| 2022.10.5	| 	|
| ✔️	| Internet Printing Protocol (IPP)	| 0.114.2	| 	|
| ✔️	| IoTaWatt	| 2021.9.7	| 	|
| ✔️	| IQVIA	| 0.118.5-12	| 	|
| ✔️	| iRobot Roomba and Braava	| 0.114.2	| Error: 500 internal server error, works after some retries...	|
| ✔️	| Islamic Prayer Times	| 0.114.2	| 	|
| ✔️	| iSmartWindow	| 2022.10.5	| provided by Motion Blinds	|
| ✔️	| Itho Daalderop Spider	| 0.114.2	| 	|
| ✔️	| iZone	| 0.114.2	| 	|
| ✔️	| Jandy iAqualink	| 0.114.2	| 	|
| ☑️	| Jasco ➜ Add Z-Wave device	| 2022.10.5	| Requires Z-Wave integration	|
| ✔️	| Jellyfin	| 2022.10.5	| 	|
| ✔️	| JuiceNet	| 0.114.2	| 	|
| ✔️	| JustNimbus	| 2022.10.5	| 	|
| ✔️	| Kaleidescape	| 2022.10.5	| 	|
| ✔️	| Keenetic NDMS2 Router	| 2021.4.6	| 	|
| ✔️	| Kegtron	| 2022.10.5	| 	|
| ✔️	| Keymitt MicroBot Push	| 2022.10.5	| 	|
| ✔️	| KMtronic	| 2021.4.6	| 	|
| ✔️	| KNX	| 2022.10.5	| 	|
| ✔️	| Kodi	| 0.118.5	| 	|
| ✔️	| Konnected.io	| 0.114.2	| 	|
| ✔️	| Kostal Plenticore Solar Inverter	| 2021.5.4	| 	|
| ✔️	| Kraken	| 2021.7.4	| 	|
| ✔️	| Kuler Sky	| 2021.1.5	| 	|
| ✔️	| LaCrosse View	| 2022.10.5	| 	|
| ✔️	| LaMetric	| 2022.10.5	| 	|
| ✔️	| Landis+Gyr Heat Meter	| 2022.10.5	| 	|
| ✔️	| Launch Library	| 2022.10.5	| 	|
| ✔️	| laundrify	| 2022.10.5	| 	|
| ✔️	| LED BLE	| 2022.10.5	| 	|
| ✔️	| Legrand	| 2022.10.5	| provided by Netatmo	|
| ✔️	| Legrand Home+ Control	| 2021.8.8	| 	|
| ☑️	| Leviton ➜ Add Z-Wave device	| 2022.10.5	| Requires Z-Wave integration	|
| ☑️	| LG ➜ LG Netcast	| 2022.10.5	| needs manual configuration	|
| ✔️	| LG ➜ LG Soundbars	| 2022.10.5	| 	|
| ✔️	| LG ➜ LG webOS Smart TV	| 2022.10.5	| 	|
| ✔️	| Lidarr	| 2022.10.5	| 	|
| ✔️	| Life360	| 0.114.2	| 	|
| ✔️	| LIFX	| 0.114.2	| 	|
| ✔️	| LiteJet	| 2021.4.6	| 	|
| ✔️	| Litter-Robot	| 2021.4.6	| 	|
| ✔️	| Local IP-Address	| 0.114.2	| 	|
| ✔️	| Locative	| 0.114.2	| Webhook	|
| ✔️	| Logi Circle	| 0.114.2	| 	|
| ✔️	| Logitech ➜ Logitech Harmony Hub	| 0.114.2	| 	|
| ☑️	| Logitech ➜ Logitech UE Smart Radio	| 2022.10.5	| needs manual configuration	|
| ✔️	| Logitech ➜ Squeezebox (Logitech Media Server)	| 0.114.2	| 	|
| ✔️	| LOOKin	| 2022.10.5	| 	|
| 	| Luftdaten	| 0.114.2, <= 2021.9.7	| 	|
| ☑️	| Lutron ➜ Lutron	| 2022.10.5	| needs manual configuration	|
| ✔️	| Lutron ➜ Lutron Caséta	| 2021.4.6	| 	|
| ☑️	| Lutron ➜ Lutron Homeworks	| 2022.10.5	| needs manual configuration	|
| ✔️	| Luxaflex	| 2022.10.5	| 	|
| ✔️	| Magic Home	| 2022.10.5	| 	|
| ✔️	| Mailgun	| 0.114.2	| Webhook	|
| ✔️	| Marantz	| 2022.10.5	| 	|
| ✔️	| Martec	| 2022.10.5	| provided by Motion Blinds	|
| ✔️	| Mazda Connected Services	| 2021.4.6	| 	|
| ✔️	| Meater	| 2022.10.5	| 	|
| ✔️	| MELCloud	| 0.114.2	| 	|
| ✔️	| Melnor ➜ Melnor Bluetooth 	| 2022.10.5	| 	|
| ☑️	| Melnor ➜ Melnor RainCloud 	| 2022.10.5	| needs manual configuration	|
| ✔️	| Met Office	| 0.114.2	| 	|
| ✔️	| Met Éireann	| 2021.5.4	| 	|
| ✔️	| Meteoclimatic	| 2021.7.4	| 	|
| ✔️	| Meteorologisk institutt (Met.no)	| 0.114.2	| 	|
| ✔️	| Microsoft ➜ Azure DevOps	| 0.114.2	| 	|
| ✔️	| Microsoft ➜ Azure Event Hub	| 2022.10.5	| 	|
| ☑️	| Microsoft ➜ Azure Service Bus	| 2022.10.5	| needs manual configuration	|
| ☑️	| Microsoft ➜ Microsoft Face	| 2022.10.5	| needs manual configuration	|
| ☑️	| Microsoft ➜ Microsoft Face Detect	| 2022.10.5	| needs manual configuration	|
| ☑️	| Microsoft ➜ Microsoft Face Identify	| 2022.10.5	| needs manual configuration	|
| ☑️	| Microsoft ➜ Microsoft Teams	| 2022.10.5	| needs manual configuration	|
| ☑️	| Microsoft ➜ Microsoft Text-to-Speech (TTS)	| 2022.10.5	| needs manual configuration	|
| ✔️	| Microsoft ➜ Xbox	| 0.118.5	| 	|
| ☑️	| Microsoft ➜ Xbox Live	| 2022.10.5	| needs manual configuration	|
| ✔️	| Mikrotik	| 0.114.2	| 	|
| ✔️	| Mill	| 0.114.2	| 	|
| ✔️	| Minecraft Server	| 0.114.2	| 	|
| ☑️	| Minut Point	| 0.114.2	| needs manual configuration	|
| ✔️	| MJPEG IP Camera 	| 2022.10.5	| 	|
| ✔️	| Moat 	| 2022.10.5	| 	|
| ☑️	| Mobile App	| 0.114.2	| needs mobile App to setup the integration	|
| ✔️	| Modern Forms	| 2021.7.4	| 	|
| ✔️	| Monoprice 6-Zone Amplifier	| 0.114.2	| 	|
| ✔️	| Moon 	| 2022.10.5	| 	|
| ✔️	| Motion Blinds	| 2021.1.5	| 	|
| ✔️	| motionEye	| 2021.5.4	| 	|
| ✔️	| MQTT	| 0.114.2	| 	|
| ✔️	| Mullvad VPN	| 2021.4.6	| 	|
| ✔️	| MusicCast	| 2021.7.4	| Error: invalid handler specified, works after second try...	|
| ✔️	| mutesync	| 2021.5.4	| 	|
| ✔️	| MyQ	| 0.114.2	| 	|
| ✔️	| MySensors	| 2021.4.6	| 	|
| ✔️	| Météo-France	| 0.114.2	| 	|
| ✔️	| Möhlenhoff Alpha2 	| 2022.10.5	| 	|
| ✔️	| Nanoleaf 	| 2022.10.5	| 	|
| ✔️	| National Weather Service (NWS)	| 0.114.2	| 	|
| ✔️	| Neato Botvac	| 0.114.2	| 	|
| ✔️	| Netatmo	| 0.114.2	| 	|
| ✔️	| NETGEAR ➜ NETGEAR 	| 2022.10.5	| 	|
| ☑️	| NETGEAR ➜ NETGEAR LTE 	| 2022.10.5	| needs manual configuration	|
| ✔️	| Nettigo Air Monitor	| 2021.7.4	| 	|
| ✔️	| Network UPS Tools (NUT)	| 0.114.2	| 	|
| ✔️	| Nexia/American Standard/Trane	| 0.114.2	| 	|
| ✔️	| Nexity Eugénie 	| 2022.10.5	| provided by Overkiz	|
| ✔️	| NextDNS 	| 2022.10.5	| 	|
| ✔️	| Nibe Heat Pump 	| 2022.10.5	| 	|
| ✔️	| Nightscout	| 0.118.5	| 	|
| ✔️	| NINA 	| 2022.10.5	| 	|
| ✔️	| Nmap Tracker	| 2021.9.7	| 	|
| ✔️	| NOAA Aurora-Sensor	| 2021.4.6	| 	|
| ✔️	| Nobø Ecohub 	| 2022.10.5	| 	|
| ✔️	| Notifications for Android TV / Fire TV	| 2021.8.8	| 	|
| ✔️	| Notion	| 0.114.2	| 	|
| ✔️	| NuHeat	| 0.114.2	| 	|
| ✔️	| Nuki	| 2021.4.6	| 	|
| ✔️	| Nutrichef 	| 2022.10.5	| provided by INKBIRD	|
| ✔️	| nVent RAYCHEM SENZ 	| 2022.10.5	| 	|
| ✔️	| NZBGet	| 2021.1.5	| 	|
| ✔️	| OctoPrint 	| 2022.10.5	| 	|
| ✔️	| Oncue by Kohler 	| 2022.10.5	| 	|
| ✔️	| Ondilo ICO	| 2021.4.6	| 	|
| ✔️	| ONVIF	| 0.118.5	| 	|
| ✔️	| Open Exchange Rates	| 2022.10.5	| 	|
| ✔️	| Open-Meteo	| 2022.10.5	| 	|
| ✔️	| OpenGarage	| 2022.10.5	| 	|
| ✔️	| OpenTherm Gateway	| 0.114.2	| 	|
| ✔️	| OpenUV	| 0.114.2	| 	|
| ✔️	| OpenWeatherMap	| 0.118.5	| 	|
| ☑️	| OpenWrt 	| 2022.10.5	| needs manual configuration	|
| 	| OpenZWave (beta)	| 0.114.2, <= 2021.9.7	| 	|
| ✔️	| Overkiz 	| 2022.10.5	| 	|
| ✔️	| OVO Energy	| 0.114.2	| 	|
| ✔️	| OwnTracks	| 0.118.5	| 	|
| ✔️	| P1 Monitor	| 2021.9.7	| 	|
| ☑️	| Panasonic ➜ Blu-Ray Player	| 2022.10.5	| needs manual configuration	|
| ✔️	| Panasonic ➜ Panasonic Viera	| 0.114.2	| 	|
| ✔️	| PECO Outage Counter	| 2022.10.5	| 	|
| ✔️	| Pentair ScreenLogic	| 2021.4.6	| 	|
| 	| Philips ➜ Philips Dynalite	| 0.114.2	| integrated configuration does not work (without device?)	|
| ✔️	| Philips ➜ Philips Hue	| 0.114.2	| 	|
| ✔️	| Philips ➜ Philips TV	| 2021.4.6	| 	|
| ✔️	| Phone Modem	| 2022.10.5	| 	|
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
| ✔️	| PrusaLink	| 2022.10.5	| 	|
| ✔️	| Pure Energy	| 2022.10.5	| 	|
| ✔️	| Pushover	| 2022.10.5	| 	|
| ✔️	| PVOutput	| 2022.10.5	| 	|
| ✔️	| Qingping	| 2022.10.5	| 	|
| ☑️	| QNAP ➜ QNAP	| 2022.10.5	| needs manual configuration	|
| ✔️	| QNAP ➜ QNAP QSW	| 2022.10.5	| 	|
| ✔️	| Rachio	| 0.114.2	| 	|
| ✔️	| Radarr	| 2022.10.5	| 	|
| ✔️	| Radio Browser	| 2022.10.5	| 	|
| ✔️	| Radio Thermostat	| 2022.10.5	| 	|
| ✔️	| Rainforest Eagle	| 2021.9.7	| 	|
| ✔️	| RainMachine	| 0.114.2	| 	|
| ️☑️	| Raspberry Pi ➜ Raspberry Pi Camera	| 2022.10.5	| need manual configuration	|
| ✔️	| Raspberry Pi ➜ Raspberry Pi Power Supply Checker	| 0.118.5	| 	|
| ️☑️	| Raspberry Pi ➜ remote_rpi_gpio	| 2022.10.5	| need manual configuration	|
| ✔️	| Raven Rock MFG	| 2022.10.5	| provided by Motion Blinds	|
| ✔️	| RDW	| 2022.10.5	| 	|
| ✔️	| ReCollect Waste	| 2021.1.5	| 	|
| ✔️	| Renault	| 2021.8.8	| 	|
| ✔️	| Rexel Energeasy Connect	| 2022.10.5	| provided by Overkiz	|
| ✔️	| RFXCOM RFXtrx	| 0.118.5	| 	|
| ✔️	| Rhasspy	| 2022.10.5	| 	|
| ✔️	| Rheem EcoNet Products	| 2021.4.6	| 	|
| ✔️	| Ridwell	| 2022.10.5	| 	|
| ✔️	| Ring	| 0.114.2	| 	|
| ✔️	| Risco	| 0.118.5	| 	|
| ✔️	| Rituals Perfume Genie	| 2021.4.6	| 	|
| ✔️	| RIVM Stookalert	| 2022.10.5	| 	|
| ✔️	| Roku	| 0.114.2	| 	|
| ✔️	| Rollease Acmeda Automate	| 0.114.2	| 	|
| ✔️	| RoonLabs music player	| 0.118.5	| 	|
| ✔️	| RTSPtoWebRTC	| 2022.10.5	| 	|
| ✔️	| Ruckus Unleashed	| 0.118.5	| 	|
| ☑️	| Russound ➜ Russound RIO	| 2022.10.5	| needs manual configuration	|
| ☑️	| Russound ➜ Russound RNET	| 2022.10.5	| needs manual configuration	|
| ✔️	| SABnzbd	| 2022.10.5	| 	|
| ☑️	| Samsung ➜ Samsung Family Hub	| 2022.10.5	| needs manual configuration	|
| ✔️	| Samsung ➜ Samsung Smart TV	| 0.114.2	| 	|
| ✔️	| Samsung ➜ Samsung SyncThru Printer	| 0.114.2	| 	|
| ✔️	| Season	| 2022.10.5	| 	|
| ✔️	| Sense	| 0.114.2	| 	|
| ✔️	| SenseME	| 2022.10.5	| 	|
| ✔️	| Sensibo	| 2022.10.5	| 	|
| ✔️	| Sensor.Community	| 2022.10.5	| 	|
| ✔️	| SensorBlue	| 2022.10.5	| provided by ThermoBeacon	|
| ✔️	| SensorPro	| 2022.10.5	| 	|
| ✔️	| SensorPush	| 2022.10.5	| 	|
| ✔️	| Sentry	| 0.114.2	| 	|
| ✔️	| Shark IQ	| 0.118.5	| 	|
| ✔️	| Shelly	| 0.118.5	| 	|
| ✔️	| Shopping List	| 0.114.2	| 	|
| ✔️	| SIA Alarmsystems	| 2021.7.4	| 	|
| ✔️	| Simplepush	| 2022.10.5	| 	|
| ✔️	| SimpliSafe	| 0.114.2	| 	|
| ✔️	| SiteSage Emonitor	| 2021.5.4	| 	|
| ✔️	| SkyBell	| 2022.10.5	| 	|
| ✔️	| Slack	| 2022.10.5	| 	|
| ✔️	| SleepIQ	| 2022.10.5	| 	|
| ✔️	| Slimproto (Squeezebox players)	| 2022.10.5	| 	|
| ✔️	| SMA Solar	| 2021.5.4	| 	|
| ✔️	| Smappee	| 0.118.5	| 	|
| ✔️	| Smart Blinds	| 2022.10.5	| provided by Motion Blinds	|
| ✔️	| Smart Home	| 2022.10.5	| provided by Motion Blinds	|
| ✔️	| Smart Meter Texas	| 0.118.5	| 	|
| 	| SmartHab	| 0.114.2, <= 2021.9.7	| 	|
| ✔️	| Smarther	| 2022.10.5	| provided by Netatmo	|
| ☑️	| SmartThings	| 0.114.2	| invalid Webhook URL, needs manual installation	|
| ✔️	| SmartTub	| 2021.4.6	| 	|
| ✔️	| SMHI	| 0.114.2	| 	|
| ❌️	| SMS notifications via GSM-modem	| 0.114.2	| cross-compile python-gammu: Failed to find Gammu! 2022.10.5 ==> Internal Server Error 500	|
| ✔️	| Solar-Log	| 0.114.2	| 	|
| ✔️	| SolarEdge ➜ SolarEdge	| 0.114.2	| 	|
| ☑️	| SolarEdge ➜ SolarEdge Local	| 0.114.2	| needs manual configuration	|
| ✔️	| SolarX Power	| 2022.10.5	| 	|
| ✔️	| Soma Connect	| 0.114.2	| 	|
| ✔️	| Somfy	| 0.114.2	| provided by Overkiz	|
| ✔️	| Somfy MyLink	| 2021.4.6	| 	|
| ✔️	| Sonarr	| 0.114.2	| 	|
| ✔️	| Sonos	| 0.114.2	| 	|
| ✔️	| Sony ➜ Sony Bravia TV	| 0.114.2	| 	|
| ✔️	| Sony ➜ Sony PlayStation 4	| 0.114.2	| 	|
| ☑️	| Sony ➜ Sony Projector	| 2022.10.5	| needs manual configuration	|
| ✔️	| Sony ➜ Sony Songpal	| 0.114.2	| 	|
| ✔️	| Soundavo WS66i 6-Zone Amplifier	| 2022.10.5	| 	|
| ✔️	| Spain electricity hourly pricing (PVPC)	| 0.114.2	| 	|
| ✔️	| Speedtest.net	| 0.114.2	| 	|
| ✔️	| Spotify	| 0.114.2	| 	|
| ✔️	| SQL	| 2022.10.5	| 	|
| ✔️	| SRP Energy	| 2021.1.5	| 	|
| ✔️	| StarLine	| 0.114.2	| 	|
| ✔️	| Steam	| 2022.10.5	| 	|
| ✔️	| Steamist	| 2022.10.5	| 	|
| ✔️	| Subaru	| 2021.4.6	| 	|
| ✔️	| Sun	| 2022.10.5	| 	|
| ✔️	| Sure Petcare	| 2022.10.5	| 	|
| ✔️	| SwitchBee	| 2022.10.5	| 	|
| ✔️	| SwitchBot	| 2022.10.5	| 	|
| ✔️	| Switcher	| 2021.8.8	| 	|
| ✔️	| Syncthing	| 2021.7.4	| 	|
| ☑️	| Synology ➜ Synology Chat	| 2022.10.5	| needs manual configuration	|
| ✔️	| Synology ➜ Synology DSM	| 0.114.2	| 	|
| ☑️	| Synology ➜ Synology SRM	| 2022.10.5	| needs manual configuration	|
| ✔️	| System-Bridge	| 2021.7.4	| 	|
| ✔️	| Tado	| 0.114.2	| 	|
| ✔️	| Tailscale	| 2022.10.5	| 	|
| ✔️	| Tankerkoenig	| 2022.10.5	| 	|
| ❌️	| Tasmota | 0.118.5	| needs manual activation of mqtt	|
| ✔️	| Tautulli	| 2022.10.5	| 	|
| ☑️	| Telegram ➜ Telegram	| 2022.10.5	| needs manual configuration	|
| ☑️	| Telegram ➜ Telegram bot	| 2022.10.5	| needs manual configuration	|
| ✔️	| Telldus ➜ Telldus Live	| 0.114.2	| 	|
| ☑️	| Telldus ➜ TellStick	| 2022.10.5	| needs manual configuration	|
| ✔️	| Tesla ➜ Tesla Powerwall	| 0.114.2	| 	|
| ✔️	| Tesla ➜ Tesla Wall Connector	| 2022.10.5	| 	|
| ✔️	| ThermoBeacon	| 2022.10.5	| 	|
| ✔️	| ThermoPlus	| 2022.10.5	| provided by ThermoBeacon	|
| ✔️	| ThermoPro	| 2022.10.5	| 	|
| ☑️	| Third Reality ➜ Add Zigbee device	| 2022.10.5	| Requires Zigbee integration	|
| ✔️	| Tibber	| 0.114.2	| 	|
| ✔	| Tile	| 2021.1.5	| 	|
| ✔	| Tilt Hydrometer BLE	| 2022.10.5	| 	|
| ✔	| TOLO Sauna	| 2022.10.5	| 	|
| ✔	| Tomorrow.io	| 2022.10.5	| 	|
| ☑️	| Toon	| 0.114.2	| needs manual configuration	|
| ✔️	| Total Connect	| 2021.4.6	| 	|
| ✔️	| TP-Link Kasa Smart	| 0.114.2	| 	|
| ✔️	| Traccar	| 0.114.2	| Webhook	|
| ✔️	| Tractive	| 2021.9.7	| 	|
| ✔️	| Trafikverket ➜ Trafikverket Ferry	| 2022.10.5	| 	|
| ✔️	| Trafikverket ➜ Trafikverket Train	| 2022.10.5	| 	|
| ✔️	| Trafikverket ➜ Trafikverket Weather Station	| 2022.10.5	| 	|
| ✔️	| Transmission	| 0.114.2	| 	|
| ✔️	| Tuya	| 0.114.2	| 	|
| ✔️	| Twente Milieu	| 0.114.2	| 	|
| ✔️	| Twilio ➜ Twilio	| 0.114.2	| Webhook	|
| ☑️	| Twilio ➜ Twilio Call	| 0.114.2	| needs manual configuration	|
| ☑️	| Twilio ➜ Twilio SMS	| 0.114.2	| needs manual configuration	|
| ✔️	| Twinkly	| 2021.1.5	| 	|
| ☑️	| U-tec ➜ Add Z-Wave device	| 2022.10.5	| Requires Z-Wave integration	|
| ✔️	| Ubiquiti ➜ UniFi Network	| 2022.10.5	| 	|
| ☑️	| Ubiquiti ➜ UniFi AP	| 2022.10.5	| needs manual configuration	|
| ☑️	| Ubiquiti ➜ UniFi LED	| 2022.10.5	| needs manual configuration	|
| ✔️	| Ubiquiti ➜ UniFi Protect	| 2022.10.5	| 	|
| 	| Ubiquiti UniFi	| 0.114.2, <= 2021.9.7	| 	|
| ✔️	| Ukraine Alarm	| 2022.10.5	| 	|
| ✔️	| Universal Devices ISY994	| 0.114.2	| 	|
| ✔️	| Universal Powerline Bus (UPB)	| 0.114.2	| 	|
| ✔️	| Uonet+ Vulcan	| 2022.10.5	| 	|
| ✔️	| UpCloud	| 0.118.5	| 	|
| ✔️	| UPnP/IGD	| 0.114.2	| 	|
| ✔️	| Uprise Smart Shades	| 2022.10.5	| provided by Motion Blinds	|
| ✔️	| Uptime	| 2022.10.5	| 	|
| ✔️	| UptimeRobot	| 2021.9.7	| 	|
| ✔️	| Vallox	| 2022.10.5	| 	|
| ✔️	| Velbus	| 0.114.2	| 	|
| ✔️	| Venstar	| 2022.10.5	| 	|
| ✔️	| Vera	| 0.114.2	| 	|
| ✔️	| Verisure	| 2021.4.6	| 	|
| ✔️	| Version	| 2022.10.5	| 	|
| ✔️	| VeSync	| 0.114.2	| 	|
| ☑️	| VideoLAN ➜ VLC media player	| 2022.10.5	| needs manual configuration	|
| ✔️	| VideoLAN ➜ VLC media player via Telnet	| 2022.10.5	| 	|
| ✔️	| Viessmann ViCare	| 2022.10.5	| 	|
| ✔️	| Vilfo Router	| 0.114.2	| 	|
| ✔️	| VIZIO SmartCast	| 0.114.2	| 	|
| ✔️	| Volumio	| 0.114.2	| 	|
| ✔️	| Volvo On Call	| 2022.10.5	| 	|
| ✔️	| Wallbox	| 2021.7.4	| 	|
| ✔️	| WattTime	| 2022.10.5	| 	|
| ✔️	| Waze Travel Time	| 2021.5.4	| 	|
| ✔️	| Whirlpool Sixth Sense	| 2022.10.5	| 	|
| ✔️	| Whois	| 2022.10.5	| 	|
| ✔️	| Wiffi	| 0.114.2	| 	|
| ❌️	| WiLight	| 0.118.5	| Aborted (empty dialog after installation)	|
| ✔️	| Withings	| 0.114.2	| 	|
| ✔️	| WiZ	| 2022.10.5	| 	|
| ✔️	| WLED	| 0.114.2	| 	|
| ✔️	| Wolf SmartSet Service	| 0.114.2	| 	|
| ✔️	| Xiaomi ➜ Xiaomi BLE	| 2022.10.5	| 	|
| ✔️	| Xiaomi ➜ Xiaomi Gateway (Aqara)	| 0.118.5-11	| 	|
| ✔️	| Xiaomi ➜ Xiaomi Miio	| 0.118.5-11	| 	|
| ☑️	| Xiaomi ➜ Xiaomi	| 2022.10.5	| needs manual configuration	|
| ☑️	| Xiaomi ➜ Xiaomi TV	| 2022.10.5	| needs manual configuration	|
| ✔️	| Yale ➜ August	| 2022.10.5	| 	|
| ✔️	| Yale ➜ Yale Access Bluetooth	| 2022.10.5	| 	|
| ✔️	| Yale ➜ Yale Smart Living	| 2021.8.8	| 	|
| ☑️	| Yandex ➜ Yandex Transport	| 2022.10.5	| needs manual configuration	|
| ☑️	| Yandex ➜ Yandex TTS	| 2022.10.5	| needs manual configuration	|
| ✔️	| Yeelight ➜ Yeelight	| 0.118.5	| 	|
| ☑️	| Yeelight ➜ Yeelight Sunflower	| 0.118.5	| needs manual configuration	|
| ✔️	| YoLink	| 2022.10.5	| 	|
| ✔️	| YouLess	| 2021.8.8	| 	|
| ✔️	| Z-Wave	| 0.114.2	| deprecated as of 2021.4.6 (?)	|
| ✔️	| Z.Wave.Me	| 2022.10.5	| 	|
| 	| Z-Wave JS	| 2021.4.6, <= 2021.9.7	| 	|
| ✔️	| Zerproc	| 0.114.2	| 	|
| ✔️	| Zigbee Home Automation	| 0.118.5	| 	|
| ☑️	| Zooz ➜ Add Z-Wave device	| 2022.10.5	| Requires Z-Wave integration	|

