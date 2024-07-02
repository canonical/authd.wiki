# authd

```authd``` is socket activated. It means that the service starts on-demand with it received a request on a socket.

If you want to restart the service, you can stop it with ```systemctl stop authd``` and it will restart automatically on next message it receives.

Run ```/usr/libexec/authd --help``` to display the entire help.

# broker

The broker is managed through the ```snap``` command. 

The main operation is to restart the broker to reload the configuration when it changed. You can reload the broker with the command:

```{shell}
snap restart msentraid
```