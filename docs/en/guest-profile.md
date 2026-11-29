# Set names and devices when creating the environment

In the "System and storage" step of the first setup, expand "Guest names and initial device configuration" (the interface keeps "guest" for Cage's Debian environment). You can fill the fields in directly or leave them empty for Cage to generate at random. "Generate names and sizes at random again" previews a new set of values. A preview does not create a disk or save the environment identity.

When the installation starts, the configuration is saved to `guest-profile.json` in the current separate configuration directory. Continuing an interrupted installation, restarting, reconnecting and updating components all reuse it. After the installation has started, these values cannot be replaced through the first setup, so that the account, file permissions, SSH and browser data do not lose their correspondence. To change the environment identity, choose "Quick switch (reset in place)" (keeps the account and system disk and rotates the host name, audio, display size, extension ID and the underlying hardware and system identifiers) or "Full new machine (rebuild from template)" (lets you customize the new machine's names and device configuration and rebuilds a brand-new guest from the base image) under "Settings → Environment and recovery → One-click new machine and fingerprint reset", or create a separate new environment.

## Settings

| Setting | Default | Manual value and scope |
| --- | --- | --- |
| Host name | Generated at random from short names of real PC models or common PC naming styles | 1–15 ASCII letters, digits and hyphens, starting with a letter and ending with a letter or digit |
| Linux work account | A common first name plus two digits, such as `alex73` | 1–24 lowercase letters, digits and underscores, starting with a letter; system accounts are not used |
| Linux browser account | Another separate random account | Same as above; must differ from the work account to keep the permission boundary between the two |
| Two Linux home folders | `/home/<account>` each | Each can be set to its own single-level folder under `/home/`; the name starts with a letter, is at most 63 characters and contains only ASCII letters, digits, dots, hyphens and underscores. They cannot share a folder or use the `cage` and `cage-browser` folders reserved by the base image |
| Linux audio device | Chosen automatically from 12 real USB audio product models | The model description matches the device name, and the device name gets its own random suffix; first setup needs no manual input. Existing custom audio settings are kept |
| Linux virtual display | Chosen at random from 1920×1080, 1920×1200, 2560×1440, 2560×1600, 2880×1800 and 3840×2160 | Width 800–3840 and height 600–2160, entered together |
| Initial browser window | Chosen at random from common window sizes that fit the display size | Same as above; on Linux the initial window cannot be larger than the virtual display. The actual workbench viewport, full screen, pixel density and later user changes still affect the final visible size |
| Linux control extension name | Chosen at random from ordinary tab/window management names | 1–64 plain ASCII characters; the extension install path and the extension ID derived from it are also randomized per environment |
| WebGL | Keeps native behavior | The 3D graphics capability of web pages can be turned off, applied when the browser process starts |
| Canvas image reading | Native behavior | You can block web pages from reading Canvas images, covering regular and authorization windows of the same browser process |
| Browser graphics backend | Uses the devices available in the environment automatically | ANGLE's Vulkan or OpenGL, or the SwiftShader software compatibility mode |
| Linux QEMU virtual GPU | Keeps the existing device | Linux hosts can choose the experimental VirGL + DRI3, which needs a host GPU, a QEMU with OpenGL support and a TigerVNC that supports `-rendernode`; containers don't offer this option |

Names, device descriptions and extension names do not accept control characters, quotes or script fragments. Sizes have clear limits. These settings cannot inject arbitrary browser arguments, change the proxy, turn off the sandbox or open a debugging port.

Choose names that are natural, easy to remember and different from your previous environment identities. Accounts, device names and sizes form one persistent configuration; they are not drawn again when the same environment restarts or reconnects.

The audio library is embedded in the program and contains 12 products from Focusrite Scarlett 4th generation, Behringer U-PHORIA UMC202HD, Steinberg UR-C and Yamaha AG MK2. The source links are stored with the records in `internal/guestprofile/audio-models.json`. These names are naming material for the Linux virtual output. They do not turn an empty output device into an actual USB sound card, and no USB VID/PID or physical device serial number is forged.

## Platform behavior

On Linux, the account settings apply to Lima initialization, the first container start, service accounts, sudo rules, the browser home folder, audio capture and attachment path checks. The work/browser roles in the clipboard protocol and internal service names stay stable; they are not used as actual Linux login names. When a container renames the image's initial accounts, it only touches this environment's file system and verifies the work account's UID and the browser account's separation.

When Lima derives a work instance from the base template, it uses the host name and accounts already chosen for this environment, while the UUID and MAC are still generated separately. Regular Lima clones without Cage creation settings keep the old random host name behavior.

Old environments without `guest-profile.json` keep their existing account and device settings. A damaged or incomplete config file, or one with unknown fields, reports an error and does not replace existing accounts or disks automatically.

## What the graphics options mean

The Vulkan and OpenGL backends depend on the drivers actually available in the environment and do not mean physical GPU passthrough. SwiftShader is offered explicitly as a software mode, and the check tells software fallback and a virtual GPU apart.

With Vulkan or OpenGL selected, the browser asks for the chosen backend and requests zero-copy upload with `--enable-zero-copy`. Chromium decides whether to use GPU rasterization from the driver capabilities and its compatibility blocklist, and Canvas 2D acceleration also depends on how the page draws. Automatic mode and SwiftShader keep their own default upload method.

A new virtual machine on a Linux host can also choose VirGL: it uses QEMU `egl-headless` and an accelerated virtio GPU, and the guest provides OpenGL rendering through Mesa and TigerVNC's DRI3 render node. Before creation, it checks whether the current user can open the host DRM render node. During provisioning, it checks the guest's `/dev/dri/renderD128`, VNC parameter support and the browser account's access permission, and fails clearly when a condition is missing. Host drivers, device permissions and the firewall are not changed. This path is not connected to Venus/Gfxstream and cannot be combined with the Vulkan option. The driver still reports VirGL. This is not an implementation that picks a physical GPU from a library of graphics card models.

The browser keeps the native UA and Client Hints of the actually installed version, and does not assemble a random browser version, operating system or graphics card model. Desktop browser UAs usually do not include the physical motherboard model, and changing the string cannot provide rendering behavior consistent with that hardware.

Turning off WebGL uses Chromium's own `--disable-3d-apis` and `--disable-webgl`; blocking Canvas reading uses `--disable-reading-from-canvas`. These options control browser capabilities and do not add random noise to images.

Sites that rely on 3D rendering, image editing, Canvas export or CAPTCHAs may be affected, so both options keep native behavior by default. Turning a feature off can itself be observed by web pages. Other browsers, apps, kernels, fonts, GPUs, software versions and Cage's internal services may still share common traits; these settings do not guarantee that the environment cannot be recognized.

The controlled network, sandbox and management arguments the browser needs are still managed by Cage. Differences in these arguments come from the graphics capabilities, window size and separate extension the user chose, not from pointlessly shuffling the order of launch arguments.

## Check what actually took effect

After the environment starts, click "Check browser" or "Check Claude Desktop" in the safety check panel.

- The browser checks, in a local diagnostic page, the major version and platform of the UA and Client Hints, display information, the checksum of known Canvas colors and font samples, WebGL shader compilation and reference pixels, and tells software rendering, a virtual GPU and the driver-reported renderer apart.
- On Linux it also checks the actual host name, work account, home folder and audio output description. Browser audio labels are limited by permissions; the check does not ask for microphone permission and shows "Not observed" when labels are missing. The diagnostic page viewport is not the user's current window size and is not used to verify the initial window size.
- Claude Desktop checks the available installation, version and running state, and the Linux system configuration. The official app has no supported in-app rendering self-check, so its internal renderer is shown explicitly as "Not observed"; browser probe results are not used as evidence about Desktop internals.

The checks do not read sign-in data, device IDs or serial numbers, do not inject code into Desktop or open a debugging port, and do not run external fingerprint lookups. The results help find configuration mismatches, rendering errors and software fallback; they do not certify a "real physical device" or anonymity. An identical Canvas checksum alone is not counted as a failure.

VirGL still needs acceptance by actually starting the environment on a Linux host.

References: [QEMU virtio-gpu backends](https://www.qemu.org/docs/master/system/devices/virtio/virtio-gpu.html), [TigerVNC rendernode](https://github.com/TigerVNC/tigervnc/blob/master/unix/xserver/hw/vnc/Xvnc.man), [official Chromium switch definitions](https://chromium.googlesource.com/chromium/src/+/HEAD/content/public/common/content_switches.cc), [machine identity](guest-identity.md).
