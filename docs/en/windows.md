# Windows installation, updates and releases

The Windows version of Cage is for x64 computers with Windows 10 22H2 (build 19045) or Windows 11, and the Home edition works too. After installation, open Cage from the Start menu, import your own proxy, then enter the workbench. The environment is a Debian 13 virtual machine. See [Debian environment](guide/guest-systems.md).

## Before you install

| Item | Requirement |
|---|---|
| System | x64 Windows 10 22H2 or Windows 11. Windows ARM64 and 32-bit systems are not included |
| Virtualization | Processor virtualization enabled in BIOS/UEFI, and "Windows Hypervisor Platform" enabled in Windows |
| Storage | A local disk with enough space for the installer, Linux image, virtual disk and update backups. The initial virtual disk limit is 24 GiB |
| Proxy | Your own Clash/Mihomo YAML source or HTTP/SOCKS5 node. Cage does not provide a proxy service |

In "Turn Windows features on or off", turn on "Windows Hypervisor Platform", then restart as the system requires. You can also run this in an administrator terminal:

```powershell
DISM /Online /Enable-Feature /FeatureName:HypervisorPlatform /All
```

This system feature needs administrator approval once. Cage runs day to day and installs as a regular user. If a company computer forbids virtualization, the device administrator has to enable it. The environment uses a separate QEMU virtual machine and does not depend on Hyper-V management tools, WSL or Docker.

## Install and get started

1. On the [project homepage](https://claude-cage.com/#download), click "Download the app" and choose Windows, and check the `SHA256SUMS` of the matching release entry. The signed installer is named `Cage-<version>-windows-amd64-setup.exe`; development previews explicitly marked unsigned are named `Cage-<version>-windows-amd64-setup-unsigned.exe`. Unsigned packages may trigger an unknown publisher warning and must be installed and updated by hand.
2. Run the installer and choose an install location. On the first install, `D:\Cage` on a local D drive is selected by default. If there is no local D drive, the current user's `%LOCALAPPDATA%\Programs\Cage` is used. An existing install keeps its original folder, but you can choose another location manually. The installer includes the .NET desktop runtime, the WebView2 installer, QEMU, the OpenSSH client and the proxy core. You don't need to install Go, Node.js or Clash separately.
3. On the "Shortcuts" page, choose "Add a desktop shortcut" and "Add to the Start menu". Both are checked by default on the first install. An overwrite install keeps your last choice, and an older install restores its choice from its existing shortcuts. Uninstalling removes the shortcuts Cage created.
4. Launch Cage from the shortcut you selected. If drive C is short on space, choose a dedicated empty folder on another disk under "Storage directory" on the setup screen, then import the proxy and start the environment. An existing environment can also be migrated from Settings. See [Choosing a disk and migrating](getting-started.md#choose-the-environment-storage-location).

After the full v0.2.2 version installs successfully, it adds the `resources` directory that holds the terminal command to the current user's PATH. In a newly opened PowerShell or Command Prompt, run `cage --help` to check the command and `cage login` to sign in to your Claude account, then go to a project folder and type `cage claude` to start working with the default account. Uninstalling removes only the PATH entry the installer added. [Terminal commands and project sharing](guide/workbench.md#use-claude-code-in-the-host-terminal)

The installer does not set the system proxy, install an SSH service or change the system-level PATH. WebView2 is the system browser runtime from Microsoft, and its installation and maintenance are handled by Microsoft's installer.

The installer extracts files one by one into a staging folder on the drive of the install location, then replaces the app after success. This avoids creating a full extracted copy in the system temp folder. The Windows temp folder may still hold a few installer helper files. If WebView2 is missing, the Microsoft installer manages where its shared runtime components go.

"Open project" accepts Windows folders. For example, `C:\Users\Name\Projects\demo` is `/c/Users/Name/Projects/demo` inside the environment. Project files stay in the original host folder, and editing and deleting affect the original files directly. The `.git` inside a project is readable and writable, so you can stage, commit and switch branches in Cage. Project sharing is limited to the directories you open explicitly, and downloads use a separate staging directory.

Windows shortcuts are based on `Ctrl`: `Ctrl+O` opens a project, `Ctrl+T` opens a new web page, `Ctrl+L` focuses the address bar, `Ctrl+W` closes the tab and `Ctrl+Shift+Enter` creates a new terminal. The terminal uses `Ctrl+Shift+C/V` to copy and paste, and `Ctrl+C` interrupts the command.

When a web input field briefly loses focus, the workbench tries to restore keyboard input to the same tab and pane. Clicks, key presses, switching tabs, opening settings or switching windows during the restore cancel this automatic restore and keep the focus the user chose. If the page still does not receive keys, click the input field again; input method composition text that was not confirmed yet is canceled when focus is lost.

The window keeps only the system title bar, and the workbench fills the area below it. Use the workbench entries and shortcuts for file, project and settings actions. You can check for app updates and view version info from the right-click menu on the tray icon. When the window first opens, it is centered in the usable area of the current screen and adapts to Windows display scaling. Manually adjusted window size and maximized state are saved. When you switch screens or lower the resolution, the window stays on the current screen. Background startup and version checks don't show a command-line window.

When you open Cage from the Start menu, the background service of both the full version and the lightweight client starts silently. Closing the workbench window keeps the environment and background tasks, and you can reopen it from the tray icon. With the full version you can also type `cage up` in a terminal to bring the window back, or use `cage start` to start the local virtual machine ahead of time. To end the tasks in the local environment and stop the virtual machine, the proxy and the background control service, run `cage stop`. To quit the desktop program, choose "Quit Cage" in the tray menu. If the local environment is still running, you can choose to keep the tasks or stop the environment.

Browser uploads use the local file selection window to pick files. After a download finishes, you can use the Windows "Save as" window to choose a location. The "Downloads" entry in the sidebar offers opening files, showing them in File Explorer and saving them again. If you cancel the save window, the file stays in the default Downloads folder. For actions and limits, see [Browser uploads and downloads](getting-started.md#browser-uploads-and-downloads).

## Updates and uninstalling

With the full v0.2.2 version you can run `cage update --check` in PowerShell to check for a new version, or `cage update` to download, verify and confirm the installation. When the workbench is already open, the updater of that same window is used. If you are told the local environment is in use, save your work and run `cage stop`, then try again. Once the new workbench is ready, check it with `cage version`. [Upgrading from the command line](guide/maintenance.md#upgrade-cage-from-the-terminal)

The in-app update picks the Windows x64 installer from the fixed public GitHub Releases source and follows the prerelease and stable channel rules. Checks and downloads prefer the host network and follow the system proxy and the host's proxy environment variables. After a connection failure or a response timeout, the proxy selected in Cage is tried. After the installer is downloaded, its SHA-256, version, product name and Authenticode signature trusted by Windows are verified. Automatic installation is allowed only when the new installer has the same publisher public key as the current app, or the country and organization in the certificate subject are both the same. The second condition lets the publisher change keys when renewing a certificate. An unsigned source build installed through the Cage installer (its installation directory contains the official `Cage.install-id`) also verifies the officially signed installer against the built-in official publisher identity and, after you confirm, switches in place to the officially signed release (set `CAGE_DISABLE_OFFICIAL_UPGRADE=1` to turn this off). An unsigned program run directly from a development build directory stays on manual updates.

When the workbench finds a new version, it shows an update button. Click it to download, and you can keep using Cage in the meantime. After the installer passes verification, save your files first, then confirm "Save, stop the environment, then install" in the workbench. The updater backs up the app and checks that the local environment has stopped. Files are replaced only after the old program has exited. The update counts as finished once the new workbench has started and confirmed that it is ready. If installation or startup fails, it tries to restore the old program and keeps the failure reason and the needed backups. When disk space runs out or files are in use by other software, follow the error message.

Before a manual update, also save your files, stop the environment and quit Cage, then run the new installer. The installer refuses to overwrite while the old backend is still running. Environment tools are updated separately under "Settings → Environment and recovery", and replacing the app keeps the existing environment and data.

Before uninstalling, stop the environment and quit, then uninstall Cage under "Settings → Apps" in Windows. Uninstalling keeps user data: the default root for configuration, proxy and environment data is `%USERPROFILE%\.claude-cage`, and an environment storage location chosen elsewhere is kept too. Download staging is usually in `%USERPROFILE%\.claude-cage-downloads\Downloads`. Files in the earlier `%USERPROFILE%\.claude-cage-workspace` are also kept, and projects you opened yourself are still in their original directories. WebView2 may be shared with other programs and is not uninstalled with Cage. If you want to delete the data separately, back it up first. Deleting the virtual disk loses the files and sign-ins stored only in the environment.

## Common startup problems

Even with Windows Hypervisor Platform turned on, QEMU can still exit because nested virtualization initialization fails, with error code `80370302`. The current development build uses `kernel-irqchip=off` in the default WHPX parameters on Windows x64. QEMU then implements the interrupt controller itself, and WHPX CPU acceleration is kept. The normal desktop entry uses this parameter directly, so no external PowerShell compatibility script is needed. A QEMU machine parameter you set explicitly still takes priority. This setting changes the interrupt controller implementation, and performance depends on the hardware and virtualization support. If startup fails, "Operation details" shows a redacted QEMU stderr summary. A full redacted diagnostics bundle can be exported from Settings.

After an upgrade or a forced quit, the current development build automatically checks old connection records and control locks. If an old lock is idle, it fixes the lock's owner and private permissions, then the new backend rebuilds the connection record. A lock held by a real running backend keeps blocking takeover. If permissions can't be migrated, the specific reason is shown. Keep your personal config folder. Don't fix connection problems by deleting the account or the virtual disk. Click the × in the top right to hide the window and keep the tray icon. To quit the app, use "Quit Cage". For a running environment, you can choose to keep it running or stop it before quitting.

Cage supports installation directories with Chinese characters. At startup it reads the UEFI firmware bundled with QEMU first, without saving another copy in the user directory. With the default virtual CPU configuration, Cage asks the Windows Hypervisor Platform which instructions are available. Claude Code needs the virtual CPU to provide SSE4.2. An environment with a virtual CPU model you set yourself keeps that setting.

- If the message says virtualization is unavailable, check the virtualization switch in BIOS/UEFI and Windows Hypervisor Platform, then restart and try again. Remote or nested VMs also need the outer host to allow nested virtualization.
- If the message says WebView2 is missing, run the full installer again. Don't download a DLL with the same name from a third-party site.
- A message says Windows Application Control or signature verification blocked QEMU: check Windows Security and the CodeIntegrity/Operational events. Use the full release package with a trusted signature, and keep the original environment storage location and virtual disk.
- The workbench opens, but the environment can't reach the internet: check whether a node is selected in Cage and the network check results. A working browser on Windows does not mean the Cage node is set up.
- If the message says permissions or the path are unavailable, use a local folder the current user can access. Don't use the Cage install folder, private config or a disk root as a shared project. The updater refuses install paths that contain symbolic links or directory junctions.
- A Go or runtime process hangs without an error at 0% CPU: check whether this computer has a corporate or university sync-drive client (such as one based on AnyShare) or other software that injects a monitoring DLL into new processes. In PowerShell, `(Get-Process cage).Modules` (look at `compile` during a build) shows whether a non-system DLL was injected. Add `cage.exe`, `Cage.exe`, `mihomo.exe`, `qemu-system-x86_64.exe`, `qemu-img.exe` and `ssh.exe` to its exclusion list, or pause the monitoring service, then try again.

When Windows also has the native Claude Desktop (MSIX) or the CLI installed, first make sure which process a connection comes from. You can check the program path and startup items in Task Manager. Cage's network status only describes the Cage environment. If Windows Firewall is set to block outbound connections by default, you still need to look at the effective rules matched by program path or app package under the current network profile: an explicit allow rule lets matching connections through, and a matching explicit block rule takes priority. [Windows Firewall rule priority](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules) · [Filtering rules by program and app package](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallapplicationfilter)

When you report a problem, include the Cage version, Windows version and build number, CPU architecture, the steps that failed, and the exact error text. Don't attach proxy passwords, subscription links, session addresses or unredacted config files.

## Building from source on Windows

Install the following tools on Windows x64. The build scripts need PowerShell 7, so open the terminal with `pwsh`. After installing command-line tools, reopen the terminal or update `PATH` in the current session.

| Tool | Version and purpose |
| --- | --- |
| [PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/install-powershell-on-windows) | Check with `pwsh --version`. The `powershell.exe` that comes with the system is 5.1. |
| [Git](https://git-scm.com/install/windows), [Node.js](https://nodejs.org/en/download) | Git fetches the source. CI builds the workbench with Node.js 24 and the npm that comes with it. The latest 24.x patch release is recommended. If an older Node exits with `0xC0000409`, switch to a newer Node 24. Node 24.22.1 passed a recheck in the same Windows checkout directory. [#301](https://github.com/Lee-xeo/Claude-Cage/issues/301) |
| [Go](https://go.dev/dl/) | Check [go.mod](../../go.mod) in the root and [tools/tailnet/go.mod](../../tools/tailnet/go.mod). The current minimum versions are 1.26.10 and 1.27.3. Installing Go 1.27.3 satisfies both. With `GOTOOLCHAIN=auto` the needed toolchain can be downloaded online. |
| [.NET SDK](https://dotnet.microsoft.com/download/dotnet/10.0) | Run `dotnet --version` in the repository root. It should print 10.0.404, pinned in [global.json](../../global.json). The build also checks the .NET runtime 10.0.15 in [dependencies.json](../../packaging/windows/dependencies.json). |
| [uv](https://docs.astral.sh/uv/getting-started/installation/), [7-Zip](https://www.7-zip.org/) | The workbench build needs `uv` to run the noVNC patch script. The Windows build needs the full 7-Zip (`7z` or `7zz`) to unpack dependencies, including PE/NSIS format support. The build checks this with `7z i` at the start, and a reduced version is rejected even under the same name. Check with `uv --version` and `Get-Command 7z, 7zz -ErrorAction SilentlyContinue`. |
| [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) | This runtime has to be installed on the computer. After the build finishes, the workbench is started for a self-test. |
| [MSYS2](https://www.msys2.org/), NSIS | The UCRT64 environment of MSYS2 compiles QEMU. Building the installer also needs NSIS. |

First open PowerShell in a writable local NTFS directory and fetch the source with Git. The Lima configuration and templates in the repository contain relative symbolic links. Make sure the current user is allowed to create symbolic links, for example with Windows Developer Mode turned on. [Git for Windows notes on symbolic links](https://gitforwindows.org/symbolic-links.html)

```powershell
git clone -c core.symlinks=true https://github.com/Lee-xeo/Claude-Cage.git
Set-Location Claude-Cage
Get-Content .\third_party\lima\pkg\cidata\cloud-config.yaml -TotalCount 1
```

The last command should print `#cloud-config`. If it prints `cidata.TEMPLATE.d/user-data`, Git checked the link out as a text file that only holds the target path. Unpacking GitHub's **Code → Download ZIP** with the `tar.exe` that comes with Windows can also fail because it cannot create links, and the source is incomplete even if the other files were unpacked. In either case, check the link permission and clone again into a new directory with the commands above.

Install MSYS2 to a short local path with only ASCII characters and no spaces, for example `C:\msys64`. Open **MSYS2 UCRT64** and run `pacman -Syu` to update. On networks in mainland China, if the default mirror `mirror.msys2.org` often returns 503 or times out, switch `/etc/pacman.d/mirrorlist.*` to a mirror site there (such as USTC or TUNA), and note that the MinGW repositories in `pacman.conf` share `mirrorlist.mingw` (with the `$repo` variable). If the terminal closes during the update, reopen UCRT64 and run it once more. If `pacman` shows no progress for a long time and the log keeps repeating `gpg: waiting for lock` or `starting migration from earlier GnuPG versions`, gpg-agent may be unable to create its local socket (seen so far on some Windows 11 preview builds). End the leftover `gpg`, `gpg-agent`, `dirmngr` and `pacman` processes in MSYS2, delete `.#lk*`, `*.lock` and `S.gpg-agent*` under `/etc/pacman.d/gnupg/`, then try again. If it is still stuck, first look into how Windows updates or security software affect AF_UNIX sockets. Turning off package signature verification is not recommended. After the update, install the dependencies below. The package list is the same as in CI. [Windows CI tool configuration](../../.github/actions/windows-toolchain/action.yml)

```bash
pacman -S --needed make patch diffutils git tar gzip findutils curl \
  mingw-w64-ucrt-x86_64-{gcc,glib2,pixman,libslirp,dtc,ninja,python,pkgconf}
```

Go back to PowerShell 7 as a regular user and build from the repository root. Set `CAGE_MSYS2_ROOT` to where it is actually installed.

```powershell
$env:CAGE_MSYS2_ROOT = 'C:\msys64'
.\scripts\build-windows.ps1
```

The first build downloads and verifies the QEMU source, then compiles `qemu-system-x86_64.exe` and `qemu-img.exe`. The pip, setuptools, wheel and packaging that the QEMU configure stage needs have their versions and SHA-256 pinned in [dependencies.json](../../packaging/windows/dependencies.json). They are downloaded, verified and placed in the `qemu-python-wheels` directory of the dependency cache, and configure does not access PyPI. These packages are used only for the build and are not distributed with the installer. The source prefers the archive on the project's release page and falls back to Git when the download fails. Both ways verify the SHA-256 of the source tar file. MSYS2's tar expands the relative links in the archive into regular files or directories, so a regular account can unpack it. QEMU is compiled in a separate directory with a short path. MSYS2's `tmp` is tried by default, and the Cage repository path may contain spaces and Chinese characters. If that directory is not writable, set `$env:CAGE_QEMU_BUILD_ROOT = 'D:\CageBuildTemp'` to a path that a regular user can write to, without spaces and with only ASCII characters. The directory also has to be short enough: during QEMU configure, pip creates very deep temporary paths under it, and a directory that is too long fails with `The filename or extension is too long`. The script warns about this in advance. A short drive letter mapped with `SUBST` does not help, because Python expands it to the original physical path. Use a short physical directory directly.

Before QEMU is downloaded, minimal C and C++ programs are compiled, linked and run separately. By default, `-B` for GCC and G++ points to `ucrt64/bin` in MSYS2, so the assembler and linker load the toolchain DLLs from the same directory. This avoids a conflict between an old `zlib1.dll` in `System32` and GCC's default subtools. If `CC` or `CXX` is set, the build uses that explicit configuration.

When the pre-check fails, the terminal shows the failed stage, the exit code if available and the path of the local `compiler-preflight.log`. The detailed compiler output is saved in that log. If the system directory has a `zlib1.dll` and the log shows DLL loading or assembler errors, clear your custom `CC` and `CXX` first so the build uses the default tool directory, then try again. If the failure happens in the QEMU configure stage that follows, the script shows the directory with `config.log` and `meson-logs/meson-log.txt`. [#403](https://github.com/Lee-xeo/Claude-Cage/issues/403)

Dependencies are cached in `_output/windows-deps` by default. Pass the same `-DependencyCache` to the build and packaging commands to reuse the cache. QEMU is cached in separate directories by source, build script and `CC`/`CXX`. The complete runtime is written to the cache only after it passes loading and hash checks, so you can simply retry after a failure. The Linux Mihomo archive for the cloud deployment package is cached in `_output/linux-deps` and written only after the download finishes and passes the SHA-256 check. You can also run `.\scripts\fetch-windows-dependencies.ps1` to fetch them in advance. If the company network requires a proxy, set `HTTPS_PROXY`, `HTTP_PROXY` and an approved `GOPROXY` as needed in the current build session, then retry the NuGet, Go or build dependency downloads. Keep the existing certificate and hash checks.

When NuGet reports `Central Directory corrupt` or `Received an unexpected EOF or 0 bytes from the transport stream`, check whether the proxy cut off the download of a runtime package. The finished QEMU, frontend and NuGet global package caches can be kept. Download the complete `.nupkg` of the same version from the official source, check that it matches the `packageHash` recorded in the official NuGet catalog, put it in a local directory, then retry the restore with `--locked-mode` kept. When the command line names both the official source and the local directory, put the HTTPS source first, for example `dotnet restore .\desktop\windows\Cage.Windows.csproj --locked-mode -r win-x64 -p:Configuration=Release --source https://api.nuget.org/v3/index.json --source C:\CageNuGetFeed`. With the local directory first, some SDKs treat the address after it as a file path and report `NU1301`. You can also set up the local package source through `NuGet.Config`.

The app is written to `_output/windows-amd64/app`. The default local self-test directory is `_output/workbench-smoke` inside the repository. If the source is checked out under AppData or resolves through a reparse point to another private directory, the build tells you before it starts to point `RUNNER_TEMP` at a regular local directory outside AppData, for example `D:\CageBuildTemp`. When the source is on a partition that does not store file owners and permissions, such as exFAT or FAT32 (common on external SSDs and USB drives), Cage cannot confirm that private files belong to the current user, and the self-test window does not start. The build also warns about this before it starts, so point `RUNNER_TEMP` at a directory outside AppData on an NTFS partition, for example `C:\CageBuildTemp`. If the self-test fails, the build output shows the recognized shared directory error, the candidate app directory and the diagnostics path. See `smoke.json` and `profile/logs/events.jsonl`. `prepareStatus=prepared` is the backend's stop confirmation at the end of the self-test.

The workbench self-test opens a WebView2 window and needs the interactive desktop of a signed-in user. A process run through Win32-OpenSSH or as a service is in session 0, and the self-test reports `Invalid window handle (0x80070578)`. `build-windows.ps1` and `package-windows.ps1` detect this at the start and stop early. For a remote build, run in a desktop session, or run the build and packaging scripts with a one-time scheduled task that uses an interactive logon (that user has to be signed in to the desktop):

```powershell
$action = New-ScheduledTaskAction -Execute 'pwsh.exe' -Argument '-NoProfile -WindowStyle Hidden -File C:\path\package.ps1'
$principal = New-ScheduledTaskPrincipal -UserId $env:USERNAME -LogonType Interactive -RunLevel Highest
Register-ScheduledTask -TaskName CageBuildOnce -Action $action -Principal $principal -Force
Start-ScheduledTask CageBuildOnce   # when it finishes: Unregister-ScheduledTask CageBuildOnce
```

Troubleshooting common host environment problems in source builds:

- **The Go compiler process (`compile.exe`) sits at 0% CPU and hangs without an error**: usually a third-party corporate or university sync drive (such as the AnyShare file monitoring service) or security software injected a hook DLL into child processes. In PowerShell, run `(Get-Process compile).Modules` to see the loaded non-system DLLs, and add `go.exe`, `compile.exe`, `link.exe`, `vet.exe`, `asm.exe` and `cgo.exe` (and `cage.exe`, `Cage.exe`, `mihomo.exe`, `qemu-system-x86_64.exe`, `qemu-img.exe` and `ssh.exe`, used at run time) to its exclusion list, or pause that service during the build.
- **A checkout directory with low integrity (Low Mandatory Level / Low IL) makes `verify-vm-assets` report `mkdir %TEMP%\cage-vm-assets-*: Access is denied`**: directories created by some automated agent sandboxes carry the `Low Mandatory Level` label. Executables started from such a directory inherit the low integrity level and cannot write to the medium-integrity `%TEMP%`. `build-windows.ps1` runs a pre-check with `icacls` and `whoami /groups` before it starts and tells you. In this case, copy the repository to a regular local directory without the low integrity label (such as `C:\src\Claude-Cage`) and build there. If the only problem is that the default `%TEMP%` is not writable for build child processes, you can also set `$env:CAGE_TEMP` (or `TEMP`/`TMP`) to a writable temporary directory before building.

To produce the unsigned installer, install the verified NSIS with the repository script, then package the app you just built. The script first downloads from the default SourceForge address. If that fails or what it gets is not a ZIP, it moves through several named mirrors in turn. Each address gets only a few retries with a short timeout, and an error is reported only when every address fails. Whichever address it comes from, the ZIP has to pass the pinned SHA-256 check before it is unpacked and used.

```powershell
$tools = Join-Path (Get-Location).Path '_output/windows-tools'
.\scripts\install-nsis.ps1 -Destination $tools
$env:Path = "$(Join-Path $tools 'nsis-3.13');$env:Path"
.\scripts\package-windows.ps1 -SkipBuild
```

The installer and its SHA-256 checksum file are in `_output/releases/<version>/windows`.

An official release also checks the publisher signature, timestamp and file hash of the two bundled QEMU EXEs and their DLLs. The signed runtime path and the matching source archive have to come from the same build. Release acceptance should upgrade and start an existing Linux environment with the officially signed installer on a Windows 11 test machine with Smart App Control turned on. The regular build self-test only checks the workbench, QEMU loading and the firmware path.

## Silent install options

A silent install can take both `/DESKTOPSHORTCUT=0|1` and `/STARTMENUSHORTCUT=0|1`. If you set the installation directory, `/D=` has to be the last item and appear only once. The directory needs an absolute drive letter and backslashes, and a path with spaces needs no quotes. A silent update without shortcut parameters keeps the previous choice.
