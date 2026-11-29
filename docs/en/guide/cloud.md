---
title: Cloud deployment and SSH
description: Put a working environment on your own Linux VPS, then deploy, connect to and manage tasks on the server from the desktop Cage app.
group: Remote use
order: 8
keywords: cloud remote deploy VPS SSH no KVM rootless server host fingerprint remote projects
---
## When to choose cloud

Use cloud mode when you want tasks to keep running on a server, or when this computer is not suited to running virtual machines. The terminal, browser, editor, Claude Desktop and network exit live on the server, and your computer shows the same workbench. The local virtual machine can stay off.

Server mode runs in rootless containers and does not require KVM. It still has to meet system, permission and resource requirements, and not every VPS can be deployed directly.

Local mode runs a Debian virtual machine on the computer, and cloud mode runs the same Linux environment in a container on a server. Choose cloud when you need tasks that stay on a server. Both use the same workbench. For the local environment, see [Debian environment](guest-systems.md).

## Prepare the server

The current target is Linux x86_64. It needs a systemd user service, cgroup v2, rootless user namespaces, at least 65,536 subordinate UIDs/GIDs, and `/dev/fuse` and `/dev/net/tun`. The regular SSH user needs the matching permissions. You also need basic tools such as OpenSSH, curl, tar, sha256sum, iproute2 and iptables.

The user manager `user@<UID>.service` must have the `cpu`, `memory` and `pids` controllers delegated. Distributions such as Ubuntu 22.04 do not delegate `cpu` by default, and the deployment preflight points this out. An administrator adds a drop-in with `Delegate=cpu memory pids`, runs `systemctl daemon-reload`, and then you sign in again or restart that user manager.

For the full prerequisites and maintenance commands, see the [deployment guide](https://github.com/Lee-xeo/Claude-Cage/blob/main/deploy/cloud/README.md). If a permission is missing, fix the server configuration instead of switching to a privileged container or exposing the Docker socket to the working environment.

If tasks must keep running after you leave SSH, or services must recover after a server reboot, have the server administrator configure the systemd user service, linger and the matching startup policy.

<figure class="guide-shot">
  <a href="../screenshots/ssh-sidebar.jpg" target="_blank" rel="noopener" aria-label="View original: SSH hosts sidebar with your own server added"><img src="../screenshots/ssh-sidebar.jpg" alt="SSH hosts sidebar with your own server added" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>SSH hosts sidebar with your own server added. Screenshot version: 0.1.7-rc.1 (development build) · Windows 11 x64 native app · 2026-11-11. <a href="../screenshots/ssh-sidebar.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Deploy and connect from the sidebar

1. Open Cage, go to "SSH hosts" in the left sidebar, click the plus and fill in the name, address, port, user name and a local key file or SSH agent. Custom paths can be set under "Cloud install paths". When using an SSH agent, see [Specify the SSH agent](#specify-the-ssh-agent) below.
2. Click "Connect to this host" and compare the SSH host fingerprint with the record the server shows separately. If the fingerprint has changed, find out why before you continue.
3. On first use with an empty configuration directory, click "Deploy and connect". Cage transfers the matching program and scripts, and sets up an independent engine and persistent environment on the server.
4. If it is already deployed and ready, you go straight in. If a user service that Cage can confirm it owns is stopped, Cage tries to start it. After an interrupted install, retry with the same version.
5. Once the cloud workbench opens, create or unlock the server's own Cage account, then set up the server's proxy and projects.

If tasks are running locally, the connection card offers options to keep or stop the local environment. Save your content before you stop it. Do not deploy a cloud instance for the first time onto an existing local data directory that has no backup.

### Specify the SSH agent

When the sign-in method is "Local SSH agent", leaving "SSH agent socket" empty keeps the previous behavior: macOS and Linux use the `SSH_AUTH_SOCK` from when Cage was started, and Windows uses `SSH_AUTH_SOCK` first and, when it is not set, the Windows OpenSSH agent (`\\.\pipe\openssh-ssh-agent`).

When a password manager or similar program has its own agent and `SSH_AUTH_SOCK` points to another agent without keys (for example the default launchd agent on macOS), enter the agent location given by that program in this field. It is the same as the value of `IdentityAgent` in the SSH configuration, but written as a full path:

- macOS and Linux: enter the absolute path of the Unix socket. `~` and environment variables are not expanded, and the length must not exceed the system limit (103 bytes on macOS, 107 bytes on Linux). Before connecting, Cage checks that it really is a socket, belongs to the current user, and that group and other users have no write permission. It can be a symbolic link to such a socket. When the permissions do not match, follow the message and make it readable and writable only by yourself (for example `chmod 600`).
- Windows: only a local named pipe is accepted, in the form `\\.\pipe\name`. Network paths and other file paths are not accepted.

### Import the local SSH configuration

In the "SSH hosts" sidebar, click "Import local SSH configuration" and tick the hosts to add. macOS and Linux read `~/.ssh/config`, and Windows reads `%USERPROFILE%\.ssh\config`. Existing records and verified SSH fingerprints are kept.

Imported hosts sign in with the local SSH agent. Add the key with `ssh-add` first. Cage does not read private keys. Hosts that need a jump host or a proxy command are skipped. When the configuration contains `Include` or `Match`, add the hosts manually.

<figure class="guide-shot">
  <a href="../screenshots/ssh-host-form.jpg" target="_blank" rel="noopener" aria-label="View original: remote host address, authentication and private key path form"><img src="../screenshots/ssh-host-form.jpg" alt="Remote host address, authentication and private key path form" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>Remote host address, authentication and private key path form. Screenshot version: 0.1.7-rc.1 (development build) · Windows 11 x64 native app · 2026-11-11. <a href="../screenshots/ssh-host-form.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Server projects and local sharing

The remote workbench lets you choose a server directory. Cloud accounts, browsing data, the vault, nodes and system language belong to that server, and existing local configuration is not copied over automatically. Before you act, check which host name is currently active.

To use local source code, authorize one specific project in the interface and choose read-only or read-write access. Sharing is valid only while the authorized connection lasts. The Git directory and history are shared with the project: read-only sharing allows viewing, and read-write sharing allows staging, committing and switching branches. Hidden files, credentials and tool configuration inside the authorized directory are also shared, while access outside the directory is still denied. Read-write sharing modifies local source files and the repository directly, so back up first and review your changes.

Uploads are read from the files you select with the local picker. Downloads are provided by the server, and then explicitly saved to this computer. The save locations for remote files and local copies are shown separately.

## Cloud plugins, automatic sync and reverse sharing of local plugins

- **Automatic incremental sync**: after you connect to and unlock a cloud host, the desktop app automatically syncs the compatible local in-environment plugins (`guest`) and headless host plugins (`host`) to the cloud (one-way and incremental, without deleting plugins already in the cloud and without syncing authorizations or keys; screen, keyboard and mouse plugins that need a graphical desktop are skipped automatically).
- **Run commands on the remote host under control**: with the cloud plugin switch on, Claude in the cloud container can run commands through the built-in `commands` plugin in the server project directories opened in the cloud (without touching local directories reverse-mounted by the client). When confirmation is needed, the native dialog comes back to the desktop app in front of you and clearly shows the current remote host name.
- **Reverse sharing of local desktop plugins**: if you want Claude in the cloud to temporarily use plugins on the computer in front of you (such as Blender or desktop control), turn on "Share local plugins with the current remote" per plugin in the cloud plugin settings. Tool calls come back to the local computer through an encrypted SSH tunnel for approval and execution, and are withdrawn automatically when the connection drops. For details, see [Plugins and the plugin marketplace](plugins.md#plugins-on-remote-hosts).

## Disconnect, lock and stop

Closing the local window or disconnecting SSH releases the client connection, while the server environment and tasks keep running. Reconnecting reads the sessions that are still alive. To end remote tasks, click "Stop environment" in the matching cloud workbench.

After you switch hosts, file selections, input and requests from the old connection cannot reach the new host. A failed connection never falls back to operating this computer. For operations whose result is unclear, such as sending or saving, check the status after reconnecting before you retry.

<figure class="guide-shot">
  <a href="../screenshots/ssh-install-paths.jpg" target="_blank" rel="noopener" aria-label="View original: programs and configuration paths on a custom server"><img src="../screenshots/ssh-install-paths.jpg" alt="Programs and configuration paths on a custom server" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>Programs and configuration paths on a custom server. Screenshot version: 0.1.7-rc.1 (development build) · Windows 11 x64 native app · 2026-11-11. <a href="../screenshots/ssh-install-paths.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Updates and recovery

Client updates only update the local program, and server maintenance is done separately. Before you update the server, save your tasks and stop the related environments and services. Keep the configuration, projects, container file system and engine data intact, and restore them using the original absolute paths.

Do not delete containers or run commands that clear all engine data to upgrade. The container's writable file system also holds persistent data. If you see a connection, fingerprint or deployment prerequisite error, see [SSH and cloud failures](troubleshooting.md#ssh-or-cloud-deployment-failure).
