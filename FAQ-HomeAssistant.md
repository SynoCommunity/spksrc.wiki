# SynoCommunity package Home Assistant specific FAQ

As requirements, enable SSH service to gain access to your system:
- In Control Panel, section "Terminal and SNMP", check "Enable SSH service" and Apply
- Synology KB: [How to login to DSM with root permission via SSH Telnet](https://www.synology.com/en-us/knowledgebase/DSM/tutorial/General/How_to_login_to_DSM_with_root_permission_via_SSH_Telnet)

Installation of `nano` is recommended for beginners: https://synocommunity.com/package/nano

Then use command to edit configuration according to [application documentation](https://home-assistant.io/getting-started/configuration/)

```
sudo nano /var/packages/homeassistant/target/var/configuration.yaml
```
