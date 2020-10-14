# SynoCommunity package Home Assistant specific FAQ

When enabling integrations, only pure-python module or cross-compiled modules
delivered in package as wheels will work.


## Integrations availability

Many integrations require additional native Python 3 modules that have to be
made available as compiled wheels for each DSM architecture.

Here is an example of error message visible in logs (accessible from webui or
on system at `/var/packages/homeassistant/target/var/homeassistant.log`) when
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


## Configuration edition

As requirements, [enable SSH service](FAQ-ssh) to gain access to your system,
installation of `nano` is recommended for beginners (contained in [SynoCli File Tools](https://synocommunity.com/package/synocli-file)). 

Then use following command to edit configuration according to
[application documentation](https://home-assistant.io/getting-started/configuration/)

```
sudo nano /var/packages/homeassistant/target/var/config/configuration.yaml
```


When restarting service after enabling component in configuration, please check
service log
