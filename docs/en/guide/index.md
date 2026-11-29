---
title: Start here
description: Learn Cage's design philosophy, use Claude in a lightweight local isolated workbench, and extend host and environment capabilities as needed through the open plugin marketplace.
group: Getting started
order: 0
keywords: overview features navigation getting started versions environment Debian design philosophy plugins plugin marketplace MCP
---
Cage's design philosophy is simple: **Claude itself is safe, but the shell it runs in (the harness) and the programs around it are not**. That includes Claude Code, Claude Desktop, and the email and web pages met in the browser. So Cage builds a lightweight local Debian 13 isolated environment on the computer for Claude and the programs around it, puts the terminal, browser, editor, official Claude Desktop and the open plugin marketplace into one workbench, and lets Claude use host capabilities safely and under control through standard **MCP plugins** (safer than exposing SSH directly).

macOS, Windows and Linux all run the same lightweight Debian 13 environment, and there are no complex multi-system guests to maintain. Projects are shared as needed, the network is managed separately, and tools and sign-in data stay with the environment. Through the open [plugin marketplace](plugins.md) (**plugin = MCP + extension**), the dangerous part is locked up and host and community capabilities are connected to Claude gracefully.

You can work on your own computer, or connect to your own Linux server over SSH. When you step away, use your phone to pick up the same Claude Code session, handle tool approvals, or operate the browser and Claude Desktop on your computer.

This manual describes the features of the current development build. Whether a public installer includes the matching entry, and the tested scope on each platform, is stated in the matching release notes. For the environment's requirements, contents and space usage, see [Debian environment](guest-systems.md).

Screenshots come from the actual app and an isolated test environment. Each image is labeled below with its version, platform and date; click an image to see the original resolution. The main desktop images use the `0.1.6-alpha-preview` development build. Older Windows builds and phone simulator previews are noted separately. Empty accounts, stopped states and sample conversations in the UI are kept as they are. They do not mean that you are signed in or that a real model request succeeded.

<figure class="guide-shot">
  <a href="../screenshots/first-start.jpg" target="_blank" rel="noopener"><img src="../screenshots/first-start.jpg" alt="First-run guide in the Cage workbench" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>First-run guide in the Cage workbench. Screenshot version: 0.1.7-rc.1 (development build) · UI test stand on Windows 11 x64 · 2026-11-11. <a href="../screenshots/first-start.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## First use

1. Read [Installation and first start](installation.md), install the Cage that fits your computer and choose where the environment is stored.
2. In [Network and proxy](network.md), import your own nodes, apply the proxy, then start the environment and wait for the critical checks to pass.
3. Open a project following [Projects, terminal and files](workbench.md), complete Claude Code authorization inside Cage, and send your first message.
4. When you want Claude to use the host desktop, documents or local software, or want to add extension pages to the workbench, open [Plugins and the plugin marketplace](plugins.md) in the sidebar.
5. If you have several Claude subscriptions, go on to set up [Multiple accounts and usage limits](accounts.md). To keep working on tasks away from the computer, see [Phone connection and remote sessions](mobile.md).

## Find by task

| What you want to do | Read this |
| --- | --- |
| Have your own agent install, configure and troubleshoot Cage | [Let an agent configure Cage](agent.md) |
| Install the app, change disks, prepare local virtualization | [Installation and first launch](installation.md) |
| Learn the environment's requirements, contents, space usage and how old environments are handled | [Debian environment](guest-systems.md) |
| Import subscriptions, connect a residential proxy, set exit rules | [Network and proxy](network.md) |
| Open projects, start a Claude terminal, transfer files and screenshots | [Projects, terminal and files](workbench.md) |
| Use `cage claude` in a host project directory or choose an account by name, and pass Claude Code arguments, a pipe or resume a session | [Host terminal commands and examples](workbench.md#use-claude-code-in-the-host-terminal) |
| Add several subscriptions, check usage limits, assign or resume sessions | [Multiple accounts and usage limits](accounts.md) |
| Bookmark pages, browse incognito, clear cookies, install extensions | [Browser and site data](browser.md) |
| Use Claude Desktop inside Cage | [Claude Desktop](desktop.md) |
| Install MCP and extension plugins from the plugin marketplace and manage host authorization | [Plugins and the plugin marketplace](plugins.md) |
| Pair a phone by QR code, approve tools, use the remote browser on your phone | [Phone connection and remote sessions](mobile.md) |
| Deploy to a VPS without KVM, connect to servers and manage remote projects | [Cloud deployment and SSH](cloud.md) |
| Sign in to a private network in Cage and use SSH in both directions between the host and the environment | [Tailscale and private SSH networks](tailscale.md) |
| Find each setting and see when changes take effect | [Settings reference](settings.md) |
| Change the storage disk, adjust CPU and memory, upgrade, back up or uninstall | [Maintenance, resources and data](maintenance.md) |
| Recover from an error, export diagnostics | [Troubleshooting](troubleshooting.md) |

## How local, cloud and phone work together

In local mode, the Debian virtual machine runs on the computer. Host projects you open explicitly are shared with the environment, and changes affect the original files directly.

In cloud mode, the terminal, web pages, tools, accounts and network settings belong to the server you chose. The desktop app handles the connection and display. Local projects are shared temporarily only after you explicitly authorize it. Disconnecting SSH keeps remote tasks running; only stopping the remote environment ends them.

The phone is a remote client, and commands run on the paired computer. That computer must be online and running Cage. The current phone pairing points to the local Cage and does not switch to the cloud automatically when you change the SSH target in the desktop app. The phone has no mode that runs a Cage virtual machine on its own.

## Data and network boundaries

- Programs in the environment can read and modify open projects. Back up important files first. The project's `.git` is readable and writable, so you can review, stage and commit code inside Cage.
- All projects in the same environment share the system, tools, account and file system. Switching projects does not stop running tasks or revoke sharing that was already authorized.
- Cage needs your own proxy and your own eligibility to use Claude. Passing the network checks means the current configuration and sampled evidence pass. It cannot guarantee that a third-party account will not be restricted.
- By default, outbound public traffic supports IPv4 TCP, and DNS goes through the same proxy. Public UDP, IPv6, ICMP, and direct connections from the environment to the host or the LAN are restricted. After you enable Tailscale, authorized private-network devices can connect through a separate channel.
- Closing the window, locking Cage, stopping the environment and signing out of an account each have different effects. Check [Closing, locking and signing out](workbench.md#close-lock-and-sign-out) before you act.
