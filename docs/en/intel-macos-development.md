# Building and verifying on Intel Macs

Public releases provide the Intel Mac installer `Cage-<version>-macos-amd64.dmg`. Like the Apple Silicon one, it is signed with Developer ID and notarized, and supports in-app updates. The environment on an Intel Mac is also Debian 13 (x86_64) with the same workbench as on other platforms. The minimum host version is macOS 14, and hardware virtualization has to be available (`sysctl kern.hv_support` is 1). This document covers source builds, CI and the acceptance scope.

## How it runs

Intel Macs run the environment with the bundled QEMU and Hypervisor.framework hardware virtualization, and Apple Silicon keeps using Virtualization.framework. Both share Cage's account, workbench, project sharing and network check flows.

## Build a separate test package

You need Xcode, Go (the root module requires 1.26.10 and `tools/tailnet` requires 1.27.3, both as minimum versions), Node.js, Python 3.11+, Meson, Ninja, pkg-config, and gettext, pixman and libffi for source builds. GLib and PCRE2 are built by the build script from pinned source versions. The dependency tools must be in `PATH`; for downloading the Go toolchain online, offline preparation and pre-build checks, see the [macOS source build notes](../../.github/CONTRIBUTING.md#building-macos-from-source).

The QEMU configuration stage (`mkvenv`) needs, besides the `qemu.qmp` that comes with the source archive, four pure-Python build packages: `pip`, `setuptools`, `wheel` and its runtime dependency `packaging`. `scripts/build-intel-macos-runtime.sh` pins the versions and SHA-256 of these four (the same as [dependencies.json](../../packaging/windows/dependencies.json) of the Windows build), caches them in `_output/intel-runtime/python-wheels/` after download and verification, and when calling QEMU's `configure` automatically sets `PIP_NO_INDEX=1` and a `PIP_FIND_LINKS` that points to this cache directory (passed as a `file://` URI, which works with paths that contain spaces), so PyPI is no longer accessed ad hoc during configuration. These packages are used only for the build and do not go into the installer.

If the current network cannot reach `files.pythonhosted.org` directly or you need an offline build, use either of these:

- Get the `.whl` files of the four pinned versions above through an available channel in advance, check their SHA-256 and put them into `_output/intel-runtime/python-wheels/` before running the build (the script reuses and verifies the cache directly and does not download), or point `PIP_FIND_LINKS` at a local wheel directory.
- In the separate Python environment that `CAGE_BUILD_PYTHON` points to, first run `python -m ensurepip --upgrade`, install the verified `wheel` and `python/wheels/qemu_qmp-0.0.6-py3-none-any.whl` from the QEMU source archive, then set `PIP_NO_INDEX=1` in the build session.

```sh
bash scripts/build-app.sh --intel-macos-test
```

The output is `_output/Cage Intel.app`, and `CAGE_BUILD_OUTPUT` can set another absolute `.app` path. The bundle contains the standalone runtime, licenses and the required source material, and no system disk, account or proxy configuration. The test bundle uses a separate app identifier and the default configuration directory `~/.claude-cage-intel-test`. Update it with a new test bundle.

## GitHub Actions artifacts

The three-platform checks run the Intel build separately on `macos-15-intel`. The artifact is named `cage-macos-amd64-test`, next to `cage-macos-arm64-test`. The Intel job builds the full `Cage.app` with the standard `scripts/build-app.sh`, including QEMU/HVF, the Linux boot firmware and the matching source material. The local standalone test bundle is only an extra option that isolates the app identifier and configuration.

Before upload, the Go, workbench, update and account checks run, the x86_64 architecture of the main program and the runtime is checked, and the signature and executable permissions are verified again after unpacking. GitHub-hosted runners do not start nested virtual machines, so the first environment installation and workbench acceptance still need records from a real Intel Mac.

## Official releases

The release flow (`release.yml`) runs the release job of `macos-intel-build.yml` on `macos-15-intel`: it compiles the QEMU runtime from the pinned source version (without reading the cache), signs and notarizes the app and the DMG with the same Developer ID certificate, and produces `Cage-<version>-macos-amd64.dmg`. Both macOS installers ship the same Mihomo, and the matching source is published once, by the Apple Silicon job only. Before publishing, all four installers (Apple Silicon, Intel, Windows and Linux) have to pass verification. After publishing, the website build downloads both DMGs again and checks the signature, notarization, version and architecture of each.

The in-app update chooses the installer by processor: the Intel version accepts only `macos-amd64.dmg`, and when a version has no Intel installer it does not switch to the Apple Silicon one. The `--intel-macos-test` test bundle uses a separate app identifier and is not part of the update channel.

## Verification scope

A successful build does not mean workbench acceptance is done. When contributing, record the following evidence and the platforms not verified separately:

- First environment installation, resuming after an interruption, and cold start.
- Workbench terminal, browser, editor, saving projects in both directions, running, Git writes and stopping sharing.
- Internet turned off, proxy failures, network checks and the authorization gate.
- Stopping, cold start, disk persistence, and running the installer outside the source directory.
- Apple Silicon build regressions, and Linux and Windows checks of shared code.

The models and macOS versions covered by acceptance on real machines are stated in the release notes. Passing CI does not mean every Intel Mac and macOS version was verified on a real machine.
