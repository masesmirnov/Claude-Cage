---
title: Network and proxy
description: Import nodes and subscriptions, set up multi-hop relays, and understand the rules for network checks, time zone and exit changes.
group: Getting started
order: 2
keywords: Clash Mihomo YAML VLESS REALITY ML-KEM SOCKS5 SSH private key residential IP DNS DoH pause offline proxy chain subscription
---
<figure class="guide-shot">
  <a href="../screenshots/proxy-subscription.jpg" target="_blank" rel="noopener" aria-label="View original: adding a subscription link and the first-time host download option"><img src="../screenshots/proxy-subscription.jpg" alt="Adding a subscription link and the first-time host download option" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>Adding a subscription link and the first-time host download option. Screenshot version: 0.1.7-rc.1 (development build) · UI test stand on Windows 11 x64 · 2026-11-11. <a href="../screenshots/proxy-subscription.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Import from local proxy software

The proxy page of the first installation and "Settings → Network and proxy" on the local computer automatically look in the current user's configuration directories for Clash Verge Rev, Clash Neo, Clash Party (formerly Mihomo Party), Clash Nyanpasu, Clash Verge, Clash/ClashX, Mihomo, FlClash and SS/SSR configurations, and on macOS also for ClashX Meta (`~/.config/clash.meta`) and Surge configurations. When something is found, the software name, the configuration name and the number of importable nodes are shown. Click "Import this configuration", then choose the exit below and click "Apply proxy". You do not need to start the original software or enter its local port.

The automatic search for Clash/ClashX covers only the traditional configuration directory (`~/.config/clash`). Clash installed from the App Store on macOS (app identifier `com.hako.network`, also shown as Clash in Finder) is not covered: open the configuration you want in its "Profiles" library, save it as YAML with "Export…", then select this file in Cage through "Add source → Node configuration". If the exported file only references remote providers and has no specific nodes, use a configuration that contains nodes, such as the subscription from your provider. For how to export, see the [Clash Mac guide](https://clash.md/zh/guide/macos#%E7%AE%A1%E7%90%86-profile).

Cage copies the nodes and authentication parameters, and the built-in core connects on its own. The original software's configuration, groups, routing rules, system proxy and listening ports stay as they are. If a Clash Verge subscription record has an HTTPS link, it is kept too and can be updated manually on Cage's "Subscriptions" page. The import itself reads the local copy and does not download the subscription. The currently active configuration includes cached provider nodes. Uncached or incompatible nodes are pointed out, and Cage does not run the original software's configuration scripts. `nexo` of Clash Neo and `ninja` of Clash Verge Ninja are private protocols of those clients' own cores, which the bundled standard Mihomo core cannot parse. Such nodes are listed as skipped with the reason in the preview and the import result. Get a standard Mihomo-compatible node for the same exit from your provider, then import it.

A Surge configuration is read for the nodes in `[Proxy]` and `[Proxy Group]`, local `#!include` files in the same directory are followed, and `underlying-proxy` is converted into a proxy chain. A remote `#!include` is not downloaded, and those nodes have to be imported after exporting the full configuration in Surge. WireGuard, Snell v4 and later, SSH with a keychain private key, ShadowTLS that is not Shadowsocks, and nodes chained to a group with several members are listed as not imported in the preview.

The automatic search is limited to the data directories that software commonly uses. If configuration files saved with `age` encryption are detected, such as those of `FlClash for oixCloud`, Cage does not decrypt the private configuration and marks the client name and the reason it cannot be imported directly in the list. First export a plain-text Clash/Mihomo configuration with nodes from the original software or the provider, then import it through "Add source" or add the nodes manually. On Windows, FlClash for oixCloud may also be installed in `%APPDATA%\com.follow\FlClash for oixCloud`, with the configuration saved in a private encrypted format that starts with `FLEN`. Cage likewise only marks the reason it cannot be imported directly. Get a compatible Clash/Mihomo subscription or YAML from the provider's user center or the client's export entry. SakuraCat on Windows (`%APPDATA%\SakuraCat\SakuraCat`) saves its configuration in a private format, and Cage only marks it in the list and explains how to migrate: get your personal Clash/Mihomo subscription, YAML or node share links through an export entry SakuraCat supports or the provider's user center, then import through "Add source". Its local proxy port cannot be used directly as a node. Portable versions, custom directories and other formats can also be imported through "Add source". A remote connection does not read the proxy software configuration on the server. Upload the configuration you want to use manually.

## Import your own proxy

Open it from "Set up network and proxy" on the home page, or go to "Settings → Network and proxy". Click "Add source" and choose an import method:

| Source | How to fill it in |
| --- | --- |
| Subscription link | Enter a name and an HTTPS node subscription URL. If there are no usable nodes the first time, you can explicitly tick "Download this subscription over the host network". |
| Node configuration | Drag in or click to select an exported YAML, YML or JSON file (at most 8 MiB each), or paste Clash/Mihomo YAML or node share links, one per line. After it is read you can edit it, and "Import and verify" completes the import. |
| Manual node | Choose HTTP, SOCKS5 or SSH, and enter the server, port and authentication. The SSH default port is 22 and the user name is required; you can choose password or private key authentication. Private key authentication needs the full private key pasted in, and an encrypted private key also needs its passphrase. |

Click "Import and verify", go to "Nodes", choose the final exit, then click "Apply proxy". A locally imported source (local YAML, pasted content, manual nodes) can be edited on the "Subscriptions" page: saving after pasting or selecting new YAML updates this source in place, and nodes whose names did not change keep the node selection, proxy chain and per-node exit rules. When the update would remove the current exit or relay, it is refused and the original configuration is kept. On the same edit page you can change a node's server and port, the authentication and protocol parameters stay the same, and the exit check has to pass again after the change. The nodes of a subscription link source are decided by the provider and their addresses cannot be changed in Cage, so update the subscription. "Speed test" on the "Nodes" page measures latency for the current list, 4 nodes at a time, and hovering over a failed node shows the reason (core not loaded, speed test timeout or upstream failure). After the test, "Use the fastest" appears. It only sets the fastest node as the exit waiting to be applied, and you still need to click "Apply proxy" to switch and check the network again. "Save settings" is for other settings and does not replace applying the proxy. A selection that is not applied is only a draft.

"Import and verify" checks the node format and core configuration; after it succeeds you still need to verify the actual connection and exit:

1. After applying the node, click "Verify exit" in "Settings → Network and proxy". This check makes a real HTTPS request through the selected proxy, confirms it gets the exit IP and location, and compares them with the expected exit; other proxy clients on the host being able to reach the internet does not replace this step.
2. Start the work environment and look at the network status at the bottom and the check results. "Online" is shown only after the exit samples of the host, the environment terminal and the browser and the other key checks pass. For failed items, see [Why it is still offline after applying a node](#why-the-node-is-applied-but-still-offline).

A subscription or local configuration can be Clash/Mihomo YAML with `proxies` or `payload` nodes, a list of share links, one per line, or its Base64 encoding (a v2rayN-style subscription). A local import can paste one or more share links directly, and "Local import" is used when the source name is left empty. Supported share links:

| Protocol | Link format | Notes |
| --- | --- | --- |
| Trojan | `trojan://password@server:port?sni=…#name` | Supports `sni`/`peer`, `allowInsecure`, `alpn`, `fp`, and the transports `tcp`, `ws`, `grpc`, `h2` |
| VLESS | `vless://UUID@server:port?security=tls\|reality…#name`, or Shadowrocket's `vless://Base64(auto:UUID@server:port)?remarks=…` | Supports `flow`, `sni`, `fp`, `pbk`/`sid` (Reality) and the same transports. `encryption` other than `none`, `xhttp`, `kcp` and `quic` are not supported yet |
| VMess | `vmess://Base64(v2rayN JSON)`, or Shadowrocket's `vmess://Base64(cipher:UUID@server:port)?remarks=…` | Supports `tcp`, `ws`, `grpc`, `h2` and TLS. Shadowrocket links also support `obfs=http` |
| Shadowsocks | `ss://Base64(method:password)@server:port#name` (SIP002) or the old whole-string Base64 | Only the `obfs-local`/`simple-obfs` plugin is supported |
| Hysteria2 | `hysteria2://` or `hy2://auth@server:port?sni=…&obfs=salamander…#name` | Supports `insecure`, `mport`, `pinSHA256` |
| TUIC | `tuic://UUID:password@server:port?congestion_control=…#name` | TUIC v4 token links are not supported yet |
| AnyTLS | `anytls://password@server:port?sni=…#name` | Supports `insecure`, `fp`, `alpn` |

VLESS and VMess links exported from Shadowrocket use `remarks` as the node name and support `obfs` (`none`, `websocket`, `grpc`, `h2`, and for VMess also `http`), `obfsParam`, `path`, `tls`, `peer`, `allowInsecure`, `alpn`, `fp`, `tfo`, `udp` and VMess's `alterId`. Links with `mux` or `xtls` turned on, with `obfsParam` as JSON request headers, or with other parameters are listed in the skip reasons. Use Clash/Mihomo YAML for them.

Links that cannot be converted unambiguously (other protocols, unsupported transports or obfuscation headers, a missing port or credentials and so on) are not dropped silently and are listed with their names in the source's skip reasons. Skip reasons contain no link content or credentials. Native Xray/v2rayN JSON and configurations that only reference remote providers are still not supported. The import takes the supported nodes, proxy chains and node domain resolution settings, and does not take the host system proxy, TUN, listening ports or direct-connection rules from the subscription. Provider nodes of `type: inline` in the same configuration are imported as well, and inline providers with `override` or filter rules are listed in the skip reasons. When a node's `dialer-proxy` points to a group that contains only one node of this source, the proxy chain is imported through that node. When the group has several nodes, `DIRECT`, `use` or filter rules, the node is still skipped.

Ordinary node parameters are kept and handed to the Mihomo core bundled with Cage for validation. For example, a VLESS node copied from FlClash can keep `xudp: true` without changing it to another field by hand. The core may ignore unknown fields. After the configuration passes validation, you still need to apply the node and check the actual exit. The rule that blocks public UDP for the environment is not affected by these protocol options.

VMess, VLESS and Trojan WebSocket nodes can import the legacy fields `ws-path` and `ws-headers`. The node must explicitly set `network: ws`. Cage converts the path and headers to `ws-opts.path` and `ws-opts.headers`, and saved legacy nodes are converted when the proxy is applied. The new and legacy fields may coexist, but the paths must match, and headers are merged by name, ignoring letter case in names. If the values of the same header conflict, the field is written twice, or a legacy field is used for another transport, the source shows the specific reason, and you need to edit that node and import it again.

Hysteria2 nodes can use `mport` to specify a port-hopping range and `pinSHA256` to specify a certificate fingerprint. On import, these are converted to fields the core supports, and the features are kept. If a node uses an unsupported protocol, references a local file or network interface, has duplicate management fields, has conflicting alias parameters, or a proxy chain is unavailable, the node is skipped, and the source shows the number imported, the number skipped and the reasons. Click "See reasons" to expand the specific nodes. Proxy chains that depend on failed nodes are also skipped. If all nodes are skipped, the import fails. When an update affects the current exit or a relay node, the original configuration is kept, so apply another node first and then update. The remaining nodes must also pass the core configuration validation as a whole. If validation fails, the original configuration stays unchanged, and you can export a diagnostics bundle from "Logs and diagnostics" in settings to see the validation record.

When adding an SSH node by hand, you can enter trusted public keys in "Server public key", one per line; if empty, the server identity is not verified.

An SSH node (`type: ssh`) can use your own VPS directly as a fixed exit. The server only needs SSH enabled, with no separate proxy service to deploy. Authentication can use `password` or `private-key`. `private-key` must hold the PEM private key content itself (including `-----BEGIN ... PRIVATE KEY-----`), nodes that reference a local private key file path are skipped, and an encrypted private key can be combined with `private-key-passphrase`. Pinning the server public key with `host-key` is recommended (the `ssh-ed25519 AAAA...` part of the `ssh-keyscan` output). Without it, the core does not verify the server's identity. When `host-key-algorithms` is not written, Cage limits the negotiated algorithms to the type of the public key you entered, so the one you pinned is used even when the server has several host keys enabled. An explicit `host-key-algorithms` is used as written. SSH nodes forward TCP only. Example:

```yaml
proxies:
  - name: my-vps
    type: ssh
    server: 203.0.113.10
    port: 22
    username: root
    private-key: |
      -----BEGIN OPENSSH PRIVATE KEY-----
      ...
      -----END OPENSSH PRIVATE KEY-----
    host-key:
      - "ssh-ed25519 AAAA..."
```

The same subscription address may return different formats depending on the client identity of the request. Cage downloads with a Clash client identity. When the provider returns YAML, it can be imported. When it returns Base64 or a list of share links, it is imported by the share link rules above.

`dns.proxy-server-nameserver` in Clash/Mihomo YAML is saved with the source for the usable entries, and at most 4 remote HTTPS DoH addresses are used (domain names are supported). Entries that are not HTTPS, are local or private network addresses, contain a user name and password, carry `#` parameters (such as `#skip-cert-verify=true` or `#h3=true`) or exceed the limit are ignored and do not block the node import or the subscription update. When no custom address is used, Cage falls back to its own "Node domain resolution" setting. An address that ends exactly in `#DIRECT` is used with that suffix removed: Cage already connects to node DNS directly through the physical network adapter, which has the same effect as `#DIRECT`. Other forms such as `#direct` or `#DIRECT&h3=true` are still treated as carrying parameters. They resolve only the server domain names of the specific nodes in this source. Business DNS, subscription downloads and other sources keep their own settings, and the resolver's own domain name is bootstrapped through Cage's "Node domain resolution" setting. A subscription update replaces or removes this list in sync, and an imported subscription has to be updated once to get the setting. Importing from a local client keeps the usable list by the same rules. Cage does not take the subscription's business DNS, DNS listening port, hosts or global DNS matching rules.

The built-in core tells node resolvers apart by domain name. When several sources use the same node domain name with different DNS, importing, updating or applying reports an error and keeps the original configuration. Make the node DNS of these sources the same, or remove the conflicting source.

<figure class="guide-shot">
  <a href="../screenshots/proxy-manual.jpg" target="_blank" rel="noopener" aria-label="View original: entering an HTTP / SOCKS5 node manually"><img src="../screenshots/proxy-manual.jpg" alt="Entering an HTTP / SOCKS5 node manually" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>Entering an HTTP / SOCKS5 node manually. Screenshot version: 0.1.7-rc.1 (development build) · UI test stand on Windows 11 x64 · 2026-11-11. <a href="../screenshots/proxy-manual.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Migrate a proxy chain from the original client to Cage

If an old configuration shows "The proxy chain needs migration", first look in the original client at the nodes actually passed through. For example, `127.0.0.1:10808` that v2rayN listens on can only hand traffic to v2rayN and cannot tell Cage which exit is finally used. Cage disables such nodes and keeps the old configuration for comparison.

1. In v2rayN, select the relay and the final exit of the original chain and use "Export share links to clipboard (multiple)". In Cage's migration notice, click "Import nodes", enter a source name, paste one link per line, then click "Import and verify". You can also get there through "Add source → Node configuration". With Clash, import a configuration with specific nodes from the existing proxy software, or import Clash/Mihomo YAML. If a hop of the original chain cannot be imported, get a compatible node configuration for that hop and continue.
2. Open "Nodes". With only one remote node, choose "Single node". If you used to reach a residential proxy through a relay, choose "Chained proxy", select the relay and the residential exit in order, and check that the preview is `Cage → relay node → residential exit`.
3. Click "Apply proxy", then "Verify exit", and check the IP and region. After starting the environment, confirm that the network status at the bottom is "Online". If an account was bound separately to an old local node, a usable node has to be chosen for it again as well.

When filling in manually, the "Server" field should hold the remote node address given by the proxy service. For example, replace the address and port below with the values from your provider, and fill in authentication too when it is required:

```yaml
proxies:
  - name: Residential exit
    type: socks5
    server: proxy.example.com
    port: 1080
```

## Reach a residential exit through a relay

If a residential node cannot connect directly, switch to "Chained proxy" on the "Nodes" page. Choose the relays in connection order, set the residential node as the "Final exit", and click "Add relay" when you need multiple relays. Nodes can come from different sources.

Any non-exit relay hop can have 1 node selected, or several nodes or a whole subscription for automatic switching (the final exit is always locked to a single fixed node, so the outward IP does not drift):

- **Single node**: with only 1 relay node selected, it is used as a fixed single-node relay.
- **Several nodes / a whole subscription**: click "+ Relay" / "Set as exit" on the nodes in the list below (or "Select all as relay" in the region bar), or select several specific nodes in the dropdown of the relay input (across sources, at most 300) or choose a whole subscription directly (it follows node additions and removals when the subscription updates). With several nodes, you can choose "Failover" (the priority order can be changed) or "Lowest latency" below that hop.

The relay group is handled by the built-in Mihomo core, which fails over or picks the best node within the candidate pool, and the relay node currently in effect is marked live in the chain summary at the top, the chain preview and the node list. If every node in the group is unavailable, the network stays off and does not fall back to a direct connection. When a subscription update removes some offline nodes from a hand-picked pool, the invalid entries are cleaned up automatically and service continues as long as the pool still has usable nodes. If all usable nodes are removed or the fixed exit is removed, the update is refused and the original configuration is kept.

Check the preview before applying, for example: `Cage → relay group (daily provider) → residential proxy → target site`. The target site sees the final exit. A subscription update does not overwrite a saved combination. When a fixed node in use is removed, the original configuration is kept and an error is shown, and you need to choose again.

<figure class="guide-shot">
  <a href="../screenshots/network-settings.jpg" target="_blank" rel="noopener" aria-label="View original: network and proxy page and exit change rules"><img src="../screenshots/network-settings.jpg" alt="Network and proxy page and exit change rules" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>Network and proxy page and exit change rules. Screenshot version: 0.1.7-rc.1 (development build) · UI test stand on Windows 11 x64 · 2026-11-11. <a href="../screenshots/network-settings.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Why the node is applied but still offline

The proxy core being ready and the work environment being allowed online are two steps. After the environment starts, business internet access stays off first while the key checks run: exit, DNS, system and browser configuration, shared directories, host management interfaces and network blocking. The DNS item also requires that the resolver points only to addresses inside the environment and that direct UDP/53, TCP/53 and DoT/853 connections to public DNS do not bypass the gateway. The host management interface item also probes the link-local metadata address and the configured user proxy port. The IPv6 item requires that the environment has zero global IPv6 addresses and checks the routes or reject records. A missing probe result is shown as unknown. Internet access stays off when any key item fails or evidence is missing.

A macOS host selects only physical exits with a usable IPv4 address from the hardware ports reported by `networksetup`. Tunnel, bridge and virtual machine interfaces such as `utun`, `bridge`, `vmen`, `vmenet`, `vmnet`, `tap`, `lima`, `awdl`, `llw`, `p2p`, `gif`, `stf`, `anpi` and `ap` are not bound as the proxy exit even when they have an address or a default route.

A Windows host selects only hardware network adapters with a usable IPv4 address and a default route. Virtual adapters such as VPN, TUN and virtual machine NAT are not selected. When the physical adapter is bridged to a Hyper-V external virtual switch, the physical adapter itself has no IPv4, and Cage uses the management `vEthernet` adapter with the same MAC address and an IPv4 default route. If the host has no usable hardware IPv4 adapter or twin adapter with the same MAC (for example when the physical port is passed through or dedicated to a Hyper-V software router virtual machine), Cage falls back to accepting a host Hyper-V virtual Ethernet adapter (`Hyper-V Virtual Ethernet Adapter`) with a valid unicast MAC, a preferred IPv4 address and a default route. The `Default Switch` without a default route and other virtual adapters such as TUN, VPN and TAP are still excluded.

If a directly connected node uses a Tailscale private address (`100.64.0.0/10`, `fd7a:115c:a1e0::/48`) or an address in a private subnet directly connected through another adapter of the host, Cage binds only that node to the adapter the host route points to (for example `Tailscale` on Windows, `utun*` on macOS, `tailscale0` on Linux), while DNS and public proxy nodes stay bound to the physical adapter. Later-hop nodes relayed through `dialer-proxy` are not rebound to a host adapter.

Exit detection reads the public IPv4 address through the selected proxy and covers services of several independent networks and operators in order: `https://ipv4.icanhazip.com/`, `https://checkip.amazonaws.com/`, `https://whatismyip.akamai.com/`, `https://1.1.1.1/cdn-cgi/trace` (only the `ip=` line of the response is read), `https://api.ipify.org/` and `https://ipv4.geojs.io/v1/ip`. When a service fails, the next one is used immediately. When a service has no result within 1 second, the next one starts at the same time, and the first valid public IPv4 is taken. All requests go out only through the selected proxy and carry only Go's default User-Agent, with no cookies, credentials or other custom headers. A dual-stack node completes the check with its IPv4 exit. Only when a node in the currently selected chain (including the nodes in front) has a server that is a pure IPv6 literal address does the built-in proxy core turn on IPv6 at the top level, so that proxy server can be reached over host IPv6. This switch applies to the whole core, and while it is on, node servers given as domain names may also resolve to IPv6 addresses and connect over host IPv6. Nodes that are not selected (including nodes used only as account-specific nodes) do not turn it on, so a pure IPv6 literal node can connect only when it is selected as the environment exit or is on the selected chain. The core's `dns.ipv6` is always `false`, and the guest IPv6 block and the IPv4 exit rules do not change. The host, the environment terminal and the browser use the same detection method. When the startup check cannot get a valid address, business internet access stays off, and you can retry later or check the node. When all detection services time out, Cage sends one more request through the same proxy to `https://www.gstatic.com/generate_204`, which the node latency test uses, only to tell the causes apart: on a 204 it says the node exit may be blocking the detection services by domain name, and you can change the node or ask your proxy provider to allow any of the detection addresses above. If that also times out, it says the node may be unreachable, and you need to check the node address, port, account and password and the network from the host to the node. The result of this request is not used as the exit address and does not open internet access.

Click the network status at the bottom to see the failed items, fix them, then check again. When the core is running but the environment has not started, it shows "Waiting to start environment". "Connected" is shown only when the critical checks pass and the network access authorization is valid.

"Exit sampling is incomplete" lists the paths that did not get a result, namely the host, the virtual machine terminal or the browser, along with reasons such as a timeout, the HTTP status returned by the detection channel, or a missing address. A passing terminal proxy check only proves that this terminal sample succeeded. The host and browser must each still get results. The dynamic IP rule decides which exit addresses are acceptable. When sampling fails, you still need to detect again.

If the browser's exit sampling gets no response or returns HTTP 503, Cage waits one second and retries once. Internet access stays off during the retry. If it keeps failing, the last detection result is kept. If the browser configuration does not match, or the response lacks an exit address, first fix the corresponding failed item. When the environment is ready but only the network check failed, the page shows "Environment started, but the network check did not pass", and you can recheck the network directly.

While offline you can still use terminals, shared files and local services inside the environment. `localhost` in the browser address bar means the current Cage environment, and dev servers should be started in a Cage terminal.

<figure class="guide-shot">
  <a href="../screenshots/region-settings.jpg" target="_blank" rel="noopener" aria-label="View original: time zone and language settings that follow the exit IP"><img src="../screenshots/region-settings.jpg" alt="Time zone and language settings that follow the exit IP" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>Time zone and language settings that follow the exit IP. Screenshot version: 0.1.7-rc.1 (development build) · UI test stand on Windows 11 x64 · 2026-11-11. <a href="../screenshots/region-settings.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Download network for system images

The system image is downloaded over the host network, separately from the proxy nodes of the Cage environment. Software such as Clash can take over these downloads with only "System proxy" turned on, without TUN. The download connections are not bound to the physical adapter and do not change the proxy software's nodes or rules. If the host proxy rules set the download site to direct, Cage follows that rule. When the host has no proxy configured, a direct connection is used.

- macOS: reads the system HTTP, HTTPS and SOCKS proxies and PAC. Each request and redirect is resolved by its target address.
- Windows: reads the current user's system proxy. PAC and auto-detection are resolved by target address through WinHTTP.
- Linux: supports proxy environment variables, the GNOME manual desktop proxy and host TUN. In this build, if GNOME automatic PAC is encountered, it stops and asks you to switch to TUN or proxy environment variables. For other desktop environments, set proxy environment variables or turn on TUN.

When started from a terminal, the `HTTP_PROXY` or `HTTPS_PROXY` for the target protocol takes priority over the system settings, `ALL_PROXY` is the default proxy, and the matching `NO_PROXY` exceptions are respected. These host settings are not passed into the environment. When the proxy cannot be reached or a configured PAC fails to resolve, the download stops and does not switch to a direct connection because of the failure. After fixing the host proxy, continue the installation on the setup screen, and existing downloads try to resume.

System images and development tools prefer official sources. If the Debian image download fails, Cage tries a mirror in mainland China of the same fixed version. Debian package sources and Linux tools try backup mirrors when official sources are unavailable. Each download path keeps its original digest, package signature or app signature checks, and custom Debian package sources are kept as they are.

Processes inside the environment and development tools downloaded inside the environment keep using Cage's own proxy. A successful system image download does not mean the network check passed, and entering the workbench still needs the environment's network and isolation checks to be completed.

## Time zone, language and exit rules

Under "Settings → Time zone and language", choose to follow the exit or set it manually. Automatic mode looks up the exit location through the proxy and does not use the host location instead. If location lookup fails, you can retry or switch nodes. When you set the time zone and language manually, you still need to confirm the exit country or region.

The "IP change rules" on the network page are saved per final exit node. They support a static IP, and a dynamic IP within the same city, the same state or province, the same country or region, or any region. City mode also checks the country and state or province. Switching the final exit restores that node's rule automatically. A node used for the first time takes over the current static or dynamic mode and allowed range, and binds its own IP or region after it is checked through the proxy and confirmed as an exit outside mainland China. Changing only the relay, refreshing a subscription, rechecking or restarting keeps that node's baseline.

For example, residential nodes 001 and 003 are each bound to their own fixed IP, and switching back and forth uses the matching address automatically. If the same residential node changes its IP unexpectedly, internet access is still paused, and you need to confirm and edit the rule explicitly. When an older configuration did not record which node the exit baseline belongs to, the original rule stays in effect until you explicitly apply a node, which is then checked and bound.

Exits in mainland China are not allowed. When the detected address matches the built-in mainland China network list, or the location result is mainland China, internet access for the business stays off. Neither a static IP nor "any region" can be exempted. If the exit country or region cannot be confirmed, it also stays off, while offline terminals and files remain usable. Location and the network list may have errors. Sampling runs periodically in the background, and it cannot guarantee that every connection of a third-party proxy uses the same exit.

Saving settings that affect the system environment may require a restart, so save your files first. A running task is not silently restarted just because the backend detects a location change.

## Pause, resume and network switching

Click the status at the bottom to pause internet access manually. Pausing cuts existing external connections and keeps local tasks and file operations. Closing and reopening Cage, or refreshing a subscription, does not lift a manual pause.

The backend checks the exit and the environment configuration regularly. When all exit detection services time out, Cage keeps retrying until the current network permission expires and does not extend the permission. If it is still not confirmed at expiry, internet access is turned off and a full recheck is attempted. When the exit or the environment configuration is found not to match the rules, access is paused immediately. After the host changes networks, it tries to recover and runs a full recheck. A pause you made yourself still has to be lifted by you. After the control service is lost, the existing network authorization is closed when it expires. A fixed exit also has to be guaranteed by the proxy service itself, and periodic sampling cannot prove that all connections use the same IP.

The first automatic full recheck is attempted 15 seconds later. After a failure, it waits 30, 60, 120 and 240 seconds in turn, and then 300 seconds each time. The actual start time also depends on environment readiness, the current operation and memory pressure. The network state shows the remaining wait time or the reason for waiting. A recheck must obtain all critical evidence, and automatic recovery does not change the saved exit rules.

## DNS and diagnostics

Business DNS is forwarded through the selected proxy. The entry is under "Settings → Network and proxy":

| Setting | Default | Purpose |
| --- | --- | --- |
| Encrypted DNS | `https://1.1.1.1/dns-query` | Used by business DNS inside the environment, the DNS item of the network checks and the built-in core's own resolver, and sent through the selected node. |
| Backup encrypted DNS | Empty | One HTTPS DoH address per line, up to 4. When the main endpoint fails to connect or returns 429 or 5xx, the next one is used in order, also sent through the selected node. The endpoint that succeeded most recently is used first, so queries do not wait every time for a blocked endpoint to time out. After switching to a backup endpoint, one query every 5 minutes tries the main endpoint first, and when the main endpoint is back it is preferred again, so a single occasional failure does not leave you on a backup endpoint or public DNS for long. |
| Public DNS fallback | Off | When on, Google Public DNS `https://8.8.8.8/dns-query` is added after the endpoints above. |
| Node domain resolution | `https://1.1.1.1/dns-query`, `https://223.5.5.5/dns-query` | Resolves node server domain names over the host network and serves host network downloads. Only DoH addresses with a numeric IP are accepted, because there is no other resolver at this step. When the encrypted DNS or a backup endpoint is a domain name, that name is also resolved by the services here over the host network (not through the selected node), so these providers see that DoH domain name. |

The network checks, guest DNS and the built-in core read the same set of endpoints, so a check never uses one endpoint while actual resolution uses another. When all endpoints are unavailable, the error lists the endpoint host names and points to the settings above. The endpoint path is not shown, because some services put a personal resolver ID in the path.

When you save any of the DNS settings above, a running environment restarts. When the environment starts, the built-in proxy core also switches to the new encrypted DNS, backup endpoints and node domain resolution, in line with the environment's business DNS and the network checks, and the node does not need to be applied again.

The public DNS fallback is off by default: when it is on and the endpoints you set are unavailable through the node, domain queries inside the environment are sent to a second provider in exchange for availability. If you chose a certain DoH so that only one provider sees your queries, keep it off and enter endpoints you trust under "Backup encrypted DNS". Backup endpoints and node domain resolution are saved in `dns.json` in the configuration directory, separately from the main configuration, so older versions reading the main configuration are not affected. After going back to an older version, these additional settings do not apply.

If the selected proxy exit interrupts `curl`'s TLS 1.3 handshake during installation or tool downloads, you can explicitly turn on "Compatibility mode for installs and tool downloads (limit curl to TLS 1.2 at most)" under "Settings → Network and proxy". This switch is off by default and applies only to temporary `curl` calls during environment installation, tool updates and component downloads. It does not change the TLS version of normal browsing, conversations and API connections.

By default the exit location is looked up only with the five services ipwho.is, IP.SB, ipwhois.app, GeoJS and ipapi.co. If none of them is available through your node, you can explicitly turn on "ipinfo.io as a backup service for exit location lookup" under "Settings → Network and proxy". This switch is off by default and is independent of the install compatibility mode. When it is on, and only when all five fail, the measured exit IP is sent through the selected node to the third party ipinfo.io (a request to `https://ipinfo.io/<exit IP>/json`, without an account, cookies or project identifiers) in exchange for the country or region and the time zone. Its result is used only for the country-level decision: the state, province and city stay empty, nothing is bound to or decided about a state, province or city scope from it, and such rules keep internet access off when there is only an ipinfo.io result. The exit check of account-specific nodes follows the same switch.

Resolving node domain names at startup is part of preparing communication and is separate from the environment's business DNS. Cage does not change the host's system proxy or TUN, or the nodes of other proxy software on the host.

On the proxy page, "Diagnostics" can check the core status, restart the Cage core, or choose an independent listening port. If a port is in use, select an unused port, then restart the environment as prompted. For specific symptoms, see [Troubleshooting](troubleshooting.md#node-applied-but-no-internet-access).

### VLESS REALITY handshake fails

After moving VLESS + TCP + REALITY nodes from clients such as V2rayN, the configuration may pass validation while real HTTPS requests fail and the core log reports `REALITY authentication failed`. First compare the original client and server parameters one by one, including the server, port, UUID, transport, SNI, client fingerprint, flow, public key and short-id; correct configuration syntax can still have handshake compatibility problems.

Once the parameters match, check `reality-opts.support-x25519mlkem768` following the [official Mihomo TLS documentation](https://wiki.metacubex.one/config/proxies/tls/#reality-optssupport-x25519mlkem768); this option supports the X25519-MLKEM768 key exchange. For nodes that need this compatibility option, keep the original public key and short-id in the node's existing `reality-opts` and add:

```yaml
reality-opts:
  public-key: <original node public key>
  short-id: <original node short-id>
  support-x25519mlkem768: true
```

This is a configuration fragment inside the node; put it back into the full Clash/Mihomo YAML, then import and apply again. Keep the original configuration, change only this one option at a time, and repeat the same HTTPS and exit checks. Some nodes connect again after this option is turned on; use it as the original node and server require, and do not add or rewrite parameters on all REALITY nodes unconditionally. If it still fails, keep the logs and keep troubleshooting; this error alone does not tell the server version or settings, and do not handle it by turning off certificate verification, relaxing exit rules or enabling direct fallback.

### Handshake timeout on TLS nodes without client-fingerprint

Some VMess, VLESS, Trojan and similar nodes with `tls: true` (common with TCP-type transports such as `network: grpc`) and **no `client-fingerprint` set** connect fine on older Mihomo versions (such as v1.18.x built with Go 1.22). On the Mihomo built with Go 1.26 that is bundled with Cage (v1.19.33 and later), the core log keeps reporting `connect error: context deadline exceeded`, all exit probes time out and internet access stays off.

This is because Go 1.26 carries a post-quantum key exchange (X25519MLKEM768) in the TLS handshake by default, which makes the ClientHello larger, and some node servers or links in between drop it. "Compatibility mode that sends the TLS ClientHello in fragments" in Settings applies to the HTTPS handshake with the target site inside the proxy tunnel and does not rewrite the TLS fingerprint the built-in core uses to connect to the outer proxy node.

When you see this, add the following explicitly, only for the affected nodes, in the imported Clash/Mihomo YAML:

```yaml
client-fingerprint: safari
```

If `safari` still does not work, try `firefox` (on some links `chrome` and `random` may still trigger the same loss of the large ClientHello). After saving the change, refresh or re-import the source on the proxy page and apply the node again, then run the exit probe and the full network check again and confirm that the exit IP and all key checks pass. Add this only for the affected nodes as needed. Do not rewrite all nodes in bulk, and do not work around it by turning off certificate verification, weakening exit rules or enabling a direct-connection fallback.

## Use SSH over the Tailscale private network

Open "Tailscale" below "Browser" in the sidebar. After authorizing in the Cage browser, you can make SSH work in both directions over the private network between this computer and the Cage environment. For connection steps, public keys and local SSH service requirements, see [Tailscale and private-network SSH](tailscale.md).

Private-network access is enabled by you and is limited by device and SSH authorization. Outer traffic still goes through Cage's controlled exit, and pausing internet access or a proxy interruption affects the connection. This entry is handled separately from the host and LAN direct connections that are blocked by default, and it does not open public listening on the host or subnet routing.
