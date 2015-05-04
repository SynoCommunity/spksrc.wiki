## Intro
You can use Firefox Sync Server to synchronize your bookmarks, passwords, settings, history, add-ons and tabs with Firefox on other computers.
Firefox Sync Server 1.5 is compatible with Firefox 29 and later, and can also be used on mobile clients (Firefox 33 and up for Android) and forks (e.g. Iceweasel).

## Synology package installation
During installation, the wizard will ask you to enter the MySQL root password and a user password. These will be used to create a MySQL database on your Synology, which will store the synced data.

In the next step, a public URL will be asked. This will usually take the form of a domain name, e.g `sync.example.com`. 
A DNS record should exist to resolve the provided name to the IP of your Synology.

After installation, the service will be available as * `http://sync.example.com:8132/token/1.0/sync/1.5`.

For testing purposes, entering that URL in a browser should show the following text:

`{"status": "error", "errors": [{"location": "body", "name": "", "description": "Unauthorized"}]}`

## Configuring your Firefox clients
### Desktop clients
1. To configure Firefox to talk to your new Sync server, go to “about:config”. Search for “services.sync.tokenServerURI” and change its value to the URL mentioned above:

 `services.sync.tokenServerURI: http://sync.example.com/token/1.0/sync/1.5`

2. Open the menu in Firefox, and click `Sign in to Sync`. Follow the instructions to create a Firefox account, and select which items you want to sync.
Additional clients can be configured by first changing `services.sync.tokenServerURI` to the same value, and signing in with the credentials of the existing account.

### Android clients
The following explains how to configure Firefix for Android [How to connect Firefox for Android to self-hosted Firefox Account and Firefox Sync servers](http://www.ncalexander.net/blog/2014/07/05/how-to-connect-firefox-for-android-to-self-hosted-services/).

## SSL
SSL is currently not directly supported from the package due to technical limitations. A reverse proxy, such as HAProxy (available as package from SynoCommunity) can be used to secure data transfer.

## Manual configuration and troubleshooting
The configuration file can be found at `/usr/local/ffsync/var/ffsync.ini`. In the same location, a log file is stored, providing minimal logging (starting/stopping the package and errors).

Your browser will store error logs. These are accessible via `about:sync-log`.
To enable success logs, go to “about:config” and set the following preference to true:

* services.sync.log.appender.file.logOnSuccess

When the server log shows the following error `The public_url setting doesn't match the application url.`, this is usually caused when the value for `tokenServerURI` on the client does not match the value for `public_url` in the configuration file. You might need to restart your client after changing the configured values.

#### Sources:
* https://docs.services.mozilla.com/howtos/run-sync-1.5.html
* http://www.ncalexander.net/blog/2014/07/05/how-to-connect-firefox-for-android-to-self-hosted-services/

