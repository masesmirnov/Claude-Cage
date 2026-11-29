---
title: Plugins and the plugin marketplace
description: Extend the MCP capabilities of Claude in the environment and customize Cage workbench pages through the open plugin marketplace, and manage the authorization and safety boundary of host calls.
group: Daily use
order: 6.2
keywords: plugins plugin marketplace MCP extension host plugin in-environment plugin authorization permission dialog cage-plugins desktop-control blender office npx uvx
---
## Design philosophy: plugin = MCP + extension

Cage's core approach is to keep the risky shells (Claude Code, Claude Desktop and the built-in browser) in a lightweight local Debian 13 isolated environment, then let Claude use host capabilities safely and under control through standard [MCP](https://modelcontextprotocol.io) plugins. Compared with exposing host SSH directly, every call that leaves the environment has a clear permission declaration and user authorization.

In Cage, **plugin = MCP + extension**. The two have separate jobs, and one plugin can provide both:

| Form | What it does | Manifest field |
| --- | --- | --- |
| **Capabilities for Claude (MCP)** | Provides MCP tools over standard input and output, so Claude in the environment can operate the host desktop, handle local documents, call host software or read and write services inside the environment | `contributes.mcpServers` |
| **Customizing Cage (extension)** | Adds separate sandboxed pages to the Cage sidebar, bringing status panels, consoles or workflow interfaces straight into the workbench | `contributes.views` |

Through the open plugin marketplace [cage-plugins](https://github.com/Lee-xeo/cage-plugins), the open-source community can keep contributing MCP tools and workbench extensions without crowding into the issue list of the main Cage repository, and the core Cage team can focus on the stability of the isolated environment, the network and the workbench itself.

## Host plugins and in-environment plugins

Plugins come in two `kind`s depending on where they run:

| Type | Where it runs | When to use | Authorization |
| --- | --- | --- | --- |
| **Host plugin (`host`)** | Your computer (macOS / Windows / Linux) | Needs host capabilities: screen, keyboard and mouse control, reading and writing Office documents, working with desktop apps such as Blender, running host commands in shared project directories | Runs with your user permissions and is not protected by isolation. By default each call asks for confirmation in a dialog, and "Always allow" can be turned on as needed |
| **In-environment plugin (`guest`)** | The Debian 13 environment inside Cage | Works only inside the environment: viewing system status, working with files in the environment, controlling the Chromium browser or internal services in the environment | No confirmation dialog when no permission to leave the environment is declared |

> **Note**: this page is about "Plugins" in the Cage sidebar and the open plugin marketplace (`cage-plugins`). If you are looking for how several accounts share Claude Code's own skills, hooks and plugins, see [Multiple accounts and usage limits](accounts.md#share-skills-plugins-hooks-and-memory).

## Install and manage from the plugin marketplace

1. Open **Plugins** in the left sidebar of the workbench and turn on the main switch first.
2. Switch to **Plugin marketplace** and browse by category (Desktop control, Development, System and status, Network, Files, Productivity, Example) or search for plugins.
3. Open a plugin's details page to see what it does, the permissions it declares and the upstream open-source project it is based on, then click install.

The marketplace index and archives come from [cage-plugins](https://github.com/Lee-xeo/cage-plugins):

- **Verification and network**: the app reads the marketplace index, downloads the archive and checks its SHA-256, and also checks the archive size (at most 100 MiB and 2000 files after unpacking) and that the permissions in the index match the plugin manifest exactly. Reading and downloading use the computer's own network and follow the system proxy settings.
- **Upstream open-source dependencies**: plugins based on open-source projects show the project name, version, license and address under "Upstream project" on the details page. Some plugins fetch a pinned upstream version through `npx` or `uvx` at first start, which needs Node.js or [uv](https://docs.astral.sh/uv/) installed on the host first. Host plugins start with the same `PATH` as the terminal.
- **Manual installation and debugging**: put the plugin directory directly under `plugins/` in the configuration directory (by default `~/.claude-cage/plugins/<plugin name>/`), then click **Reload plugins** on the plugins page. The files of in-environment plugins are synced to `~/.local/share/plugins/<plugin name>/` inside the environment at startup and on reload.
- **Settings and secrets**: a plugin can declare settings that need to be filled in (such as a service address or an access token), which you enter on the **Settings** tab of the details page. When a required item is empty, the plugin shows "Setup needed" and does not start, and it starts automatically after saving. Secrets are stored encrypted with your Cage account and are not shown again after saving. While Cage is locked, plugins that use secrets stop, and they resume automatically after unlocking. For details, see the [plugin documentation](../plugins.md#settings-and-secrets).
- **Preinstalled defaults and uninstalling**: at its first setup, Cage automatically deploys the officially selected default plugins (`cage-plugin`, the Plugin workshop, and `use-cage`, Control Cage), recorded in `default-plugins.json` in the configuration directory. Default plugins can be disabled or uninstalled at any time like ordinary plugins. After uninstalling, a Cage update does not force them back, and you can restore them in one click under **Plugin settings → Uninstalled default plugins** when needed.
- **Disabling and uninstalling**: every plugin (including the built-in commands plugin) can be disabled on its own. A disabled plugin stops running and exposes no tools to Claude, and its files stay in place. When a plugin is uninstalled or updated, the old directory is moved to `plugins-removed/` in the configuration directory and kept, not deleted directly.
- **Calling explicitly in Claude Code and Desktop**: enabled plugins are provided to Claude Code, the default Claude Desktop and the numbered Desktops of multiple accounts through one MCP server named `computer`. Every plugin that provides model tools (and the MCP Prompts a plugin declares itself) is exposed as a slash command: type `/mcp__computer__<plugin or command name>` in Claude Code (for example `/mcp__computer__commands`), or pick the matching command under `computer` in the `/` / `+` menu of the Claude Desktop input box, to call that plugin's tools explicitly.

## Let Claude find and create plugins (`cage-plugin`)

The preinstalled **Plugin workshop (`cage-plugin`)** is an in-environment plugin with no permissions that reach the host, and it supports the full loop of **finding an existing plugin first and creating one only when there is none**:

1. Describe what you need directly to Claude in the environment (for example "help me read and write Excel spreadsheets" or "write me a sidebar panel that shows the build status of the current project").
2. Claude first calls `search_plugins` to search the plugin marketplace and the installed plugins: if a plugin already exists, it suggests using it or installing it from the plugin marketplace in one click, so nothing is built twice.
3. If the marketplace has no suitable plugin, Claude generates a scaffold following a neutral spec, writes the code, and automatically runs manifest validation, the CSP check of sandboxed pages and a smoke test with real MCP `initialize` / `tools/list`.
4. After validation passes, Claude submits a read-only draft snapshot (Claude itself has no permission to write to the host plugin directory). Open **Drafts awaiting review** in the plugins sidebar of the workbench, look through the source file by file, check the permissions and contribution points, choose where it runs (in the environment is recommended; on the host, a confirmation dialog for each call is enforced), and click **Install and reload** for it to take effect. When an existing plugin is overwritten, the old version is kept in `plugins-removed/`, and the previous "Always allow" authorization is revoked.

## Let Claude adjust Cage settings under control (`use-cage`)

The preinstalled **Control Cage (`use-cage`)** lets Claude in the environment help adjust Cage preferences within a strictly controlled capability boundary:

- **Safe scope that can be queried and adjusted**: read the current appearance, display preferences, opened projects and a summary of extensions; switch the light or dark theme, font size, colors and motion preference; adjust allowlisted preferences such as display density, 12/24-hour time, automatic time zone and language, and the browser's default home page.
- **Strong confirmation for sensitive controls**: enabling or disabling non-core extensions or reloading plugins (`workspace_manage_extension`) has "Always allow" hard-coded off. Even if the plugin was granted "Always allow", every call still shows a dialog for you to confirm.
- **Safety boundary that cannot be crossed**: high-risk items such as adding host shared directories, changing proxy and network exit rules, changing plugin authorization state, account passwords and encryption keys are never open to this plugin. Only you can do these, in the workbench or through the external agent entry on the host.

## Host authorization and safety boundary

Host plugins run on the computer with your system user permissions, and you decide whether to let a call through:

- **Explicit confirmation**: before a call, a system confirmation window shows the plugin name, tool name and arguments. You can refuse, allow just this once, or tick "Always allow". A confirmation window with no response for 2 minutes is treated as a refusal.
- **Persistent authorization and revoking**: "Always allow" is recorded per plugin and covers all of that plugin's tools (the built-in commands plugin records it per project directory), and it stays valid after a restart. You can view, grant or revoke it at any time under **Authorization and permissions** on the plugin details page. After revoking, confirmation for each call is back immediately. When installing from the marketplace you can also tick "Always allow its tools after installing".
- **Protection when permissions change**: after a plugin update, as soon as it declares a new permission you have not agreed to before, the existing authorization lapses automatically and you are asked again. When a plugin is uninstalled through the plugins page, its authorization record is cleared too.
- **Blocking over-long and invisible arguments**: when the arguments exceed 4000 bytes or contain control characters or invisible formatting characters, the call is refused right away even with "Always allow" ticked, so that the confirmation window can always show the full call. Longer content should be written to a file first, and the file path passed.
- **Pages and the model share authorization**: tool calls from a plugin's sandboxed page and tool calls from Claude share the same authorization. A sandboxed page itself cannot access the network and cannot get workbench credentials.
- **Cross-platform notes**:
  - **Windows**: the system confirmation window has two buttons, allow and refuse. "Always allow" is set under "Authorization and permissions" on the plugin details page (the built-in commands plugin can be authorized separately for each opened project).
  - **Linux**: showing the system confirmation window depends on `zenity` or `kdialog`. When neither is installed, every host call that needs confirmation is refused.
- **Secrets of in-environment plugins**: when you give a secret to an in-environment plugin, the secret leaves this computer, and other programs running as the same user inside the environment (including Claude) may be able to read it. Each time before a secret is saved, you have to confirm this risk in a confirmation window.
- **Personal data is kept**: authorization records are stored in `host-grants.json` in the configuration directory. They are personal data and are kept when Cage is upgraded or reinstalled.

## Plugins on remote hosts

Cage deployed on a cloud server or remote host supports plugins too:

- **Automatic sync to the remote**: after you connect to and unlock a remote host over SSH from the desktop app, Cage automatically syncs the compatible plugins installed on the local computer to the remote, one-way and incrementally (skipping incompatible systems and screen, keyboard and mouse plugins that a headless server cannot use; plugins installed separately on the remote are not deleted, and local authorizations and secrets are not synced).
- **Approval dialogs come back to the local computer**: when `commands` and host plugins on the remote host need confirmation, the dialog appears in the desktop app in front of you and names the remote host. Projects or plugins set to "Always allow" are still let through automatically after the client disconnects.
- **Reverse sharing of local plugins**: plugins that depend on the local desktop, such as `blender` and `desktop-control`, can be turned on temporarily as needed under "Plugin settings → Share local plugins with the current remote" in the remote workbench. When they are on, calls from the remote Claude come back through an encrypted tunnel to your computer for approval and execution, and are withdrawn automatically after the connection drops.

## Run other desktop apps in the environment

Besides Claude Desktop, Cage can also run official desktop apps from other vendors in the environment through plugins, such as `codex-app` (OpenAI's Codex, the Linux version of the ChatGPT app) and `antigravity-app` (Google's Antigravity). Like Claude Desktop, they run in their own view, and you can copy and paste, choose projects and upload attachments. Sign-in is completed in the Cage browser and then returns to the app. These plugins do not manage multiple accounts, and each app has one sign-in.

- **Install and open**: after you install the plugin from the plugin marketplace, the app's entry appears in the sidebar. The first time you open it, click "Download and install", Cage downloads from the vendor's official channel, then click "Open app".
- **Latest version by default**: the plugin only names the official download channel and does not pin a version. Click "Update app" at the top of the app, and Cage closes the app, installs the latest official version at that time and opens it again. After a vendor changes its download channel, the maintainers may update Cage and the plugin together. Install the matching versions of Cage and the plugin, then click "Update app" again.
- **Data is kept**: the app's sign-in, settings and projects are stored in the environment. Updating or uninstalling the app or upgrading the plugin only touches the app files, and after reinstalling you keep using the original sign-in.
- **Resources**: each app takes its own share of memory. When the environment runs short of memory, the system may close an app. Before running several apps at once, check the compute resources in Settings.

## Common plugin examples

You can browse all plugins, their permission declarations and SHA-256 checksums online in the [plugin marketplace on the website](https://claude-cage.com/plugins/), or read the source in the [cage-plugins](https://github.com/Lee-xeo/cage-plugins) repository. Representative plugins include:

- **`desktop-control`** (host plugin): views the screen and controls the host keyboard and mouse, and declares the `screen` and `input` permissions.
- **`blender`** (host plugin): connects to and operates a Blender running on the host (based on `ahujasid/blender-mcp`).
- **`local-preview`** (host plugin): opens a dev preview page on a host loopback address and reads back the tab title and address.
- **`excel-workbooks` / `word-documents` / `powerpoint-slides`** (in-environment plugins): read and write spreadsheets, documents and presentations without installing Office.
- **`documents-to-markdown`** (in-environment plugin): parses PDF, Office, EPUB and HTML documents into clean Markdown.
- **`browser`** (in-environment plugin): controls Chromium in the environment to browse the web (based on `microsoft/playwright-mcp`).
- **`codex-app` / `antigravity-app`** (in-environment plugins): run the official desktop app of Codex or Antigravity in the environment, following the latest official version by default.
- **`system-status`** (in-environment plugin): provides both MCP tools and a custom sidebar page that shows the environment's processor, memory and disk status.
- **`clock`** (host plugin): a minimal example plugin, suitable as a development template.

## Develop and publish your own plugin

Any program that can read and write standard input and output can be written as a Cage MCP plugin, and any static HTML/JS/CSS page can be packaged as a workbench extension view.

- For the full manifest format (`plugin.json`), the permission list, the JSON-RPC protocol of sandboxed pages, the tool naming rules (no product or runtime environment names exposed to the model) and local debugging, see the [plugin development spec](../plugins.md).
- For the packaging script, review requirements and submission flow, see [cage-plugins](https://github.com/Lee-xeo/cage-plugins). When opening a PR, fill in the repository's PR template and attach real screenshots of the plugin running in Cage to the description (drag them into the PR description box after removing sensitive data, and do not put them into the plugin package). You are welcome to contribute your MCP tools and Cage extension pages directly to the plugin marketplace.
