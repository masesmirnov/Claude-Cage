---
title: Tailscale private network
description: Sign in to Tailscale, join Cage to your private network, view devices, and connect to SSH, web and other TCP services.
group: Daily use
order: 6.5
keywords: Tailscale tailnet devices private network SSH web TCP proxy
---

## Sign in and join the private network

"Tailscale", below "Browser" on the left of the workbench, adds the current Cage environment to your Tailscale network as a separate device. The sign-in is saved on the environment disk, and the connection stays after you switch workbench pages. The host computer, phone or server also needs Tailscale installed and joined to the same network.

Start the Cage environment, click "Tailscale" on the left, and choose "Connect and sign in" in the main workbench area. Cage switches to the built-in browser and opens the official Tailscale authorization page. After authorizing, it returns to the device list automatically. If the browser asks whether to open the app, confirm to return to this environment's Tailscale page. You can also click "Tailscale" on the left at any time to see the progress. After connecting, you can see the current account, network name, Cage's private address and the device list. If the network requires device approval, the panel shows "Waiting for administrator approval", and the network administrator can approve Cage in the Tailscale admin console to continue.

If Google sign-in shows "This browser or app may not be secure", first update Cage and the environment components, stop and restart the environment, then go back to the Tailscale panel and click "Sign in again". Browser startup settings only take effect after the environment restarts, so continue from the new authorization page. Web sign-in state and device identity are kept in your existing personal data.

The first time, click "Install Tailscale". An installed Tailscale is updated together with the environment components, and the device identity and SSH public keys are kept.

## Use a self-hosted Headscale control server

By default the official Tailscale control server is used. To join a self-hosted Headscale, expand "Control server" in the Tailscale panel, enter the HTTPS root address (for example `https://headscale.example.com`, or with a port `https://headscale.example.com:8443`) and save. Leave it empty or click "Restore official service" to switch back to the official service.

- **Safety boundary**: only an `https://` root address is accepted (without a path, credentials, query string or fragment). The authorization sign-in page only allows HTTPS links with the same origin as the saved control server. When the configuration file is damaged, the connection is refused without silently falling back to the official service, and the `TS_CONTROL_URL` environment variable inside the guest is ignored.
- **Separate identities for several servers**: the official service keeps using the original node directory, and the device identity for each self-hosted control server is stored in its own subdirectory. Switching between the official service and several self-hosted servers does not overwrite existing identities, and added SSH public keys are kept. After an environment restart, the currently selected control server stays in use.
- **Network limits unchanged**: a self-hosted control server is also reached through Cage's controlled proxy exit, with no system VPN, subnet routes, exit nodes or direct public connections enabled.
- **Switching does not sign this device out of the original server**: switching the control server only drops the current connection. The device identity for the original server stays in its directory on this computer, and the device stays in the original server's device list. To sign this device out of the original server, click "Sign out" while connected to it, then switch the control server.
- **Self-hosted servers do not upload logs to Tailscale**: with a self-hosted control server, the Tailscale client's runtime logs are not uploaded to Tailscale's log service (`log.tailscale.com`). This applies from the very start of the connection, without waiting for settings from the control server. With the official service, the Tailscale client keeps its default behavior.
- **Device name**: a new device identity is registered with the host name of this virtual environment, without a product prefix. Identities created by earlier versions keep their original name (starting with `cage-`), so MagicDNS names, existing SSH configurations and bookmarks do not break.

The device list shows the devices this network lets Cage discover. Online devices appear first, and you can search by name, system or private address. If the list is empty, first check whether other devices have joined the same network and what the network's device access rules are.

## Use services on devices

Click "Use device" next to a device and choose a connection method based on the service type. Online means the device is connected to Tailscale. Whether the service is usable still depends on whether the target device has started that service, and on the port and access permissions.

### Web, databases and other TCP services

For example, if a development website on your server listens on port `8080`, enter `8080` as "Service port" and click "Create connection address". The panel gives you an address like `127.0.0.1:32123`. Use this address in apps inside Cage to connect to port `8080` on that device. For an HTTP site, click "Open HTTP page" directly. For database clients and similar apps, enter this address and the matching port, and authenticate as the target service requires.

These addresses only work inside the current Cage environment. Opening the same loopback address on the host will not connect. The mapping does not change the target service's sign-in method. For HTTPS and other services that require the target domain and certificate to match, use the private-network proxy described below, which keeps the original target domain and certificate validation.

### Apps that need device domains, HTTPS or multiple ports

Expand "Apps using the private network", click "Copy private network proxy address", and configure it as the HTTP proxy of apps inside Cage. The proxy supports HTTP and HTTPS CONNECT, and only connects to devices visible on the current private network. Configure it only for apps that need private-network access. This dedicated proxy rejects public targets and cannot replace an app's existing public proxy.

The copied address includes local access credentials, so do not share it. After the component process restarts, copy the proxy address again.

Cage uses an embedded Tailscale node. SSH is already configured for private-network transport, and other apps reach TCP services through the local connection address or the HTTP proxy. The system VPN, apps using private addresses directly, UDP, subnet routing and exit nodes are not enabled. This feature does not take over the host's Tailscale or system network.

### SSH from Cage to other devices

The target device must have remote login or an SSH service enabled. In "SSH connection", enter the device's system username, click "Copy SSH command", and run it in the Cage terminal. Authentication uses the password or key that the target SSH service supports. Cage does not import the host's private keys automatically.

Ordinary `ssh`, SFTP and tools that use OpenSSH can also use the device's private IPv4 address, full name or short name. Cage maintains a dedicated OpenSSH transport configuration for discovered devices and keeps the user's existing rules.

## SSH from other devices to Cage

Expand "SSH into Cage from other devices" only when you need a remote terminal, SFTP or editor connection. Add the connecting device's SSH public key to the panel, and keep the private key on that device. The panel accepts one public key, not a private key or an `authorized_keys` entry with restriction options.

Copy the command shown in the panel and run it in the terminal of the connecting device, for example:

```sh
ssh cage@100.88.2.3
```

On the first connection, check and save the SSH server fingerprint. After signing in you have the permissions of the regular user of the current Cage environment and can use an interactive terminal, remote commands, SFTP and SSH local port forwarding. Removing a public key refuses new connections with that key, and disconnecting Tailscale ends existing private network connections.

This uses standard SSH public-key authentication. Tailscale's own "Tailscale SSH" identity authentication must be configured separately, and signing in to Tailscale itself does not automatically grant system SSH access.

## Disconnect, sign out and data retention

"Disconnect" ends the private-network connection and service mappings, and keeps the sign-in state, public keys and SSH server identity. Reconnecting uses the same device, but local service addresses need to be created again. "Sign out" revokes the current sign-in. The next connection requires browser reauthorization, and added SSH public keys are kept.

The outer private-network traffic still goes through Cage's controlled exit. When public UDP is restricted, Tailscale transfers through a relay. Pausing Cage networking, a proxy interruption, stopping the environment or quitting in the backend affects private-network connections. After the environment restarts, the enabled Tailscale identity is restored.

Access between devices is still controlled by Tailscale network rules. After you connect to other devices, command permissions and network behavior are governed by the target device.
