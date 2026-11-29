# Getting started with Cage

This guide starts with installing the app and takes you through proxy setup, starting the environment and your first project. Cage runs a lightweight, persistent local Debian 13 isolated environment on your computer, the same one on macOS, Windows and Linux. The terminal, browser, editor, official Claude Desktop and the open plugin marketplace are all reached from one workbench. When you want Claude in the environment to use host capabilities safely and under control, or to customize workbench pages, see [Plugins and the plugin marketplace](guide/plugins.md) and the [plugin development spec](plugins.md).

Features are described for the current development build. For the entry points and verified scope in a public installer, see its release notes. Detailed day-to-day tasks are in the [user manual](guide/index.md). This page covers the path from installation to your first session of work, plus common reference details.

Opening Cage goes to your local home page by default. To use a server, click "SSH host" in the sidebar, use the plus button to save the address, SSH user and key, then click "Connect to this host". Verify the host fingerprint on first connection. If the server is ready, you go straight to the remote workbench. Stopped deployed services start automatically. The first install shows "Deploy and connect". When you click it, Cage uploads the deployment package over SSH and prepares the container. Your local VM can stay off the whole time. If the local environment is running, you can choose to keep or stop it before switching. [Supported servers and deployment requirements](../../deploy/cloud/README.md)

## Before you use the local environment

| What you need | Details |
|---|---|
| Supported platforms and virtualization | Apple Silicon and Intel Macs need macOS 14+, and Intel Macs also need VT-x hardware virtualization. Windows 10 22H2 / 11 x64 needs the Windows Hypervisor Platform. Debian 12 / Ubuntu 22.04 / 24.04 x86_64 hosts need KVM. Windows ARM64 and Linux ARM64 are not supported yet. |
| A usable proxy | A Clash/Mihomo configuration, share links of specific v2rayN nodes, or a remote HTTP/SOCKS5 node. Cage ships with a proxy core and does not provide a proxy service. |
| Your own Claude access | To use Claude Code, authorize your own account inside Cage. Sign-ins on the host are not imported automatically. |

The first time the environment is created, the Debian 13 base image and development tools are downloaded, so keep the network available and leave disk space. Download and installation time depends on network speed. Later starts reuse the existing environment. For the environment's requirements and contents, see [Debian environment](guide/guest-systems.md).

## 1. Install the app

On the [project homepage](https://claude-cage.com/#download), click "Download the app" and choose macOS, Windows or Linux. You can also go straight to [GitHub Releases](https://github.com/Lee-xeo/Claude-Cage/releases) without repository access. Downloadable versions may differ by platform; platforms without a public installer have install and build instructions.

| Platform | How to install |
|---|---|
| macOS | Download the `.dmg` for your chip: `macos-arm64` for Apple Silicon, `macos-amd64` for Intel. Open it, drag Cage into Applications, then launch it from Applications. |
| Windows | Download the x64 `.exe` installer, run it, then open Cage from the Start menu. Trusted signed packages let you verify the publisher. Older builds, or preview builds marked "Preview · unsigned", are only for manual install testing and cannot install updates automatically. See the [Windows guide](windows.md). |
| Linux | Download the x86_64 `.deb` and install it with `sudo apt install ./Cage-<version>-linux-amd64.deb`. If host dependencies such as QEMU, GTK, WebKitGTK or OpenSSH are missing, APT installs them from your system's configured sources. Then open Cage from the application menu. See the [Linux guide](linux.md). |

You don't need to install developer tools or Clash first. For signing, notarization and platform verification, see the release notes for that installer. If your system refuses to open the app, first check the version and source under [Installation problems](troubleshooting.md#download-or-installation-problems). The proxy, environment and project steps below apply to all platforms.

When you open Cage for the first time, register a username and a password of at least 8 characters, then choose the storage location and the network proxy. The full desktop version on all three platforms ticks "Remember me" by default, and you can untick it. An existing account with a password can also tick it at sign-in, or turn it on under "Settings → Account → Remember me". Your choice is kept after you turn it off.

The account is stored on the current host. Save the recovery key after registering. An existing account can set one up under "Settings → Account" after verifying the password. If you forget the password, reset it with the key on the sign-in page. See [Account recovery](guide/settings.md#save-the-recovery-key). "Settings → Account" in the avatar menu at the lower left changes the avatar and password. The Cage account does not replace a Claude account, and it does not encrypt project files or the whole virtual disk.

### Choose the environment storage location

The Windows installer lets you choose the program folder. To keep both image downloads and the virtual disk on drive D, change the pre-filled "Storage directory" under "System and storage" on the separate setup screen after your first sign-in, or choose an empty folder such as `D:\CageData`. Save it when you click "Next: configure proxy". macOS and Linux use the same steps. You only reach the workbench after installation, required authorization and network checks finish. If you close the app midway, reopening it lets you continue. With the default Debian settings, the virtual disk is at `.claude-cage/state/lima` in your home folder, and image download cache is in the `lima` folder under the system user cache directory (on Windows, `%LOCALAPPDATA%\lima`).

Choose a local disk that supports private file permissions and sparse files. On Windows, use NTFS. On Linux, use ext4, XFS or Btrfs. On a Mac, use an APFS volume with ownership enabled. If you use an external disk on a Mac, open its "Get Info" window in Finder and uncheck "Ignore ownership on this volume".

For an existing environment, you can change the disk in "Settings → Environment and recovery → Local environment storage". First save your work in the terminal and editor, then choose an empty folder and confirm the move. Cage stops the environment, copies and verifies the data, then switches the directory. Start the environment manually and check your old files and sign-in state. After that, you can clear the old backup shown in the panel to free up space. The target disk needs enough free space. If you use an external disk, reconnect the original disk before every start. Account settings stay in the original user folder, and shared projects still open from their own project folders. The old system user cache may still be used by other Lima instances, so the move leaves it where it is.

### What is downloaded on first start

The first start downloads what is listed in the table below. The virtual disk starts with a limit of 24 GiB and grows with what is actually written.

| Item | Source and purpose |
|---|---|
| Debian 13 base image | One image per processor architecture, about 320–325 MiB. Tries the Nanjing University and USTC mirrors first, then the official Debian source. Verified with the SHA-512 checksum pinned by Cage. |
| Linux packages | Debian provides Chromium, Python, Git, build tools, remote desktop, fonts and system dependencies. Before installing dependencies, Cage checks the APT version in Debian 13. If it is older than 3.0.4, it upgrades from the official security source and keeps Debian signature and digest checks. By default, packages use the Nanjing University and USTC mirrors first, but only if a connectivity test passes, then fall back to the official source. Unreachable mirrors are skipped for this run. Custom software sources keep their original settings. |
| Node.js, editor and tool manager | Node.js 24 is installed through NodeSource. mise first downloads the upstream executable for your architecture from npmmirror. code-server first downloads a pinned Debian package from USTC. Both are verified with the SHA-256 checksums pinned by Cage. If public mirrors are unavailable, they fall back to their GitHub Releases. The editor also pre-fetches JSON validation rules from sources such as SchemaStore for offline use. A missing rule only affects validation of the matching files. |
| Claude Code | The official npm registry provides version and integrity information. Larger Linux executables are downloaded from npmmirror first and verified with the official npm digest. |

The first install and tool upgrades choose download sources automatically, so you don't need to fill the cache by hand. The USTC code-server mirror keeps only recent versions. If the version Cage pins is missing there, Cage downloads that version directly from GitHub. Downloads still go through the Cage proxy you selected. The initial virtual disk is capped at 24 GiB. Download traffic and actual disk use depend on the architecture, package versions and existing cache. Later starts reuse the installed environment. If you need Claude Desktop, install it separately from the workbench. Only then does Cage contact Anthropic's software source.

Before the first installation, Cage measures the download speed of the NJU and USTC mirrors and the official Debian source in turn through the selected proxy (at most 5 seconds or 4 MiB each, never switching to a direct connection) and lists the results on the setup screen for you to choose: official source first (the default), or mirrors in China first, with the faster measured mirror in first place, the other mirror second and the official source last. The mirror option is recommended when the fastest mirror in China is at least 1.5 times as fast as the official source. The choice is saved in Settings and used for later installs, updates and maintenance, and retrying the installation does not measure again.

You can also write `official` to `/etc/claude-cage/debian-mirror` in the environment to use only the official source, or `nju` or `ustc` to prefer that mirror. Writing `auto` or removing the file restores official source first. It takes effect at the next installation or maintenance. The preference stays with the virtual disk and is inherited by working environments cloned from the base environment. Mirror probing waits at most 8 seconds per address. Installation downloads wait 15 seconds without a response and retry at most once. A failed APT upgrade stops the installation of later dependencies. After you fix the network you can retry, without deleting personal data or the virtual disk.

### Trusted local sign-in

When you register an account, check "Remember me" and the same system user can open Cage automatically later. For an existing password account, you can turn it on after verifying the password on the sign-in page, or turn it on or off in "Settings → Account → Remember me". All three platforms use the same local trust mechanism. Manual locking still requires verification, and signing out of the account revokes this trust. Remote connections cannot use local trusted sign-in. Claude services still need your own authorization.

Trusted mode relies on the operating system's user sign-in. Lock the system when you leave the computer. An existing workspace without an account can still be used, and its internal keys and existing data are kept. When you back up a workspace without an account, also back up the private trust credentials in `Cage/trusted-local` under the system user's configuration directory (`%LOCALAPPDATA%` on Windows), and store them with private permissions.

## 2. Import and choose a proxy

In the workbench, click "Set up network and proxy". You can also open it later from "Settings → Network and proxy" at the bottom left. If there are no nodes, click "Add source" and choose an import method:

- **Subscription link**: Enter a source name and an HTTPS subscription URL. If you don't have any usable nodes yet, check "Download this subscription over the host network". If you leave it unchecked, the subscription downloads through the proxy you configured. If that fails, the path doesn't switch automatically.
- **Node configuration**: choose a Clash/Mihomo configuration file, or paste node share links copied from v2rayN or Shadowrocket, one per line.
- **Manual node**: Enter your HTTP or SOCKS5 node settings. Fill in the username and password in their fields.

Click "Import and verify", then go to "Nodes", choose the final exit and click "Apply proxy". The top bar shows the current exit and its exact status. When the core is running but the environment isn't started, it shows "Waiting to start environment". After checks pass, it shows "Connected". If the core is stopped or no node is applied, internet access is not allowed.

If a residential proxy cannot be reached directly from mainland China, switch to "Chained proxy" on the "Nodes" page, choose a relay node that can be reached from China, and then set the residential proxy as the "Final exit". Nodes can come from different subscriptions. They connect in the order shown on the page, from top to bottom. The preview should show "Cage → relay node → residential proxy → target site". The chain takes effect after you click "Apply proxy", and websites see the IP of the final exit. For more relays, click "Add relay".

Proxy combinations are saved separately, so subscription updates don't overwrite them. If an update removes a node that is in use, the original config is kept and an error is shown. Choices you haven't applied yet are drafts. If you leave the page, you are asked whether to discard them. "Save settings" is for DNS, IP change rules and other settings. For the proxy, use "Apply proxy" in the configuration area.

Cage connects directly to the imported proxy nodes. If you used to forward through v2rayN or Clash, import the relay and the exit from the original client, then choose them in order in Cage and apply. A local listening address (for example `127.0.0.1:10808`) cannot be used as a node. For supported share formats and a migration example, see [Move the proxy chain of your original client to Cage](guide/network.md#migrate-a-proxy-chain-from-the-original-client-to-cage).

Cage uses its own ports and config. It does not set the system proxy, does not turn on the host TUN, and does not change the node choice in your local Clash. Downloading a subscription through the host and resolving node domains at startup are proxy preparation traffic. Business DNS inside the Cage environment still goes through the selected node.

HTTP/SOCKS5 services can be added through "Subscription → Add source → Manual node", including the server, port and authentication. All nodes are handled by Cage's built-in core. Encrypted DNS on the network page is forwarded through the current node. If no valid node is applied, Cage does not connect to the internet.

## 3. Start and wait for checks to finish

Go back to the workbench. On first setup, confirm the storage location, then click "Start Cage environment". You do not need to choose a project first. After the installation finishes, later starts keep using the same environment.

Installation, startup and project sharing do not check the host's bare repository protection setting and do not rewrite the host's global Git configuration. Existing Git settings stay as they are; to change them, see [host Git settings](troubleshooting.md#host-git-settings-and-bare-repositories).

On the first start, the workbench shows the component currently being downloaded or installed. While the Debian image downloads you can see the amount of data received, and a percentage when the server provides the total file size. While mise, Claude Code and the web editor download, you can see the amount received for the current file. During package installation it shows the component name, and "Operation details" shows the install log. If a download is interrupted, click "Continue installation" and Cage tries to resume from the saved position. After the environment starts, it connects the browser and runs the network checks.

After the environment starts, business internet access is turned off first. Then it runs 11 critical checks covering exit, DNS, system and browser settings, file sharing, the host management interface, proxy fail-closed behavior, UDP, IPv6 and exit rules. The first base image build has no project mounts and has to download tools through the proxy you chose.

When the environment is ready, critical checks pass, and network authorization is valid, the interface shows a green shield with a check mark. If a check fails or evidence is missing, internet access stays off. The terminal, shared files and local web pages inside the environment still work. Click the network status at the bottom to see which checks failed. After you fix the issue, check again. You can cancel a check that is running, or stop the environment.

On first use on macOS, Windows and Linux, "Follow the time zone of the exit IP" is on by default. It syncs the Cage environment's time zone when you start it or apply settings. To choose one manually, go to "Settings → Time zone and language". Saved manual choices are kept. Language can be set to follow automatically or chosen manually, separately. Network and system settings need the environment restarted after you apply them. The interface warns you to save files, since terminals will be interrupted. Running tasks are not silently restarted just because a background check found a location change.

## 4. Open a project and start working

To use the full v0.2.2 version from the host terminal, run `cage login` first and sign in to your Claude account in the Cage browser. Then go to a project folder and type `cage claude` to use the default account. The folder appears in the workbench's project list automatically, and Claude Code starts working in the current directory. Use `cage start` to start the local virtual machine ahead of time, and `cage up` to open or bring back the desktop workbench. [Installing the terminal command and usage examples](guide/workbench.md#use-claude-code-in-the-host-terminal)

Click the plus button next to the "Projects" heading on the left to choose an existing project, or click "Add a local project…" to choose a project folder on your host. New terminals and file editors start in this folder. If there is no project, add a folder first. The terminal uses the Linux tools in the environment.

Click the terminal icon on the right of a project and choose "New Claude terminal". Cage automatically runs `claude` in that project. You can also choose a regular terminal and type commands yourself. "Settings → General → Claude terminal startup command" lets you add options, such as `claude --continue`. Saving only affects new Claude terminals. After you quit Claude, you can still use the shell.

Open "Settings → Claude account". If you have already signed in to your subscription with Claude Code in a regular Cage terminal, the page shows the email detected by the default terminal once the environment is ready. Click "Add to scheduling" to reuse that sign-in. When you use `cage claude` or a named `cage sarah` on the host, Claude uses the account in the Cage environment. Claude Code, Claude Desktop and the browser installed separately on the host each manage their own sign-in.

To add another Claude subscription, click "Sign in to a new account" and complete the official authorization in a temporary browser window. Cage gives this sign-in its own folder. After success, it's registered by email and included in scheduling. You can also edit the note afterwards. Canceling sign-in does not add a schedulable account. Later, click the terminal icon on the right of a project to create a new Claude terminal. Its tab shows the account it was assigned.

If a regular terminal was first signed in as A and later signed in as B, Cage stops assigning the default folder to A. B needs its own click on "Add to scheduling". To keep A and B both online over time, keep one default sign-in, then use "Sign in to a new account" to create a separate sign-in for the other account.

Turning off "Include in automatic assignment" for an account only affects terminals created later. Sessions already using that account can continue. When you open the account panel, Cage asks the official Claude Code in the environment for the five-hour and seven-day usage limits. Click "Check status" on the card to recheck that account right away, without sending a model message first. If a window returns no reading, the panel explains this and keeps that window's last percentage and read time. [Account scheduling and usage limits](guide/accounts.md)

New sessions can be assigned evenly or chosen in list order. An existing session can switch accounts to resume its history only when you explicitly allow it, the session is in the same handoff group, and the original task can be stopped safely. You can also allow automatic handoff in advance, after a usage limit is confirmed to be used up. For how skills, instructions and project memory are shared, see [Multiple accounts and usage limits](guide/accounts.md). The Agent number on a Claude Code tab shows the account it is currently bound to.

You can first ask Claude to read the project and explain a file, to confirm model requests work. Then ask it to make a small change to a test file. Use "Browse files" to view the content, and check the same file's changes on your host. Back up important projects before first use.

File changes apply directly to the shared folder. The `.git` folder in a project is readable and writable, so Claude can change code, and you can review, stage and commit it in Cage.

Click "Browser" on the left to return to the browser page you were using. Use the plus button at the top to open a new web page. `localhost` in the address bar points to the current Cage environment, so you can preview dev servers you started in a Cage terminal.

## Daily use

### Claude website and desktop app

The `claude.ai` entry below the browser opens the website directly in the Cage browser. The `Claude Desktop` entry gives you the official desktop app. The first time, click "Download and install". Cage installs it from Anthropic's official source, then opens the app. Chat and Code switch within the same app. Before installing, start the environment and make sure the proxy you chose works. You don't need to wait for business internet access to be allowed. Internet access inside the app still has to pass the network check. If installation fails, you can check progress and retry.

If the browser and Claude Desktop stutter while scrolling, turn on "Settings → General → Prefer smoothness" and save. The next time you start the environment, both draw at 1.5× pixel density, while text and controls keep their original size. Turn it off to switch back to the default 2× high-definition graphics.

The Desktop view adjusts automatically with the Cage window and sidebar. Text and controls can be zoomed directly in the app with `Ctrl`/`Cmd` + `+`, `-` and `0`, with no app restart. If a notice says the view size could not be synced, click "Retry resizing".

The app is downloaded and started only when you use it. It keeps running when you switch to the browser or terminal. Move the mouse over the Desktop item in the sidebar and click the close button to free its resources. Your sign-in data stays in Cage. After closing the app, you can click "Update / repair installation", or update it directly under versions and components in "Settings → Environment and recovery". Your first Claude account sign-in happens inside Cage and does not import a host account. Cage creates and unlocks the system keyring internally, so you do not need to set a separate keyring password. Changing your Cage password keeps the app's sign-in data. Cowork, which needs an extra virtual machine, is not supported yet.

When the app page or the Cage host window is not visible, Cage pauses its scheduled checks of app status. It reads the status again right away when you return. Tasks inside the app keep running, and your graphics setting stays as it was.

The Desktop app managed by Cage hides its window automatically after the last computer or phone viewer disconnects, to reduce background drawing. The window comes back when you open the view again. The app process and running tasks keep going.

### Lock and sign out of account

"Lock Cage" in the avatar menu at the lower left hides the workbench and asks for the password again, while running Claude sessions, terminals and environment tasks keep going. "Sign out" first reminds you to save your files, then stops the environment and locks the credentials. Quitting only the app leaves background tasks running. "Settings → Account → Remember me" turns on automatic sign-in on this computer, so the next time the current system user opens Cage it goes straight in. After a manual lock the password or Touch ID is still needed, and reopening does not skip the check. When the Mac has a fingerprint enrolled and the Cage installer has the keychain signing entitlement, Touch ID can be turned on under "Sign-in and unlock". If the installer does not support it, the settings page tells you to unlock with the password. Signing out revokes the quick sign-in authorization on this computer.

### Save website passwords

After you submit a sign-in form for a site such as your email in the Cage browser, the browser tools area asks whether to save the password. First make sure the sign-in worked, then click "Save password". If the password changes, you can choose "Update password". "Never for this site" only turns off save prompts for that site.

When you open the same site again, expand "Passwords" in the browser tools area, choose an account to fill into the sign-in form, then submit it yourself. Common forms on HTTPS top-level pages are supported for now. Embedded frames, CAPTCHAs and passkeys are not handled automatically. If an older environment says the password feature is unavailable, update the environment components under "Settings → Environment and recovery" first.

In "Settings → Password vault", you can search, add, edit and delete entries, or restore save prompts for a site. Viewing or copying a password requires you to enter your Cage account password again. The vault unlocks and locks along with Cage. If Remember me is on, it also unlocks along with Cage. Passwords are stored only on this computer. When you back up, keep both the account file and the password vault in the config folder. For the exact limits, see [Password vault settings](guide/settings.md).

### Projects, tabs and files

"Projects" on the left lists the folders you opened explicitly. Cage saves the list, so it is still there after you reopen the app. Each project has two icons on its right. Click the open icon (↗) to edit the files of that directory in code-server. Click the terminal icon (>_) to choose a terminal type and create a terminal in that directory. An existing terminal always stays in the directory it was created in. All projects share one persistent environment, including the system, tools, accounts and file system. Opened directories are reconnected when the environment starts.

The browser is separate from projects. Web pages and file editors use tabs at the top. Switching projects does not close or move web pages. Hover over a terminal row, or focus it with the keyboard, to pin, rename or delete the terminal from the right side. Browser tabs open their action menu with right-click or Shift+F10. Drag to change the order within the same list. The order is kept after a refresh. ⌘1–9 switches between pages in the current browser or terminals in the current folder.

Click the × in the top right of the browser workspace to leave the browser view and return to the home page, terminal or Claude Desktop you were on before. If that terminal has already ended, you return to the home page. Both horizontal and vertical tab layouts have this button, and a split view of two web pages shares one close button. Web tabs, sign-ins and background incognito sessions are kept. Click "Browser" in the sidebar again to continue. To end an incognito session, close all incognito tabs or stop the environment.

When there are many tabs, they shrink automatically, and the current page's tab keeps more room for its title. While you drag, other tabs move aside right away. Release to save the order, or press Esc to cancel. Pinned tabs are sorted within the pinned group. The down arrow on the right lets you search open pages.

Click the star on the right of the address bar, or press ⌘D, to bookmark the current web page. You can edit its name and choose or create a bookmark folder. Click the bookmarks button next to it, or press ⌘⇧O, to search, open and edit bookmarks. When editing, you can move a bookmark to another folder. Deleting a folder moves its pages to "Uncategorized". Bookmarks are saved in the current Cage config on this computer. They are shared by all projects and kept after a restart.

### Browser settings and extensions

Click "Settings" in the "…" menu at the top right of the browser to open a separate settings tab. Clicking it again returns you to the same tab. In "New tab", you can save a default address. In "Appearance", you can choose horizontal or vertical tabs. In "Privacy and site data", you can manage cookies and site permissions. The browser manages these browser-specific settings itself.

Go to "Extensions" to add a Manifest V3 ZIP extension. After you choose a file, check its name, version and permissions, then click "Install extension". The installed list lets you enable, disable, remove and open extension options. You can also open Chromium's native extension management or the extension store. Install and enable or disable state is saved with the current Cage environment, and it stays after a restart.

Click "Import from this computer", choose the user profile of Edge, Chrome, Brave or Chromium, check the list, then import the extensions you pick. If the original enabled state can be read, it is imported as is. If not, a note is shown and the extension stays disabled. Incompatible or already imported extensions are marked separately. Failed items show the reason, without affecting the results of the others. When done, click "Done and close" to return to the installed list.

After importing, the two are managed separately. Accounts, cookies, extension sign-in data and native companion programs from your local browser are not included in the package, so some extensions may need you to sign in again or set them up. Some extensions depend on browser-specific features or permissions, so compatibility is judged by how the extension actually runs in Cage. For details, see [Browser settings and extensions](guide/browser.md).

### Incognito browsing and cookies

Click "Browser menu" on the right of the address bar and choose "New incognito tab". You can also press ⌘⇧N on macOS, or Ctrl+Shift+N on Windows and Linux. Incognito tabs show "Incognito" in the title and address bar. Clicking the plus button on the tab bar, or pressing the new web page shortcut on an incognito page, creates another incognito tab. To go back to normal browsing, choose "New regular tab" from the menu.

Cookies, sign-in state and site storage for regular and incognito web pages are kept separate. Incognito tabs share a temporary session. The session is cleared after you close the last incognito tab. Restarting the environment does not restore incognito pages. Incognito pages do not prompt you to save passwords, and tab renames and order are not written to local persistent storage. Downloaded files and bookmarks you saved are kept. Closing or hiding the Cage window only keeps the background browser running. To end an incognito session, close all incognito tabs or stop the environment. Incognito browsing still uses Cage's network exit, so websites and proxy services can still recognize the requests. Incognito pages can be split with a terminal, but split view of two web pages currently supports regular tabs only.

Choose "Manage cookies" in the browser menu to view the cookies of the current site, or switch to "All sites". The list supports searching by site or name, viewing values, adding or editing a single cookie for the current site, deleting a single cookie, and clearing the cookies of the current site or of all sites in the current session. Each action only affects the regular or incognito session that the current tab belongs to. The search filter does not narrow what gets cleared, clearing needs a second confirmation, and sites may ask you to sign in again afterwards. Clearing all cookies of the regular session also clears the file editor's authentication, which you can reopen with "Restore editor" in the editor menu. Clearing cookies keeps the site's other storage, such as localStorage.

### Browser uploads and downloads

After you click upload on a web page, the workbench shows "Upload local files". Click "Choose local files" to pick images, videos or documents in the system file window, and the transfer status is shown in the panel. Only the selected files are transferred, and no folder sharing is added. When the page allows several files, you can select up to 100, each up to 2 GB. The target site's own format and size limits still apply. You can cancel an upload, and after refreshing or closing the original page you need to select again. File uploads in Claude Desktop use the same local selection entry. If the file window inside the environment still appears, save and close Claude Desktop, then open it again. When you choose a working folder on the Code page of Claude Desktop, Cage shows "Choose a work project", with the same list as the project list on the left. Select an existing project and click "Use this project". For a new directory, "Add a local project…" opens the system window, and after you confirm, the directory is added to the Cage project list and handed to Claude. Choosing a project for Claude does not switch the current Cage project or existing terminals. Changes in that directory are synced to this computer.

Web downloads still finish inside Cage. This computer first receives the complete file in the download staging directory, and a file with an existing name is renamed automatically. When the workbench sees a download finish while it is connected, it opens the system "Save as" window. If you cancel, the file stays in the default location. When the shared directory is temporarily not writable but the file was fully downloaded inside the environment, you can also save it elsewhere directly from the downloads list.

The "Downloads" entry on the left and the download button next to the address bar both show progress, file names and save locations, and offer "Open file", "Show in folder" and "Save as". Recorded local files can still be viewed after the environment stops, and the save locations are kept when Cage is opened again. The download staging folder is usually `~/.claude-cage-downloads/Downloads/`, and you can download without adding a project. When the workbench is opened in a regular browser, exports are handled by that browser's downloads.

Host file actions in Desktop only accept files in authorized projects or in saved download records, and a generated document has to be saved first. If you need another directory, authorize it explicitly with "Add a local project…" first, then close and reopen Desktop after the update. For the current conditions and how to recover, see [Claude Desktop](guide/desktop.md#choose-a-project-and-transfer-files).

### Closing, quitting and reopening

| Action | What happens |
|---|---|
| Close the window | The environment and background terminals keep running. |
| Quit and keep the environment | Background tasks keep running. The app reconnects the next time you open it. |
| Run `cage stop` in the host terminal | Ends the tasks in the local environment and stops the virtual machine, the proxy and the background control service. The disk and project files are kept. |
| Stop the environment, or stop it and quit | Terminal processes end. Project files, the virtual disk and sign-in state are kept. |
| Refresh the workbench | Reconnects to terminals that are still running in the control service. |
| Restart the control service or VM | Old terminal sessions can't be restored. Create new terminals. |

Save changes in the editor before you stop the environment. When you open Cage again, it uses the same environment, so you don't need to import projects again or recreate the virtual disk.

When you switch to a terminal or the settings page, or hide or minimize the window, Cage pauses the browser view's display connection. Web pages, downloads and background tasks are kept. The view reconnects automatically when it is visible again. This display-saving behavior does not mean the browser is paused or the environment is stopped.

### Keys and clipboard

"Settings → General" lets you choose a keyboard style. Mac mode maps shortcuts such as `⌘F`, `⌘Z` and `⌘⇧Z` in web pages and the editor to the matching Ctrl combinations on Linux. The address bar and settings inputs on this computer keep Mac shortcuts. In the terminal, `Ctrl+C` interrupts a command, and `⌘C` copies selected text.

Windows and Linux use the Ctrl keyboard style by default. `⌘` in workbench shortcuts maps to `Ctrl`. Terminal copy and paste use `Ctrl+Shift+C/V`, and `Ctrl+C` still interrupts commands.

In multi-line input in Claude Desktop, Claude Code and regular terminals, press `Shift+Enter` to start a new line within the current input, and press `Enter` to submit a message or run a command. The target input box in web pages and Desktop must support multiple lines. Terminal programs must support multi-line paste or recognize Shift+Enter. When multi-line paste is on in Bash or zsh, line breaks don't run commands that are already written. If you turn this mode off yourself, or use another terminal program, the behavior depends on that program's key support. While a Chinese input method is still choosing candidates, Enter is handled by the input method first.

Copy and paste support plain text, Chinese, multiple lines and emoji. Click the target input box first, then use the shortcut or toolbar button. If a regular browser limits clipboard access, use the "Text transfer" panel. Cage only accesses the clipboard on this computer when you copy or paste, and does not keep polling it.

The copy button on web pages in the Cage browser can also sync plain text to this computer. After you click it, keep the current web page and Cage window in front. When "Copied to this computer" appears, you can paste into other apps. If the web page uses an unsupported old copy method, or you switch tabs, input position or windows during copying, copy again, or use the copy shortcut and the "Text transfer" panel.

Screenshots from this computer can be pasted into Cage. Video, document and image files can be dragged straight into the work area, or copied in the file manager on this computer and then pasted in Cage. Files keep their original name and content, including animated GIFs. A single file can be up to 2 GB, and up to 100 files at a time. A drop on a web page goes to the drop point, and a pasted file goes to the current input position. The target page has to accept dropped attachments, and in Claude Desktop you have to click an input that accepts attachments first. The terminal saves the file to the environment's attachment directory and inserts the quoted path for tools such as Claude Code to read, without running any command.

Pasted screenshots are limited to 20 MB and 40 million pixels. Cage transfers attachments over the control channel between this computer and the environment, without an external storage service. The target page or app may upload them according to its own behavior. Terminal attachments are kept until you delete them, and Desktop upload copies are kept until the graphics session is rebuilt. After you switch targets or disconnect, input that was not sent yet is canceled. With an older environment, update the environment components as the app prompts first.

### Appearance and browser home page

"Settings → Appearance" lets you follow the system theme or use a fixed light or dark theme. Basic colors let you adjust the accent, background and text. Expand "Customize" for each theme to adjust the sidebar, toolbar, titles, secondary text, borders, inputs, buttons, links, focus, hover, selection and status colors separately. The terminal's background, text, cursor, selection and ANSI palette can also be set separately. Web pages and editors inside the VM keep their own appearance settings.

The preset dropdown for each theme is grouped into "Classic", "Editor", "Reading" and "Accessibility". It has 14 families and 22 light and dark pairings. Options include Codex, Solarized, Ayu, VS Code Modern / Classic, GitHub, Nord, Dracula, Monokai, and paper white, warm paper and night styles inspired by Typora. Some themes come only in a light or dark version, and the dropdown shows only the versions available for the current mode. Choosing a preset applies both interface and terminal colors. It replaces earlier element color overrides and keeps your font settings. Saved custom themes are not changed.

"Accessibility → Color-blind friendly · Blue and orange" uses blue and orange to tell success and error apart, which reduces reliance on red and green. "High contrast" offers black-on-white and white-on-black pairings, with stronger borders and focus outlines. Both presets turn off the translucent sidebar to keep contrast stable. Success, warning and error previews on cards, which have icons and text, help you compare status colors. Suitable palettes vary between people with different color vision. You can keep customizing and save a theme separately. These colors affect the Cage interface and the built-in terminal. Web pages and editors in the VM keep their own appearance.

Colors support a color picker and six-digit HEX input. HEX input takes effect when you press Enter or leave the input box. Next to a color you set separately, you can restore automatic coloring. Font, text size, contrast, pointer and motion effects are also adjusted here. Changes apply immediately and save automatically. If saving fails, your current input is kept, and you can click "Retry save".

In "My themes", enter a name and click "Save as theme". This saves the light and dark color sets, font and sidebar transparency as one theme. The dropdown switches themes. After you change a theme, you can click "Update this theme", save it under a new name, or click "Restore saved palette" to discard these color changes. Deleting a theme keeps the current colors. You can save up to 50 custom themes.

"Export theme" saves the current light and dark settings as a `.cage-theme.json` file. "Import theme" checks the file, then adds and applies it. If a theme with the same name already exists, the imported one is saved as a new theme, and existing themes are not overwritten. The desktop version reads and writes files through the system file window. The browser version uses file selection and downloads. Theme files do not include accounts, proxies, projects or local paths. The light/dark switching mode, text size and interaction preferences are not moved with the theme file. A file must be a Cage JSON theme of up to 256 KB. If the format version is unsupported or the content is invalid, the current settings are kept.

"Sync from local Codex" copies Codex's current appearance preferences. The copy is saved separately after import, and your saved custom themes in Cage are kept.

"Settings → New tab" in the browser's "…" menu controls the default address for new web pages. It starts as Bing. It takes effect the next time you open a web page after saving. No environment restart is needed.

### Compute resource limits

"Settings → Environment and recovery → Compute resources" sets the limits automatically by default: the smaller of the host share and 8 GiB (the host share defaults to half of the host's memory). When set by hand, it can still go up to the full host share. After you turn off "Automatically assign resource limits", you can set memory in GiB and CPU logical cores separately, and the allowed range is shown below each input. On a Windows host each environment uses at most 16 CPU logical cores: the bundled QEMU can only wait on a limited number of events at once on Windows, and with too many vCPUs the environment exits during startup. Click "Save resource settings" to apply them the next time the environment starts. While it is running, click "Restart and apply the saved settings". Save your work first, because the restart ends running commands. Memory still grows and is reclaimed as needed within the limit. macOS, Windows and Linux work the same way. Server container resources are managed by the server deployment configuration.

### Time zone, language and exit changes

New users have time zone and language following the exit IP turned on by default. Automatic time zone checks the exit location through the proxy and uses the IANA time zone it returns. It syncs when you save and at the next start after stopping. If the location service is unavailable, an error is shown, and the host's location is not used instead. IP geolocation depends on an external database, so it cannot guarantee a node's physical location.

Language can follow the exit region separately, or be chosen manually. Automatic mode uses built-in regional defaults. For regions with several languages, you can adjust the choice yourself. For unknown regions, the current language is kept.

"Settings → IP change rules" supports a static IP, or a dynamic IP within the same city, the same state or province, the same country or region, or any region. A city rule checks the country, state or province, and city together. For how rules are tied to the final exit node, the first binding and what happens on switching, see [Time zone, language and exit rules](guide/network.md#time-zone-language-and-exit-rules). An existing baseline for the same node only changes when you explicitly edit it. A recheck does not accept a new exit automatically.

### Check, pause and restore network access

Click the network status at the bottom to view evidence, recheck, or pause internet access. Pausing cuts existing external connections, while the terminal and files still work offline. Third-party IP reputation is only a hint and does not decide connectivity on its own. Community check websites open only when you open them yourself.

A manual pause is saved. It stays paused after you close and reopen the backend service, and regular subscription refreshes do not restore it. If an older config has no pause record, or the record is damaged, Cage keeps internet access off by default. After you confirm, you can restore access by starting the environment, rechecking, or applying the network config manually. If a notice says the state couldn't be saved, internet access is still turned off. Fix the config write problem, then try again.

In the background, Cage checks the exit and environment config about every 30 seconds, and pauses internet access if a rule is broken. Each internet access allowance lasts up to 90 seconds. If the control service loses contact, it expires and turns off. A full report is valid for up to 24 hours and must be rechecked after that. HTTP/SOCKS5 proxies may assign different exits per connection, so sample checks cannot prove that every connection uses the same IP. A fixed exit still depends on the proxy service itself.

## Network and data boundaries

Cage uses a lightweight Linux VM without a full desktop. Browser and editor pages run inside the VM. The workbench on this computer shows the display and terminal. Chromium runs as a regular user and keeps its own sandbox.

- Outbound TCP from the host-side virtual network interface always goes to the proxy you chose, with no direct fallback. DNS goes through the same proxy as DoH. If the proxy fails, DNS does not fall back to the host's DNS.
- The environment's public IPv6, regular UDP, ICMP, and direct connections to the host and LAN are restricted. Public outbound currently supports IPv4 TCP. SSH management, shared files and the local display use explicit internal channels. After you turn on a [Tailscale private network](guide/tailscale.md), connections can run both ways, based on device and SSH permissions. The outer traffic is still subject to the proxy and pause controls.
- Proxy credentials are stored in the host's private configuration and are not passed into the environment. Terminal SSH disables local escape sequences, local commands, proxy forwarding and interactive passwords, and does not inherit host environment variables.
- The workbench only listens on local loopback. The app exchanges for a session automatically. The interface checks Host, Origin and the session, so external web pages cannot call management actions directly.
- Explicitly opened project folders and the download staging folder are shared with the same environment and can reach each other. Changing or deleting shared files affects the host, so keep backups. Do not use Cage's private configuration folder or a running control program as a shared project.

Network limits are enforced outside the virtual machine, so sudo in the environment cannot turn them off directly. This boundary cannot stop VM or browser vulnerabilities, changes to the configuration by a host administrator, or scripts from a shared project that the user runs on the host. Cage does not predict account bans or promise to avoid restrictions. Image-based sharing and system clock spoofing are not available yet.

### Play sound from the environment

When you play video or audio in the Cage browser, sound comes out of the speakers or headphones currently used by this computer. Click the speaker button at the bottom to open the volume slider, which controls the volume for the whole Cage environment. While it's open, click the speaker again to mute or unmute. When the mouse leaves the control, the slider closes automatically. Claude Desktop and terminal programs share this control. If playback is blocked, click the page to continue playing.

Switching tabs or projects does not stop sound. Muting, stopping the environment, locking the Cage account or quitting the app disconnects playback. When you unmute, the current content plays, and sound missed during the interruption is not replayed. Older environments need their components updated the first time you use this. This feature provides sound output only, not microphone input on this computer.

## Upgrading and uninstalling

The full v0.2.2 version can check for a new version with `cage update --check` and install it with `cage update`. The text below covers replacing the macOS installer and uninstalling. For other platforms, see [Windows updates and uninstalling](windows.md#updates-and-uninstalling) and [Linux updates and uninstalling](linux.md#updates-and-uninstalling).

For a first installation you can download the official DMG, or use `npm install -g claude-cage` once the official v0.2.2 npm package is published. [Install from npm](guide/installation.md#install-from-npm)

Installing, reinstalling, updating and uninstalling all keep personal data. On macOS, Windows and Linux, the default location is `~/.claude-cage/` in your home folder. Local accounts, bookmarks and settings are stored there. Browser history, website sign-in state and files inside the environment are stored on the persistent virtual disk in that folder. Moving the app to a different install location does not change the default data folder. If you set another config with `CLAUDE_CAGE_CONFIG`, always use the same config. Temporary terminal window output and running processes are not part of the disk backup.

If you created an account before but see the create-account page again, first check the folder under [Account and data folder check](troubleshooting.md#existing-account-shows-the-create-account-page-again). Do not create a new account or delete the old config.

The app checks for updates automatically after it starts and rechecks every six hours while running. After a regular check fails it retries every five minutes. When the update source asks to wait, it retries at the time the source gives. Checks pause while the window is hidden. When a new version is found, click the update button at the lower left to download it and see the progress. After verification finishes, save your current work, then confirm stopping the environment and installing in the workbench. An update started from the terminal asks you to run `cage stop` yourself when the environment is running. The installation keeps projects, configuration, virtual disks and sign-ins. [App updates and recovery](guide/maintenance.md#upgrade-cage-from-the-terminal)

Public macOS versions `0.1.3-alpha.1` and earlier have a local update verification bug. If you see "Local update verification did not complete", save your files, stop the environment and quit Cage. Then download the DMG for `0.1.3-alpha.2` or later from the official Release and replace the app once. Your existing projects and data are kept. After the fixed version, you can use in-app updates.

The app prefers the host network for checks and downloads and tries the proxy applied in Cage when the connection fails. Before installing, it verifies the Apple signature and the publisher identity. The updater uses the public GitHub Releases interface and needs no GitHub sign-in. For the release channels, the upgrade conditions for unsigned source builds and how to recover from a failure, see the [maintenance guide](guide/maintenance.md#upgrade-cage-from-the-workbench).

Before you replace the app manually, save your files and choose "Stop environment and quit". The new app checks the backend version. If you see "update pending", first open the existing environment and save your files, then choose "Save, stop environment, and update". For compatibility and special migration requirements between pre-release versions, see the release notes for that version.

"Settings → Environment and recovery" provides separate updates for environment components and tools, and shows the actual versions. Updating components restarts the browser and editor, and keeps the VM, the disk and the workbench's own terminals. Integrated terminals in the editor may end, so save content before you start. Dependency installs and tool updates use the proxy you selected, and don't need business internet access to be allowed first. Tool updates use the minimum version the current app specifies. A manual internet pause is not lifted by an update. Replacing the app does not mean all Linux tools have been upgraded.

Before uninstalling the app, also stop the environment and quit first, then move Cage.app to the Trash. Deleting the app does not delete shared projects, the download staging directory, the proxy configuration or virtual disks. To clean up this data, back it up first: private state is in `~/.claude-cage/` by default, and download staging is usually in `~/.claude-cage-downloads/Downloads/`. Personal files in the earlier `~/.claude-cage-workspace/` are also kept, and projects you opened yourself are still in their original directories. Deleting the virtual disk loses the files and sign-ins that exist only in the environment.

Next: [Troubleshooting and recovery](troubleshooting.md)
