# Broker discovery

Create the the directory that will contain the declaration files of the broker and copy the one from the Entra ID broker snap package:

```shell
sudo mkdir -p /etc/authd/brokers.d/
sudo cp /snap/authd-msentraid/current/conf/authd/msentraid.conf /etc/authd/brokers.d/
```

This file is used to declare the brokers available on the system. Several brokers can be enabled at the same time.


# Entra ID configuration

Register a new application in the Microsoft Azure portal. Once the application is registered, note the `Application (client) ID` and the `Directory (tenant) ID` from the `Overview` menu. These IDs are respectively the `<CLIENT_ID>` and `<ISSUER_ID>` used in the broker configuration file described in this document.

![image](https://github.com/ubuntu/authd/assets/1928546/a2ae5f7b-108e-4679-9b58-caf5661535f9)


In the `API permissions` menu, set the following Microsoft Graph permissions:
![image](https://github.com/ubuntu/authd/assets/1928546/c99ab5d2-3a8a-4554-88b1-da56854e489a)


# Broker configuration
To configure the broker edit the file `/var/snap/authd-msentraid/current/broker.conf`: 

```ini
[oidc]
issuer = https://login.microsoftonline.com/<ISSUER_ID>/v2.0
client_id = <CLIENT_ID>

[users]
# The directory where the home directory will be created for new users.
# Existing users will keep their current directory.
# The user home directory will be created in the format of {home_base_dir}/{username}
# home_base_dir = /home

# The username suffixes that are allowed to login via ssh without existing previously in the system.
# The suffixes must be separated by commas.
# ssh_allowed_suffixes = @example.com,@anotherexample.com
```

Replace `<ISSUER_ID>` and `<CLIENT_ID>` by the issuer ID and client ID retrieved from the MS Entra ID portal.

When a configuration file is added you have to restart authd:

```shell
sudo systemctl restart authd
```

When the configuration of a broker is updated, you have to restart the broker:
```shell
sudo snap restart authd-msentraid
```

# PAM and NSS

During installation of the Debian package, authd creates new entries for PAM and NSS. It also enables [`pam_mkhomedir`](https://manpages.ubuntu.com/manpages/noble/en/man8/pam_mkhomedir.8.html) to create the user's home directory on first login.

It appends `authd` to the file `/etc/nsswitch.conf`

```
passwd:         files systemd sss authd
group:          files systemd sss authd
shadow:         files systemd sss authd
```

It also adds a line for `pam_authd_exec.so /usr/libexec/authd-pam` to the PAM configuration files `common-auth`, `common-account` and `common-password` located in `/etc/pam.d`.

Finally, it adds a PAM configuration file for GDM named `/etc/pam.d/gdm-authd`. 
