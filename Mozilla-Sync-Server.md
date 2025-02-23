## Introduction  
Mozilla Sync Server enables synchronization of bookmarks, passwords, settings, history, add-ons, and tabs across Firefox browsers on multiple devices. It supports:  
- **Desktop:** Firefox 42+  
- **Mobile:** Firefox 44+ (Android) and Firefox 18+ (iOS)  
- **Forks:** Compatible with alternatives like Iceweasel  

## Installing the Synology Package  
During installation, you’ll be prompted to enter the **MariaDB root password** to create a database for storing synced data.  

Next, provide a **public URL**, which can be:  
- **Internal network:** Use an IP address (e.g., `http://192.168.1.100:8132`).  
- **External access:** Use a domain name (e.g., `https://example.com:8133`), ensuring a DNS record maps it to your Synology's public IP.  

After installation, the service will be available at:  
```
http://192.168.1.100:8132/1.0/sync/1.5
```  
📌 **Note:** To use HTTPS (required for Firefox mobile clients), see the [SSL Configuration](#enabling-ssl-https).  

### Testing Installation  
Entering the Sync URL in a browser will return an **"Unauthorized"** error. To verify the server is running, visit:  
```
http://192.168.1.100:8132/__heartbeat__
```

## Configuring Firefox  

### Desktop Clients  
1. Open Firefox and go to `about:config`.  
2. Search for `identity.sync.tokenserver.uri` and update it to:  
   ```
   http://192.168.1.100:8132/1.0/sync/1.5
   ```  
   ⚠️ For Firefox versions **before 42**, use `services.sync.tokenServerURI` (still recognized but not recommended).  
3. Open the menu in Firefox and click **Sign in to Sync**. Follow the prompts to create an account and select sync options.  
4. Repeat step 2 on additional devices before signing in with the same account.  

### Android Clients  
1. Before logging into your Mozilla account, enable the debug menu:  
   - Go to **Settings > About Firefox** and tap the logo **five times**.  
   - A **"Debug menu enabled"** notification will appear.  
2. Open **Settings > Sync Debug** and set:  
   - **Custom Sync server**: `https://example.com:8133` *(do not include `/1.0/sync/1.5`)*  
3. Tap `✕ Stop Firefox` that appears in the menu and then re-open app
4. Go to **Synchronise and save data** to Sign in and Sync.  

### iOS Clients  
1. Before logging in, enable debug settings:  
   - Go to **Settings > About** and tap the version number **five times**.  
2. In **Account > Advanced Sync Settings**, configure:  
   - **Custom FxA Content Server**: `https://accounts.firefox.com`  
   - **Custom Sync Token Server**: `https://example.com:8133` *(do not include `/1.0/sync/1.5`)*  
3. Go to **Settings > Account > Synchronise and Save Data** and Sign In.  

📌 **Important:** Once signed in, **Advanced Sync Settings** won’t be visible to make changes. To do this:  
- Go to **Settings > Account** and tap **Disconnect Sync**  
- Repeat the steps above for iOS Clients to update the custom URLs and Sign In again.  

## Enabling SSL (HTTPS)  
Mozilla Sync Server does not natively support SSL. Instead, use **Synology DSM's built-in reverse proxy**.  

### Prerequisites  
- **Sync server runs on** `http://192.168.1.100:8132`.  
- **HTTPS will be accessible via** `https://example.com:8133`.  
- **SSL settings should be configured during installation.**  

### DSM Reverse Proxy Setup  
1. Navigate to:  
   - **DSM 6:** `Control Panel > Application Portal > Reverse Proxy`  
   - **DSM 7:** `Control Panel > Login Portal > Advanced > Reverse Proxy`  
2. Create a new rule:  
   - **Description**: Mozilla Sync Server  
   - **Source**:  
     - Protocol: **HTTPS**  
     - Hostname: **example.com**  
     - Port: **8133** *(or 443 if available)*  
     - ✅ Enable HSTS  
   - **Destination**:  
     - Protocol: **HTTP**  
     - Hostname: **localhost**  
     - Port: **8132**  
3. Save and apply the settings.  

### Firefox SSL Configuration  
Update `identity.sync.tokenserver.uri` to:  
```
https://example.com:8133/1.0/sync/1.5
```
📌 **Android and iOS users:** Use `https://example.com:8133`.  

### Router & Firewall Configuration  
- Allow port **8133** in your Synology's internal firewall.  
- Open port **8133** on your router/firewall to allow external access.  
- Set up an **internal DNS record** to resolve `example.com` to the local Synology IP for reliable internal access.  

## Troubleshooting  

### Checking Logs  
Firefox logs sync errors at:  
```
about:sync-log
```  
To enable success logs, go to `about:config` and set:  
```
services.sync.log.appender.file.logOnSuccess = true
```

### Common Errors  

#### ❌ Unauthorized Error  
```json
{"status": "error", "errors": [{"location": "body", "name": "", "description": "Unauthorized"}]}
```  
**Cause:** Directly accessing `http://192.168.1.100:8132/1.0/sync/1.5`.  
✅ **Fix:** Use `http://192.168.1.100:8132/__heartbeat__` for server testing.  

#### ❌ Mobile Clients Can’t Connect  
- **Firefox mobile requires HTTPS.** Ensure SSL is properly set up.  
- **iOS login issues:** If login fails with a blank screen, ensure **Custom FxA Content Server** is set to:  
  ```
  https://accounts.firefox.com
  ```  
- **TLS validation error:**  
  ```
  Validation error: URL does not use TLS protocol
  ```
  **Cause:** The public URL set during installation does not match the Sync server hostname.  
  ✅ **Fix:** Reinstall or manually update the database:  
  ```sql
  UPDATE nodes SET node = 'https://example.com:8133' WHERE id = 1;
  ```

## References  
- [Mozilla Sync Server Documentation](https://mozilla-services.readthedocs.io/en/latest/howtos/run-sync-1.5.html)
- [How to set up Firefox Sync in Firefox for Android](https://support.mozilla.org/en-US/kb/how-set-firefox-sync-firefox-android)