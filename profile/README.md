<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/hero.svg">
  <img alt="Wonder：一颗带亮芯的彗星，旁边是一块分成两个功能区的工作区，摆着实例、启动、便笺与外观面板。" src="https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/hero-light.svg">
</picture>

Wonder（奇想启动器）是一款面向 Minecraft Java 版的独立桌面启动器。实例、启动按钮、日志、便笺都是组件，拖到顺手的位置就好；组件库可以单独打开，临时用一下里面的工具。

**0.9.0 开发预览** · Windows x64 / Linux x64 原生发行 · macOS 从源码构建

[下载][releases] · [使用指南][guides] · [第一次启动][first-run] · [源码][repo]

## 桌面不是列表

![三个动作：从组件库拖出添加，拖动分隔边拆分，拖回组件库移除](https://raw.githubusercontent.com/WonderLauncher/.github/main/profile/assets/moves.svg)

从组件库拖出一份，松手就落在指针处；拖动分隔边，把一个功能区拆成两个；把快捷方式拖回组件库，这一处入口消失，内容仍留在库里。

同一应用可以有多处入口，共享同一份内容，每个快捷方式独立保存位置。放不下时，区标题上出现页码；暂时不用的区域收成侧条，悬停展开。整块桌面可以导出为 `.wonderlayout`，换台机器再导入。

## 一个工作区，做完全部

- **实例与启动**：登记已有游戏目录，安装游戏与加载器，为每个实例单独指定 Java、内存和游戏目录。启动前默认校验本地文件，缺失或损坏时修复后继续。
- **下载中心**：按分类、关键词和游戏版本筛选模组、整合包、资源包、光影与数据包；数据包可以直接装进选中的世界。
- **账户**：微软、离线与第三方 Yggdrasil 账户。微软登录会检查游戏权限，离线身份仅用于本地启动。
- **插件**：从仓库浏览或导入 ZIP，查看代码分析结果后决定是否启用；插件可以向组件库加入工具。
- **外观**：磨砂玻璃与扁平纯色两种界面风格，可搭配明暗主题和强调色；动效支持减少动态、关闭动画，以及 50%–200% 的速度。

组件库里有设置、便笺、启动器状态、实例管理、启动游戏、启动日志、账户管理、下载和插件，每一项都能在桌面上放多份。

## 下载

发行文件都在 [v0.9.0 发行页][releases]。便携版自带 .NET 运行时，适合首次离线使用；轻量版功能相同，缺少 .NET 10 时自动从微软下载，校验 SHA-512 后安装到当前用户目录。

| 使用环境 | 便携版 | 轻量版 |
| --- | --- | --- |
| Windows x64 | `Wonder-0.9.0-win-x64.exe` | `Wonder-0.9.0-win-x64-lightweight.exe` |
| Linux x64 | `Wonder-0.9.0-linux-x64` | `Wonder-0.9.0-linux-x64-lightweight` |
| macOS Intel / Apple Silicon | 从源码构建对应架构的 `.app`，本地签名后试用 | — |

首次打开：点左上角 **WONDER → 组件库**，从「下载」安装游戏，或在「实例管理」登记已有目录；再到「账户管理」选择身份，点「启动游戏」。

更新时先退出 Wonder，把新版应用放回原来的 `WonderData/` 旁。布局、设置、账户与实例登记都在那里，游戏与存档另存于实例目录。

## 从源码构建

需要 .NET 10 SDK；发布脚本另需 PowerShell 7.4+。

```powershell
dotnet build Wonder.slnx -c Release
dotnet run --project src/Wonder.Desktop/Wonder.Desktop.csproj

# Windows x64 便携版，产物在 artifacts/Wonder-win-x64/
pwsh -File packaging/Wonder.Publish.ps1 -Runtime win-x64
```

`-Runtime` 还接受 `linux-x64`、`osx-x64`、`osx-arm64`；省略时一次构建四个目标，并在 `artifacts/` 生成源码包与 SHA-256 校验清单。

## 许可

Wonder 的原创代码与文档采用 **GPL-3.0-only**，附 GPLv3 第 7(b)、7(c)、7(e) 条允许的署名、修改标识与商标条款；允许合规商业使用。分发程序时须提供该版本的对应源码，并保留项目及第三方声明。

Wonder 由社区独立开发，与 Mojang、Microsoft 无官方隶属或背书关系。

维护者 TouristH · [Issues][issues] · [radiafidw@gmail.com](mailto:radiafidw@gmail.com)

[repo]: https://github.com/WonderLauncher/Wonder-Launcher
[releases]: https://github.com/WonderLauncher/Wonder-Launcher/releases/tag/v0.9.0
[guides]: https://github.com/WonderLauncher/Wonder-Launcher/blob/main/Guides/README.md
[first-run]: https://github.com/WonderLauncher/Wonder-Launcher/blob/main/Wonder.md
[issues]: https://github.com/WonderLauncher/Wonder-Launcher/issues
