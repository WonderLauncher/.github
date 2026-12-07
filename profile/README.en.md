# Wonder Launcher

[简体中文](https://github.com/WonderLauncher) · **English**

Wonder is an independent desktop launcher for Minecraft Java Edition. Keep favorite instances, launch buttons, download progress, and notes on one desktop. Open the Component Library on its own when you need a tool.

**0.9.2 Preview** · Downloads for Windows x64 and Linux x64 · Build from source on macOS

[Download][releases] · [First launch guide (Chinese)][first-run] · [Help topics (Chinese)][guides] · [Launcher project][repo] · [Plugin registry][plugins]

![Wonder 0.9.2 default desktop with a Minecraft background and shortcuts for launching, instances, accounts, downloads, settings, and plugins][shot-home]

*Default home shown with a sample instance and an offline profile.*

## Make the desktop yours

Drag a shortcut out of the Component Library and give it an icon, bar, card, or panel style. Place multiple shortcuts for the same app to share its content across the desktop while keeping each shortcut's position and appearance. Split an area, give it multiple pages, or collapse it into a sidebar with compact status entries.

Right-click a panel to edit its controls or restore their default positions. Give panels their own background images and set background opacity globally or per shortcut. Frosted glass and flat styles both support light and dark themes and a choice of accent colors. [Desktop and personalization guide (Chinese)][desktop-guide]

![Wonder desktop split into two areas. The left shows the launch panel. The right shows Notes and the instance panel in edit mode, with dotted outlines on movable controls][shot-panel]

Export a `.wonderdesktop` package to share or move your desktop. Choose which areas, panel control positions, shortcut background opacities, background images, and personalization options to include.

![Desktop layout export window with individual options for panel positions, background opacity, background images, theme, and motion][shot-package]

## Manage Minecraft and its content

- Import an existing instance or install Minecraft and a mod loader. Configure Java, memory, and the game directory per instance. Wonder checks game files before launch by default and asks whether to repair missing or damaged files. Repair can install the required files and Java while preserving saves, mods, and settings. [Instances and launch (Chinese)][instance-guide]
- Filter mods, modpacks, resource packs, shader packs, and data packs by content type, category, and game version. Install a data pack into the world you select. When exporting a `.mrpack`, choose which files to include. [Downloads and modpacks (Chinese)][download-guide]
- Switch among Microsoft, offline, and third-party Yggdrasil accounts. Microsoft sign-in checks game ownership. [Account help (Chinese)][accounts-guide]

## Downloads and updates

| Platform | Portable, with .NET included | Standard lightweight, with .NET on demand |
| --- | --- | --- |
| Windows x64 | [Download EXE][win-portable] | [Download lightweight EXE][win-light] |
| Linux x64 | [Download executable][linux-portable] | [Download lightweight executable][linux-light] |
| macOS Intel / Apple Silicon | [Build from source and sign locally (Chinese)][build-guide] | — |

Open the launcher update page in Settings to check for a new release. The standard lightweight edition supports opt-in automatic updates. In the portable edition, download the replacement and swap it in after closing Wonder. Updates keep using the same `WonderData/` and game folders. [Update guide (Chinese)][update-guide]

Send feedback from launcher settings. Telemetry is off by default and can be enabled separately. [Privacy and feedback (Chinese)][privacy]

## Wonder Plugins

**Wonder Plugins** is the official plugin registry. It hosts the public index used by the launcher, submission rules, and SDK examples. Authors release their own ZIP files. The index records each version's download address, SHA-256 checksum, and human review status.

Browse versions, source projects, and review status in the launcher's online plugin repository. Plugins can add tools and interactive guides to the Component Library. Wonder shows analysis results and risk information before you enable a package. [Registry][plugins] · [Player guide (Chinese)][plugin-guide] · [Submission guide (Chinese)][plugin-submission] · [SDK example][plugin-example] · [Public index][plugin-index]

![The in-app plugin repository showing HelloWonder and the launcher tutorial, with version-specific install buttons and human review status][shot-plugins]

Wonder is developed independently and is unaffiliated with Mojang or Microsoft. The original code and documentation use **GPL-3.0-only**, with additional terms permitted by GPLv3 sections 7(b), 7(c), and 7(e). [Licenses and notices][license]

Maintained by TouristH · [Issues][issues] · [Email](mailto:radiafidw@gmail.com)

[repo]: https://github.com/WonderLauncher/Wonder-Launcher/blob/main/README.en.md
[releases]: https://github.com/WonderLauncher/Wonder-Launcher/releases/tag/v0.9.2
[first-run]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/Wonder.md
[guides]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/Guides/README.md
[desktop-guide]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/Guides/13-wonder-ui-foundation.md
[instance-guide]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/Guides/18-instance-management-and-launch.md
[download-guide]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/Guides/33-download-center.md
[accounts-guide]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/Guides/26-account-management.md
[build-guide]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/Guides/32-native-cross-platform.md
[update-guide]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/Guides/14-settings-component.md#更新启动器
[privacy]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/PRIVACY.md
[win-portable]: https://github.com/WonderLauncher/Wonder-Launcher/releases/download/v0.9.2/Wonder-0.9.2-win-x64.exe
[win-light]: https://github.com/WonderLauncher/Wonder-Launcher/releases/download/v0.9.2/Wonder-0.9.2-win-x64-lightweight.exe
[linux-portable]: https://github.com/WonderLauncher/Wonder-Launcher/releases/download/v0.9.2/Wonder-0.9.2-linux-x64
[linux-light]: https://github.com/WonderLauncher/Wonder-Launcher/releases/download/v0.9.2/Wonder-0.9.2-linux-x64-lightweight
[plugins]: https://github.com/WonderLauncher/Wonder-Plugins
[plugin-guide]: https://github.com/WonderLauncher/Wonder-Launcher/blob/v0.9.2/Guides/35-plugins.md
[plugin-submission]: https://github.com/WonderLauncher/Wonder-Plugins/blob/main/CONTRIBUTING.md
[plugin-example]: https://github.com/WonderLauncher/Wonder-Plugins/tree/main/examples/Wonder.Example.Hello
[plugin-index]: https://raw.githubusercontent.com/WonderLauncher/Wonder-Plugins/main/public/v1/index.json
[license]: https://github.com/WonderLauncher/Wonder-Launcher/blob/main/README.en.md#license-and-contact
[issues]: https://github.com/WonderLauncher/Wonder-Launcher/issues
[shot-home]: https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/screenshots/0.9.2/desktop.png
[shot-panel]: https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/screenshots/0.9.2/panel-edit.png
[shot-package]: https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/screenshots/0.9.2/desktop-package.png
[shot-plugins]: https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/screenshots/0.9.2/plugin-registry.png
