---
title: Installation and first launch
description: Install the Cage that fits your computer, choose a data disk and complete the first environment start.
group: Getting started
order: 1
keywords: download install environment macOS Windows Linux Debian Apple Silicon WHPX KVM account password image continue installation
---
## Choose an installer

Choose your platform in the [download section of the website](https://claude-cage.com/#download). Public assets, signatures and checksum files on [GitHub Releases](https://github.com/Lee-xeo/Claude-Cage/releases) are authoritative. Source archives are for development and cannot be installed directly.

| Platform | Requirements and install method |
| --- | --- |
| macOS | Apple Silicon or Intel processor, macOS 14+. Download the `.dmg` for `macos-arm64` or `macos-amd64` according to the chip, drag Cage into "Applications" and start it from there. |
| Windows | Windows 10 22H2 / 11, x64. Run the `.exe` installer, enable "Windows Hypervisor Platform" and restart when the system asks. Unsigned preview packages are clearly marked. |
| Linux | Debian 12 / Ubuntu 22.04 / 24.04, x86_64. Requires KVM and access for the current user. Run `sudo apt install ./Cage-<version>-linux-amd64.deb` to install the app dependencies, then open it from the application menu. |

Windows ARM64 and Linux ARM64 are not supported yet. For platform dependency details, see the [Windows guide](../windows.md) and the [Linux guide](../linux.md).

What you choose here is the platform of the computer that runs Cage. The environment is Debian 13 on all three platforms, and there is no system to choose separately. See [Debian environment](guest-systems.md).

### Install from npm

Starting with the official v0.2.2 npm package, a computer with Node.js 20 or later can also install the full version from a terminal.

```sh
npm install -g claude-cage
cage --version
```

npm installs the terminal entry. Type `cage` alone to see the help. When you run `cage version`, the entry looks for a Cage already installed on this computer. If a compatible version exists, it uses the existing installation and account directly. On a new computer it downloads and verifies the official installer of the same version, and on Linux you authorize the APT installation as the system prompts. If an old version already on macOS asks you to upgrade in the workbench first, finish the upgrade and try again. The first download needs an internet connection. `cage update --check` only checks the version and does not trigger an installation even when the native program is not installed yet. After that, `cage update` upgrades the local app. Go to a project folder and run `cage claude` to use the default account, or `cage sarah` to choose the account named `sarah` for just this call. If an old preview version does not support choosing by name, upgrade the workbench as the terminal says. On Linux, to keep an existing `cage` command of the same name on the system, install the npm package into a separate prefix and run `bin/claude-cage` under that prefix. [Terminal usage examples](workbench.md#use-claude-code-in-the-host-terminal)

<figure class="guide-shot">
  <a href="../screenshots/account-setup.jpg" target="_blank" rel="noopener" aria-label="View original: first-time Cage account creation"><img src="../screenshots/account-setup.jpg" alt="First-time Cage account creation" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>First-time Cage account creation. Screenshot version: 0.1.7-rc.1 (development build) · Windows 11 x64 native app · 2026-11-11. <a href="../screenshots/account-setup.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Create a Cage account

For the first use you create a user name and password, and the password must have at least 8 characters. This account unlocks the current Cage, and a Claude subscription is signed in separately inside the environment. After registering, save the recovery key, which you can use on the sign-in page to reset a forgotten password. For how to save it or set it up later, see [Account recovery](settings.md#save-the-recovery-key).

The full desktop version ticks "Remember me" by default when the account is created, and you can untick it. When it is ticked, the same system user enters Cage automatically the next time it is opened. A new installation has no way to skip registration. Workspaces created earlier without an account can still be used, and for their scope see [Trusted local sign-in](../getting-started.md#trusted-local-sign-in). For an existing account, "Remember me" can be changed on the sign-in page or under "Settings → Account". In macOS installers that support Touch ID you can also turn on fingerprint unlock. After a manual lock, verification is still required, and signing out of the account revokes the quick sign-in authorization. The account password does not encrypt the whole project directory or the virtual disk.

If you had an account before and the create page appears again, stop and check [Data directory issues](troubleshooting.md#original-account-and-data-seem-to-be-gone).

## Initialize the system and storage

After the first sign-in, Cage shows a separate setup screen, and its first step, "System and storage", decides where the environment is stored. The environment is fixed to Debian 13. Later starts use the same environment and disk, and updating Cage does not replace it.

The "Storage directory" field is already filled in with the default location. To change it, edit it directly or click "Choose folder" to select an empty dedicated folder on a local disk. The path is saved when you click "Next: Configure proxy". If the directory is invalid, you stay on this page with a prompt to fix it. In the Windows installer, the program directory and the environment data directory are separate. For example, the app can be on drive C while the environment goes in `D:\CageData`.

With the default configuration on Mac and Linux, the environment data is in `.claude-cage/state` in the user's home directory. On the first setup of the released Windows installer, if the app is installed outside `AppData` and temporary directories (for example `D:\Cage`), the default is `CageData` in the installation directory (such as `D:\Cage\CageData`). If the app is installed in `AppData` or a temporary directory, such as `%LOCALAPPDATA%\Programs\Cage`, the default stays `.claude-cage\state` in the user's home directory, so the virtual machine's local sockets are not restricted under `AppData`. When there is no write permission or you need another disk, choose another local folder outside `AppData` that you have permission for in this field. An existing environment keeps using its original storage location and is not migrated automatically, and it can be migrated to another local directory from Settings at any time. During an update or an install over the existing one, `CageData` in the installation directory stays in place and does not move with the program files, and the virtual disk path does not change. The account and configuration are still stored in `.claude-cage` in the user directory.

The initialization page shows the full local path. System images, the later image download cache and the persistent virtual disk all use the same storage location. Files that older versions left in the system cache directory are not moved or deleted automatically. Updating, reinstalling and uninstalling the app keep the environment data directory, so after reinstalling you can continue with the existing data. Do not delete this directory by hand.

Choose a disk that supports permission management and sparse files: NTFS on Windows, ext4, XFS or Btrfs on Linux, and APFS with ownership enabled on macOS. Do not choose a disk root, a network drive, an existing project or the app's install directory. To move an existing environment to another disk, follow [Storage migration](maintenance.md#move-the-environment-to-another-disk).

## Import a proxy and start

1. Click "Next: set up the proxy". Under "Import from existing proxy software", find the existing configuration and click "Import this configuration", with no need to look for the file yourself. If nothing is found, click "Add source" and use a subscription link, a configuration file or manual nodes. For the detailed steps, see [Network and proxy](network.md).
2. Choose the final exit and click "Apply proxy". Cage uses its own core and does not automatically adopt the node currently selected in your local Clash.
3. Click "Start installation".
4. Stay on the setup screen to watch the download, verification, system installation and tool setup progress. These steps finish on their own, and specific instructions are shown when you need to do something. On failure, retry as the current step says. "Operation details" shows the specific error and check results, and the full record can be exported under "Logs and diagnostics". An environment whose system installation is finished does not need to be downloaded or installed again.
5. After the network and isolation checks pass, click "Enter the workbench". Later, opening Cage goes straight to the same workbench, and a stopped environment can be started and used directly. If you only need to connect to a remote server, "Connect to an SSH host only" on the setup screen skips the local installation.

Installation, startup and project sharing do not require changing the host's global Git configuration, and do not require upgrading Git for bare repository protection.

## What to expect during first launch

The first installation downloads the Debian 13 base image (about 320–325 MiB), then installs the browser, editor and development tools. For image sources and storage requirements, see [Download size and disk space](guest-systems.md#download-size-and-disk-space).

The system image is downloaded through the host network and follows the host's proxy settings. Without a proxy it connects directly to the official source. With software such as Clash, you can turn on its system proxy or TUN, and the actual exit is decided by that software's rules for the download site. When the chosen host proxy fails to connect or an explicitly configured PAC fails to resolve, the download reports an error and does not fall back to a direct connection. Processes and download tasks inside the environment use Cage's own proxy. For the choice between the official source and backup mirrors and the platform settings, see [Download network for the system image](network.md#download-network-for-system-images).

The initial virtual disk capacity limit is 24 GiB, and actual usage grows with installation and use. Claude Desktop is downloaded separately on demand. Later starts reuse the tools, files and sign-in data.

When the app prepares development tool packages with a fixed digest and at least 8 MiB is left to download, it tries a segmented download with up to 4 connections. Small files, files whose length cannot be obtained and servers without range support use a single connection. All connections use the proxy settings of the matching download task, the whole file is verified after everything is received, and it is used for installation only after verification succeeds.

Claude Code and Claude Desktop query the latest official version when they are actually downloaded and installed, and a newer version already installed is kept. The environment versions page shows this download policy, and the version numbers in the environment are those actually installed.

When a download is interrupted, read the error, fix the network or disk space, then click "Continue installation". Existing continuous progress and saved segments are used to resume, and segments are still reused even when less than 8 MiB is left. When the digest does not match or the server does not support resuming, that file is downloaded from the start. The latest official Claude Desktop installer has no digest fixed in advance, so after an interruption the whole installer may need to be downloaded again. Do not try to fix a failed installation by emptying `.claude-cage` or recreating the account.

During a download, the received bytes, the total when available and the sampled speed are shown, and verification shows its own progress. Tool installation shows the stage when there is no measurable total. Continuing the installation uses the original installation record and the disk already created.

<figure class="guide-shot">
  <a href="../screenshots/windows-native-download.png" target="_blank" rel="noopener" aria-label="View original: first image download progress in the Windows native app"><img src="../screenshots/windows-native-download.png" alt="First image download progress in the Windows native app" width="753" height="347" loading="lazy" decoding="async" /></a>
  <figcaption>First image download progress in the Windows native app. Screenshot version: 0.1.7-rc.1 (development build) · UI test stand on Windows 11 x64 · 2026-11-11. <a href="../screenshots/windows-native-download.png" target="_blank" rel="noopener">View original (753 × 347) ↗</a></figcaption>
</figure>

## Do your first task

Click the plus next to a project to open your own directory, then complete the authorization inside the environment with "New Claude terminal". First let Claude read a file or make a small edit, and check the result on the host before you start a real task. For files, terminal and uploads, see [Projects, terminal and files](workbench.md).
