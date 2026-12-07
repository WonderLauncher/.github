# 奇想启动器 · Wonder Launcher

**简体中文** · [English](https://github.com/WonderLauncher/.github/blob/main/profile/README.en.md)

Wonder 是一款面向 Minecraft Java 版的独立桌面启动器。把常玩的实例、启动按钮、下载进度和便笺摆在同一张桌面上。组件库也可以单独打开，需要时直接使用里面的工具。

**0.9.2 开发预览** · Windows x64 与 Linux x64 提供下载 · macOS 可从源码构建

[下载][releases] · [第一次启动][first-run] · [使用指南][guides] · [启动器源码][repo] · [插件仓库][plugins]

![Wonder 0.9.2 的默认主页，Minecraft 场景背景上显示启动面板和实例、账户、下载、设置、插件快捷方式][shot-home]

*默认主页截图，使用演示实例与离线身份。*

## 布置自己的桌面

从组件库拖出快捷方式，按需要切换成图标、横条、卡片或面板。一个应用可以放多份快捷方式，它们共享内容，各自保存位置和外观。功能区可以拆分、分页或收进侧栏，收起后用紧凑入口显示状态。

右键进入面板编辑，可移动面板内的控件，也可恢复默认位置。面板可以放自己的背景图，组件背景的不透明度可全局设置或逐个调整。磨砂玻璃与扁平纯色风格都可搭配明暗主题和强调色。[桌面与个性化指南][desktop-guide]

![左右分区的 Wonder 桌面。左侧是启动台，右侧是便笺和正在编辑的实例面板，虚线标出可拖动的控件][shot-panel]

分享或迁移桌面时，可以导出 `.wonderdesktop` 布局包。功能区、面板控件位置、组件背景不透明度、背景图和各项个性化设置都可以分别勾选。

![导出桌面布局包窗口，可分别勾选面板位置、组件背景不透明度、背景图、主题和动效][shot-package]

## 管理游戏和资源

- 导入已有实例，或安装 Minecraft 和加载器。每个实例可指定 Java、内存和游戏目录。启动前默认检查游戏文件，发现缺失或损坏会询问是否修复。修复会补齐所需文件和 Java，保留存档、模组和配置。[实例与启动][instance-guide]
- 按内容类型、分类和游戏版本找模组、整合包、资源包、光影包和数据包。数据包可直接装进选中的世界。导出 `.mrpack` 时，可以逐项选择随包分发的内容。[下载与整合包][download-guide]
- 在微软、离线和第三方 Yggdrasil 账户之间切换。微软登录会校验游戏权限。[账户与认证][accounts-guide]

## 下载与更新

| 平台 | 便携版（自带 .NET） | 标准轻量版（按需安装 .NET） |
| --- | --- | --- |
| Windows x64 | [下载 EXE][win-portable] | [下载轻量 EXE][win-light] |
| Linux x64 | [下载程序][linux-portable] | [下载轻量程序][linux-light] |
| macOS Intel / Apple Silicon | [从源码构建并本地签名][build-guide] | — |

在 **设置 → 启动器设置 → 启动器更新** 检查新版。标准轻量版可开启自动更新，默认关闭。便携版可打开下载链接，退出后手动替换程序。更新后继续使用原来的 `WonderData/` 和游戏目录。[更新说明][update-guide]

反馈可从启动器设置直接发送。遥测默认关闭，可单独选择是否开启。[反馈与隐私][privacy]

## Wonder Plugins

**Wonder Plugins** 是 Wonder 的官方插件仓库，提供启动器读取的公开索引、插件收录规范和 SDK 示例。插件作者各自发布 ZIP，索引按版本记录下载地址、SHA-256 和人工验证状态。

在启动器的 **插件 → 在线仓库** 可查看版本、来源与人工验证状态。插件可为组件库添加工具或交互教程。启动器会在启用前展示分析结果和风险提示。[插件仓库][plugins] · [玩家使用指南][plugin-guide] · [插件提交指南][plugin-submission] · [SDK 示例][plugin-example] · [公开索引][plugin-index]

![启动器内的在线插件仓库，显示 HelloWonder 和启动器使用教程，以及各版本的安装入口和人工验证状态][shot-plugins]

Wonder 由社区独立开发，与 Mojang、Microsoft 无官方隶属关系。原创代码和文档使用 **GPL-3.0-only**，含 GPLv3 第 7(b)、7(c)、7(e) 条允许的附加条款。[许可与第三方声明][license]

维护者 TouristH · [问题反馈][issues] · [邮件联系](mailto:radiafidw@gmail.com)

[repo]: https://github.com/WonderLauncher/Wonder-Launcher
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
[license]: https://github.com/WonderLauncher/Wonder-Launcher/tree/v0.9.2#许可与联系
[issues]: https://github.com/WonderLauncher/Wonder-Launcher/issues
[shot-home]: https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/screenshots/0.9.2/desktop.png
[shot-panel]: https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/screenshots/0.9.2/panel-edit.png
[shot-package]: https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/screenshots/0.9.2/desktop-package.png
[shot-plugins]: https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/screenshots/0.9.2/plugin-registry.png
