# Linux installation, use and testing

The Linux desktop version of Cage is for x86_64 computers with Debian 12 or Ubuntu 22.04/24.04 and uses GTK 3 and WebKitGTK to show the workbench. Projects, terminals, the browser, the editor and the built-in proxy work the same way as on other platforms. When you choose this computer, Cage creates a persistent Debian 13 virtual machine, and all local projects share this environment and the Linux toolchain in it. The host distribution does not need to match it. See [Debian environment](guide/guest-systems.md).

The same desktop app can also connect over SSH from the sidebar to a server where Cage is deployed. The remote workbench only needs local graphics dependencies. Local mode also needs KVM and VM tools. For container deployment without KVM on a cloud server, see the [Cloud guide](guide/cloud.md) and the [deployment notes](../../deploy/cloud/README.md).

The desktop package for Ubuntu 22.04 uses a build baseline compatible with that system, and a real window, browser startup, reinstallation and data retention on uninstall have been verified in an isolated container. A full KVM environment installation, input methods on a physical desktop and Claude sign-in have not been tested on real hardware, so the container verification does not mean these operations pass.

## Scope of support

The only officially released Linux desktop package is the x86_64 `.deb`, for Debian 12, Ubuntu 22.04 and Ubuntu 24.04. Upgrades and uninstalls are managed by `apt`/`dpkg`. Non-Debian distributions such as Arch and Fedora and Linux ARM64 desktops have no official installer at this time and have not been verified by the project. Community-maintained converted packages (for example an AUR package unpacked from the `.deb`) are not released by this project, and their dependencies, upgrades and uninstalls follow their maintainers' notes.

To build from source on another x86_64 distribution, `scripts/build-linux.sh` needs the development files of GTK 3, json-glib and WebKitGTK 4.1 (2.40 or newer), plus Go, Node.js and uv. The output is in `_output/linux-amd64/app`. `scripts/package-linux.sh` only produces a `.deb`. Running a local environment also needs QEMU (`qemu-system-x86_64`, `qemu-img`), OVMF firmware, the OpenSSH client, iproute2, a systemd user session and a D-Bus user session. Find the matching package names for your distribution yourself.

A Linux ARM64 server can build the cloud working image natively on that machine with `deploy/cloud/build-guest.sh`, following the [deployment notes](../../deploy/cloud/README.md). One-click deployment from the desktop app is still for x86_64 servers only.

## Before you install

Ubuntu 22.04 needs `universe`, `jammy-updates` and `jammy-security` enabled, and an updated WebKitGTK 4.1 (at least 2.40). The old WebKit in the initial system image can't run the current workbench.

Your computer needs a graphical desktop, working KVM hardware virtualization, enough disk space and your own proxy node. The default virtual disk limit is 24 GiB. A cloud host must have nested virtualization enabled by the provider. A server without `/dev/kvm` can't start the Cage environment with the normal desktop flow.

Check that the current user can read and write `/dev/kvm`:

```sh
test -r /dev/kvm && test -w /dev/kvm
```

If the device doesn't exist, check virtualization in BIOS/UEFI and the kernel KVM module. If the device exists but permissions are insufficient, an administrator can add the user to the `kvm` group, then sign out of the desktop and sign back in:

```sh
sudo usermod -aG kvm "$USER"
```

Cage normally runs as a regular user. Don't start the workbench with `sudo cage-desktop`.

## Install and get started

On the [project homepage](https://claude-cage.com/#download), click "Download the app" and choose Linux. Download `Cage-<version>-linux-amd64.deb` and `SHA256SUMS` from the matching Release, check the file's SHA-256, then install it. Only run the install command below when the matching Release provides the package:

```sh
sudo apt install ./Cage-<version>-linux-amd64.deb
```

The installer ships with the Cage backend, the workbench and the Mihomo proxy core. APT installs graphical dependencies such as WebKitGTK. If you only connect to SSH hosts, you can open the app right away. To use a local environment, also run `sudo apt install qemu-system-x86 qemu-utils ovmf openssh-client iproute2 git` and make sure KVM is available. The first start of the local environment downloads the Debian image and environment tools.

Installing and starting Cage does not require enabling host Git bare repository protection, and does not require upgrading Git for this setting. Cage does not change the host's global Git configuration.

When used as a remote host for the phone, Cage asks the system to keep running through `systemd-inhibit` and logind. The screen can still turn off. The full installer depends on systemd. If the service or user permissions aren't enough, "Settings → Remote connection" shows why sleep prevention failed. It does not change the system power policy automatically.

Open **Cage** from the applications menu, or run `cage-desktop`. The system package name and the backend command are `claude-cage`, to avoid a conflict with the Wayland program of the same name that distributions ship. Import your own proxy, choose a node, then open a project as described in [Getting started](getting-started.md#2-import-and-choose-a-proxy). A project path looks like `/home/alice/Projects/demo`. Project sharing is limited to the directories you choose explicitly, and downloads use a separate staging directory. Changes and deletions in a project are synced to the host. Git metadata in authorized projects is readable and writable, and commits made inside the environment update the host repository directly. The shared scope is still limited to authorized directories.

Linux uses Ctrl shortcuts: `Ctrl+O` opens a project, `Ctrl+T` opens a new web page, `Ctrl+L` focuses the address bar, `Ctrl+W` closes a tab, and `Ctrl+Shift+Enter` opens a new terminal. Terminals use `Ctrl+Shift+C/V` to copy and paste, and `Ctrl+C` interrupts commands.

With the full v0.2.2 version, run `claude-cage login` in the host terminal and sign in to your Claude account in the Cage browser. Then go to a project directory and run `claude-cage claude` to share that directory and start Claude Code with the default account. Type `claude-cage sarah` to use the named account `sarah` for just this call. If the command name `cage` is free on your system, install the short name with `claude-cage install-cli`. [Host terminal commands and examples](guide/workbench.md#use-claude-code-in-the-host-terminal)

Closing the window keeps the background environment and tasks. `claude-cage up` brings the desktop workbench back, and `claude-cage start` starts the local virtual machine ahead of time. When you are done, `claude-cage stop` ends the tasks in the local environment and stops the virtual machine, the proxy and the background control service. Local accounts on Linux unlock with a password, and device quick unlock is not available yet.

Browser uploads use the local file picker. Downloads can use the GTK "Save as" window to choose a save location. The "Downloads" entry in the sidebar offers opening files, opening the containing folder and saving again as. Files open in the app associated with the current desktop. For actions and limits, see [Browser uploads and downloads](getting-started.md#browser-uploads-and-downloads).

## Updates and uninstalling

The full v0.2.2 version can run `claude-cage update --check` in a terminal to check the version, or `claude-cage update` to download and verify the official `.deb`. After you confirm, APT installs it, and a regular account authorizes as the system prompts. If the installer says Cage is still running, save your work, stop the environment with `claude-cage stop`, quit the workbench, then try again. You can also install the new `.deb` manually.

Updating and uninstalling keep the configuration, proxies and virtual disks in `~/.claude-cage`, and the download staging, the original `~/.claude-cage-workspace` and project folders you opened yourself are also kept. The uninstall command is:

```sh
sudo apt remove claude-cage
```

Back up user data yourself before you delete it. Files and sign-in state that exist only in the virtual disk are lost when the virtual disk is deleted.

## Common problems

- The workbench cannot be shown: make sure it is started in a regular user's graphical desktop session and that the system WebKitGTK is fully installed. Do not turn off the WebKit sandbox to get around a desktop configuration problem. If the host has the NVIDIA GStreamer plugin (`libgstnvcodec.so`) or gst-libav (`libgstlibav.so`, which makes the WebKit render process crash repeatedly), Cage automatically sets up a private plugin directory and registry cache for the built-in WebKit and excludes these plugins. The built-in WebKit then does not use NVIDIA and FFmpeg decoding, and the workbench is not affected. When the proprietary NVIDIA driver is detected (`/proc/driver/nvidia/version` or `/sys/module/nvidia`), WebKit DMA-BUF rendering is also turned off, while other graphics cards keep the WebKit default. You can also set `WEBKIT_DISABLE_DMABUF_RENDERER=1` (off) or `=0` (keep on) yourself. An explicit setting always wins, and if the render process crashes during startup, Cage falls back to software rendering and retries once. If it still fails, see the WebKit exit diagnostics in `~/.claude-cage/logs/events.jsonl`.
- On Ubuntu 24.04, `bwrap: setting up uid map: Permission denied` or `Failed to fully launch dbus-proxy` appears before the window does: the system restricts unprivileged user namespaces by default, so WebKitGTK's bubblewrap sandbox cannot start. Keep the sandbox and add an app-specific AppArmor profile for the Cage desktop program, for example by creating `/etc/apparmor.d/claude-cage` as an administrator:

  ```text
  abi <abi/4.0>,
  include <tunables/global>
  profile claude-cage /usr/lib/claude-cage/cage-desktop flags=(unconfined) {
    userns,
    include if exists <local/claude-cage>
  }
  ```

  Then run `sudo apparmor_parser -r /etc/apparmor.d/claude-cage` and open Cage again. Lifting the restriction for the whole machine with `kernel.apparmor_restrict_unprivileged_userns=0` is not recommended. For background, see the [Ubuntu 24.04 release notes](https://documentation.ubuntu.com/release-notes/24.04/).
- KVM is unavailable: check the device and permissions as described under "Before you install". A regular Alibaba Cloud instance may not provide nested virtualization.
- No physical network interface found: the built-in proxy needs a recognizable host network interface. Docker container veth interfaces, VPN tunnels and bridge interfaces are not used as physical exits. Desktop hosts and container tests have different network conditions.
- The workbench opens but there's no internet access: in Cage, make sure a proxy node is selected and check the network results. A browser on the host being online doesn't prove that the Cage proxy works.

When you report a problem, include the distribution, CPU architecture, Cage version, desktop environment, the steps that failed, and the exact error text. Avoid attaching proxy passwords, subscription links, account files, and addresses that contain session information.
