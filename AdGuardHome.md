# AdGuardHome Installation Instructions

1. Install package but uncheck the box to run the package automatically after installation
2. Run one of the commands below in Set Permissions
3. Start the package
4. Click Open to open the Web Browser to the AdGuardHome welcome page e.g. http://192.168.0.2:6053/

## Set Permissions

This is necessary to run AdGuardHome on port 53 (the default DNS port) otherwise AdGuardHome won't run. Choose one of the blow options

### Option 1 - Running as Root

The following command (as root) needs to be run after installation and after any SynoCommunity package updates

```sh
sed -i 's/package/root/g' /var/packages/adguardhome/conf/privilege
```

### Option 2 - Running Without Superuser

Learn more: https://adguard-dns.io/kb/adguard-home/getting-started/#running-without-superuser

The following command (as root) needs to be run after installation and after every AdGuardHome update or SynoCommunity package update.

```sh
setcap 'CAP_NET_BIND_SERVICE=+eip CAP_NET_RAW=+eip' /var/packages/adguardhome/target/bin/adguardhome
```

If you are too late with running the command the update should roll back or stop, you should be able to stop & start the package again to try the update again after running the command.

![image](https://github.com/user-attachments/assets/2ee6a4a6-8b0b-4f56-a851-67affc589b12)

### How to use the Task Scheduler as root

![image](https://github.com/user-attachments/assets/5618c6d4-328a-455a-91b7-8000a602b6f5)

![image](https://github.com/user-attachments/assets/99633045-31c2-4c9f-a648-807a647ca4c3)

## Updating
If you see this: 

<img width="1088" height="61" alt="image" src="https://github.com/user-attachments/assets/0f8e0a3f-cfff-4edb-b7b9-3a6343505d6a" />

1. Stop Adguard Home package
2. Run `sudo sed -i 's/package/root/g' /var/packages/adguardhome/conf/privilege` via ssh
3. Sart Adguard Home
4. Try to update again

Once the update is completed you can run `sudo sed -i 's/package/sc-adguardhome/g' /var/packages/adguardhome/conf/privilege` to revert the changes but you need to have the `setcap 'CAP_NET_BIND_SERVICE=+eip CAP_NET_RAW=+eip' /var/packages/adguardhome/target/bin/adguardhome` set.
