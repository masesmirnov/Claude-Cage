# Cage documentation

Cage gives Claude and the programs around it a lightweight local Debian 13 isolated environment, and its open plugin marketplace (**plugin = MCP + extension**) lets Claude call host capabilities and customize workbench pages safely and under control. If you are new to Cage, start with installation and proxy setup. If an existing environment has a problem, go straight to recovery. For public installers and the verification scope of each version, see [GitHub Releases](https://github.com/Lee-xeo/Claude-Cage/releases). For a product introduction, see the [project homepage](https://claude-cage.com/).

## Usage and feedback

The [documentation on the website](https://claude-cage.com/docs/), written for everyday use, has a categorized index, full-text search and section links. Its sources are in [guide/](guide/index.md) and cover the plugin marketplace, multiple accounts, the browser, phone, cloud, settings and troubleshooting. The table below keeps direct entries for installation, plugins, platform notes and maintenance material.

| What you want to do | Start here |
|---|---|
| Have your own agent download, install and configure Cage, track tasks and troubleshoot | [Agent guide](guide/agent.md) |
| Choose a macOS, Windows or Linux installer, set up a proxy and open your first project | [Getting started](getting-started.md) |
| Sign in to a Claude account in the host terminal, share the current project, or call Claude Code through a pipe | [Host CLI commands and examples](guide/workbench.md#use-claude-code-in-the-host-terminal) |
| Learn the Debian environment's requirements, space usage and data retention | [Debian environment](guide/guest-systems.md) |
| Install plugins from the marketplace, manage host authorization and permission boundaries | [Plugins and the plugin marketplace](guide/plugins.md) |
| Develop an MCP tool or a custom page plugin, and learn the manifest and protocol spec | [Plugin development spec](plugins.md) |
| Browse the open plugin marketplace or contribute a community plugin | [cage-plugins marketplace](https://github.com/Lee-xeo/cage-plugins) |
| See shortcuts, file saving, and closing and quitting behavior | [Daily use](getting-started.md#daily-use) |
| Install, use and update on Windows | [Windows support](windows.md) |
| Install, use and update on Linux | [Linux support](linux.md) |
| Upgrade the app, update environment tools or uninstall | [Upgrading and uninstalling](getting-started.md#upgrading-and-uninstalling) |
| See what the first internal beta can do and what was tested | [0.1.0-alpha.1 release notes](releases/0.1.0-alpha.1.md) |
| Troubleshoot downloads, startup, internet access and authorization | [Troubleshooting and recovery](troubleshooting.md) |
| Export a diagnostics bundle and learn about automatic cleanup | [Export a diagnostics bundle](troubleshooting.md#export-a-diagnostics-bundle) |
| Report an isolation or credential security issue | [Security report](SECURITY.md) |
| Contribute fixes, features or documentation, and learn the issue review, collaborator invitation and pull request flow | [Contributing](../../.github/CONTRIBUTING.md) |

License materials: [LICENSE](../../LICENSE), [NOTICE](../../NOTICE) and [third-party licenses](../../THIRD_PARTY_LICENSES).
