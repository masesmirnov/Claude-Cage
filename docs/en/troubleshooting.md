# Troubleshooting and recovery

Start by finding the symptom you are seeing. After a fix, use the retry, recheck or recovery options on the page first. Deleting the config loses diagnostic clues and may affect the virtual disk, so it is not a routine troubleshooting step.

## Task exits with 137, or internal network drops after heavy tasks

137 usually means the process was killed, and the exit code alone does not tell you whether memory ran out. Under "Settings → Environment and recovery → Compute resources", look at the OOM count since this environment started, the memory limit and the usage, then export the diagnostic logs. A higher OOM count confirms that the environment ended a process for lack of memory. If it did not go up, also look into timeouts, canceled tasks or other sources of a forced kill.

Automatic resource management grows and reclaims memory within the startup capacity. If a running older environment still uses a smaller limit, save your content first, then click "Restart and apply automatic resource settings". The restart stops running commands. When you hit the limit, reduce parallel rendering or build jobs. Automatic management cannot make limited memory handle unlimited work.

A heavy task may keep the environment or browser from answering the network check in time, which makes Cage withdraw the internal internet authorization. The recovery task runs a full recheck automatically, and access is restored only when every check passes. A manual pause is not lifted automatically. If the network is still not back, look at the specific failed items, the selected proxy and the exit rules. Do not conclude from the outage alone that the host network is at fault. For resource metrics and platform scope, see [Maintenance and resources](guide/maintenance.md).

## Download or installation problems

**GitHub shows 404, or you cannot see the installers.** The repository and public release attachments need no repository access. On the [project homepage](https://claude-cage.com/#download), click "Download the app" and choose your platform, and check that the network and link are complete. macOS uses `.dmg`, Windows uses the `.exe` installer, and Debian/Ubuntu Linux uses `.deb`. The source archives in a Release are for development and cannot be used as installers; platforms without a public installer have install and build instructions instead.

**The Mac says the app is damaged, cannot be verified or is not supported.** Make sure you use macOS 14+ and that the downloaded DMG matches the chip (`macos-arm64` for Apple Silicon, `macos-amd64` for Intel). Download the complete installer of that release again and check the release's signature, notarization notes and checksum file. Keep the original system message when you report the problem. Do not hide a release problem by turning off Gatekeeper or removing the quarantine attribute.

**Windows shows an unknown publisher, or Linux cannot install.** For the identity limits and tested scope of unsigned Windows preview packages, see the [Windows guide](windows.md) and the matching release notes. Do not treat such a package as a signed version. On Linux, first make sure you use Debian 12 / Ubuntu 22.04 / 24.04 x86_64, install the dependencies of the `.deb` through APT, and check KVM permissions as described in the [Linux guide](linux.md).

**The home page says the macOS / Windows / Ubuntu guest is no longer supported.** The current version only uses the Debian 13 environment. The old system's disk and files stay on the computer as they are, and Cage does not delete them. An old Ubuntu environment blocks the creation of the new one, so click "Keep the old Ubuntu environment and create Debian" on the home page. For how this is handled, see [Other systems created by earlier versions](guide/guest-systems.md#other-systems-created-by-earlier-versions).

**The proxy core is missing.** The full app includes Mihomo. Reinstall the full installer for your platform, and don't copy only the command-line files from it. Use the full installer for your platform.

## Forgot the Cage account password

On the sign-in page, click "Forgot password?", set a new password with the recovery key you saved earlier, then save the new key and go back to sign in. Your existing personal data and Claude sign-in state are kept; Cage's Remember me and quick unlock need to be turned on again. An existing account can set a key later while it can still sign in and knows the password; see [account recovery](guide/settings.md#save-the-recovery-key).

If no recovery key was set before and all unlock methods are unavailable, the encrypted data cannot be recovered for now. Keep the configuration folder and persistent disks, and do not handle a forgotten password by deleting account files or rebuilding the environment.

## Existing account shows the create-account page again

The create-account page means the current config folder has no account file. First check whether you started with a different config. On macOS, Windows and Linux, the default is `.claude-cage/config.json` in your home folder. `CLAUDE_CAGE_CONFIG` can point to a different, separate config. If a development start and the installed app use different folders, your original account and data may still be in the original folder.

Keep the current folder and the original folder. Check whether the original folder contains `account.json`, `favorites.json` and `state/`. Don't create a new account, clear the config, or copy only the account file. Browser history, website sign-in state and other environment files also depend on the same virtual disk. Before migrating, save your work, stop both environments and background processes, and make a full backup. The quick sign-in binding in the account file is tied to the original path, so after migration you may need to unlock with the original password and turn quick sign-in on again. If you can't find the original files, restore from a backup and check what deleted them.

## Quick sign-in needs to be turned on again after migration

Quick sign-in credentials are bound to the account's folder. After the folder is moved, if the new path has no matching system keychain record, the sign-in page says the credentials are missing and keeps the password option. The matching switch in "Settings → Account → Sign-in and unlock" shows as off. You can turn it on directly without turning it off first. Credentials and personal data in the original folder stay unchanged.

If you see "The system keychain cannot be checked right now", unlock with your password first. When the system keychain is available again, click "Check quick sign-in again". Failed checks like this keep the authorization record and don't require you to rebuild the account.

## Host Git settings and bare repositories

Installation, startup and project sharing do not require enabling host Git bare repository protection, and Cage offers no switch to change this global setting. Changes in shared folders are synced to the host; when running project scripts or Git operations on the host, still judge whether they are trustworthy by where the project comes from.

If you enabled `safe.bareRepository=explicit` before, the setting stays in effect, and updating Cage does not undo it automatically. You can see the setting and where it comes from with this command:

```sh
git config --show-origin --get-all safe.bareRepository
```

To undo the current user's global setting, run this in a host terminal yourself:

```sh
git config --global --unset-all safe.bareRepository
```

The command removes this entry from the current user's global configuration file and leaves other Git settings unchanged; it returns a non-zero status when there is no such entry. The system configuration or other configuration files may still provide this setting, and the final behavior depends on the remaining configuration and the Git version.

## First start shows a proxy connection failure

Cage needs its own proxy selected first. On the first home page, click "Set up network and proxy", or go to "Settings → Network and proxy" and confirm that a source is imported, a node is selected and it shows "Applied". Then go back and start. If your browser on this computer can reach the internet, that doesn't mean Cage's proxy is set up. Cage does not automatically use the node your local Clash has selected.

If you haven't imported a source yet, use a local YAML file, or check "Download this subscription over the host network" when you add an HTTPS subscription. Automatic updates always use the current proxy config. If a subscription download fails, it does not silently switch to a direct host connection.

## Browser time zone and language check failed

Click "View checklist" next to the notice, then expand the failed items to see expected and actual values. If the language doesn't match, save your work in the browser and editor, then go to "Settings → Environment and recovery" and update the environment components. The update adds missing Chromium language packs and syncs the browser's preferred language with the saved config. Dependency installs use the restricted channel provided by the selected proxy. Business internet access stays off until critical checks pass, and you don't need to remove network restrictions manually.

If a language pack download fails, check the proxy and operation details, then try again. If it still fails after the update, export a diagnostics bundle and keep the expected and actual values for the failing fields. Don't clear browser data, rebuild the account or keep restarting the environment to get around the check.

## Subscription import fails, or no nodes appear after import

A Clash/Mihomo YAML with `proxies` or `payload` is supported, and you can also paste supported plain-text node share links, one per line. If the provider returns one whole Base64-encoded list, or the configuration only references remote providers, get a configuration that contains specific nodes. If you see a notice about a local proxy port, follow the [proxy chain migration steps](guide/network.md#migrate-a-proxy-chain-from-the-original-client-to-cage). Check that what you have is the node subscription URL. Do not use a website's sign-in page address as a subscription URL, and do not submit a private subscription to online conversion sites or issues.

A proxy chain must reference specific nodes from the same source. Selecting groups and DIRECT links is rejected. Protocol-specific fields must also pass validation by the bundled Mihomo core. The error details can help you find missing fields.

## Startup stuck at preparing the environment

The first time, the Linux image is downloaded and the development tools are installed, and the speed depends on the network. Click "Operation details" to see the current stage and errors. If it is still downloading or installing, keep the window open and wait. After a failure, check the proxy node and disk space first, then start again. If the error says "Cannot connect to the host proxy", the host proxy port used for the image download did not respond: the image is downloaded by the host through the system proxy or the `HTTP_PROXY`, `HTTPS_PROXY` and `ALL_PROXY` environment variables, not through a Cage node, so switching nodes does not help. Make sure these settings point to a running proxy port. On macOS, an old value left by `launchctl setenv` applies to every graphical app. Check it with `launchctl getenv HTTPS_PROXY`, clear it with `launchctl unsetenv`, then reopen Cage. If the error says "Cannot resolve the host proxy settings", the host's system proxy or automatic proxy (PAC) settings could not be read or resolved. Cage does not switch to a direct connection. Check the system proxy and PAC settings and the proxy software that provides them, or set `HTTPS_PROXY` and continue the installation.

Linux images with pinned digests, plus the code-server, mise and Claude Code native packages, keep unfinished downloads and retry a limited number of times. On the next start, Cage tries to resume. If the server doesn't support resume, the file is downloaded again. A file is used only after full verification passes. APT uses its own package cache and download retry mechanism. Don't clear the personal data folder or rebuild the account to fix a download failure.

APT 3.0.3 in Debian 13 can pile up a large number of `Tried to start delayed item` warnings during download retries and run out of memory. Before installing dependencies, Cage upgrades an old APT to at least 3.0.4. When the official security source is temporarily unreachable, the rest of the installation stops, so check the proxy and try again. Repeated log lines are shown as the first line and a repeat count, and the task is finished when the installation process exits. When a mirror keeps failing, the unreachable source is skipped. To use only the official source, set the mirror preference as described in [What the first start downloads](getting-started.md#what-is-downloaded-on-first-start).

Image and development tool downloads retry when no new data arrives for 60 seconds in a row. Downloads of code-server, mise, GitHub CLI and the native Claude Code package also detect sustained low speed: a single connection retries when it stays below 1 KiB/s for 60 seconds, and a segmented download checks each connection. Tool packages that have a backup source try it after the first download from the official source fails, and each side keeps its own download progress. After the backup source fails, the download resumes from the official source. APT uses its own timeout and retry rules.

File transfers have no total download time limit; establishing a connection still has its own timeout. After automatic retries run out, the install page keeps the failure information, and clicking "Continue installation" tries again and reuses the saved download; after repeated failures you can still continue by hand.

| Error in operation details | What to do |
| --- | --- |
| `Guest DNS could not resolve the Debian download sources` | The Linux environment could not resolve the Debian download sources. Check the nodes and DNS settings under "Network and proxy", apply them, then try again. |
| `Download interrupted; partial data is saved` or `partial data retained` | The unfinished file is kept. Try again after the network recovers. Operation details show the retry count or the number of bytes saved. |
| `checksum mismatch` | The file failed the integrity check, so the install was rejected, and the damaged unfinished file is removed. A retry downloads it again. Don't skip the check. |
| NodeSource public key download failed | The download retries a limited number of times, and any existing public key is kept until it succeeds. If it keeps failing, check the connection from the node to `deb.nodesource.com`, then try again. |
| `APT failed`, followed by `oom_kill before` / `after` | The installer recorded the OOM counts before and after the failure, a memory summary at the time of the failure and the kernel OOM log. Export a diagnostics bundle for the maintainers to judge. A higher count means the environment had an OOM in that period, and the kernel log shows which process was ended. |

You can stop the environment while it is starting or checking. If a network setting needs a restart, save your files first. Don't run several installer copies at once, or edit the private config while it is running.

## The environment cannot start when the user directory contains a space

Cage creates an internal transfer directory next to the configuration directory (`%USERPROFILE%\.claude-cage-downloads` by default) and shares it into the environment through Lima. Lima cannot share a directory whose path contains a space, so the environment cannot start when the Windows account name contains one (for example `C:\Users\Jae Young`). At startup Cage points straight at this directory. Earlier versions finish the base system installation first and only then report "exit code 1, no recognizable cause returned", and the operation details end with `project path contains whitespace, which Lima cannot mount`.

The fix is to move the whole configuration directory to a path without spaces, then have Cage use the new location. The account, settings, proxy and the downloaded base system all move with the directory, and you do not need to create the account again.

1. Stop the environment in Cage, quit Cage from the system tray, and make sure in Task Manager that no `cage.exe` or `mihomo.exe` is still running.
2. Move the configuration directory within the same disk. Copying or moving across disks changes the file permissions, and Cage refuses to use private files with unexpected permissions.

   ```powershell
   New-Item -ItemType Directory C:\CageData
   Move-Item -LiteralPath "$env:USERPROFILE\.claude-cage" -Destination C:\CageData\.claude-cage
   ```

3. Delete `C:\CageData\.claude-cage\environment.json`. It records the original internal transfer directory with the space, and after you delete it, Cage generates it again for the new location. If the file has an `identity_directory` field, the environment has run in another location before. In that case keep the file, export a diagnostics bundle and report it.
4. Set `CLAUDE_CAGE_CONFIG` for the current user, then sign out of Windows and sign in again so the Start menu and desktop shortcuts read the new setting:

   ```powershell
   [Environment]::SetEnvironmentVariable('CLAUDE_CAGE_CONFIG', 'C:\CageData\.claude-cage\config.json', 'User')
   ```

5. Open Cage, unlock with the original password and start the environment. The downloaded base system is reused, and Cage only has to create the environment in the new location.

The original `%USERPROFILE%\.claude-cage-downloads` can be deleted if it is empty. Later starts, updates and maintenance should all keep using the same `CLAUDE_CAGE_CONFIG`. To go back to the default location, quit Cage first, move the directory back, then delete this user environment variable.
## Node is applied, but internet access is still offline

"Applied" means the proxy core selected the node successfully. The workbench's network checks still need to pass. Click the network status at the bottom to see failed or unknown critical checks:

| What you see | Next step |
|---|---|
| Exit IP or region doesn't match the rule | Switching the final exit uses that node's binding automatically, and a node is checked and bound on first use. If the same node's IP has changed, confirm it and then edit it under "IP change rules". A recheck keeps the original binding. |
| Matches a mainland China network range, or is located in mainland China | Switch to a non-mainland exit. Static IP and any-region settings can't bypass this. If you think the location is wrong, keep the check report and exit details for review. |
| Proxy unavailable, or core not ready | Apply the node again on the proxy page, or go to "Diagnostics" to check the core status and restart the Cage core. |
| A TLS / gRPC node keeps timing out during the handshake (the core log reports `connect error: context deadline exceeded`) | The built-in core built with Go 1.26 sends a larger post-quantum TLS ClientHello by default. For nodes such as VMess/VLESS/Trojan without `client-fingerprint`, try adding `client-fingerprint: safari` or `firefox` to the node YAML, then import and apply again. See [Handshake timeout on TLS nodes without client-fingerprint](guide/network.md#handshake-timeout-on-tls-nodes-without-client-fingerprint). |
| Port already in use | In the proxy's "Diagnostics", choose an unused, separate port for Cage. You don't need to stop other proxies on this computer. Changing the port requires restarting the environment. |
| The exit IP was measured, but the location lookup failed | Cage tries the next location service when one fails; retry or change the node. Every mode must confirm a non-mainland exit; a manual time zone, language, static IP or unrestricted region cannot skip the country or region check. |
| Proxy infrastructure DNS unavailable | Make sure the host can reach Cloudflare or Alibaba DoH. Cage tries both in parallel. Business DNS settings don't change how node domains are resolved at startup. |
| Paused, or the check report has expired | Confirm the config, then recheck. Internet access is restored only after critical checks pass. |
| Temporarily offline after the host network changed | Wait for Cage to rebind to the current physical network adapter and finish its checks. If you paused it manually before, you still need to recheck it yourself. |

The location lookup goes through the selected proxy and sends the measured exit IP to ipwho.is, IP.SB, ipwhois.app, GeoJS and ipapi.co in turn, stopping as soon as a valid location is returned. Each one waits at most 8 seconds, so the five lookups in series take at most about 40 seconds, also limited by the time left in the current check. When all services fail, it does not switch to a direct connection. If you explicitly turned on "ipinfo.io as a backup service for exit location lookup" under "Settings → Network and proxy" (off by default), the same exit IP is also sent to ipinfo.io through the selected proxy after all five fail, waiting at most 8 more seconds. Its result is used only for the country or region decision. The interface shows the two-letter code, the state, province and city stay empty, and exit rules limited by state, province or city keep internet access off in this case.

While offline, you can still use the terminal, shared files and local services in the Linux environment. The green shield means the current state and checks have passed. It does not show account eligibility or platform risk.

If "Check or monitoring authorization expired" keeps appearing, record when it goes offline, when the full recheck starts, and when access is restored. A node can still reach the internet and still hit a renewal wait or slow checks. The current diagnostic patch records how long each stage takes to help find the cause. It does not yet mean the scheduling problem is fixed. For steps, see [Network authorization keeps expiring](guide/troubleshooting.md#network-permission-keeps-expiring).

## Blank browser, or a pending recovery message

Click "Restore browser". This tries to restore the display connection, and existing terminals keep running. If the whole workbench says the connection was interrupted, reopen the app first. If it still fails, check "Operation details".

When you open `localhost` in the Cage browser, you connect to the current Cage environment. Dev servers have to be started in a Cage terminal. A port with the same number running on the host is not in the same address space. When public UDP, IPv6 or direct LAN connections are restricted, related tools may also fail to connect. For private network connections you turn on yourself, see [Tailscale troubleshooting](guide/troubleshooting.md#tailscale-sign-in-or-ssh-failure).

## Upload window still shows Cage's internal folder

First update Cage's environment components. For Claude Desktop, also save your work, close the app and reopen it so the file picker service takes effect. After you click upload, you should see "Upload local file". Then click "Choose local file" to open the system window on this computer. To drag or paste files, the target must accept attachments. On the Code page of Claude Desktop, when you choose a working folder, Cage should show "Choose a working project". You can use a project from the list directly, or call the local window with "Add a local project…". For a project in the list with a connection error, choose it again to retry sharing. If you see "The file picker didn’t open", update Cage, then save and close Claude Desktop and reopen it so the folder picker service takes effect. The website's own format and size limits still apply.

## Desktop text is too large, or the display ratio is off

The view adapts automatically when the window and sidebar change. Text or interface zoom can be adjusted or reset inside Claude Desktop with `Ctrl`/`Cmd` + `+`, `-` and `0`. When "The view size could not be synced" appears, click "Retry resizing". If that does not help, save your work, close Claude Desktop from the left sidebar and open it again so the app zoom parameters of the current environment take effect.

The size control script of older builds can be affected by the mise initialization in the environment's zsh and keep returning a resize failure. In that case you need a Cage build that includes the fix for the control script. The fix is compatible with existing environment configurations and names the script interpreter explicitly at the control entry.

Google sign-in and external links in Desktop open in the Cage browser, and the interface should switch to the matching tab automatically. After the sign-in callback completes, you return to Desktop. In older versions that open the page only in the background, first click "Browser" in the sidebar to continue.

## Claude sign-in or request failed

Cage does not read the Claude sign-in on the host automatically. Run `claude` in a Cage terminal, then complete authorization in the Cage browser as prompted. If you need to open the link manually, copy the full authorization link into the Cage address bar.

When web authorization is blocked, first note whether the verification box did not load, whether you keep coming back to the verification box after verifying by hand, or whether an account or region notice appears after returning to Claude. Cover the full Cloudflare Ray ID when you report publicly. [Troubleshoot by web sign-in stage](guide/troubleshooting.md#where-web-sign-in-stops)

Confirm that the workbench's critical checks pass, then check the account's own eligibility and the error Claude returns. Being able to open the sign-in page only proves the page is reachable. This usage path succeeds only after authorization completes and one real model request works. When you report it, keep the error type, and hide the email, authorization link, tokens and session information.

If the history list fails to load, the sessions already loaded are kept, and old active markers are cleared. First press the retry button to read the latest status. Then deal with the specific cause: config, pairing, connection, communication or desktop status. Avoid signing in again right away. If an account handoff is blocked, check the original task, approvals, group and usage limit. For detailed steps, see [Session and account problems](guide/troubleshooting.md#claude-sign-in-and-account-problems).

## Files change on this computer too; Git commit fails

This is expected for shared projects. Cage reads and writes the local folder you opened directly. The `.git` folder in a project is readable and writable, so after you change code, you can review the diff and commit it in Cage.

All projects share tools and accounts in the same environment. Switching projects does not revoke sharing for folders opened earlier, and it does not stop existing terminals.

## Terminal, clipboard or quit behavior differs from what you expect

| Symptom | What to do |
|---|---|
| `Ctrl+C` doesn't copy | In the terminal, it interrupts the command. After you select text, copy with `⌘C` on macOS, or `Ctrl+Shift+C` on Windows and Linux. |
| Copy after selecting in the terminal, but this computer still pastes old content | Some terminal programs take over the mouse. On macOS, hold `Option` while selecting, release it, then press `⌘C`. On Windows and Linux, hold `Shift` while selecting, release it, then press `Ctrl+Shift+C`. |
| You've visited several pages, but back or forward is still grey | Update Cage and sync the environment components. Older versions' live updates didn't include navigation history. Newer versions update it with navigation and tab switches. On a new tab with no history, grey arrows are normal. |
| Paste doesn't work | Click the target input box first, then paste. In a regular browser, you can use the "Text transfer" panel. Only plain text is supported. |
| The web page copy button shows success, but this computer still pastes old content | Try again with the web page and Cage window in front. If an existing page has changed the copy API, refresh it and try again. For complex DOM selections, images, rich text or very long text, use the copy shortcut and the "Text transfer" panel. |
| Old terminals are gone after stopping | Stopping the VM ends its processes. The disk and sign-in state are kept, but you need to create new terminals. |
| Tasks keep running after closing the window | Closing the window keeps the environment running. To end it, choose "Stop environment and quit". |
| Cage's backend was stopped from the command line, but the desktop window is still open | Choose "Quit Cage" from the app menu (on Windows, you can also use the tray menu). If it says the environment state can't be confirmed, choose "Quit the desktop app only". After reconnecting, you can check the environment and task status. |
| Something doesn't work after changing settings | "Settings → Environment and recovery" can restore the previous config. This needs the environment to be stopped and restarted, and ended terminals can't be restored. |

## Page and exit status

The node list, the current selection and the actual exit are all maintained by Cage's proxy manager. If the config isn't set, isn't applied, or the core is stopped, internet access stays off. If the list doesn't match the actual connection status, reapply the current node on the diagnostics page and check the report. Don't change the generated local exit address, or start another proxy program that takes Cage's port.

## Export a diagnostics bundle

Open "Settings → Environment and recovery → Logs and diagnostics", click "Export diagnostics bundle", and choose a save location on this computer. macOS, Windows and Linux use the same entry point. You can export local logs even when the environment is stopped. The bundle is not uploaded automatically.

Before logs are written, common passwords, tokens, authentication headers, URLs, emails, IPs and local paths are masked automatically. Host logs are limited to 40 MiB, Cage service logs inside the environment have a budget of 10 MiB, and logs are kept for at most 14 days. The diagnostics bundle contains masked logs, versions and collection status, and does not collect terminal content, project files or the full configuration. The log configuration of an existing environment takes effect with an environment component update.

When you look back at a network outage, locate the events by the time of the failure, then check when the most recent safety check was generated. [Compare the time fields in the diagnostics bundle](guide/troubleshooting.md#export-diagnostics-and-feedback)

If the app window won't open, run `cage diagnostics --json /absolute/path/cage-diagnostics.zip`. Inside the macOS app, the command is at `Cage.app/Contents/Resources/cage`. On Windows, it's at `resources\cage.exe` in the install folder. On Linux, it's `cage` in the app folder. You can still export local logs when the control service can't be reached. The file must be saved to an absolute path on this computer. For technical details, see [Troubleshooting and diagnostics](guide/troubleshooting.md).

## What to include when you report a problem

In [GitHub Issues](https://github.com/Lee-xeo/Claude-Cage/issues), include the Cage version, OS version, processor architecture, steps, expected result, actual error and the stage where it happened. You can attach a cropped status screenshot or a diagnostics bundle you have checked.

Don't upload the whole `~/.claude-cage/` folder, full proxy config, subscription links, account tokens, authorization URLs, project content, or unchecked diagnostic output. Network reports may include exit IPs, and screenshots may include project paths. Hide what's needed before sharing. For issues involving credential leaks or isolation bypass, use the private security report entry provided by the repository first.
