# [matrix] Synapse homeserver package

This package installs Synapse, an open-source Matrix homeserver written and maintained by the [Matrix.org](https://matrix.org) Foundation.

At installation time you have to configure the server name, as this cannot be changed afterwards.

The homeserver config file is installed at `/var/packages/matrix-synapse/var/homeserver.yaml` on your diskstation. For further configuration you have to ssh into your device and edit this file with a privileged user.

For all configuration deails please visit [Configuring Synapse](https://matrix-org.github.io/synapse/latest/usage/configuration/config_documentation.html).


## The installation wizard offers two options at installation time

### Report usage statistics

This sets the option: `report_stats: true|false`

For what's reported see [Reporting Homeserver Usage Statistics](https://matrix-org.github.io/synapse/latest/usage/administration/monitoring/reporting_homeserver_usage_statistics.html#reporting-homeserver-usage-statistics).


### Open private ports

Default is not set. 