---
title: Claude Desktop
description: Install the official desktop app inside Cage as needed, adjust the display, pass projects and attachments, and work around common limits.
group: Daily use
order: 6
keywords: Desktop Chat Code Cowork image quality zoom install upload
---
## Install and sign in

Claude Desktop runs in Cage's Debian environment and uses Anthropic's official Linux version. The workbench provides the entry points for installing, opening, displaying and closing it, and the app data stays in the environment.

In the sidebar, click "Claude Desktop" and choose "Download and install" the first time. Start the environment and confirm the proxy works first. Cage installs from Anthropic's official source. If the download fails, you can check progress and retry. Install and maintenance downloads can run before internet access is allowed, but network access from inside the app still requires the critical checks to pass.

The first sign-in is completed inside Cage, and Desktop accounts on the host are not imported. Sign-in and external web pages open in the Cage browser, and after the callback completes you return to Desktop. If it stays in the browser, go back to the app entry in the sidebar to check.

Chat and Code run in the same official app. Cowork, which needs an extra virtual machine, is not supported yet. A phone can pick up the same Desktop window on your computer, and both ends share the account and app data. See [Use Claude Desktop from your phone](mobile.md#use-claude-desktop-from-your-phone).

<figure class="guide-shot">
  <a href="../../../www/public/docs/screenshots/cloud-desktop-welcome.png" target="_blank" rel="noopener" aria-label="View original: Claude Desktop welcome page in a cloud Linux environment"><img src="../../../www/public/docs/screenshots/cloud-desktop-welcome.png" alt="Claude Desktop welcome page in a cloud Linux environment" width="1192" height="875" loading="lazy" decoding="async" /></a>
  <figcaption>Claude Desktop welcome page in a cloud Linux environment. Screenshot version: Claude Desktop 4.16336.0 · real Linux cloud environment · 2026-11-06 · Cage version not recorded; not signed in to Claude. <a href="../../../www/public/docs/screenshots/cloud-desktop-welcome.png" target="_blank" rel="noopener">View original (1192 × 875) ↗</a></figcaption>
</figure>

## Adjust text and display

The view adapts automatically when the window and sidebar change. When "The view size could not be synced" appears, click "Retry resizing". To make interface text and controls larger or smaller, use `Ctrl`/`Cmd` + `+`, `-` and `0` directly inside Claude Desktop.

In the Linux environment, the Desktop picture automatically lowers its refresh rate when nobody is interacting and returns to 120 Hz as soon as you act. Sharpness stays the same. The picture renders at the pixel density of the screen it is on. For details, see the [browser notes](browser.md#open-web-pages-and-browser-settings).

If scrolling stutters, turn on "Prefer smoothness" in "Settings → General"; it takes effect after saving and the next environment start. On high-density screens it lowers the drawing pixel density while keeping the logical size of controls. In Linux environments it also makes Claude Desktop reduce motion: while an animation plays, the app redraws the whole message area every frame, and with it off the picture only updates when content changes. Performance also depends on the host CPU, memory and the remote network.

## Copy and paste

While the environment is running, the Cage desktop app shares the clipboard of the host, the Cage browser and Claude Desktop. Click the copy button of a Claude message, or select text and press the copy shortcut, and you can paste directly in host apps. Text, images, files and folders copied on the host can also be pasted inside Cage. Syncing continues after you switch to another view or a host window, and the old connection ends when the account is locked, the environment is switched or the workbench quits.

Text can be up to 2 MB, and images up to 20 MB and 40 megapixels. You can select at most 100 files or folders at a time, and each regular file can be up to 2 GB. Files and folders copied on the host are not read in the background. They are read and passed into the environment only when you press the paste shortcut inside the Cage view, and one copy is passed only once. Before that, the clipboard inside the environment is empty. File transfer keeps the original names and directory structure, the source files stay, and cutting files across environments is handled as a copy. Receiving files or images still needs the target app to support that kind of paste. The regular web entry is limited by browser permissions, and when automatic sharing is not possible you can use the existing copy, paste and text transfer entries.

## Choose a project and transfer files

When Desktop Code asks to choose a directory, Cage shows "Choose a working project". Select an authorized project and click "Use this project", or use "Add a local project..." to add a directory explicitly. Project changes apply directly to the shared original files.

When you upload attachments in the web app or Desktop, click "Choose local file" to open the system window. You can also drag files into an area that accepts attachments, or paste after selecting the attachment input. For detailed limits on count, size and retention, see [Uploads and attachments](workbench.md#uploads-downloads-and-attachments).

In local mode, opening and locating files accepts only files in authorized projects or in saved download records. When there is no record of a successful save on the host, check the files in the environment and the operation details first. Cloud files need to be saved to the host through the remote download flow.

## Close, update and recover

Desktop keeps running when you switch to a terminal or the browser. Click the close button on the Desktop item in the left sidebar to release its resources, and the sign-in data is kept.

Claude Desktop is updated from Anthropic's official apt repository, and the update entry inside the app may open the official instructions page. Under Versions and components in "Settings → Environment and recovery", click "Update Claude Desktop", save your work and confirm. Cage closes the app, installs the version available in the repository and opens it again. After closing the app you can also choose "Update / repair installation". To do this through a terminal, close Desktop first, then run in a Cage terminal:

```sh
sudo apt update
sudo apt install --only-upgrade claude-desktop
```

After installation, reopen Desktop from the sidebar. Updating again from the same repository keeps the currently installed version. For the Linux update method, see [Anthropic's install instructions](https://support.claude.com/en/articles/10065433-install-claude-desktop).

Cage creates and unlocks the credentials needed by its internal system keyring, so you do not need to set a separate keyring password. Changing the Cage password keeps Desktop sign-in data.

Desktop's Code authorization is encrypted and stored in the internal system keyring, and keeps working after you close and reopen the app. If an old authorization has expired, you still need to sign in to Desktop once more. When the official service requires reauthorization, the app also shows a sign-in prompt.

After you update Cage or the environment components, save your work, then close and reopen Desktop so that file selection, zoom and other components take effect. If the picture or uploads still misbehave, see [Troubleshooting](troubleshooting.md#browser-desktop-or-file-upload-problems).
