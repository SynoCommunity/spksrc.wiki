# AdGuardHome

## Set Permissions

This is necessary to run AdGuardHome on port 25 (the default DNS port)

Learn more: https://adguard-dns.io/kb/adguard-home/getting-started/#running-without-superuser

### Option 1 - Running Without Superuser

```sh
setcap 'CAP_NET_BIND_SERVICE=+eip CAP_NET_RAW=+eip' /var/packages/adguardhome/target/bin/adguardhome
```

![image](https://github.com/user-attachments/assets/5618c6d4-328a-455a-91b7-8000a602b6f5)

![image](https://github.com/user-attachments/assets/99633045-31c2-4c9f-a648-807a647ca4c3)

The schedule/command needs to be run everytime after a adguard update

![image](https://github.com/user-attachments/assets/2ee6a4a6-8b0b-4f56-a851-67affc589b12)

### Option 2 - Running as Root

The following command (as root) only needs to be run after a SynCummunity package update

```sh
sed -i 's/package/root/g' /var/packages/adguardhome/conf/privilege
```