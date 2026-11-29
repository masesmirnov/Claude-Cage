---
title: Projects, terminal and files
description: Run Claude Code in the workbench or the host terminal, manage shared projects, edit code, pass attachments and learn when tasks end.
group: Daily use
order: 3
keywords: project Claude Code host terminal CLI cage start cage login cage up cage stop cage account editor code-server Git GitHub gh commit push files copy paste shortcuts split view tabs localhost
---
## Open projects and edit files

Terminals and tools run in Cage's Debian environment and use a Linux toolchain. The browser, editor and Claude Desktop are all reached from the same workbench. For the environment's requirements and contents, see [Debian environment](guest-systems.md).

Click the plus next to "Projects" on the left and choose an existing project, or click "Add a local project…" to create one. Enter the project name, add the folders you need to use together one after another, then click "Create project". For example, a "Course system" can bind both its frontend and backend folders. The project name and bindings are saved and stay available on the next start. Without projects you can use the browser and Claude Desktop; terminals and the file editor need a project first.

The first folder is the default working folder. New terminals and Claude sessions start from the default folder, and Claude also gets read and write access to the other bound folders. Git repositories in different folders are still managed separately, and changes and deletions act directly on the original local files, so use version control or backups. `.git` inside projects is readable and writable, so you can stage, commit and switch branches directly in Cage.

Select a project in the project picker and click "Edit name and folders…" to rename it, add folders or unbind them. The default folder links existing session history and must be kept. After changing bindings, the change takes effect for new or reopened Claude sessions; before unbinding, save your files and close the terminals, running sessions and editor of the whole project. Unbinding a folder only stops sharing; the original files and history are kept.

By default the environment caches the names and attributes of project files, which saves a round trip to the host on every read. The cost is that files you change, delete or append to directly on the host are seen by the environment only after up to 20 seconds. Changes made inside the environment are always visible immediately. When you just changed a file on the host and need the environment to see it right away, click "Refresh project files" to the left of the plus next to "Projects". A file that some program has open still has to wait for the cache to expire. If you often edit the same files on the host and in the environment at once, you can turn off "Project file cache" under "Settings → General", and after the next environment start every read goes straight to the host.

The open icon (↗) next to a project edits the default folder in code-server. When a multi-folder project is expanded, each folder also has its own editor entry. The terminal icon (>_) chooses the terminal type, and the existing sessions of all folders in the project are shown together under the project. Project names, session groups and new sessions on the phone use the same bindings.

Select a project in the project picker, click "Remove this project from Cage" and confirm to stop sharing all bound folders and remove it from the list. Save your files and close the project's terminals, running sessions and editor first. The original files and session history are kept, and you can keep using the history after adding the same default folder again. After removing the current project, a remaining project is selected; after removing the last project, the project list is empty. Projects can also be removed while the environment is stopped.

Existing single-folder projects can be edited directly to add more folders. Local projects shared temporarily with the cloud are still authorized separately through "Share a local project…", and sharing ends when you disconnect.

All projects share one environment, tools and accounts. Switching projects does not change the directory of existing terminals, close web pages or revoke earlier sharing. For cloud directories and permissions, see [Cloud deployment and SSH](cloud.md).

Shared files appear as owned by the current user inside the environment, and Git can read the status and history of the open project normally. File contents still belong to the original host directory. Git metadata is shared with the project, and Git operations in the environment update the host repository directly. Hidden files, tool configuration, Git configuration and hooks inside the authorized directory are shared as ordinary project files. Cage does not hide extra files or block writes by filename. Read-only authorization for a whole directory shared from the cloud still applies.

## Use Claude Code in the host terminal

The host CLI is a feature of the full v0.2.2 version. With Node.js 20 or later you can install it from npm. An existing desktop version can also enable the terminal command directly. On macOS, install `cage` under **Cage → Install terminal command…**, then open a new terminal. On Windows, after installing the full version, use `cage` in a newly opened PowerShell or Command Prompt. On Linux, replace `cage` below with `claude-cage`. When the short name is free, install it with `claude-cage install-cli`. [Install from npm](installation.md#install-from-npm)

```sh
cage login
cd ~/Projects/my-project
cage claude
```

`cage login` starts the local environment when needed and opens the **Claude account** sign-in page in Cage's own browser. The terminal reports a successful sign-in only after Claude Code in the environment confirms the authorization. When a valid sign-in already exists, `claude.ai` opens directly. When the local workbench is locked, unlock it in the Cage window and the original command continues automatically.

Type `cage` alone in any directory to see the help. `cage claude` uses the CLI's current default account. If you named an account `sarah`, `cage sarah` chooses it for just this call. When an account name is misspelled, Cage suggests looking at the account list, the prompt stays on the host and the current directory is not shared.

Starting Claude in a new folder adds the **current folder** to the workbench's shared projects, and Claude's changes are written back to the host. After you close the terminal you can still find or remove the project in the workbench sidebar. When run in a subdirectory of an existing project or in another bound folder, the existing project is reused and work starts from the current subdirectory. The root directory, the user's home directory and Cage's private directories follow the workbench's sharing limits. Extra directories passed explicitly (such as `--add-dir ../library`) are shared until the last command that uses them ends. Sign-in, help and status queries do not create a project for the current directory.

When the environment is stopped, a Claude call starts it as needed. You can also run `cage start` in any directory to start the control service and the local virtual machine in the background ahead of time and wait for the environment to be ready. The first time, or when the workbench is locked, finish the setup or unlock as prompted. Terminal-only calls use the workbench's account authorization and network checks, and the file editor, remote display forwarding and virtual audio start when they are used.

### Questions, scripts and sessions

Write the Claude prompt and native arguments after `cage claude` or `cage <name>`. For example, `cage -p` in old scripts becomes `cage claude -p`. To ask directly, use `cage claude "Summarize this project"`, and to pick an account for one call, use `cage sarah "Summarize this project"`.

```sh
cage claude "Explain how this repository starts up"
cage claude -c                        # continue the most recent session in the current directory
cage claude -r "$SESSION_ID"          # resume a specific session
cage claude --model sonnet
git diff | cage claude -p "Summarize the changes" --output-format json
cage claude auth status               # show Claude's authorization status
cage claude mcp --help                # show Claude's MCP subcommands
```

Scripts can read Claude's standard output, standard error and exit code. For streaming output use `-p --output-format stream-json --verbose`. In a state that needs manual authorization, the script gets an error and the message is written to standard error. After the local interactive terminal is closed, sessions still running can be picked up from the workbench. To start a long-running task with Claude's own `--bg`, add the extra directories it needs in the long run to the project binding in the workbench.

### Background service and environment

| Command | Purpose |
| --- | --- |
| `cage start` | Starts or reuses the local control service and virtual machine in the background and returns to the terminal once the environment is ready |
| `cage up` | Opens or brings back the Cage window and keeps the selected local or remote connection. When the local service is already started, you go straight into the workbench. When the service is stopped, the environment selection page is shown, and the local control service starts only after you click "Enter the local workbench" |
| `cage status` | Shows the state of the background service and the environment separately, with an unlock hint when the workbench is locked |
| `cage stop` | Ends the tasks in the local environment and stops the virtual machine, the proxy core and the local background control service. The disk and saved project files are kept |
| `cage restart` | Restarts the local background control service and the virtual machine with the original disk and configuration and waits until the environment is ready again. Running tasks are interrupted |
| `cage update --check` | Shows the current version and available Cage updates, without starting the virtual machine |
| `cage update` | Downloads and verifies the new Cage for the current platform and installs it after confirmation. Scripts can confirm with `--yes` |
| `cage serve` | Runs the local control service in the foreground of the current terminal, and the virtual machine keeps its current state |
| `cage agent service.start` | Starts or reuses the local control service in the background for an external agent, and the virtual machine keeps its current state |
| `cage desktop` | Opens the web workbench in the system browser |

A local environment that is already set up can start offline. `cage start` returns after confirming that the virtual machine and guest services are ready, and internet access still has to pass the workbench's network checks. When the terminal says that internet access has not been allowed yet, you can use local files and terminals, and the reason is shown in the workbench. When the first setup or an unlock is still pending, interactive commands open the workbench and wait, and scripts get an error and a hint.

`cage stop` acts on the whole local environment, and `cage claude stop <background session ID>` stops a specific Claude background session. `cage claude update` hands the update instruction to Claude Code inside the environment. `cage --help` and `cage --version` show Cage's commands and version. `cage claude --help` and `cage claude --version` show Claude Code's help and version. [Upgrade Cage from the terminal](maintenance.md#upgrade-cage-from-the-terminal)

**Rebuilding the environment clears the files and sign-ins on the virtual disk.** When you really need to recreate the local virtual machine from the base image, back up the files you need first, then use `cage start --reset` in a local environment that is set up and unlocked. `cage up --reset` in old scripts returns an error and suggests this command. The compatibility form `cage login --reset` rebuilds the virtual machine and then signs in to Claude. For everyday sign-in use `cage login`.

### Choose a Claude account

`cage account list` shows the number, fixed ID, command-line name, Claude email and sign-in status of the registered accounts. Confirm the account by its email first. Below, number `03` is assumed to be `sarah@example.com`.

```sh
cage account list
cage account rename 03 sarah
cage sarah -p "Summarize this project"  # use sarah for this call only
cage claude                           # still uses the current default account
```

| Command | Purpose |
| --- | --- |
| `cage account use 03` | Pins account 03 for later `cage claude` calls |
| `cage account use auto` | Goes back to the workbench's automatic assignment |
| `cage account run 03 -- -p "Hello"` | Keeps the number or the existing selector from a script and chooses the account for this call |

A command-line name can contain Chinese characters, and also letters, digits and `-`, `_`, `.`. It must start with a letter or digit, cannot be all digits, and cannot be the same as another account or a Cage command. After a rename you can still run `cage account run` with the original number, the fixed ID or the registered email. Sign-in credentials stay in the Cage environment, and Claude uses the exit and permission settings of the chosen account. One environment can access several shared projects at once. [Account assignment and session handoff](accounts.md)

### Run other programs in a project from the command line

In terminal-only situations, such as signing in over SSH to the computer that runs Cage, you can use Cage's command line directly in a host project directory (for its location on each platform, see [Let an agent configure Cage](agent.md#where-the-agent-starts); on Linux it is `claude-cage`):

```sh
cd ~/Projects/my-project/src
cage run pwd          # prints the matching path of this directory in the environment
cage run --tty claude # Claude starts working from here
```

After `cage run`, write the executable and then its arguments, each passed as a separate argument, for example `cage run echo "hello world"`. A whole command inside one pair of quotes (such as `cage run "echo hi"`) is looked up as a single file name, and when it is not found you are told to write it separately, with exit code 127. When you need shell syntax such as pipes or redirection, call a shell explicitly, for example `cage run bash -lc 'echo hello | cat'`.

- When the current directory is inside an added project (including subdirectories and any folder of a multi-folder project), the command runs at the matching location in the environment, and the project is reconnected when needed. On macOS and Linux the path in the environment is the same as on the host. On Windows, `D:\Projects\demo` is `/d/Projects/demo` in the environment.
- In other cases (the current directory is not shared, Cage is not open or the environment is not ready, the project is in use by another operation, or it cannot be determined), the command runs in the environment directory as before and prints one line of explanation to standard error. When run in a terminal, it also says how to share the current directory. Existing scripts, scheduled tasks and editor integrations are not affected.
- `--here` requires running in the current directory: when it is not shared, the terminal first asks whether to share it, and after you confirm, the project is validated and created by the same rules as "Add a local project", then the command runs (locations that cannot be shared, such as the home directory and the Cage configuration directory, are refused as usual). When the input is not a terminal, you cancel, sharing fails, Cage is not open or the environment is not ready, it reports an error and does not run. For example `cage run --here --tty claude`.
- `--workdir <directory>` sets an absolute path in the environment explicitly, takes priority over the current directory and does not check sharing, for example `cage run --workdir /tmp ls`. When the directory does not exist, the command does not run. It cannot be used together with `--here`.

Running in the matching project directory needs Cage to be open and the environment ready: project sharing is maintained by the running Cage. Sharing applies to all programs in the environment, the same as adding a project in the interface.

<figure class="guide-shot">
  <a href="../screenshots/first-start.jpg" target="_blank" rel="noopener"><img src="../screenshots/first-start.jpg" alt="Workbench sidebar, default project and terminal entry (environment not started)" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>Workbench sidebar, default project and terminal entry (environment not started). Screenshot version: 0.1.7-rc.1 (development build) · UI test stand on Windows 11 x64 · 2026-11-11. <a href="../screenshots/first-start.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Git commits and GitHub sign-in

Git can stage, commit and switch branches in shared writable projects. Before your first commit, check the committer details in a regular Cage terminal. If nothing is configured, enter the name and email you want to appear in the commit history. A GitHub privacy email also works.

```sh
git config --global --get user.name
git config --global --get user.email
git config --global user.name "Your committer name"
git config --global user.email "Your committer email"
```

The global settings apply to every project in the current environment. When a single project needs a different identity, use `--local` instead of `--global` in the project directory. Local settings that a repository already has take priority. If commits must be signed with GPG or SSH, set up the signing tool and keys separately inside the environment.

Pushing to private repositories, managing PRs or closing issues also needs GitHub authorization. GitHub CLI (`gh`) is installed with the environment tools. If an older environment says the command is not found, update the environment tools under "Settings → Environment and recovery → Versions and components" first, then open a new regular terminal. macOS, Windows and Linux use the same sign-in commands:

```sh
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git --hostname github.com
gh auth status --hostname github.com
```

Follow the terminal prompt to open the GitHub authorization page, enter the one-time code and confirm the authorization yourself. If the browser does not open automatically, you can also visit the address shown in the terminal by hand. `gh auth setup-git` makes HTTPS Git operations use this sign-in. For details, see the [GitHub sign-in notes](https://cli.github.com/manual/gh_auth_login) and the [Git credential setup notes](https://cli.github.com/manual/gh_auth_setup-git).

The sign-in is saved in the current environment and survives restarts and updates. Sign-ins in Chrome on this computer, SSH private keys and Git credentials are not imported automatically. `gh` prefers the system credential store and, when that is unavailable, saves to a configuration file inside the environment. Use `gh auth status` to see where it is stored. Browser sign-in and command-line authorization are managed separately.

After signing in, check the project's remote address. HTTPS authorization does not authenticate SSH addresses. If `origin` still uses `git@github.com:…`, you can switch it to HTTPS after confirming the repository address:

```sh
git remote -v
git remote set-url origin https://github.com/OWNER/REPOSITORY.git
git push
```

The signed-in account still needs write access to the target repository. Organization SSO, branch protection and workflow permissions are still managed by GitHub.

### Use git worktree between the host and the environment

`git worktree` writes the locations of the repository and the extra worktree as absolute paths in two places: the `.git` file in the worktree, and `.git/worktrees/<name>/gitdir` in the main repository. Cage does not change these files, and whether both sides can use them depends on whether the paths on the host and in the environment are the same:

- The worktree directory must be inside a shared folder: add the parent directory of the worktree to the project, or add the worktree directory itself to the same project. Create the worktree after sharing. A directory of the same name that already existed in the environment is hidden by the shared content, and its files are still on the environment disk and do not appear on the host.
- macOS and Linux: a shared folder has the same path in the environment as on the host, and a worktree created on either side can be used directly on both.
- Windows: `D:\Projects\repo` is `/d/Projects/repo` in the environment. A worktree created in the environment is written with `/d/...`, which Git on Windows cannot recognize. One created on Windows is written with `D:/...`, which Git in the environment cannot find either, and the other side lists it as prunable.

On Windows it is recommended to use each worktree only on the side that created it. When you really need to switch between the two sides:

1. On the side that created the worktree, run `git worktree lock --reason "shared by both sides" <worktree path>`. A locked worktree does not have its registration deleted by `git worktree prune` or by the automatic cleanup of `git gc`. Without the lock, a cleanup on the other side may delete its registration (the worktree files themselves are kept, but it has to be linked again).
2. Each time before using it on the other side, run `git worktree repair <worktree path>` in the main repository to rewrite the two links to the paths of the current side. When you switch back, run it once more on the original side.
3. Do not run `git worktree prune` or `git worktree remove` on the other side for a worktree shown as prunable.

From Git 2.48 on you can write relative paths with `git worktree add --relative-paths` or `worktree.useRelativePaths=true`, so both sides can share a worktree even with different paths. But this enables `extensions.relativeWorktrees` for the repository, and an earlier Git refuses to open the whole repository. Git in the current Debian 13 environment is 2.47, so after you turn this option on on the host, the repository cannot be used in the environment. Until Git in the environment is upgraded to 2.48 or later, do not turn it on for repositories that need to be opened in Cage.

## Start a new Claude terminal

1. Click the terminal icon next to the project and choose "New Claude terminal". Cage starts `claude` in the default folder and lets it access the other folders bound to the project.
2. The first time you use it, sign in following the official prompts. The authorization page is completed in the Cage browser. Claude sign-ins already on the host are not imported automatically.
3. If you have several subscriptions, register them first following [Multiple accounts and usage limits](accounts.md). The new Claude terminal tab shows the assigned account.

Claude Code tabs use an agent icon. When numbered, the number shows the account the session is bound to. Regular terminals keep the terminal icon. Account assignment and resuming across accounts are managed in [Account settings](accounts.md#switch-accounts-within-the-same-session). The icon itself does not switch identity.

Cage's shared Claude sessions first show "Preparing the Claude session…", check the startup prompts of their own channel in the background, and then show the session screen. To see sign-in or troubleshooting information, click "Show startup progress". If preparation takes more than 8 seconds, the terminal is shown automatically so a stuck prompt is not hidden. Regular terminals still show output directly.

You can also create a regular terminal and run shell commands yourself. Add arguments under "Settings → General → Claude terminal startup command", for example `claude --continue`. This only applies to Claude terminals created later. The shell remains usable after you exit Claude.

Structured sessions on mobile and regular terminals are managed separately. See [Mobile session scope](mobile.md#create-sessions-and-handle-tool-approvals) for details.

When the history list shows a read failure, the history already displayed stays, and old active markers are cleared. Click the retry button to check the latest status. The button is disabled while reading, but the reason can still be copied. If failures persist, check the environment connection and diagnostics following [Session read failures](troubleshooting.md#claude-sign-in-and-account-problems).

### Let Claude delegate to the host's Codex (local preview)

After creating a Claude terminal in the workbench, you can say "ask Codex to check this test in the current project", and follow up after you get the answer. On the first delegation, Cage creates a dedicated Codex session for this terminal. Each terminal handles one delegation at a time, and Claude gets the matching final answer back through MCP. Closing the terminal or locking Cage ends this Codex session. After unlocking, a new Claude terminal can delegate again.

The preview needs Codex on the host to be signed in and to support named permission profiles of the App Server and external tool messages. To enable it, create an empty file `codex-window.enabled` in the Cage configuration directory on the host (by default `~/.claude-cage`), use the environment components that come with this build and open a new Claude terminal. To disable it, remove the file and close the related terminals. There is no need to open the Codex desktop window or choose a chat.

Codex can read and change files in authorized projects. The dedicated session has command network access and personal MCP tools turned off, and actions that need extra authorization may fail. Claude can see what Codex writes into the final answer, and the user's messages in other Codex chats are not sent into the communication window.

The dedicated Codex session on a Mac host can use the installed Go, Node/npm and Xcode toolchains. Build scripts can create temporary output with `mktemp -d` or `$TMPDIR`. Put results you need to keep into the project directory, because the dedicated temporary directory and build cache are cleaned up when the session ends.

Go projects can use an offline module bundle. On the Mac, run `uv run --no-project python scripts/prepare-codex-go-proxy.py "/absolute/path/to/project"` to copy the dependencies for the project's committed `go.sum` from the Go cache already on the host. With local replacement modules, pass `--sum` repeatedly to name each checksum file. npm builds can use the `node_modules` the project already has installed.

**Claude Desktop → Code** in the environment supports this window too. In the local preview, the host records the Desktop accounts allowed to use it and the shared projects in `codex-desktop-projects.json` in the configuration directory. Cage registers the `codex` connector only for matching local Code projects and assigns a separate Codex session to each conversation. After the first registration, a new Code conversation in the same project loads it, and existing conversations may need to be reopened. Switching projects in the workbench sidebar does not change the delegation target of this conversation.

## Manage tabs and split view

Hover over a terminal row or focus it with the keyboard to pin, rename or delete it. For web tabs, right-click or press Shift+F10 to open the menu. Drag to reorder within the same list, press Esc to cancel dragging, and refreshing keeps the order. When there are many pages, use the down arrow to search open web pages.

The workbench supports combining web pages and terminals. Regular web pages also support two-page split view. Incognito pages can be split with a terminal, but two-page split view only supports regular tabs. The × at the upper right of the browser returns you to the previous workspace, and open pages and sign-in state are kept.

When you switch away from a terminal tab, hide the window or go back to the workbench home page, terminal tasks keep running. When you return, the output from while you were away is filled in, and the view you already saw and the scrollback are kept. When a long run of heavy output exceeds the in-memory replay limit, the workbench says there is a gap in the middle and shows the most recent output. Terminal copy actions are not run again during replay. A dedicated authorization terminal clears its local view after it is hidden. When connected to an older remote service, reconnecting uses the terminal output that version kept.

On macOS, `⌘1–9` switches between web pages and terminals in the current directory. On Windows and Linux, use Ctrl in the workbench. Ctrl+C in a terminal always interrupts the command.

## Uploads, downloads and attachments

When you choose files to upload on a web page, "Upload local files" is shown. Click "Choose local file" to open the system window. Up to 100 files at a time, each up to 2 GB; websites may have smaller limits. Only the files you select are passed, and the whole folder is not shared. If you cancel, refresh or close the original page, you need to select the files again.

You can drag images, audio, video and documents onto a target that supports attachments, or copy them in the file manager and paste in Cage. The terminal saves the attachment to an environment directory and inserts the quoted path for Claude Code to read, without running anything. A pasted screenshot can be up to 20 MB and 40 megapixels. File transfer does not go through external storage.

Browser uploads, desktop and terminal attachments, pasted screenshots and the host file clipboard (including folders) all follow "supported formats are cleaned automatically → when safe cleaning is not possible, the user chooses whether to pass the file unchanged". Cleaning is done on the host side and does not use external storage or online cleaning services.

By default, media that cannot be cleaned safely is not passed unchanged. When you really need it, tick and save **"Allow unsupported formats to pass through unchanged"** under **Settings → General**. When it is on, such files can be passed with their original bytes, and metadata such as GPS, time zone offset and region codes may be kept. Supported files are still cleaned automatically first. The choice is saved in the current Cage configuration and applies to both uploads and the file clipboard. Turning it off applies to new transfers, and copies already imported are not withdrawn afterwards.

| Format | What is cleaned automatically | Handling that keeps the file usable |
| --- | --- | --- |
| JPEG, PNG, GIF, WebP | Supported EXIF/XMP/IPTC, comments and additional text metadata | Pixels, colors and GIF frames and looping are kept. A safe orientation field is rebuilt for JPEG |
| OOXML, ODF | Document properties, container comments and original times, and supported embedded media | Body text, tables and styles are kept. ODF language, region and time zone settings are kept as functional settings |
| PDF | Recognized location, country or region and date properties with a time zone offset in the information dictionary, and the matching optional fields in XMP | A local PDF object parser is used, and content streams, fonts, encodings and the document language are kept. Encrypted or digitally signed PDFs are not rewritten, and the user decides whether to pass them unchanged |
| TIFF | The GPS IFD, EXIF time zone offset and recognized XMP region fields of classic TIFF | Compressed images, the page chain, orientation, ICC and file offsets are kept. For BigTIFF, GeoTIFF or overlapping or unknown layouts the user chooses |
| HEIC, AVIF | Exif/XMP metadata items in common ISO BMFF layouts | Encoded images, transparency, orientation and color properties, item references and offsets are kept. For scattered or unknown metadata layouts the user chooses |
| MP4, MOV, M4A | Recognized optional location boxes, mdta/ilst region and date fields with an offset, and XMP | Media samples are not re-encoded or moved. The timeline, subtitle and audio track languages and indexes are kept. For unknown telemetry tracks and protected or compressed metadata structures the user chooses |
| MP3 | Explicit region keys and date frames with an offset in common ID3v2.3/v2.4 TXXX/PRIV | Audio bytes, the title and the TLAN language frame are kept. For unsupported tag variants the user chooses |
| FLAC | Explicit region keys and dates with an offset in Vorbis comments, and the metadata of supported cover images | STREAMINFO, samples, language tags, the seek table and the cue sheet are kept. For unknown application blocks the user chooses |
| PCM/IEEE float WAV | Optional additional metadata in LIST/INFO, XMP and padding chunks | Samples, the fact count and cue/loop markers are kept. BWF/iXML and unknown variants may carry sync or track functions, so the user chooses |

Cleaning changes only metadata confirmed to be removable on its own. Fields that affect reading, playback or display, such as the document language, subtitle and audio track languages, character encoding, fonts, colors and orientation, are kept. Body text, file names, code and configuration, and visible image content are not scanned for region information. Explicit region codes in optional descriptive fields such as XMP are cleaned, but not every `zh-CN` string is removed.

Unsupported photo, audio and video formats (such as camera RAW, PSD, BigTIFF, MKV/WebM, AVI, Ogg/Opus, AIFF and WMA), and files in supported formats with an abnormal structure or beyond the parsing budget, show the pass-through option above and do not fall back automatically. Other files such as archives, old Office documents, SVG, BMP, ICO, code and text are passed unchanged without parsing. For Office, a single unpacked entry is limited to 64 MB, the total unpacked content to 256 MB and the number of entries to 4096. The PDF parsing limit is 256 MB, and other complex structures also have depth and metadata size limits. Ordinary files are still subject to the 2 GB limit per file.

Shared project directories get no metadata cleaning. The environment reads and writes the original files on the host directly, so builds, version control and file sizes match the host, and photos, audio, video and documents put into a shared directory keep their original metadata. When you need cleaning, pass them in through upload, attachments or the file clipboard. Only the workbench entries above and recognized metadata structures are covered. Metadata may still remain in shared directories, files already in the environment, other access channels, unrecognized fields, files inside archives and files passed unchanged.

Downloads happen inside the Cage environment. In local mode the complete file is first kept in the download staging folder, with automatic renaming for duplicate names; when the workbench sees the download finish, "Save as" opens. Canceling still keeps the file in the default location. You can see progress, open the file, show it in its folder or save it elsewhere from "Downloads" on the left or the browser's download button.

Cloud files and copies already saved to this computer are recorded separately. To open a remote file in another app, first save it to this computer explicitly.

## Input methods and clipboard

Click the target input first, then copy or paste. macOS terminals use `⌘C/V`, and Windows/Linux terminals use `Ctrl+Shift+C/V`. A Claude terminal in the Cage desktop app also supports `Ctrl+V` to paste a screenshot or text from the host clipboard. An image is saved to the environment, and a path that Claude Code can read is inserted. Pressing Enter before the transfer finishes waits, and a failed transfer cancels this pending send. Regular web pages, the editor and host input fields follow the selected keyboard style, which can be changed under "Settings → General".

Selections managed by Claude Code itself and text copied with `/copy` are written to the local clipboard and take part in the existing shared-clipboard sync. When a terminal reconnects, it only restores the history screen and does not run old copies again. When a terminal program takes over the mouse, you can also hold Option and drag on a Mac, or hold Shift and drag on Windows/Linux, then copy. Ctrl+C keeps its terminal interrupt behavior. If a regular browser cannot use the clipboard because of permission limits, use the "Text transfer" panel to pass plain text.

While the environment is running, the Cage desktop app shares the clipboard for text, images, files and folders in both directions between the host, the Cage browser and Claude Desktop. After clicking a copy button inside an app, you can paste directly on the other side. Sharing continues when you switch views and when the window loses focus. Dragging to select text only changes the selection, and the shared content is updated only after copying. For the scope, size limits and file retention rules, see [Claude Desktop: copy and paste](desktop.md#copy-and-paste).

The copy button in the regular web workbench can sync plain text to this computer. Keep the web page and window in front and wait for "Copied to this computer". Switching tabs or input positions may cancel a transfer that has not finished. Just copy again.

## Close, lock and sign out

| Action | Effect on tasks |
| --- | --- |
| Closing or hiding the window | The environment, terminals, web pages and downloads keep running. The workbench pauses rendering of terminals that are not visible and the display connection of remote views, and picks the output and view up again when reopened. |
| Lock Cage | Hides the workbench and requires verification. Running tasks continue. Protected actions on the phone are paused. |
| Quit the app and keep the environment | Background tasks continue, and they reconnect when you open the app again. |
| Stop the environment or sign out of the account | Ends running terminals. Projects, disk and sign-in data are kept. |
| Refresh the workbench | Lets you reconnect to terminals still alive in the background. |
| Restarting the control service or virtual machine (such as `cage restart`) | Old terminal processes end. To continue, create a new terminal, and you can restore saved conversations with Claude Code's history. |

Save editor contents before stopping. Files and Claude history saved on disk do not mean that ended processes and temporary terminal output can be recovered.
