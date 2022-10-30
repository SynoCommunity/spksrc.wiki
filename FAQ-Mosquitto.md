# SynoCommunity package Mosquitto specific FAQ

## Configuration

At installation, initial configuration is available under: `/var/packages/mosquitto/target/var/mosquitto.conf`.
On DSM7, try in `/volume1/@appdata/mosquitto/mosquitto.conf` if the above seems to have no effect.

For package upgrade to preserve configuration, additional files like password
file must be placed under `/var/packages/mosquitto/target/var/` (or /volume1/@appdata/mosquitto/ on DSM7?)

### Reference: 
* [mosquitto.conf — the configuration file for mosquitto (mosquitto.org/)](https://mosquitto.org/man/mosquitto-conf-5.html)

