# Entra ID configuration

> [!TODO] Document the configuration of the application on Entra ID

# Service configuration

Create the the directory that will contain the configuration file for the broker:

```shell
sudo mkdir -p /etc/authd/brokers.d/
```

In this directory, create a configuration file named `msentraid`. This file contains the configuration of the broker and is used to declare the brokers available on the system. Several brokers can be enabled at the same time.

```ini
[authd]
# This section is used by authd to identify and communicate with the broker.
# It should not be edited.
name = MS EntraID Broker
brand_icon = ${snap_base_dir}/current/broker_icon.png
dbus_name = com.ubuntu.authd.MSEntraIDBroker
dbus_object = /com/ubuntu/authd/MSEntraIDBroker

[oidc]
issuer = https://login.microsoftonline.com/<ISSUER_ID>/v2.0
client_id = <CLIENT_ID>

# The directory where the home directory will be created for new users.
# Existing users will keep their current directory.
# The user home directory will be created in the format of {home_base_dir}/{username}
# home_base_dir = /home
```

Replace `<ISSUER_ID>` and `<CLIENT_ID>` by the issuer ID and client ID retrieved from the MS Entra ID portal.

When a configuration file is added you have to restart authd:

```shell
sudo systemctl restart authd
```

When the configuration of a broker is updated, you have to restart the broker:
```shell
sudo snap restart msentraid-broker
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
