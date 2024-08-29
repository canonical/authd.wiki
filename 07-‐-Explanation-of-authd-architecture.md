# Architecture components

![isoflow-export-2024-08-29T11_29_26 705Z](https://github.com/user-attachments/assets/51408b3c-4458-451e-9680-da12b6693b52)

The architecture of authd consists of the following components:
* Broker: Trusted component running on the host and serving as an interface with the identity provider
* Authentication Daemon: Daemon that manages access to the authentication service (e.g. SSSD)
* PAM Module: Libraries that handle the authentication tasks of applications on the system. In this case.
  * It can be the GDM process, which will then communicate with the following components
    * Gnome Shell: Graphical shell for the GNOME desktop
    * Webview (not available yet): Offscreen screen process that renders web content.
  * Any other in process (login, ssh, sudo):
    * The capability detection will be done directly by the PAM module itself in most cases. It could communicate with other processes like a webview or an application.
 * Identity Provider: Service that manages digital identities

# Main principles

The platform (Ubuntu Desktop, Ubuntu Server or cloud) describes its capabilities and current state, including graphical interface availability, online status, and other general features such as TPM, smartcard, or biometry.
The broker, acting as the decision maker, considers its own capabilities and current states to select the appropriate workflow. It can also consider specific decision factors, such as temporarily avoiding full MFA (Multi-Factor Authentication) or allowing offline cached authentication for a specified duration.
The broker is a trusted component within the system and serves as the interface with the identity provider.
