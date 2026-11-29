# Plugins

Cage's core approach is to keep the shell Claude runs in inside a lightweight local isolated environment, then let Claude use host or in-environment capabilities safely and under control through standard [MCP](https://modelcontextprotocol.io) plugins (safer than exposing SSH directly).

In Cage, **plugin = MCP + extension**, standing for "capabilities for Claude" and "customizing the Cage workbench". One plugin can have both:

| Purpose | What it does | In the manifest |
| --- | --- | --- |
| Capabilities for Claude (MCP) | Provides tools so Claude in the environment gets host or in-environment capabilities safely and under control | `contributes.mcpServers` |
| Customizing Cage (extension) | Adds your own sandboxed page to the Cage sidebar, extending the workbench interface and workflow | `contributes.views` |
| Running desktop apps | Installs and runs a vendor's official desktop app in the environment, following the latest version by default | `contributes.desktopApps` |

Tools are provided by a standard [MCP](https://modelcontextprotocol.io) server that communicates over standard input and output and can be written in any language. A page is ordinary HTML and runs in a sandbox. All community plugins work with Cage through the open plugin marketplace [cage-plugins](https://github.com/Lee-xeo/cage-plugins), decoupled from the main repository: the community keeps contributing MCP tools and page extensions in the marketplace, and the Cage maintainers focus on the isolated environment, the network and the workbench itself. For everyday installation, permission management and usage, see also the [Plugins and plugin marketplace guide](guide/plugins.md).

A plugin can run in two places, decided by `kind` in the manifest:

| `kind` | Where it runs | Good for |
| --- | --- | --- |
| `host` | Your computer | Needs the computer's own capabilities: screen, keyboard and mouse, host files and programs |
| `guest` | Inside the environment | Works only in the environment: viewing status, handling files in the environment, services installed in the environment |

## Usage

### Installing

Open "Plugins" in the sidebar, turn on the main switch first, then go to "Plugin marketplace" and choose a plugin to install. The marketplace content comes from the [cage-plugins](https://github.com/Lee-xeo/cage-plugins) repository: the app reads the index there, downloads the archive and installs it after checking the SHA-256. Reading and downloading use the computer's own network and follow the system proxy settings.

You can also install manually: put the plugin directory under `plugins/` in the configuration directory (by default `~/.claude-cage/plugins/<plugin name>/`), then click "Reload plugins" on the plugins page.

- **Preinstalled default plugins**: at setup the app automatically deploys the bundled default plugins (`cage-plugin`, the Plugin workshop, and `use-cage`, Control Cage). Their state is saved in `default-plugins.json` in the configuration directory (personal data, kept through upgrades and reinstalls). Default plugins can be disabled and uninstalled. After the user uninstalls one, later updates do not force it back, and it can be restored in one click in the plugin settings at any time. If its files were not changed locally, an app upgrade updates a default plugin smoothly and automatically (the old version is kept in `plugins-removed/`). When `cage-plugin` is synced into the environment, it uses a neutral directory name and carries a masked snapshot of the marketplace index for `search_plugins` to search. `use-cage` provides a narrow allowlisted interface through a one-time random token bound only to the host loopback address, does not touch shared directories, the network exit, plugin authorization or secrets, and its tool for enabling, disabling and reloading extensions has "Always allow" hard-coded off.
- **Draft review and installation**: a custom plugin draft submitted through `cage-plugin` is frozen in `~/.local/share/plugin-submissions/` inside the environment and is not written directly to `plugins/` on the host. Under "Drafts awaiting review" in the plugins sidebar of the workbench, the user can inspect every file read-only, confirm where it runs (`guest` or `host`), then convert, install and reload it in one click. When a plugin of the same name is overwritten, the old version is moved to `plugins-removed/` and the plugin's previous "Always allow" authorization is revoked.
- On uninstall or update, the original plugin directory is not deleted but moved to `plugins-removed/` in the configuration directory.
- Each plugin can be disabled on its own, including the built-in commands plugin. A disabled plugin does not start, its tools are no longer provided to Claude and its pages are no longer shown. The files stay in place.
- A host plugin's program starts with the same `PATH` as the terminal, so the manifest can use commands such as `python3`, `node`, `npx` and `uvx` directly. When the app is opened from the desktop, these commands are also looked up with the terminal's `PATH`. When the host lacks a runtime such as `uv`, `uvx`, `npx`, `node` or `python3`, the plugin details page shows the name of the missing program and where to install it, and after installing, "Reload plugins" makes it take effect.
- The files of an in-environment plugin are synced at startup to `~/.local/share/plugins/<plugin name>/` in the environment, and the program runs there. The manifest `plugin.json` is not synced.
- The plugin marketplace shows plugins by category, and a plugin declares its categories in `categories` of the manifest.
- For plugins based on open-source projects, "Upstream project" on the details page lists the project name, version, license and project address. The "Information" section also shows the runtime (`runtime`) and supported systems declared in the marketplace index. This information comes from the marketplace index and is for display only.
- Some host plugins in the marketplace (such as `blender`) get a pinned version of the upstream program through `uv` or `npx` at first start, so [uv](https://docs.astral.sh/uv/) or Node.js has to be installed on the host first. In-environment plugins such as the document and office ones reuse Python 3 or Node.js inside the environment, verify dependencies against locked hashes and need no extra runtime on the host.

### Authorization

Host plugins run on the computer with your user permissions and are not protected by the environment's isolation. You decide whether to let a call through, and the decision can be remembered:

- Before a call, a confirmation window shows the plugin, the tool and the arguments. You can refuse, allow just this once, or choose "Always allow".
- "Always allow" is recorded per plugin and covers all of that plugin's tools. The built-in commands plugin records it per project. Once remembered, you are not asked again, and it stays valid after the app restarts.
- Authorization can be viewed, granted and revoked under "Authorization and permissions" on the plugin details page, and after revoking you are asked for each call again right away. When installing from the marketplace you can also tick "Always allow its tools after installing".
- If a plugin update declares a permission you did not agree to originally, the authorization lapses automatically and you are asked again. Uninstalling a plugin clears its authorization too.
- Tool calls from a plugin's own page use the same authorization as tool calls from Claude.
- An in-environment plugin that declares no permissions is not asked about when called: it acts only in the environment that Claude can already operate.
- The confirmation window on Windows has only two buttons, allow and refuse. "Always allow" is set on the plugin details page. The built-in commands plugin is set per project on the details page, and only opened projects can be chosen.
- A confirmation window with no answer for 2 minutes is treated as a refusal.
- When the arguments exceed 4000 bytes or contain control characters or invisible formatting characters, no confirmation window is shown and the call is refused directly, even with "Always allow": such a request cannot be shown in full in the window. Write longer content to a file, then pass the file path to the tool.
- On Linux, showing the confirmation window needs `zenity` or `kdialog`. When neither is present, every call that needs confirmation is refused.
- Deleting a plugin directory by hand does not clear the authorization, and a plugin of the same name installed later keeps the original authorization. Only uninstalling on the plugins page clears it too.

Authorization records are saved in `host-grants.json` in the configuration directory. They are personal data and are kept when the app is updated or reinstalled.

### Settings and secrets

A plugin can declare in its manifest settings that you need to fill in, such as a service address or an access token. A plugin that declares settings has an extra "Settings" tab on its details page:

- When a required setting has no value, the plugin is listed as usual with the status "Setup needed" but does not start. It starts automatically after you fill it in and save.
- After saving, the plugin restarts and the new value takes effect at the next start. Values are handed to the plugin's program as environment variables and are not written on the command line.
- Settings of the secret type are stored encrypted with your Cage account in `plugin-secrets.json` in the configuration directory. After saving they are not shown again and can only be replaced or cleared. Other settings are saved in `plugin-settings.json`.
- Secrets cannot be read while Cage is locked: plugins that use secrets stop and restart automatically after unlocking. Secrets cannot be saved while locked either.
- In-environment plugins can receive secrets too, but the secret leaves this computer, and other programs running as the same user inside the environment (including Claude) may be able to read it. Each time before a secret is saved for an in-environment plugin, you have to confirm this risk in a confirmation window.
- When a plugin is uninstalled on the plugins page, its settings are cleared too. Deleting the plugin directory by hand does not clear the settings.

## Development

### Directory

```
my-plugin/
├── plugin.json      Manifest
├── i18n.json        Descriptions in several languages (required for the plugin marketplace)
├── icon.svg         Icon, optional
├── server.py        MCP server
└── view/            Pages, optional
    ├── index.html
    ├── app.js
    └── style.css
```

The directory may contain only regular files and folders, no links. This is checked when installing from the marketplace, syncing to the environment, reading files for pages and reading icons. A host plugin put in by hand is not checked for this, but should not contain links either.

### Manifest `plugin.json`

```json
{
  "name": "system-status",
  "displayName": "System Status",
  "version": "0.1.0",
  "description": "Shows processor load, memory and disk use.",
  "icon": "icon.svg",
  "engines": { "cage": ">=0.2.0" },
  "kind": "guest",
  "permissions": [],
  "categories": ["system"],
  "contributes": {
    "mcpServers": [
      { "id": "status", "command": ["python3", "server.py"] }
    ],
    "views": [
      { "id": "status", "title": "System Status", "icon": "icon.svg", "entry": "view/index.html", "server": "status" }
    ]
  }
}
```

| Field | Required | Description |
| --- | --- | --- |
| `name` | Yes | Lowercase letters, digits and hyphens. Must be the same as the directory name, at most 40 characters |
| `displayName` | No | The name shown in the interface. `name` is used when omitted. At most 80 characters |
| `version` | Yes | The version number in the form `1.2.3`. The packaging script checks the format when publishing |
| `description` | Yes | A one-sentence description, cannot be empty |
| `icon` | No | A PNG or SVG image inside the plugin directory, at most 256 KB. A missing or oversized file is not an error, it is just not shown |
| `engines.cage` | Yes | The app version needed: `>=X.Y.Z`, or `^X.Y.Z` (from that version up to the next incompatible version). When it is not met, the plugin is listed but does not start |
| `kind` | Yes | `host` or `guest`, see above |
| `platforms` | No | Host plugins only: the supported systems `darwin`, `linux`, `windows`. Omitting it means all are supported |
| `permissions` | Yes | What the plugin does. It must be stated, with an empty list when there is nothing. Possible values: `files` (read and write files), `commands` (run commands), `screen` (view the screen), `input` (control the keyboard and mouse), `network` (access the network). An in-environment plugin only needs to declare capabilities that leave the environment |
| `categories` | No | The categories the plugin belongs to in the marketplace, at most 3, see the table below. Needs `engines.cage` of at least `0.2.0`: earlier apps do not know this field and reject the whole manifest |
| `contributes` | Yes | What the plugin provides, see below |

The manifest cannot have other fields, and the same goes for nested objects. Field names are case-sensitive.

Possible values of `categories`:

| Value | Category |
| --- | --- |
| `desktop` | Desktop control: screen, keyboard and mouse, windows |
| `developer` | Development |
| `system` | System and status |
| `network` | Network |
| `files` | Files |
| `productivity` | Productivity |
| `example` | Example |

When the app meets a category it does not know, it keeps it but does not show it, so categories added to the marketplace later do not make older apps reject the plugin. This applies only to category values: the `categories` field itself is known only from 0.2.0 on, and a plugin with `engines.cage` below `0.2.0` that uses it shows as compatible in earlier apps but fails at installation because the manifest contains an unknown field. Plugins published to the marketplace can use only the values in the table above.

`contributes.mcpServers[]`：

| Field | Description |
| --- | --- |
| `id` | Lowercase letters, digits and hyphens, unique within the plugin, at most 40 characters |
| `command` | The program and its arguments. A program with a path is resolved from the plugin directory. For one without a path, a file of the same name in the plugin directory is used when it exists, otherwise it is looked up on `PATH`. Arguments can use the `${PROJECT_DIR}` placeholder, which is replaced at startup with the currently open project directory (the host path for host plugins, the mount path inside the environment for in-environment plugins; the executable name itself is not replaced). When the project changes, only plugins that use this placeholder are restarted in the background, and other plugins and their calls in progress are not affected. When the current project is not a folder shared from the host (no project open, the environment's default directory and so on), such plugins do not start and show the reason, and they do not use another project's directory |

Currently each plugin can have at most one MCP server. A plugin that lists several servers is listed with the reason but does not start.

A host plugin's program inherits the app's environment variables, but not the app's own variables. An in-environment plugin's program gets only `HOME`, `USER`, `LOGNAME`, `SHELL`, `PATH`, `LANG`, `LC_ALL` and `TZ`. Both kinds of plugins also get the values set in `contributes.settings`.

`contributes.settings[]` (needs `engines.cage` of at least `0.2.0`, at most 20 items):

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Lowercase letters, digits and hyphens, unique within the plugin, at most 40 characters |
| `title` | Yes | The name shown in the form, at most 80 characters |
| `description` | No | The description shown below the name, at most 500 characters |
| `type` | Yes | `string` (text), `secret` (a secret, stored encrypted and not shown again), `boolean` (a switch, with the value `true` or `false`) or `choice` (one of `choices`) |
| `env` | Yes | The name of the environment variable handed to the program: starts with an uppercase letter, contains only uppercase letters, digits and underscores, at most 64 characters, unique within the plugin. It cannot be `HOME`, `USER`, `LOGNAME`, `SHELL`, `PATH`, `LANG`, `LC_ALL` or `TZ`, and cannot start with `LD_` or `DYLD_` |
| `required` | No | When `true`, a plugin without a value does not start |
| `default` | No | The value used when the user did not fill anything in. A secret cannot have a default. A switch can only be `true` or `false` and is `false` without a default. A choice must be one of `choices` |
| `choices` | Required for the choice type | The possible values, 1 to 20, all different, each at most 80 characters |

A value is at most 8192 bytes and cannot contain a line break or NUL. For a setting that has no value and is not required, no environment variable is set.

```json
"settings": [
  { "id": "url", "title": "Server address", "type": "string", "env": "NOTES_URL", "required": true },
  { "id": "token", "title": "Access token", "type": "secret", "env": "NOTES_TOKEN", "required": true }
]
```

The values for an in-environment plugin are written at startup through SSH standard input to a temporary file `~/.local/share/plugins/<plugin name>.env` in the environment that only that user can read. The start script reads it and deletes it immediately, and the values do not appear on the command line or in process arguments.

`contributes.views[]`：

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Lowercase letters, digits and hyphens, unique within the plugin, at most 40 characters |
| `title` | Yes | The name shown in the sidebar and the title, at most 80 characters |
| `entry` | Yes | An HTML file inside the plugin directory. The page can load only files in the folder it is in |
| `icon` | No | Same format as the top-level `icon`. The sidebar currently shows the plugin's top-level icon, and this field is reserved for later |
| `server` | No | The `id` of the MCP server the page can call. Omitting it means a purely static page |
| `openUrls` | No | The address patterns the page can ask to open, see below |
| `presentation` | No | How it is shown: `page` (default, opens as a separate workspace page) or `floating` (a draggable, collapsible translucent frosted-glass window floating over the workbench). Needs `engines.cage` of at least `0.2.1` |
| `width` | No | Only with `presentation: "floating"`: the initial width of the floating window (CSS pixels, range `220`–`720`). Needs `engines.cage` of at least `0.2.1` |
| `height` | No | Only with `presentation: "floating"`: the initial height of the floating window's content area (CSS pixels, range `100`–`720`). Needs `engines.cage` of at least `0.2.1` |

File paths in the manifest are at most 200 characters.

How to write `openUrls`:

- The scheme is `https://` with an explicit host name, or `http://127.0.0.1` or `http://localhost`. `https://localhost` is not valid.
- A path is required, at least `/`: `https://example.com` is not valid, write `https://example.com/*`.
- The port can be a number or `*`. Without a port only the default port matches, so `http://localhost/*` matches only port 80, and a local service usually needs `http://localhost:*/*`.
- The path can use `*` only at the end. Matching compares the query string too, so to allow addresses with a query string the path has to end in `*`.

`contributes.desktopApps[]` (in-environment plugins only, needs `engines.cage` of at least `0.2.1`, at most 4):

A plugin can have Cage install and run a vendor's official desktop app in the environment, opened from the sidebar and shown in its own view like Claude Desktop. The plugin only describes **where to get the latest version and how to start it**. The steps that need administrator rights (download, signature verification, install, update, uninstall) are all done by Cage, and the plugin's own program does not get administrator rights. Installing and "Update app" fetch the latest app version the vendor has published at that time.

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Lowercase letters, digits and hyphens, unique within the plugin |
| `title` | Yes | The name shown in the sidebar and at the top of the app, at most 80 characters |
| `icon` | No | A PNG or SVG inside the plugin |
| `source` | Yes | Where the latest version comes from, see the table below |
| `command` | Yes | The program and arguments that start the app. For the `apt` and `deb` sources, write the absolute path where the package installs it (under `/usr` or `/opt`). For the `archive` source, write the relative path inside the archive |
| `schemes` | No | The link schemes the vendor uses to return to the app after sign-in, at most 4. When the Cage browser meets these links, it hands them to the running app. Reserved schemes such as `http`, `https` and `claude` cannot be used, and schemes cannot repeat those of other plugins |
| `packages` | No | Extra Debian packages the app needs, at most 40 |

The three forms of `source`:

| `type` | Fields | Install and update |
| --- | --- | --- |
| `apt` | `repository`, `suite`, `components`, `key`, `fingerprint`, `package` | Downloads `key` and checks it against the full 40-character uppercase fingerprint `fingerprint`, stopping on a mismatch, then installs `package` from the signed repository. When the vendor's package registers the same repository itself at installation, the vendor's registration is used, so apt does not refuse updates because of a duplicate registration |
| `deb` | `resolve`, `hosts` | Runs the resolver to get the address of the latest `.deb`, downloads it and installs it with apt |
| `archive` | `resolve`, `hosts` | Runs the resolver to get the address of the latest `.tar.gz` / `.tar.xz`, unpacks it into a new version directory, and switches only after confirming that the start program exists. The previous version is kept. When the archive has a single top-level folder, `command` is resolved from inside that folder |

The resolver `resolve` is a separate `.py` or `.sh` file inside the plugin (it can take arguments). It runs as the regular user inside the environment with clean environment variables, its first argument is the processor (`amd64` or `arm64`), and it has to print one JSON object to standard output within 90 seconds:

```json
{ "version": "2.35.0", "url": "https://dl.example.com/2.35.0/linux-arm/App.tar.gz", "sha256": "optional, 64 hexadecimal characters" }
```

`url` must be `https`, and the host name must be one of the official download sites listed in `hosts`. When the vendor publishes a checksum, give `sha256` as well.

During the installation and update of a desktop app, the maintenance proxy checks the target host of each request. By default only built-in maintenance domains such as the Debian repositories, GitHub and `downloads.claude.ai` are allowed. Setting `source.hosts` only constrains the installer address returned by the resolver and does **not** allow it through the maintenance proxy automatically. If a plugin accesses additional vendor sites (for example Codex and Antigravity), only a plugin whose content exactly matches the version Cage has reviewed can access those sites over HTTPS 443 during this installation or update.

#### Checks before publishing when adding or updating a desktop app plugin

When you add a `contributes.desktopApps` plugin, or make **any file change** to a reviewed desktop app plugin (including only replacing an icon, changing a translation or raising the version number, all of which change `hostbridge.PluginDigest`), every check below has to be completed, so that after the plugin is published users do not hit a 403 from the maintenance proxy at the "Download and install" stage or break the installation of other software:

1. **Sync the digest and the allowed domains in the main program first, then publish the plugin and align `engines.cage`**:
   - First check the archive against the SHA-256 in the marketplace index, and review `plugin.json`, the resolver and every exact HTTPS 443 host name the actual download chain passes through (including HTTP redirects).
   - Compute the content digest of the unpacked plugin directory with `hostbridge.PluginDigest`, and update the digest and the exact host names in the [desktop app installation policy](../../internal/workbench/desktop_app_sources.go). Cage checks the local files with the same algorithm when an installation or update starts.
   - For earlier versions that were already distributed and whose content was reviewed, keep their digests in `reviewedDesktopApps`, so existing users who have not updated the plugin yet do not hit a 403 when they click install or update.
   - **Do not merge a plugin that depends on extra download domains into the plugin marketplace before the Cage version with the matching digest and allowed domains is released.** `engines.cage` in the plugin manifest must not be lower than the Cage version that actually contains this allow rule, so an older Cage does not install the plugin and then fail to download the app.
2. **An end-to-end installation through the real maintenance proxy is required (testing `curl` or `resolve.py` alone is not enough)**:
   - In an isolated Debian environment, go through "first download and install → update the app → reinstall after uninstalling" through Cage's real maintenance proxy, and check the signing key fingerprint, the package actually downloaded (including resuming a large package) and the executable permissions.
   - **Coexistence across apps and rollback on failure**: after installing an `apt`-type desktop app (such as Codex), install or update other desktop apps (such as Antigravity or Claude Desktop) or run other maintenance tasks, and confirm that the third-party `sources.list.d` entry is isolated and does not cause 403 warnings or failures in `apt-get update`. Also confirm that a first `apt` installation that fails midway does not leave a damaged `.list` file behind.
3. **Check desktop interaction and data retention**:
   - Verify app startup, window size sync (`resize`), the clipboard and file selection, the sign-in callback through custom `schemes`, and that the user's sign-in and configuration directory are fully kept after an update or uninstall.

The app runs with the home directory of the environment user and can use the shared projects. Its sign-in credentials are stored in a separate keyring. The app uses Cage's clipboard, file selection, upload and input method, and web pages it opens go to the Cage browser. Uninstalling deletes only the app files and the repository and key registered at installation. The sign-in, settings and projects stay in the environment.

#### Old format

A manifest without `contributes` is in the old format and keeps working. It is the same as a host plugin with one MCP server:

```json
{
  "name": "clock",
  "version": "0.1.1",
  "description": "Tells the current time on this computer.",
  "platforms": ["darwin", "linux", "windows"],
  "permissions": [],
  "command": ["python3", "server.py"],
  "icon": "icon.svg"
}
```

The old format cannot have `engines`, `kind` (other than `host`) or `activationEvents`, and can have `categories`. The old format cannot declare a version requirement, and an old-format manifest with `categories` cannot be loaded by apps before 0.2.0. Leave categories out when you need to stay compatible with those versions.

### Descriptions in several languages `i18n.json` and author attribution

The Cage interface shows a plugin's name and description automatically in the current interface language (the language code is matched exactly, then falls back by the primary language code, and without a match falls back to the English `displayName` and `description` in `plugin.json`).

Translations go into `i18n.json` inside the plugin directory (not into `plugin.json`, to stay compatible with earlier versions of Cage):

```json
{
  "zh-CN": {
    "displayName": "系统状态",
    "description": "在独立页面和 Claude 工具中展示当前环境的处理器负载、内存与磁盘使用情况。"
  },
  "zh-TW": {
    "displayName": "系統狀態",
    "description": "在獨立頁面與 Claude 工具中顯示目前環境的處理器負載、記憶體與磁碟使用情況。"
  }
}
```

- Each language entry supports `displayName` (optional, at most 80 characters) and `description` (required, at most 600 characters), and must not contain reserved words or control characters.
- When submitting to the official plugin marketplace [cage-plugins](https://github.com/Lee-xeo/cage-plugins):
  - `i18n.json` must fully cover all 15 interface languages of the original Cage (`zh-CN`, `zh-TW`, `ru`, `ar`, `fa`, `ko`, `es`, `my`, `be`, `ps`, `prs`, `am`, `so`, `ti`, `fr`). English, which this fork adds to `internal/uilocale/languages.json`, uses the `displayName` and `description` from `plugin.json`.
  - The plugin name and the contributor's GitHub user name have to be registered in `authors.json` in the root of the marketplace repository. The marketplace client shows "Cage official" for officially maintained plugins and the GitHub user name for community plugins.

### Naming and describing tools

The names, titles and descriptions of tools, and the names and descriptions of arguments and results, are all sent to the model, so describe only what the tool does. If they contain this product's name, or words that describe the runtime environment such as "virtual machine", "guest" or "VM" (including the Chinese words for them), the plugin is refused at load time. Tools meant only for pages are checked the same way. Results and error messages returned by tools are also handed to the model, so follow the same requirement there.

A tool name cannot repeat an existing tool. `run_command` and `command_job` are used by the built-in commands plugin. When two plugins have a tool of the same name, the one whose plugin directory name sorts first loads normally and the other fails to load.

### Prompts and slash commands (MCP Prompts)

The MCP capabilities of all enabled plugins are connected through one MCP server named `computer` to Claude Code in the environment, the default Claude Desktop and the numbered Desktop instances of multiple accounts.

- **Prompts a plugin brings**: if a plugin's MCP server declares the `prompts` capability (`prompts/list` and `prompts/get`), Cage aggregates and forwards these Prompts automatically. The reserved word rule above also applies to a Prompt's name, title, description, argument descriptions and the content returned at runtime. `commands` is reserved by the built-in commands plugin, and on a name conflict the plugin loaded later fails to load.
- **Automatic slash commands**: for a plugin that provides tools to the model but no Prompt of its own with the same name, Cage automatically generates an MCP Prompt with the plugin's name (with an optional `request` argument) for triggering that plugin's tools explicitly in a conversation. Plugins that provide only page tools (`visibility: ["app"]`) get no Prompt for the model.
- **How to call**: type `/mcp__computer__<command name>` in Claude Code (for example `/mcp__computer__clock` or `/mcp__computer__commands`), or in Claude Desktop pick a command under `computer` from the `/` or `+` menu of the input box. Tool execution still follows the existing authorization and approval boundary.

### Who a tool is for

By default a tool is provided to Claude and can also be called by the plugin's own page. To give it to only one of them, state it in the tool's `_meta.ui.visibility` (a field defined by MCP Apps):

```json
{
  "name": "disconnect",
  "description": "Leave the network.",
  "inputSchema": { "type": "object", "properties": {} },
  "_meta": { "ui": { "visibility": ["app"] } }
}
```

| Form | Meaning |
| --- | --- |
| Omitted, or `["model", "app"]` | Both Claude and the page can use it |
| `["app"]` | For the page only: it does not appear in Claude's tool list and Claude cannot call it. Good for actions that only the user should click |
| `["model"]` | For Claude only: the page cannot call it |
| `[]` | Nobody can use it |

This limit is enforced by the app and does not rely on the plugin behaving well. Tools for the page only do not take up a tool name and do not conflict with tools of other plugins.

### Pages

A page is shown in Cage's workspace and its entry is in the main sidebar. It runs in a sandboxed frame:

- It can run scripts, but has no workbench identity and cannot get any credentials.
- It can load only scripts, styles, images and fonts in the folder of the entry file. Scripts must be in separate files and cannot be written in the HTML. Styles can be inline, and images can use `data:` addresses.
- It cannot access the network, submit forms, nest another frame, or use Workers or `eval`. The data it needs comes from calling this plugin's tools.
- A page has no origin of its own, so `localStorage`, `alert`, `window.open` and the like are unavailable. To save state use `ui/setState`, to tell the user something use `ui/notify` or `ui/confirm`, and to open a URL use `ui/openUrl`.
- File types are recognized by extension: `.html`, `.htm`, `.js`, `.mjs`, `.css`, `.json`, `.txt`, `.svg`, `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.ico`, `.woff`, `.woff2`, `.ttf`, `.otf`, `.wasm`. Files with other extensions are not served to the page. A single file is at most 20 MiB.
- A page is closed when you leave it and loaded again the next time it is opened. Save what needs to be kept with `ui/setState`.
- A host plugin's page can call tools only in the app window on this computer (or in a desktop client authenticated over SSH). When the main switch for host plugins is off, pages of host plugins are not shown.

### Remote hosts and automatic sync

When Cage is deployed on a remote host (including cloud Linux containers and remote VM hosts) and connected over SSH from the desktop app:

- **Plugins running on the remote host**: the remote environment can run in-environment plugins (`guest`), headless command-line and development host plugins on the remote host (`host`) and the built-in `commands` plugin (which acts only on project directories opened on the remote host and does not touch directories reverse-shared by the client).
- **Automatic incremental sync**: after you connect to and unlock a remote host, the desktop app automatically syncs compatible local plugins to the remote (one-way and incremental: only compatible versions are added and upgraded, plugins installed separately on the remote are not deleted, and screen, keyboard and mouse plugins that do not support the target system or cannot be used on a headless server are skipped automatically). When an update overwrites a plugin, the old version is moved to `plugins-removed/` on the remote and kept. Local authorizations (`host-grants.json`) and secrets (`plugin-secrets.json`) are not synced automatically.
- **Approval dialogs come back to the local computer**: when the remote host needs confirmation, the approval request comes back to the current desktop app over the encrypted connection, and a native system confirmation window is shown on your computer that clearly names the remote host. Requests made while offline without "Always allow" are treated as refused.
- **Reverse sharing of local plugins**: plugins available only on the computer in front of you (such as `blender` and `desktop-control`) can be turned on explicitly per plugin under "Plugin settings → Share local plugins with the current remote" in the remote workbench. When on, tool calls from Claude in the remote environment come back through the SSH tunnel to a dialog on your computer for approval and execution. They are withdrawn right away, with nothing left behind, when the connection drops or the switch is turned off.
- **Extension page proxy**: sandboxed pages of remote plugins are proxied through the local gateway, which enforces a strict CSP and `sandbox allow-scripts` locally and does not pass remote cookies or policy headers through.

A page communicates with the workbench through `postMessage`, and the messages are JSON-RPC 2.0 objects. A page must call `ui/initialize` first.

| Method | Parameters | Result |
| --- | --- | --- |
| `ui/initialize` | `{"protocolVersion":1}` | `{"protocolVersion":1,"plugin","view","presentation":"page" or "floating","theme":{"scheme":"light" or "dark","tokens":{…}},"locale","state"}`. `locale` is the current workbench interface language |
| `tools/list` | None | `{"tools":[{"name","description","inputSchema"}]}` |
| `tools/call` | `{"name","arguments":{…}}` | The MCP call result: `{"content":[…],"structuredContent"?,"isError"?}`. A tool name is at most 200 characters |
| `ui/openUrl` | `{"url"}` | `{}`. The address must match `openUrls` in the manifest, is at most 4096 characters, and opens in the app's built-in browser |
| `ui/confirm` | `{"title","message","confirmLabel"?,"danger"?}` | `{"confirmed":true or false}`. The title is at most 200 characters, the body at most 2000 and the button text at most 40 |
| `ui/copy` | `{"text"}` | `{}`. At most 64 KiB |
| `ui/notify` | `{"message","tone"?:"info" or "error"}` | `{}`. At most 500 characters |
| `ui/setState` | `{"state":<any JSON>}` | `{}`. At most 64 KiB after serialization, and -32002 is returned when it is exceeded. It comes back in `state` at the next `ui/initialize`. The state is saved in the current window and is not synced across devices |
| `ui/resize` | `{"width"?,"height"?}` | Changes the width and height of a `floating` window (the width is clamped to `220`–`720` and the height to `80`–`720`, and the effective size is returned). For views that are not floating, the values are only validated and the clamped values returned |

`theme.tokens` holds the colors of the workbench's current theme, named `paper`, `ink`, `strong`, `muted`, `line`, `chrome`, `hover`, `selected`, `accent`, `link`, `focus`, `input`, `button`, `button-ink`, `success` and `danger`. The values are CSS colors, and names the theme does not define do not appear.

The workbench sends two notifications to a page: `ui/themeChanged` (`{"scheme","tokens"}`) and `ui/visibilityChanged` (`{"visible"}`). A page is closed when you leave it, so `ui/visibilityChanged` is sent only when the whole window is hidden or shown again.

Error codes:

| Code | Meaning |
| --- | --- |
| -32001 | The user refused in the confirmation window, or the confirmation window could not be shown |
| -32002 | Not allowed: not initialized yet, the tool called is not provided to the page, the address does not match `openUrls`, a limit was exceeded, or the page is not in a window on this computer |
| -32003 | The plugin is not running, or the page has no server bound |
| -32004 | The tool call had no result for 60 seconds. Time spent waiting for the user's confirmation is not counted |
| -32005 | The tool failed, or the address could not be opened |
| -32700, -32600, -32601, -32602 | The standard JSON-RPC errors: the message cannot be parsed, it is not a valid request, there is no such method, the parameters are wrong |

A single message sent by a page is at most 1 MiB (counted in characters after serialization), and one page can have at most 8 requests in progress at once. A failure reported by the tool itself is not a protocol error: the result is returned with `isError: true`.

A minimal page script. Load it with `<script type="module" src="../app.js"></script>`, because it uses top-level `await`:

```js
const waiting = new Map();
let nextId = 1;

function request(method, params) {
  return new Promise((resolve, reject) => {
    const id = nextId++;
    waiting.set(id, { resolve, reject });
    window.parent.postMessage({ jsonrpc: "2.0", id, method, params }, "*");
  });
}

window.addEventListener("message", event => {
  const message = event.data;
  if (event.source !== window.parent || !message || message.jsonrpc !== "2.0") return;
  const pending = waiting.get(message.id);
  if (!pending) return; // a notification: handle it by message.method
  waiting.delete(message.id);
  if (message.error) pending.reject(new Error(message.error.message));
  else pending.resolve(message.result);
});

await request("ui/initialize", { protocolVersion: 1 });
const result = await request("tools/call", { name: "system_status", arguments: {} });
```

### Local debugging

1. Put the plugin directory under `plugins/` in the configuration directory, with the directory name the same as `name`.
2. Click "Reload plugins" on the plugins page. When the manifest has a problem, the plugin is listed with the reason.
3. After changing files, click "Reload plugins" again. The files of in-environment plugins are synced again at that point.

An MCP server can be tested separately, without Cage: it is just a program that reads standard input and writes standard output.

### Publishing to the marketplace

For the marketplace rules, packaging and listing requirements, see [cage-plugins](https://github.com/Lee-xeo/cage-plugins). When submitting a new plugin or an interface or interaction change to the marketplace, fill in the plugin information, permissions, data flow and tested scope in the repository's PR template, and drag **real screenshots of the plugin running in Cage** straight into the PR description (a screenshot, GIF or short screen recording; cover sensitive information before uploading, and do not commit them into the plugin directory or archive).

When the app installs a plugin from the marketplace, it also checks that the archive is at most 100 MiB and at most 2000 files after unpacking, and that the permissions in the index match the plugin manifest exactly.

An index entry can carry `source` (describing the upstream open-source project: `project`, `version`, `license`, `url`) and `runtime` (a runtime identifier such as `python3`, `node`, `npx`, `uv` or `powershell`). When the format is wrong, the app does not show them and the plugin is listed as usual. They are generated by the marketplace's packaging script and are not written into `plugin.json`, because earlier apps do not accept unknown fields when reading the manifest.

### Not available yet

Parts reserved in the spec that the app has not implemented yet:

- `contributes.uriHandlers` (handling links with a custom scheme) and `activationEvents`: the field names are reserved and can be written in the manifest, but they have no effect and the format is not settled yet, so do not use them for now.
- Several MCP servers in one plugin.
- Notifications sent by an MCP server on its own are not forwarded to the page, so the page has to call a tool periodically to get the latest state.

## Examples

- [`clock`](https://github.com/Lee-xeo/cage-plugins/tree/main/plugins/clock): the smallest host plugin, old format, one tool.
- [`desktop-control`](https://github.com/Lee-xeo/cage-plugins/tree/main/plugins/desktop-control): a host plugin that views the screen and uses the keyboard and mouse, declaring the `screen` and `input` permissions.
- [`system-status`](https://github.com/Lee-xeo/cage-plugins/tree/main/plugins/system-status): an in-environment plugin with one page and one tool.
- [`browser`](https://github.com/Lee-xeo/cage-plugins/tree/main/plugins/browser): an in-environment plugin that browses the web with Chromium in the environment, based on microsoft/playwright-mcp.
- [`excel-workbooks`](https://github.com/Lee-xeo/cage-plugins/tree/main/plugins/excel-workbooks), [`word-documents`](https://github.com/Lee-xeo/cage-plugins/tree/main/plugins/word-documents), [`powerpoint-slides`](https://github.com/Lee-xeo/cage-plugins/tree/main/plugins/powerpoint-slides): in-environment plugins that read and write Office files without installing Office or a local `uv`, started through `launcher.py` with dependencies verified against the SHA-256 locks in `pylock.json`.
- [`blender`](https://github.com/Lee-xeo/cage-plugins/tree/main/plugins/blender): a host plugin that operates a running Blender, based on ahujasid/blender-mcp.

For how to submit a plugin to the marketplace, see [cage-plugins](https://github.com/Lee-xeo/cage-plugins).
