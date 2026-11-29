---
title: Debian environment
description: Cage uses the same Debian 13 environment on macOS, Windows and Linux. Learn its requirements, contents, space usage and how data is retained.
group: Getting started
order: 1.5
keywords: environment system Debian 13 Linux virtual machine image disk space host name old environment migration macOS Windows Ubuntu
---
## One environment, three platforms

Cage runs a lightweight Debian 13 virtual machine on the computer, and the official Claude Code and Claude Desktop both run in this environment. Cage on macOS, Windows and Linux uses the same environment and no longer maintains complex multi-system guests. When you need the host's desktop, documents or software, call them under control through MCP with [Plugins and the plugin marketplace](plugins.md). The terminal, browser, editor and Claude Desktop work the same way on all three platforms, and there is no system to choose.

| Your computer | Environment architecture | Virtualization needed |
| --- | --- | --- |
| Apple Silicon Mac, macOS 14+ | Debian 13 ARM64 | Built into the system, no extra setup |
| Intel Mac, macOS 14+ | Debian 13 x86_64 | Hardware virtualization available in the system (`sysctl kern.hv_support` in a terminal shows 1). Uses the bundled QEMU and Hypervisor.framework |
| Windows 10 22H2 / 11 x64 | Debian 13 x86_64 | BIOS/UEFI virtualization and "Windows Hypervisor Platform" |
| Debian 12, Ubuntu 22.04 / 24.04 x86_64 | Debian 13 x86_64 | KVM, and read and write permission on `/dev/kvm` for the current user |

Windows ARM64 and Linux ARM64 are not supported yet. Windows Home works too: tick "Windows Hypervisor Platform" under "Turn Windows features on or off" and restart. "Virtual Machine Platform", "Windows Subsystem for Linux" and Hyper-V are not requirements of Cage. For the installation steps on each platform, see [Installation and first start](installation.md).

## What is in the environment

- **Terminal and Claude Code.** The terminal uses a Linux toolchain, and Git, Python, Node.js, build tools, GitHub CLI and mise are installed with the environment.
- **Browser.** Chromium runs inside the environment and is used for sign-in, authorization and previewing dev servers. See [Browser and site data](browser.md).
- **Editor.** code-server opens project files in a workbench tab.
- **Claude Desktop.** Install the official Linux version in the workbench when you need it. See [Claude Desktop](desktop.md). Cowork, which needs an extra virtual machine, is not supported yet.
- **Plugins and the plugin marketplace.** Open the open plugin marketplace (`cage-plugins`) through "Plugins" in the sidebar and install host or in-environment plugins as needed (**plugin = MCP + extension**), so Claude in the environment can call host capabilities safely and under control (such as screen, keyboard and mouse, Office documents, Blender and command execution), or add custom sandboxed pages to the workbench. Host plugins are protected by permission declarations and confirmation dialogs by default. See [Plugins and the plugin marketplace](plugins.md) and the [plugin development spec](../plugins.md).

There is only one environment. All projects share its system, tools, account and file system, and switching projects does not create another virtual machine.

## First creation of the environment

1. Install Cage as described in [Installation and first start](installation.md), then create or unlock the Cage account.
2. Confirm the storage location under "System and storage" on the setup screen, then configure your own proxy.
3. Click "Start installation". Cage downloads and verifies the Debian 13 base image, creates the virtual disk, then installs the browser, editor and development tools.
4. After the network and isolation checks pass, click "Enter the workbench", open a project, create a terminal and complete the Claude authorization inside Cage.

The installation card shows the current stage. While the image downloads you can see the downloaded size, the total, the percentage and the sampled speed, and verification shows its own progress. After an interruption, click "Continue installation" to reuse the original installation record and the saved download. Later starts use the same environment, and tools, files and sign-ins are all kept.

Cage does not import the host's system accounts, Claude sign-in, browser profiles or SSH keys into the environment.

## Download size and disk space

The Debian 13 base image is about 320–325 MiB, and one copy is downloaded for the processor architecture. The virtual disk has an initial capacity limit of 24 GiB and grows with what is actually written. The browser, editor, development tools and Claude Desktop, installed on demand, take additional space. Before creating the environment, leave enough space for the image, the virtual disk, project output and update backups.

The environment can be placed on a separate data disk. The app installation directory, the Cage configuration directory and the environment storage are managed separately, and shared projects stay in the original directories you chose. For choosing and changing the disk, see [Environment storage](maintenance.md#move-the-environment-to-another-disk).

## Open a project

After you choose a project, the terminal, Claude Code and the editor all start working from this directory. Changes and deletions in a shared directory act directly on the original host files, so important projects should use version control or backups. Project sharing is limited to explicitly authorized directories, downloads use a separate staging directory, and Git metadata inside a project is readable and writable. For how to use it, see [Projects, terminals and files](workbench.md).

To reduce round trips to the host, the environment caches the names and attributes of project files by default, and changes made on the host become visible after at most 20 seconds. To see them right away, use "Refresh project files", described in [Projects, terminals and files](workbench.md).

## Name and device settings at creation

Under "System and storage" in the first setup you can enter or randomly generate a host name, and also set the account name inside the environment, the home directory, the display size and the name of the control extension. A natural, memorable name different from your earlier environments is recommended. The audio output name is chosen automatically from a built-in library of product models, and the browser keeps the UA information of its actual version.

The browser graphics backend can be automatic, Vulkan, OpenGL or software rendering, and Linux hosts can also try VirGL acceleration. The actual effect depends on the devices and drivers in the environment. In the browser you can also turn off WebGL or block Canvas image reads manually, which may affect some sites.

After the start you can check the browser and Claude Desktop in the safety check panel. The check lists the actual evidence, software fallbacks and items not observed. These settings are saved with the environment and cannot be changed after the installation starts. For details, see [Environment creation settings](../guest-profile.md).

## Updates, reinstalling and data retention

Updating Cage, reinstalling the app or restarting does not replace the environment or clear the virtual disk. The account, favorites, proxy and settings are stored in `~/.claude-cage` on the host. The tools, files and sign-ins inside the environment are stored on the persistent virtual disk. For backup and uninstall steps, see [Backup, reinstalling and uninstalling](maintenance.md#back-up-reinstall-and-uninstall).

When the disk with the environment storage is not connected or a migration is not finished, the workbench shows "The environment storage needs recovery". After connecting the original disk, click "Retry recovery" on the projects and environment page in Settings. Do not create another environment or delete the original virtual disk before the recovery is finished.

If the default project of an older version is inside the Cage configuration directory, the files in that directory are kept after the upgrade. Find the project in the old directory shown on the settings page, move it to a dedicated project folder outside the configuration directory, then open it from the workbench.

## Other systems created by earlier versions

Earlier versions supported creating macOS, Windows 11 or Ubuntu environments. Now that Cage has settled on "a lightweight local isolated environment + an open plugin marketplace (MCP + extension)", the current version no longer maintains complex multi-system guests and uses the Debian 13 environment everywhere. When you need host software and desktop capabilities, bridge them safely through [Plugins and the plugin marketplace](plugins.md):

- The Cage account, proxy, favorites, settings and added projects keep working. The files of shared projects have always been stored on the host and are not affected.
- The old system's virtual disk, installation media and configuration files stay in the original configuration directory and environment storage location. Cage does not read, change or delete them. The workbench home page says that this data is still on the disk.
- A new Debian environment is created at the first start. Files, tools and sign-ins stored only on the old system's disk do not enter the new environment, and you need to sign in to Claude again in the new one.

An old Ubuntu environment shares the same environment storage location with the Debian environment, and Cage does not move it automatically, so at startup it says the Ubuntu guest is no longer supported. After you click "Keep the old Ubuntu environment and create Debian" in the notice on the workbench home page and confirm, Cage first stops the old environment and moves its virtual disk, installation image and system choice record, in their original directory structure, to the folder `state/guests-removed/ubuntu-<version>-<time>` under the Cage configuration directory (when the environment storage is on another disk, this folder is on that disk too; files are only moved, not copied or deleted, and a `manifest.json` lists the moved files), then downloads and creates the Debian environment. Creation settings such as the account name and host name inside the environment keep the original values. If moving any file fails, the files already moved are put back and the old environment stays as it was.

Once you are sure the old system has no files you need to keep, you can delete this data yourself (including the folders in `state/guests-removed`) to free space. Back it up before deleting.

## How cloud and phone work together

Cloud mode runs on your own Linux server, uses containers and does not need KVM from the server. After you enter the remote through SSH in the sidebar, projects, programs and the network exit all belong to the chosen server, and the local virtual machine can stay off. See [Cloud deployment and SSH](cloud.md).

The phone connects to Cage on the computer to continue Claude Code sessions, handle tool approvals and operate remote windows, and tasks still run on the computer. The phone does not run the Cage environment. For how to connect, see [Phone connection and remote sessions](mobile.md).
