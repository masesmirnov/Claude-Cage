---
title: Browser and site data
description: Manage web pages, bookmarks, incognito sessions, cookies and extensions, and sign in to websites and preview development sites inside Cage.
group: Daily use
order: 5
keywords: Chromium browser settings incognito cookies extensions plugins ZIP bookmarks new tab vertical tabs privacy
---
## Open web pages and browser settings

Click "Browser" in the sidebar, use the address bar to visit sites, and the plus at the top creates a new page. The `claude.ai` entry opens the Claude website directly. `localhost` belongs to the current Cage environment, and preview servers have to be started from a Cage terminal.

The browser menu to the right of the address bar offers settings, incognito, site data and other actions. The browser settings page can search "New tab, Appearance, Privacy and site data, Extensions, About the browser". The default new tab address affects tabs created afterwards. The horizontal or vertical tab layout takes effect immediately and is saved in the current client.

Closing the browser view only returns you to the previous workspace, and pages and sign-ins stay open. To end an incognito session, close all incognito tabs or stop the environment.

Web copy sync keeps the site's original clipboard interface, does not add product markers to the page's main execution environment, and does not grant the site extra clipboard read permission for it. Automatic sync needs Chromium 144 or newer; older browsers still browse normally, and if you need automatic sync, update the browser in the environment tools.

On Linux environments, after the last browser view window leaves, the browser window is minimized so that background pages use Chromium's throttling. When you return to the browser, the original window and unsaved input are restored. When several workbenches view it at once, windows still being viewed keep displaying. Mobile browsers have their own sessions.

On Linux environments, the refresh rate of the browser and Claude Desktop adjusts to how you use them. It stays at 60 Hz in the browser and 120 Hz in Claude Desktop while you use them, and drops to 20 Hz after about 3 minutes of inactivity. It returns to full rate as soon as you act again. Resolution, font size and sharpness stay the same. Web animations and videos play at a lower frame rate when nobody is interacting. This feature is enabled by environment component updates and requires `python3-xlib` in the environment. Environments with Claude Desktop installed get it immediately. Environments that only use the browser get it after the next environment tools update.

On Linux environments, the browser and Claude Desktop render at the density of the screen that shows them. On a 2x high-DPI screen, each pixel of the picture maps to one screen pixel. On a regular screen at 100% scaling, only a quarter of the pixels are rendered, and text is equally pixel-sharp. When you move the window to another screen or change system scaling, the picture redraws at the new density, while font size and visible content stay the same. Screens above 2x render at 2x.

New setups turn on "Settings → General → Prefer smoothness" by default. On high-DPI screens it renders at three quarters of the screen pixels, which cuts the pixel count on a 2x screen by about 44%. Regular screens already use the fewest pixels, so they do not change. Turn it off if you need finer detail. The setting takes effect the next time you start the environment. Existing setups keep their original quality.

Per-screen rendering is enabled with an environment component update and needs `xsettingsd` in the environment: an environment with Claude Desktop installed gets it right away, and an older environment that only uses the browser gets it after the next environment tools update. Until then the picture keeps using fixed 1.5x or 2x rendering.

The browser scrolls by the actual distance of the trackpad swipe: the page follows the finger and stops when you stop, without catching up in fixed steps and overshooting. A mouse wheel with notches keeps step-by-step scrolling and the page's own smooth animation. A macOS host already converts wheel notches into distance, so it scrolls by distance too. When the pointer is over a dropdown list or menu, when split view is used or developer tools are open, and when scrolling with a modifier key such as Ctrl or Shift held, the original step-by-step way is still used. This behavior is enabled with an environment component update, and old components keep step-by-step scrolling.

The download button to the right of the address bar opens the file list at the top right, where you can see download progress, use Save as, open the file or show it in its folder; failed saves can be retried. Long lists scroll inside the panel; click outside or press Esc to close it.

"Privacy and site data" in the browser settings also offers "Site permissions" and "Clear browsing data", which open the matching Chromium pages. The microphone is connected on demand: audio is captured from the host only when a web page or software in the environment actually starts recording (the status bar at the bottom shows an in-use indicator at the same time), and the host microphone is released as soon as recording stops, the account is locked or the environment is stopped. Cameras and other hardware devices are not passed through. "Search engine" and "Download settings" under "About the browser" open more native browser settings. A web page showing these options does not mean Cage has connected every device capability.

## Bookmarks and tabs

Click the star in the address bar, or press `⌘D` on a Mac, to bookmark the current page. Edit its name and choose or create a folder. The bookmarks button or `⌘⇧O` opens management, where you can search, open, rename and move bookmarks. On Windows and Linux, use Ctrl instead.

Deleting a folder moves its pages to "Uncategorized". Bookmarks belong to the current Cage configuration and are shared by all projects, so switching projects does not remove them.

Right-click a tab or press Shift+F10 to open its action menu, and drag tabs to change their order. When the list is long, you can search open pages. Pinned tabs are sorted within their own group.

## Use incognito sessions

Choose "New incognito tab" from the menu, or press `⌘⇧N` on a Mac or `Ctrl+Shift+N` on Windows and Linux. Incognito tabs and the address bar are clearly marked. The plus button on an incognito page keeps opening incognito tabs. To open a regular page, choose it from the menu.

Cookies, sign-ins and site storage for regular and incognito sessions are kept separate. All incognito tabs from the same batch share one temporary session. Closing the last incognito page clears that session, and restarting does not restore those tabs. Incognito never offers to save passwords, but bookmarks and downloads you save on purpose are kept.

Incognito sessions still use the same proxy exit, so websites and the proxy service can still see requests. Hiding a window does not end a background incognito process.

## View, edit and clear cookies

Open "Manage cookies" from the browser menu to view the current site or all sites, search by site or name, view values, add or edit a single cookie, delete one, delete several after selecting them, or clear all cookies of the current site and the current session.

On a site's page, click "Add cookie", or click the edit button of one of the current site's cookies, fill in the name, value, domain, path, Secure, HttpOnly, SameSite and expiry time, then save. The value is masked by default and visible after you tick "Show value". Adding and editing are limited to the site of the current tab and its session: a domain set to the current host name applies to that host only, and the current host name or a parent domain starting with "." also applies to subdomains. Other sites, parent domains of IP addresses and public suffix domains like co.uk are rejected. The name and value together must not exceed 4096 bytes, cannot contain control characters or semicolons, and the name cannot contain an equals sign. The `__Secure-` prefix requires Secure, and the `__Host-` prefix also requires the path `/` and no parent domain. SameSite=None requires Secure. When editing changes the name, domain or path, the new entry is saved first and the original is then deleted. Partitioned cookies cannot be added or edited yet and can be viewed or deleted. Sign-in authorization tabs do not offer cookie management.

Tick individual cookies, or tick "Select all current search results", then click "Delete selected" and confirm. Select all covers every page of the search results, and paging keeps the selection. Changing the search, switching the site scope or refreshing the list clears the selection. Special partitioned cookies that cannot be located individually have selection and single deletion disabled, and you need "Clear all sites".

Clearing only affects the regular or incognito session that the current tab belongs to. **A search filter does not narrow what gets cleared.** Check the site and session before you confirm. You may need to sign in again after clearing. Clearing cookies does not also delete the site's localStorage.

Clearing all cookies in the regular session also clears the file editor's authentication. Use "Restore editor" in the editor menu to get back in.

## Install or import extensions

In the browser settings under "Extensions", import a Manifest V3 ZIP. Each package is limited to 32 MB. Read the permissions the interface lists before you confirm the install. Install only from trusted sources, since an extension can read the web page content it is allowed to access.

The desktop app can copy extensions and their on/off state from Edge, Chrome, Brave or Chromium on this computer. Importing does not copy browser accounts, cookies or an extension's own sign-in data. Some extensions whose IDs change need to be set up again. Extensions run in the Cage browser, so your local browser's environment and network do not move with them.

If an older environment lacks the entry point or shows an error about installation components, update the app and environment components first, then reopen the browser.

<figure class="guide-shot">
  <a href="../screenshots/password-vault.jpg" target="_blank" rel="noopener" aria-label="View original: password vault management entry"><img src="../screenshots/password-vault.jpg" alt="Password vault management entry" width="2560" height="1764" loading="lazy" decoding="async" /></a>
  <figcaption>Password vault management entry. Screenshot version: 0.1.7-rc.1 (development build) · UI test stand on Windows 11 x64 · 2026-11-11. <a href="../screenshots/password-vault.jpg" target="_blank" rel="noopener">View original (2560 × 1764) ↗</a></figcaption>
</figure>

## Save website passwords

After you finish signing in to a website, choose "Save password" or "Update password" in the tools area. On your next visit, expand "Password", pick an account to fill in, and then submit the sign-in yourself.

"Settings → Password vault" lets you search, add manually, edit, delete and restore website prompts. To view or copy a password, you must enter your Cage password again. For supported scopes and backup requirements, see [Settings reference](settings.md#password-vault).
