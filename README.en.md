> **English fork.** This fork adds English as an interface language to [Claude Cage](https://github.com/Lee-xeo/Claude-Cage). The other languages of the original keep working. The Windows installers on this fork's [releases page](https://github.com/masesmirnov/Claude-Cage/releases) are not code-signed, so Windows may warn before running them. The in-app update button installs new releases from this fork after checking the installer against its SHA-256 checksum. A daily workflow merges each new stable upstream release into the `english` branch and publishes a build when the English catalogs cover every string; otherwise it opens a pull request and the missing strings are translated by hand.

<div align="center">

<h1>Claude Cage</h1>

**Lock Miss Claude in a cage, to keep our encounters safe**

<img src="assets/claude-cage-character.png" alt="Claude Cage" width="320" />

[![Release](https://img.shields.io/github/v/release/Lee-xeo/Claude-Cage?include_prereleases)](https://github.com/Lee-xeo/Claude-Cage/releases) [![MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

<a href="https://trendshift.io/repositories/339051#achievements"><img src="https://trendshift.io/api/badge/trendshift/repositories/339051/daily?language=Go" alt="Trendshift — Go Repository of the Day" width="250" height="55" /></a> <a href="https://trendshift.io/repositories/339051#achievements"><img src="https://trendshift.io/api/badge/trendshift/repositories/339051/weekly?language=Go" alt="Trendshift — Go Repository of the Week" width="250" height="55" /></a>

<a href="https://trendshift.io/repositories/339051#achievements"><img src="https://trendshift.io/api/badge/trendshift/repositories/339051/daily" alt="Trendshift — Repository of the Day" width="250" height="55" /></a> <a href="https://trendshift.io/repositories/339051#achievements"><img src="https://trendshift.io/api/badge/trendshift/repositories/339051/weekly" alt="Trendshift — Repository of the Week" width="250" height="55" /></a>

**[Project homepage](https://claude-cage.com/) · [Download the app](https://claude-cage.com/#download) · [Plugin marketplace](https://claude-cage.com/plugins/) · [Documentation](https://claude-cage.com/docs/) · [Troubleshooting](https://claude-cage.com/docs/troubleshooting/)**

[简体中文](README.md) · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [한국어](README.ko.md) · [Español](README.es.md) · [မြန်မာဘာသာ](README.my.md) · [Беларуская](README.be.md) · [پښتو](README.ps.md) · [دری](README.prs.md) · [አማርኛ](README.am.md) · [Soomaali](README.so.md) · [ትግርኛ](README.ti.md) · [Français](README.fr.md)

</div>

## Design philosophy

1. **Claude itself is safe, but the shell it runs in (the harness) and the programs around it are not.** That includes Claude Code, Claude Desktop, and the email, web pages and environment signals it meets in the browser.
2. **To use Claude's capabilities while staying safe, there are usually two routes: a reverse proxy, or remote control.** Either you pull Claude out of the remote server and run it directly on the host, or you deploy Claude in a controlled environment and let it operate the host remotely. We think the second is safer and more compliant.
3. **So the core idea of Cage is to build a lightweight local isolated environment for Claude and the programs around it, then let Claude use the host's capabilities safely and under control through standard MCP plugins.** Every call that leaves the environment has a clear permission boundary and a user confirmation, which is safer than exposing SSH directly.

This way Cage reaches three goals at once:

- **Lock up the dangerous part and let the useful capabilities out.** Miss Claude stays safely in the Cage, sitting on her little crab, and only reaches a hand out to handle the work outside. There is no need to build a whole new office inside the Cage.
- **Work with the open-source community through the plugin marketplace, decoupled from the main repository.** We opened the [plugin marketplace (cage-plugins)](https://github.com/Lee-xeo/cage-plugins): **plugin = MCP + extension**, meaning "capabilities for Claude" and "customization of the Cage workbench". The community can keep contributing tools, desktop control and workflow extensions in the marketplace without crowding into the issue list of the main Cage repository, and the core Cage maintainers can focus on the isolated environment, the network and the workbench itself.
- **Compliant, safe, lightweight, local and low-cost, with one-click install, one-click setup and nothing else to prepare.** We no longer maintain complex, bloated multi-system guests, no longer worry about Claude's capabilities being stuck on an island, and do not carry high cloud costs or data security risks. All of this works gracefully on your own computer.

## Fed up with Anthropic

As ordinary users who just want to talk and work with Claude, we are fed up with juggling VPSes, fingerprint browsers and environment detection, and with the constant fear of bans and financial loss. So we built **Claude Cage**: **a ready-to-use desktop app. Set up your own network proxy, and it manages a lightweight isolated environment, time zone and language, environment checks and plugin capabilities in one place.**

Claude Cage runs the official Claude Code and Claude Desktop in a small Debian 13 environment, the same one on macOS, Windows and Linux. The terminal, browser, editor, official Claude Desktop and plugin marketplace come together in one workbench. Projects are shared only when you choose, and the network is managed separately. You can call host capabilities safely through plugins, connect your own server, or pick up a task from your computer on your phone. Key features:

- Network settings isolated from the host: Cage takes over and proxies all traffic inside the environment
- Fingerprint settings isolated from the host, including time zone and language, with automatic sync to the proxy IP
- End-to-end adaptation for using Claude (browser sign-in, authorization, the Claude Code process)
- Built-in network and isolation checks that pause internet access when a critical check fails or the evidence is incomplete; community and third-party detection sites provide extra reference

**Environment detection results with Cage:**

| Network and isolation checks | Browser environment detection (community reference) |
| :---: | :---: |
| <a href="docs/en/assets/network-checks.png"><img src="docs/en/assets/network-checks.png" alt="Network and isolation checks" width="400" /></a> | <a href="assets/community-browser-check.png"><img src="assets/community-browser-check-cropped.png" alt="Browser environment detection (community reference)" width="400" /></a> |

[FuckClaude](https://fuck-claude.vercel.app/) · [LinXiaoTao / GitHub](https://github.com/LinXiaoTao/FuckClaude)

**The Cage main window:**

![Cage](docs/en/assets/workbench-2026-11.jpg)

## What you can do with it

- **Use Claude Code in the host terminal (new in v0.2.2).** `cage login` opens the Cage browser so you can sign in to your Claude account. In a project directory, type `cage claude` to share the current folder and open a session with the default account. Native Claude Code arguments and pipes are supported. To use the account named `sarah` for just this call, type `cage sarah`. Type `cage` alone to see the help. `cage start` starts the Cage service and the local virtual machine in the background ahead of time and returns once the environment is ready. `cage up` opens or brings back the desktop workbench. `cage update` upgrades Cage right from the terminal. Once the v0.2.2 npm package is published, you can also install with `npm install -g claude-cage`. [Terminal commands and examples](docs/en/guide/workbench.md#use-claude-code-in-the-host-terminal)
- **Do everything in one window.** Run Claude Code in the terminal, review changes in the editor, and use the Cage browser to preview services and sign in.
- **Unlock every capability through the plugin marketplace.** The open [plugin marketplace (cage-plugins)](https://github.com/Lee-xeo/cage-plugins) is built in, and a plugin = MCP + extension. Claude in the environment can use host capabilities safely and under control through standard MCP (such as desktop keyboard and mouse control, Office documents, Blender and command-line tools), and sandboxed pages can customize the Cage workbench. Host plugins are protected by permission declarations and confirmation dialogs by default. [Plugins and the plugin marketplace](docs/en/guide/plugins.md) · [Development spec](docs/en/plugins.md)
- **Three platforms, one lightweight environment.** Cage on macOS, Windows and Linux runs the same lightweight Debian 13 environment. There are no complex multi-system guests to maintain, and the tools and the way of working are the same. [Debian environment](docs/en/guide/guest-systems.md)
- **Control what is shared.** Only the default workspace and project folders you open explicitly are shared; the host's Claude sign-in, browser profile and SSH keys are never imported automatically.
- **See the network state.** Built-in proxy management lets you import subscriptions, pick a node and check the exit. While a critical check fails, the environment stays offline; if the proxy is unavailable there is no direct fallback.
- **Pick up where you left off.** Tools, files and sign-in state are kept on the virtual disk, and background tasks can keep running after you close the window.
- **Manage several Claude Code subscriptions.** View usage limits, assign an account to a new session, and switch accounts to continue history once you explicitly authorize it. [Claude Code](docs/en/guide/accounts.md)
- **Continue tasks from your phone.** Pair an Android phone or iPhone with your computer to continue Claude Code conversations and approve tool calls, or operate the remote browser and Claude Desktop. [Phone connection](docs/en/guide/mobile.md)
- **Put the environment on your own server.** Deploy to or connect a Linux VPS over SSH. Tools, tasks and data stay on the server, and no KVM is needed. [Cloud deployment and SSH](docs/en/guide/cloud.md)
- **Connect devices over a private network.** Sign in to Tailscale inside Cage, see the devices on your network, and use SSH, the web and other TCP services. [Tailscale private network](docs/en/guide/tailscale.md)

For browser bookmarks, private sessions, cookies, extensions, the password vault, appearance, resources, storage and tool updates, see the [full documentation](https://claude-cage.com/docs/).

## Quick start

Send this to your agent (Codex, DeepSeek, WorkBuddy, anything but Claude Code 😁):

```markdown
Pull the latest source of https://github.com/Lee-xeo/Claude-Cage for me, build and install it, and import my exported upstream node configuration [file path] into Cage. If a proxy chain is used, set up the relay node and the exit node in order. Verify that the public exit IP is [expected IP]. Watch the whole process, fix problems directly, and if needed open an issue for the project to help them improve compatibility.
```

An address that Clash/Mihomo or sing-box listens on locally (such as `127.0.0.1:7890`) cannot be used as an upstream node. [Migrate an existing proxy chain](docs/en/guide/network.md#migrate-a-proxy-chain-from-the-original-client-to-cage)

All you need is a reliable proxy node. This project does not promote any proxy service; you can search for one yourself.

## Download and install

Cage supports macOS, Windows and Linux: Apple Silicon and Intel Macs on macOS 14+, Windows 10 22H2 / 11 x64, and Debian 12 / Ubuntu 22.04 / 24.04 x86_64. Windows ARM64 and Linux ARM64 are not supported yet. [macOS](docs/en/getting-started.md) · [Windows](docs/en/windows.md) · [Linux](docs/en/linux.md).

1. Open the [project homepage](https://claude-cage.com/#download), click "Download the app" and choose your platform.
2. macOS: open the installer, drag **Cage** into **Applications**, then launch it from Applications. Windows: [installation guide](docs/en/windows.md#install-and-get-started) · Linux: [installation guide](docs/en/linux.md#install-and-get-started).
3. Follow the in-app guide to set up your own proxy, start the environment and open a project.

The installer ships with the workbench and the proxy core, so you do not need to install Go, Node.js, Docker or Clash first. When you create the environment for the first time, choose the storage location, and Cage downloads the Debian 13 image and development tools. Cage does not provide proxy services or Claude accounts.

The Windows setup wizard and the first launch of Cage preselect the interface language from the host's display language, and you can change it on the first screen. The supported languages are listed above, and you can switch later under "Settings → General → Interface language". [About the interface language](docs/en/guide/settings.md#interface-language)

The source code and installers are public; release notes and checksum files are on [GitHub Releases](https://github.com/Lee-xeo/Claude-Cage/releases). Building the workbench from source needs `uv`; for the platform tools see the [build notes](.github/CONTRIBUTING.md#工作台构建). For the environment's requirements, image sources and how data is retained, see [Debian environment](docs/en/guide/guest-systems.md). For building and verifying on Intel Macs, see the [Intel Mac notes](docs/en/intel-macos-development.md).

Features depend on the build you use; the capabilities and verification scope of public installers are defined by the release notes.

macOS and signed Windows builds can update through the selected proxy; unsigned Windows previews and Linux are updated manually with the installer. Save your work and stop tasks before updating; personal data is kept. [Upgrade and uninstall](docs/en/guide/maintenance.md)

## Three steps to start

### 1. Choose a proxy

Import a Clash/Mihomo YAML subscription or a local config, pick a node and click "Apply proxy". If you need a relay, configure a chained proxy. [Network and proxy](docs/en/guide/network.md)

### 2. Start the environment

The first time, choose the storage location, click "Start Cage environment" and follow the guide to finish the installation. Progress and errors are in "Operation details". Later starts reuse the existing environment.

### 3. Open a project and run Claude

Click "Open project" to pick a folder on this computer, then open a new terminal, type `claude`, and complete your own account authorization in the Cage browser. You can also start with the default workspace, with no project prepared in advance. For the full steps, see [Getting started](docs/en/getting-started.md).

## Know these limits before you start

- Changes and deletions in a shared project directly affect the original files on this computer, including Git operations. Use version control or backups and check your commits.
- Projects in the same Cage configuration share one Debian environment and its tools, account and file system. There is no isolation between projects.
- By default, outbound public traffic supports IPv4 TCP, with DNS going through the same proxy; public UDP, IPv6, ICMP, and direct connections to the host and the local network are restricted. After you enable Tailscale, devices can be reached with private-network permissions.
- Network checks show the current configuration and sampled evidence. They cannot guarantee that your account will not be restricted by a platform, and they are no substitute for a full virtualization security audit.

For the detailed mechanism, see [Network and data boundaries](docs/en/getting-started.md#network-and-data-boundaries).

## Documentation and contributing

The user-facing [online documentation](https://claude-cage.com/docs/) can be browsed by feature, searched, and linked by section. For each task, see the [documentation index](docs/en/README.md).

| What you want to do | Start here |
|---|---|
| Let your own agent download, install, configure and troubleshoot Cage | [Agent guide](https://claude-cage.com/docs/agent/) |
| First install, proxy setup, opening a project | [Installation and first start](https://claude-cage.com/docs/installation/) |
| Learn the Debian environment's requirements, space and data retention | [Debian environment](https://claude-cage.com/docs/guest-systems/) |
| Install marketplace plugins, manage host authorization and permission boundaries | [Plugins and the plugin marketplace](https://claude-cage.com/docs/plugins/) |
| Develop an MCP tool or a custom page plugin and publish it | [Plugin development spec](docs/en/plugins.md) |
| Browse the open marketplace or submit a community plugin | [cage-plugins marketplace](https://github.com/Lee-xeo/cage-plugins) |
| Add several subscriptions, check quotas and assign terminals | [Multiple accounts and quotas](https://claude-cage.com/docs/accounts/) |
| Phone pairing by QR code, tool approvals, remote browser | [Phone connection and remote sessions](https://claude-cage.com/docs/mobile/) |
| Deploy and connect an environment on your own VPS | [Cloud deployment and SSH](https://claude-cage.com/docs/cloud/) |
| Every setting and when it takes effect | [Settings reference](https://claude-cage.com/docs/settings/) |
| Maintain storage, resources, updates and backups | [Maintenance, resources and data](https://claude-cage.com/docs/maintenance/) |
| Fix download, startup, network and sign-in problems | [Troubleshooting](https://claude-cage.com/docs/troubleshooting/) |
| Files, keys, and closing and quitting | [Projects, terminals and files](https://claude-cage.com/docs/workbench/) |
| Report a reproducible problem | [GitHub Issues](https://github.com/Lee-xeo/Claude-Cage/issues) |
| Submit fixes, features or documentation improvements | [Contributing](.github/CONTRIBUTING.md) |

Want to connect a new MCP capability for Claude or make an extension page for Cage? Submit a plugin directly at [cage-plugins](https://github.com/Lee-xeo/cage-plugins), decoupled from the main Cage repository.

Contributions to Cage's core code and documentation follow this flow: review of a `contribution` issue → invitation to become a collaborator → pull request → review and merge. Open a [proposal issue](https://github.com/Lee-xeo/Claude-Cage/issues/new?template=05-contribution.yml) first. After a maintainer approves it and adds the `accepted` label, automation sends a collaborator invitation. Create the pull request after you accept the invitation. For the detailed steps and permissions, see the [contributing guide](.github/CONTRIBUTING.md).

The project is still iterating quickly. Join the community groups to share feedback, and community experts are welcome to help maintain it and build the plugin ecosystem.

| QQ group · 782087179 | WeChat |
| :---: | :---: |
| <a href="assets/community-qq.png"><img src="assets/community-qq.png" alt="QQ group · 782087179" width="240" /></a> | <a href="www/src/assets/community-wechat.png"><img src="www/src/assets/community-wechat.png" alt="WeChat" width="240" /></a> |

[Telegram](https://t.me/claude_cage)

## Sources and license

Cage is built on [agent-vm](https://github.com/sylvinus/agent-vm).

The project is licensed under [MIT](LICENSE). Bundled components keep their own licenses, and Mihomo is distributed as a separate executable under GPL-3.0; see also [NOTICE](NOTICE) · [Third-party licenses](THIRD_PARTY_LICENSES) · [noVNC](ui/vendor/novnc/LICENSE.txt).

Cage is an independent community project and is not affiliated with Anthropic.

## References and thanks

Thanks to these projects for providing the foundation or design reference for Cage:

- [agent-vm](https://github.com/sylvinus/agent-vm): the base Cage is built on.
- [Lima](https://github.com/lima-vm/lima): virtual machine management and the runtime foundation for the Linux environment.
- [gvisor-tap-vsock](https://github.com/containers/gvisor-tap-vsock): virtual machine networking.
- [sshocker](https://github.com/lima-vm/sshocker) and [SFTP](https://github.com/pkg/sftp): file sharing between the virtual machine and the host.
- [noVNC](https://github.com/novnc/noVNC): remote display and interaction in the browser.
- [Mihomo](https://github.com/MetaCubeX/mihomo): the built-in proxy core.
- [code-server](https://github.com/coder/code-server): the code editor in the browser.
- [AIO Sandbox](https://github.com/agent-infra/sandbox): reference for the working environment and interaction design.
- [claude-switcher](https://github.com/YOURSJEYO/claude-switcher) and [Claude-Guardian](https://github.com/DUNHKpcc/Claude-Guardian): reference for network checks and security diagnostics.
- [claude-post-ban-cleanup](https://github.com/l2461090/claude-post-ban-cleanup): reference for the flow of precise inventory, protecting user data and cleaning recoverable caches; Cage has its own implementation.

<a href="https://www.star-history.com/?repos=Lee-xeo%2FClaude-Cage&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Lee-xeo/Claude-Cage&amp;type=Date&amp;theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Lee-xeo/Claude-Cage&amp;type=Date" />
    <img alt="Claude Cage GitHub star history" src="https://api.star-history.com/svg?repos=Lee-xeo/Claude-Cage&amp;type=Date" width="800" />
  </picture>
</a>
