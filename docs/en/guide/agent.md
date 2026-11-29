---
title: Let an agent configure Cage
description: The complete entry for external agents, covering download verification, installation, proxy and environment setup, task tracking, fault location and recovery.
group: Getting started
order: 5
keywords: Agent CLI JSON automation configuration interface install diagnostics repair capabilities doctor llms
---

You can give the paragraph below to your own agent, and it will prepare Cage for your goal. You only need to provide your own proxy source, choose the working environment, and complete authorization when the operating system requires it. You decide the Cage account password, the Claude sign-in, license confirmations and the project sharing scope.

> Read https://claude-cage.com/agent.md and help me install, configure and verify Cage. First check the local installation and interface capabilities, then act based on the actual state; when done, tell me whether the environment is ready, whether the network passed the checks, and what I still need to do. Keep all existing accounts, projects and virtual machine data.

This page describes the interfaces of the current source code and development build. The public release may not include `cage agent` yet. After installation, you must run a capability probe first. If you hit an unknown command, use that version's interface and release notes, or install a newer build the user has authorized. Do not infer that an interface exists from the version string alone.

## Where the agent starts

The `cage agent` below is the JSON interface for external agents to configure and check Cage. For the actual command in each installer, see the table below. To ask Claude Code a question in the host terminal, pass in a pipe or resume a session, start a session with the default account using `cage claude`, read a pipe with `cage claude -p` or resume a session with `cage claude -r`. When a script needs a specific account, use `cage sarah -p`, where `sarah` is a registered name. In the Linux package the command is named `claude-cage`. [Host terminal examples](workbench.md#use-claude-code-in-the-host-terminal)

| Platform | Default CLI location | Example call |
| --- | --- | --- |
| macOS | `/Applications/Cage.app/Contents/Resources/cage` | `"/Applications/Cage.app/Contents/Resources/cage" agent capabilities` |
| Windows | `resources\cage.exe` in the installation directory. On first install the default is `D:\Cage` when a local fixed disk D: exists, otherwise `%LOCALAPPDATA%\Programs\Cage`. Upgrades keep the original directory, as recorded in the registry | `& (Join-Path (Get-ItemPropertyValue 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\ClaudeCage' InstallLocation) 'resources\cage.exe') agent capabilities` |
| Linux | `/usr/bin/claude-cage` | `claude-cage agent capabilities` |

`agent capabilities` prints this build's protocol version, operation list, input fields and exit codes. It does not start the backend service or create configuration. Read it once before the first setup and after every upgrade. The machine-readable entry points are `/agent.md`, `/llms.txt` and `/llms-full.txt`. External agents using Cage should start from this page.

All `agent` commands output JSON automatically, so `--json` can be omitted. The examples use `cage` as a placeholder command. Replace it with the path from the table above when you run them. `--config /absolute/path/config.json` selects the configuration explicitly. When it is omitted, `CLAUDE_CAGE_CONFIG` is used, and if that is also omitted, `.claude-cage/config.json` in the user's home directory. The `config_path` in each output is the actual target. A remote selection in the desktop configuration does not change this target. When managing a server, you can also manage desktop connections through the desktop / selected scopes described below, or run the server interfaces inside an authorized SSH channel.

## Download, verify and install

The download helper is `/agent-bootstrap.mjs` on the website. It needs Node.js 20 or later and has no other dependencies. You can download and inspect the script before running it. It only finds the Release, downloads and verifies the installer. It outputs the follow-up installation steps and an argument array. The agent runs the installation for each platform, and the user handles system permission prompts.

On macOS and Linux, you can also fetch `/cage-install.sh` and run it. Its arguments are the same as the download helper's, and it needs Node and curl. `/install.sh` is kept for the upstream agent-vm compatibility flow. To install Cage, use the dedicated entry listed in this section.

```sh
curl --proto '=https' --proto-redir '=https' -fL \
  https://claude-cage.com/agent-bootstrap.mjs -o agent-bootstrap.mjs
node agent-bootstrap.mjs plan --platform darwin-arm64
node agent-bootstrap.mjs download --platform darwin-arm64 \
  --version v0.1.6-alpha-preview --destination /absolute/path/downloads
```

The platform argument for Intel Macs is `darwin-amd64`. On Windows, download the script with PowerShell and run `node .\agent-bootstrap.mjs plan --platform win32-amd64`. The platform argument for Linux is `linux-amd64`. When the platform is omitted, the platform and architecture of the current Node process are detected automatically. `--version` pins the release tag and reads only the static assets and `SHA256SUMS` of that release, without the GitHub API. When it is omitted, GitHub's latest release is queried, which may not include prereleases and may lack the asset for some platform. When the API is rate limited, the tag is taken from the latest redirect of the releases page. If it still cannot be determined, `rate_limited` is returned. Pick a tag on the releases page and retry with `--version`.

The helper reads the installer and `SHA256SUMS` from the same tag, and rejects incomplete attachments, duplicate checksum entries, HTTP downgrades and checksum mismatches. Downloads use a separate temporary file and create the target file only on success. If the target already exists, it is kept and an error is reported. After a failure, you can download again into a new target directory. When only an unsigned preview package exists for Windows, it returns `unsigned_package_requires_consent`. Add `--allow-unsigned` only after the user explicitly chooses that preview.

Downloads use the host network and need access to GitHub and the release assets. With `--version`, the GitHub API is not needed. Node 22.21+ and 24.5+ can use the `HTTPS_PROXY` / `HTTP_PROXY` the user explicitly configured through `node --use-env-proxy agent-bootstrap.mjs ...` (or `NODE_USE_ENV_PROXY=1`). The user's existing host TUN works too. Do not echo proxy credentials. Without this option, or with an older Node, fetch does not use these environment proxies. You can also download the `url` printed by `plan` with curl, which reads the proxy, and verify it against its `sha256`. A download network failure returns `download_connection_failed`, `download_timeout` (no data received for 120 seconds in a row) or `download_interrupted`, with `next_action` set to `check_host_network`. When proxy variables are set and Node does not use them, `message` explains how to enable them. Check the host's download network first, then retry `download`, and avoid rebuilding the Cage configuration again and again.

| Platform | Installation and verification |
| --- | --- |
| macOS | Mount the DMG read-only, check the app signature and the Gatekeeper result, then place the app in the Applications folder following the [installation guide](installation.md). Before updating, save tasks and stop the old environment. Keep the old app so it can be restored, and roll back the app files if the installation fails. Do not remove quarantine attributes or turn off system checks to continue the installation. |
| Windows | Check the signature status of the downloaded package. Run the installer in an installation context authorized by the user. `/S` supports silent installation. An existing custom installation directory follows the installation record. System security prompts, enabling "Windows Hypervisor Platform" and restarting may need the user. |
| Linux | Run `sudo apt-get install -- /absolute/path/Cage-version-linux-amd64.deb` in a permission context the user has authorized, and let the package manager check dependencies. The public command name is `claude-cage`. |

Installing, updating and uninstalling only handle app files. Keep `.claude-cage`, the data directory the user specified, shared projects and the persistent VM disk. When an existing account shows the create screen again, first check `config_path` against the original data location. Do not create a replacement account or initialize the old data directory. A successful download and an installed app are two different states. After installation, verify the real CLI file and `agent capabilities` before you start configuring.

When you build or package from source on Windows over SSH, the process is in session 0, the workbench self-test cannot create a window, and the build script stops at the start. Run it in a desktop session where the user is signed in, or in a one-time scheduled task with interactive logon, and write the output to a log file so the result can be read. For a scheduled task example, see [Building from source on Windows](../windows.md#building-from-source-on-windows).

## Full order of the first setup

First make clear which directory may be shared. The agent can probe host conditions and propose choices based on the report. It cannot accept licenses for the user, weaken exit rules or authorize host directories that were not specified.

```sh
cage agent capabilities
cage agent doctor
cage agent init
cage agent service.start
cage agent call account.status
cage agent host.inspect
```

`init` only creates the missing default configuration. An existing valid configuration is kept, and a damaged one is reported as an error. `cage agent service.start` starts the missing local control service, reuses an existing service of the same build and reports an error for a mismatched build. The virtual machine keeps its state at this point, and the agent can call `environment.start` after finishing the configuration. When the user runs `cage start` in the host terminal, the local virtual machine is started as well and the command waits until the environment is ready. `doctor` only reads the current state. [Host terminal commands](workbench.md#background-service-and-environment)

`service.start` inherits the permissions and sandbox context of the calling process and cannot run outside the caller's sandbox. In a restricted agent sandbox, allowing writes to the Cage configuration directory alone is not enough to call the system virtualization interface or run a virtual machine. If the agent runs in a restricted sandbox, start the native Cage desktop app in the host's regular environment so the background service runs outside the sandbox, then let the agent connect to it. `host.inspect` is a local probe run inside the current CLI process: in a restricted macOS sandbox, reading `kern.hv_support` may return a permission error (such as `Operation not permitted`). This only means the current calling context is not allowed to detect it. It does not mean the host lacks virtualization or that the native desktop backend already running is unusable. Do not trigger a rebuild or reinstall or conclude the host is incompatible because of it. Run `sysctl kern.hv_support` in a regular terminal to check, or judge the state from `status` and `guest.options` of the running native backend (`available: false` from `guest.options` also reflects whether the current environment is ready, not the result of hardware virtualization detection).

If the account exists and is unlocked, continue to the next step. Otherwise, have the user create or unlock it in Cage. If the user chooses to provide the password through the agent, call `account.create` or `account.unlock` with the private input format below. Command-line arguments do not accept passwords. Account creation only applies to a truly blank profile.

```json
{"username":"the name the user chose","password":"the password the user provided","confirm_password":"the same password"}
```

```sh
cage agent call account.create --input /private/path/account.json
cage agent call account.unlock --input -
```

`--input -` reads one complete JSON object and then waits for EOF. `call` reads input only through `--input`. Without `--input`, standard input is not read, and if standard input already holds data, `invalid_input` is returned and the call does not run with empty input. The agent should pass credentials through the child process's standard input, or use a temporary file with restricted access and clean it up promptly. Do not write sample values with passwords, subscription links or node keys into shared logs, commit history, chat echoes or shell history. This interface is for agents authorized by the user and running under the same operating system account on the host, with the same permissions as the local workbench. It is not a restricted remote interface for untrusted plugins.

### Import a proxy and confirm the exit

Read `proxy.status` first. Old nodes with a `blocked_reason` have to be migrated: import the real relay and the final exit, apply the new chain explicitly with `proxy.route`, and check the exit and the check results. Other saved, usable sources can be reused. The first import supports Clash/Mihomo configurations with `proxies` or `payload` and supported v2rayN plain-text node share links. A node address in Cage must point to a specific proxy server. For the migration steps, see [Migrate an existing proxy chain to Cage](network.md#migrate-a-proxy-chain-from-the-original-client-to-cage).

```json
{"name":"My proxy","url":"https://the-user-subscription-url","interval_hours":0,"host_download":true}
```

```sh
cage agent call proxy.import --input /private/path/subscription.json --wait 2m
cage agent call proxy.status
```

`host_download:true` explicitly allows the host to download this subscription over the network and is used only to fetch the subscription. The environment does not get a direct-connection fallback from it. When a Cage proxy already exists, you can omit it so the subscription goes through the existing proxy. Do not extract subscriptions automatically from the host's browser, proxy software or the credential files of other agents.

When importing from a local YAML file, the CLI still takes JSON, with the YAML text in the `content` field. You can read the private file with Node.js and pipe it in directly, so the node content does not end up in command-line arguments:

```sh
node --input-type=module -e '
import { readFileSync } from "node:fs";
process.stdout.write(JSON.stringify({
  name: "My proxy",
  content: readFileSync(process.argv[1], "utf8")
}));
' /private/path/nodes.yaml |
  cage agent call proxy.import --input - --wait 2m
cage agent call proxy.status
```

For the node content, use the [complete SOCKS5 YAML example](network.md#migrate-a-proxy-chain-from-the-original-client-to-cage) in the network guide or the user's own compatible configuration. Do not pass a YAML file directly as the JSON input of `--input`. Use one of the two import methods, so the source is not created twice.

`proxy.import` must have `name` (1–100 bytes) and either `content` (the whole configuration or the share link text) or `url` (an HTTPS subscription link). It does not import by `id`: the host configurations listed by `GET /api/proxy/local-configs` can only be imported in the Cage window on this computer, and the agent has to read the file the user specified and put it into `content`. When a field is missing, a field has the wrong type, there is an unknown field or the bundled proxy core is missing, the request returns 4xx right away with the field or reason and no job is created. Whether the source or node ID exists and whether the configuration passes core validation is still decided by the job result.

Choose the exit the user asked for from the returned sources and node list. Do not treat the first node in the subscription as an exit the user has agreed to.

```json
{"node_id":"node ID returned by proxy.status"}
```

```sh
cage agent call proxy.select --input /private/path/selection.json --wait 2m
cage agent call proxy.status
```

`proxy.select` accepts only `node_id` (and optionally `port`). The request body may carry `"action":"select"` matching the path, and other values are rejected. Proxy chains use `proxy.route` with the input `{"node_ids":["entry ID","final exit ID"]}` (a fixed chain of single nodes) or `{"hops":[{"relay":{"strategy":"fallback"|"url-test","source_id":"source ID"|"node_ids":["relay 1","relay 2"]}},{"node_id":"final exit ID"}]}` (non-exit relay hops can use an automatic switching group; `node_ids` and `hops` cannot be passed together, and the final exit must be a single fixed node), in order from entry to exit. Passing a single node is the same as `proxy.select` and keeps the `dialer-proxy` relay that the node carries in the subscription. `route_hops` in `proxy.status` returns the structured route, the number of candidates and `active_node_id`, the relay node in effect right now. `proxy.select` always replaces the route with the single selected node: an existing chain is cleared, and the selected node may be one that was in the chain. When the node is invalid, or configuration validation or core startup fails, the original route is kept. The network check after the route is saved may still fail, so go by the current route returned by `proxy.status`. To keep or rebuild a multi-hop chain, call `proxy.route` again. Update a subscription with `proxy.refresh` and the `id` of an existing source. A local source has no subscription link, so `proxy.refresh` also needs new `content`, and node IDs, the selection and exit rules are kept by node name. `proxy.edit-node` takes the source `id`, `node_id`, `server` and `server_port` and changes only the address and port of a local node. `proxy.import` creates a source every time and must not be retried blindly.

Switching only the node or the proxy chain (including across countries) keeps the running environment and terminals. Old network connections and the check authorization are revoked, and internet access is restored only after a full check passes. Turning on the built-in proxy for the first time, changing the proxy port or changing environment settings may still need an environment restart.

If the operation says "The proxy node was saved, but internet access is not back yet", first confirm the current node with `proxy.status`, then run `network.check`. The check syncs the saved proxy configuration that allows hot switching, and there is no need to reopen the app or end background processes by hand. If it clearly says that changed environment settings need a restart, save the work in the terminals first, run `environment.stop`, and when it is done run `environment.start --wait 8m`. Quitting and reopening the app or restarting the workbench service does not replace stopping and starting the environment.

A successful `proxy.import` means the node format and the core configuration passed validation. After applying the node, read the full settings with `settings.get`, then pass the settings object to `settings.probe`, which sends a real HTTPS request through the selected proxy, and check the exit IP and location it returns. Report import validation, actual connectivity and exit verification separately. Another proxy client working on the host or the core process running does not replace actual exit verification. After the environment starts, you still need to check `network.check` and the current network authorization as described below and confirm that paths such as the terminal and browser pass the check.

If a VLESS + TCP + REALITY node reports `REALITY authentication failed` after passing syntax validation, compare the original client and server parameters first, then check `reality-opts.support-x25519mlkem768` following the [REALITY troubleshooting steps in the network guide](network.md#vless-reality-handshake-fails). Change only this one option as the node requires, import and apply again, and repeat the same HTTPS and exit verification; do not rewrite all REALITY nodes in bulk, turn off certificate verification or bypass the exit rules. Node addresses, UUIDs, public keys, short-ids and raw logs should stay in private troubleshooting material.

### Prepare the environment and open a project

```sh
cage agent call guest.options
cage agent call storage.get
cage agent call resources.get
cage agent call settings.get
```

The local environment is fixed to Debian 13. `guest.options` returns the available systems and the installation state that can be resumed. For download size, disk and host conditions, see [Debian environment](guest-systems.md). Cage does not copy host accounts or personal files. An existing environment should continue its original installation.

When you first need a different storage location, use `storage.set` before installation, with the inputs `directory`, `previous` and `migrate`. The last two come from the `directory` and `has_environment` returned by `storage.get`. Migrating an existing environment stops tasks and keeps a backup, so save your work first. Use the `allocation` object of `resources.set` for resource settings. After saving changes, call apply resources with `{}`, which restarts the environment. Container resources are managed by the server deployment.

Send only the settings that need to change, and preflight before applying. browser_home_url is saved separately through browser.preferences.set, and environment settings are submitted separately. Unspecified fields are kept, including the IP, country and city baselines not specified in the exit rule object. `null` is not used to clear a field. When changing the static IP baseline hits a live exit sampling timeout or a proxy connection failure, by default nothing is saved and the message clearly says that the static IP baseline was not saved (the job's `recovery` is `static-ip-draft-available`). To save a non-mainland static IP baseline offline for later verification, pass `save_static_draft: true` explicitly. The backend then saves only a draft and keeps internet access off, and access is not allowed until the live exit, country and isolation checks all pass.

```json
{"patch":{"auto_timezone":true,"auto_language":true},"dry_run":true}
```

```sh
cage agent call settings.patch --input /private/path/settings-check.json
# When applying, change dry_run to false, then submit the same patch.
cage agent call settings.patch --input /private/path/settings-apply.json --wait 2m
cage agent call environment.start --input /private/path/guest-choice.json --wait 30m
```

For an existing environment, `environment.start` needs no input. For the first creation, pass `{"guest_system":"debian-13"}`, and the available systems are those in `guest.options`. When `macos` or `windows-11` is passed, or the data directory still holds their installation records, the request is rejected with the reason and the existing data stays unchanged. `abandoned_guests` in `status` lists which old systems still have data in the data directory. If the desktop window is in the first-run guide (`initialization.status` returns `desktop_active: true`), calling `environment.start` through the agent returns `state_conflict` right away to avoid a conflict with the desktop guide. When the user has agreed that the agent continues, call `initialization.set` with `{"action":"release"}` to release the desktop guide, without quitting the Cage window (quitting locks the local account). After that the guide page only follows the installation progress, and when the user starts the installation again in the window, the guide is taken over again. When a request is interrupted, check the installation state first, then decide the next step.

When a step that the user has to complete comes up, report exactly what has to be done and the command to query after resuming. Do not hide waiting for the user behind endless retries. Installation progress is in the job's `setup_progress`. Check `prepared`, installation finished, running and network access separately.

```sh
cage agent call status
cage agent call initialization.status
cage agent call network.check --wait 5m
```

Judge availability from `status.ready`, `vm_running` and the network check and authorization for the current configuration in `safety` together. `status.network_open` says whether the current authorization still allows the virtual machine's internet access, `status.network_paused` says the user paused networking manually, and `proxy.status.network_open` only says whether the proxy itself is ready. While internet access is not allowed, connections inside the virtual machine are refused, and `doctor` reports `network_paused`, `network_checking` or `network_closed` instead of `environment_ready`. `cage run`, `cage shell` and `cage claude` also say so on stderr. While networking is paused, respect the user's intent to pause and run `network.check` only when the user asks to restore networking. Finish the first-run guide with `{"action":"complete"}` of `initialization.set`, and the backend checks the environment and network state once more.

After a network change or a wake from sleep, the backend rebinds the physical network adapter when needed and checks the exit again. After a recovery task fails, the pending recovery state is kept, and it waits at least 15 seconds before trying again. After the environment is stopped, no more recoveries are queued, and internet access is not allowed automatically during a manual pause. The most recently saved check report does not replace a valid authorization for the current configuration and the current running instance.

Open a project with `project.open`: `{"workspace":"absolute path authorized by the user","add":true,"activate":true}`. It lets the environment access this directory, and changes affect the host files. Signing in to Claude's service is still done in the official tools inside Cage. This interface does not import host Claude credentials.

To remove an added project, use `project.remove` with `{"workspace":"path from the project list"}`. Sharing stops after the folder's terminals, running sessions and editor are closed; the original files and session history are kept. After removing the current project, switch to a remaining one; after removing the last project there is no current project.

By default the environment caches the names and attributes of project files, and changes made on the host become visible after at most 20 seconds. When you just changed a file on the host and need the environment to see it right away, call `project.refresh`, which takes no arguments.

## JSON results and asynchronous jobs

Except for the streaming `socket`, each command's stdout is a single JSON object. The NDJSON format of `socket` is described below. Format example:

```json
{"protocol":1,"version":"build version","config_path":"absolute config path","status":"accepted","data":{"id":"012345abcdef","kind":"start","running":true,"message":"Preparing…"}}
```

| Field or exit code | Meaning |
| --- | --- |
| `status: completed`, exit 0 | This read or sync operation completed, and the asynchronous job is confirmed successful. You still need to check the data to confirm that the environment and network reached the target. |
| `status: accepted`, exit 0 | The job was accepted and is still running. Save `data.id` and query it. |
| `status: error`, exit 1 | The operation failed. Check the stable `error.code`, `message`, `next_action` and `retryable`. |
| Exit 2 | Command or input error. Correct it before submitting again. |
| Exit 3 | The user must unlock or complete authorization. |
| Exit 4, `wait_timeout` | This wait ended, and the background job may still be running. Query the original job to avoid submitting it again. |

```sh
cage agent job 012345abcdef
cage agent job 012345abcdef --wait 30m
```

`--wait` is a bounded wait from 0 to 24 hours. Without it, the command returns immediately. Waiting or a client disconnect does not cancel the job. Each job records who started it in `initiator` (`agent`, `desktop` or `setup`). The backend keeps only the most recent job and the previous job it replaced. Older records are lost, and a restart may lose records too. When a job that is still running is stopped or canceled, the original job returns `job_canceled`, `canceled_by` gives the source of the cancellation (`agent`, `desktop` or `setup`), and `superseded_by` gives the id of the job that replaced it, which you can use to query the result of the stopping job and decide whether to retry. After `job_not_found`, `outcome_unknown` or a dropped connection, read `status` and the related configuration first and check the side effects. Do not take the success of another task as the success of the original one. `job_canceled` means cancellation only and must not be treated as completion.

`call` accepts only the names in `operations` of the capability list. `capabilities`, `doctor`, `init`, `service.start`, `host.inspect`, `routes` and `diagnostics` are top-level commands that run directly as `cage agent <command>`. Passing them to `call` returns `unknown_operation`, and `next_action` gives the matching top-level command. The input of a named call must be a single JSON object of at most 12 MiB. request supports raw binary file streams. Unknown commands and fields are rejected. `input_schema` in the capability list describes the allowed fields. The current platform, system state and field combinations are still validated by the backend. Error descriptions are masked, and normal results keep the original interface values. Passwords, cookies, pairing codes and other items the user can view can also be read by the agent after the same re-verification and permission checks pass. Handle them through a private pipe and avoid logging or echoing them by default.

## Locate problems and recover

First run `doctor` to check the configuration path, account and background. Then use `status`, `proxy.status` and `environment.versions` to find the failed stage. After a fix, repeat the matching query, and report recovery as successful only when the real state reaches the target.

| Stable error code or visible state | The agent's next step |
| --- | --- |
| `config_missing` | Check the user data location. Run `init` only for a true first use. The backend check also points to `init` in this case. After the configuration is created, run `service.start` and `account.create`. |
| `config_invalid`, `private_file_permissions` | Keep the configuration and disk, export diagnostics, and check the original files and permissions. Do not overwrite the whole profile. |
| `service_unavailable` | Check the actual CLI and path, then run the top-level command `cage agent service.start` (not `call service.start`) or open the Cage app. On failure, export offline diagnostics. |
| `authentication_failed` | The backend refused this session. Reopen the workbench from the Cage app and retry. `service.start` reuses the existing backend and cannot restore the session. |
| `controller_mismatch` | Use the CLI from the same app as the running backend. Updates require saving and stopping existing tasks. The agent does not take over automatically. |
| `config_path_mismatch` | The backend in the same directory uses a different configuration file name. Switch to the absolute configuration path of the original backend, and keep all existing files. |
| `account_missing` | This configuration has no account yet: the user creates one in Cage, or you call `account.create` with private input. Do not call `account.unlock`. |
| `account_locked` | The user unlocks in Cage, or calls `account.unlock` through private input. |
| `proxy_core_missing` | The bundled proxy core is missing, and `core_error` in `proxy.status` gives the expected location. Proxy import, selection and restart return `state_conflict` right away. Reinstall the full app. For a source build, run `make cage-core` on macOS and Linux, and use `scripts/build-windows.ps1` on Windows. |
| `request_rejected`, `invalid_input` | Read this build's capabilities and error descriptions, then correct the field or the node/source ID. Do not repeat the original request. |
| `state_conflict`, `service_busy` | Read the current job and system state. If a job is in progress, wait for it to finish. |
| `unsupported_operation` | Check the capabilities of the current platform and use the guide for the matching version. |
| `job_failed` | Keep `data.error` and the sanitized job log, and check the current configuration, source availability, space and host conditions. |
| `outcome_unknown`, `job_not_found` | Read the actual side effects. Proxy import, installation and migration must not be submitted again blindly. |
| Internet access not allowed, or a check failed | Check the selected proxy, the path, exit rules, time and location. If it keeps failing, keep internet access off. After the user authorizes it, you can switch nodes or recheck, but do not automatically switch to a direct connection or lower the rules. |
| `user_action_required` | Continue through the same native bridge. When the system asks for biometric authentication or administrator confirmation, query the original state after the verification is done. |

```sh
cage agent diagnostics --output /absolute/path/new-cage-diagnostics.zip
```

Diagnostics export can collect host logs even when the backend is unavailable, and it tries to add environment information when it can connect. Use a new output file name, and existing files are kept. The diagnostics bundle goes through the existing masking, and the user still decides before sharing. Do not automatically upload raw configuration, subscription addresses, keys, account files or virtual machine disks as diagnostic attachments.

Use `environment.update` to update components and `environment.tools` to update tools. Both can be tracked through the job interface. `environment.stop` ends active tasks in the environment, and keeps the disk and sign-in data. App upgrades, cross-version rollbacks and uninstalls still follow the [maintenance and data guide](maintenance.md), using the installer and system package manager as the entry points.

When `status.can_restore:true`, `settings.restore` can restore the last saved settings and restart the environment. This interrupts existing tasks, so save your work first. When the configuration file itself is damaged, the path is wrong, or the account cannot be read, keep the original file and check the backup first. A restore command cannot replace locating the data.

## Results to deliver to the user

When done, say in a few sentences: the version and path actually installed, the configuration used, whether the proxy was applied, whether the environment is running, whether the network check passed and whether the project is connected. List the authorizations and sign-ins the user has to complete and the scope not yet verified. When only a download, a simulated request or a single-platform compile was done, report each as such, and do not present it as a full installation or as tested successfully on three platforms.

## What users and agents can operate

Named operations are shortcuts for common configuration. The general `request` accesses the same HTTP API as the interface, `socket` connects to the same WebSocket, and native operations are run by the existing bridge of the actual desktop window. Both entry points use the same account permissions, password re-authentication, project authorization, network thresholds and platform capabilities. After the user authorizes an agent to complete setup, Cage does not add another product confirmation round just because the caller is an agent. Touch ID, administrator authentication and similar system requirements still apply.

### Choose a target first

| Scope | Target |
| --- | --- |
| `local`, default for the full app | The local workload for the explicit config_path. It is fixed to this computer and does not follow SSH switching. |
| `desktop` | The desktop connection configuration, SSH hosts, local trust and native window queue of the full app. Requires the desktop connection service to be running. |
| `selected` | The environment currently selected in the full app's desktop. Must include `--connection`, with the value taken from client.context.connection_id. Old generations are rejected after switching. |
| `client`, default for the lightweight client | The connection service of the lightweight client. Business requests must include the current `--connection`. Connection management requests can omit it. |

For the full app, `--config` still refers to the original main configuration, and the desktop scope locates the corresponding desktop-entry service. The lightweight client uses the CLI from its own installer package, and its default configuration is `~/.claude-cage/client/config.json`. When a desktop window is needed, the agent can open Cage the normal system way and then continue with interface operations. The user is not required to open the window by hand.

```sh
cage agent call client.context --scope desktop
cage agent routes --scope desktop
cage agent call settings.get --scope selected --connection current-connection-generation
```

`capabilities` returns named operations and the actual input types offline. `routes` reads online the routes that the current listener actually registers, and newly added interface APIs enter the list automatically. The platform and environment state still decide whether a route is currently available. Patterns with `{id}` / `{action}` must be replaced with actual values.

### Configuration capability reference

| What users can do | The agent's equivalent entry |
| --- | --- |
| Name, avatar, password, lock, sign out | account.profile: username/avatar; account.password: old_password/password/confirm_password; account.lock/logout/suspend. |
| Local trust, remembered sign-in, password protection | desktop scope client.trusted-login: action is resume/enable/disable/protect, with password and connection_id provided by the same rules. For a brand-new configuration, first register a user name and password with account.create. |
| Touch ID and quick sign-in | native.submit with accountDevice, where operation is status/enable/disable/unlock and kind is automatic/biometric. Device keys are managed by native secure storage. Operations that Windows/Linux do not support return the same limits as the user interface. |
| Appearance, fonts, color schemes, custom themes | appearance.get/set reads and writes the full object. appearance.codex reads the local Codex appearance for import. Unchanged fields are kept after reading. |
| Exit location detection, speed test, connections and logs | settings.probe takes the full settings draft. proxy.delay takes node_id to test one node and returns `delay`, or takes node_ids (at most 300, 4 at a time) for a batch test and returns per-node `results` (`delay` on success, and on failure an `error` that tells apart not loaded, timeout and upstream failure) and the fastest usable node `best`. A batch test does not change the current selection. To switch, call proxy.select with `best`. proxy.connections/logs. dry_run only validates statically. |
| Reselect the system before installation starts | guest.reselect takes guest.options.pending.id as input, and is still constrained by the original installation state. |
| Claude accounts, usage limits, groups, enable and disable, scheduling and ordering | claude-accounts.get/change. Actions and field types come from capabilities. Business actions are the same as in the interface. |
| Password vault | vault.get lists metadata. The action of vault.change is save/delete/unblock/reveal. reveal still needs account_password, and returns the real password after re-verification. vault.browser provides page filling and saving. |
| Phone pairing | mobile.get/pair/remove. For a self-hosted relay, input admin/relay. The pairing result is a private invitation code. |
| Tailscale and SSH public keys | tailscale.get, and install/connect/login/disconnect/logout/control-server/add-key/remove-key. The field for a self-hosted control server is control_url (an empty string restores the official one), and the public key field is key. |
| Browser home page | browser.preferences.get/set. set updates the browser immediately, keeps the old value on failure, and the length limit matches the interface. When settings.patch changes only the home page, it reuses the same save flow. |
| Cookies, permissions, extensions, favorites | browser.cookies/settings/extensions; favorites.get/change. The mode, scope, id and cookieKey of cookies are the same as in the interface. With mode set, give name, value, domain, path, secure, httpOnly, sameSite (Strict/Lax/None, optional) and expires (Unix seconds, omitted for a session cookie) in cookie, and a cookieKey means editing that entry. set only writes to the session and site of the site tab that id points to, with the same rules as the interface. partitioned is not supported yet and is rejected explicitly. value is sensitive data and should be passed through a private pipe. |
| SSH hosts and deployment, fingerprint checks, connection and switching | desktop scope client.hosts, client.hosts.create, client.candidate/commit/cancel/disconnect/local-stop. To update or delete a host, use PUT/DELETE /api/client/hosts/host-ID. The same connection generation, candidate, fingerprint and rules for keeping or removing local tasks are preserved. |
| Archived sessions, names, pinning, account switching | request accesses /api/cli/sessions and /api/cli/sessions/session-ID/{metadata,account,archive,restore,purge,open}. |
| File selection, theme import and export, app updates | native.submit calls the existing native actions such as chooseFolder, importTheme, exportTheme and appUpdate. System pickers and signature checks run as usual. |

### General requests and files

```sh
cage agent request GET /api/settings
cage agent request POST /api/browser/extensions/upload \
  --input /private/path/extension.zip --content-type application/octet-stream
cage agent request GET /api/diagnostics/export --output /absolute/path/new-report.zip
cage agent request DELETE /api/client/hosts/host-ID --scope desktop
```

JSON requests are passed through a private file or `--input -`. Binary requests use file streams and the correct Content-Type. Input size is constrained by the same production handler. The output gives http_status, content_type, the necessary recovery, and either the body or the path of the saved file. A valid 202 is kept. The output file is created exclusively, and an existing file is kept. Synchronous requests have a two-minute limit, and long installations are tracked through asynchronous jobs.

request returns the actual business response. The agent must still check error fields, job status and visible side effects. Collection paths in the interface list can carry the same query parameters. When a new feature has no named shortcut, use request directly. This difference does not limit the operating permissions of the user or the agent.

For WebSocket, use `cage agent socket /api/terminals/terminal-ID/stream`. Input and output are NDJSON. Each input line is `{"type":"text","data":"original protocol JSON string"}` or `{"type":"binary","data":"base64"}`. Output first sends `{"protocol":1,"status":"connected"}`, then the same frame objects, and at the end it outputs the standard command result. The handshake uses the same account, Origin and connection generation, and can carry existing messages such as terminal input, resizing and screen updates. Ctrl+C ends local viewing, and disconnecting does not stop the original terminal. Session credentials are held by the CLI.

### Native windows and client preferences

First get the actual connection generation from client.context, then submit a native action for the same window:

```json
{"connection_id":"current-generation","request":{"action":"accountDevice","operation":"status"}}
```

```sh
cage agent call native.submit --scope desktop --input /private/path/native.json
cage agent request GET /api/agent/native/returned-ID --scope desktop
```

The native queue belongs to the listener of the window where the current request is. Claiming and receipts need the window proof exchanged by the native startup bridge, and ordinary web sessions cannot take it over. The proof stays within the window and is not returned to the agent. A window claims only once. pending/running requires continuing to query the original ID. completed means a real receipt was received, and failed returns the native failure. After a connection switch, window closing or a lost receipt, the action is not replayed automatically. A request not claimed by a window within two minutes fails. After a record expires or is replaced by a later record, check the side effects first. Only operations that depend on a native window need the window to be open. Ordinary configuration can be called directly on the background.

The client's layout, volume and zoom use the WebView's existing storage. Submit `request.action:"clientPreferences"`, with operation get/set. For set, the values use the raw strings in the table below, and null restores the default. After a successful write receipt, refresh the current window so that the interface applies the change. Remote preferences are isolated by the same instance suffix.

| Logical key | Raw string encoding |
| --- | --- |
| cage-sidebar-collapsed | `true` or `false` |
| cage-browser-tab-layout | JSON string, for example `"vertical"`. In the outer JSON, the quotes must be escaped |
| cage-keyboard | `mac` / `native`, remote clients only. This computer uses settings.keyboard |
| cage.audio | JSON object, for example `{"muted":false,"volume":0.5}` |
| cage-desktop-zoom | 0.75, 0.9, 1, 1.1, 1.25, 1.5 |
| cage-active | Current tab ID |
| cage-tab-layout | JSON object returned by get that stores names, pinning and order per project |
| cage-recent-environment | `local` or the host ID |

Appearance goes through the persistent appearance interface, and the appearance in the WebView is only a cache. After saving, you can refresh through the native reconnect. Native actions continue to go to the existing receivers on the three platforms. When a platform does not support one, it returns the same unavailable result. An authorized agent can operate the authorization windows in the product. Biometric or administrator verification required by the system is still performed by the system.

Native device credentials and startup tickets are internal transport. The general request does not directly export wrapped keys such as device-enroll/device-unlock. These operations call the existing secure storage and biometric authentication through native.submit's accountDevice, keeping the same operating capability for the user.
