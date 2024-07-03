# Logging

```authd``` and the brokers are all logging to the system journal.

For ```authd``` entries, run:
```{shell}
journalctl -u authd.service
```

For the MS Entra ID broker entries, run:
```shell
journalctl -u snap.msentraid-broker.msentraid-broker.service
```

For anything else or more broader investigation, use ```journalctl```.

## Logging verbosity
You can increase the verbosity of the logs in different ways.

### PAM module

Add ```debug=true``` to all the lines with `pam_authd_exec.so` or `pam_authd.so` in the PAM configuration files in ```/etc/pam.d/``` to increase the verbosity of the PAM messages.

### NSS module

Export `AUTHD_NSS_INFO=stderr` environment variable on any program using the authd NSS module to get more info on NSS requests to authd.

### authd service

To increase the verbosity of the service itself, edit the service file:

```{shell}
sudo  systemctl edit authd.service
```

and add ```-vv``` to the exec command:
```
ExecStart=/usr/libexec/authd -vv
```


# Common issues