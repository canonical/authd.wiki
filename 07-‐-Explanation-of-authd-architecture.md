# Architecture components

Authd acts as an interface between the host system, external identity providers, and the system's standard authentication mechanisms. It caches remote information to allow offline access and improved performance.

The diagram below illustrates the components of authd and their communication methods:

![isoflow-export-2024-08-29T11_29_26 705Z](https://github.com/user-attachments/assets/51408b3c-4458-451e-9680-da12b6693b52)

The architecture of authd consists of the following components:
* An **Identity broker**: It is a trusted component running on the host and serving as an interface with the identity provider. There can be one or several enabled on the system.
* The **Authentication Daemon** (authd): It is the daemon that manages the access to the authentication service.
* A **PAM module**: It is the library that handles the authentication tasks of applications on the system. In this case.
  * It can be the GDM process, which will then communicate with the following components:
    * Gnome Shell: Graphical shell for the GNOME desktop
    * Webview (not available yet): Offscreen screen process that renders web content.
  * Any other in process (login, ssh, sudo):
    * The capability detection will be done directly by the PAM module itself in most cases. It could communicate with other processes like a webview or an application.
* An **NSS module**: It provides the mechanism to retrieve user information from the authd cache.
* The **Identity Provider**: It is the remote service that manages digital identities, for instance Microsoft Entra ID. One or several providers can be enabled at the same time. 

# Inter-process commununication

Internal components of `authd`, such as PAM and NSS modules, communicate over gRPC. gRPC delivers high performance, supports multiple languages, ensures consistency with strongly-typed APIs, and offers native streaming and built-in security for efficient and secure communication in distributed systems.

The communication between `authd` and the brokers is done over DBus. DBus supports message broadcasting, and enables efficient resource sharing. It provides a unified mechanism for applications to discover and use services, enhancing system integration and reducing complexity. The communication only goes from the authentication daemon to the broker, which responds to requests. The transactions are encrypted.

# Capabilities negotiation

The platform (whether Ubuntu Desktop, Ubuntu Server, or cloud) describes its capabilities and current state, including the availability of a graphical interface, online status, and other general features such as TPM, smartcard, or biometric support.

The broker, acting as the decision-maker, evaluates its capabilities and current state to select the appropriate workflow. It can also consider specific decision factors, such as temporarily bypassing full MFA or permitting offline cached authentication for a specified duration.

The broker is a trusted component within the system and serves as the interface with the identity provider.

On or more brokers can be enabled simultaneously.