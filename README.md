# MacOptimization

<img align="right" width="88" alt="MacOptimization 应用图标" src="Sources/App/Assets.xcassets/AppIcon.appiconset/icon_128x128.png">

MacOptimization 是一款原生 macOS 菜单栏工具。你可以让鼠标和触控板使用不同的滚动方向，随时查看网速，在访达里新建文件，或找回刚才复制的内容。各项功能都可以单独开关。

本项目派生自 [lwtdzh/MyMacSwissArmyknife](https://github.com/lwtdzh/MyMacSwissArmyknife)。目前，应用和 Xcode 工程仍使用原名 `MyMacSwissArmyknife`。

## 功能一览

| 功能 | 设置页 | 可以做什么 |
| --- | --- | --- |
| 滚动方向 | ScrollReverser | 分别设置鼠标和触控板的滚动方向，调整滚动步长。 |
| 资源监控 | ResourceMonitor | 在菜单栏或悬浮窗查看网速、磁盘读写、CPU 和内存占用，自选指标、单位和刷新间隔。 |
| 访达右键菜单 | RightClickMenu | 用指定应用打开文件，在当前目录打开终端，或按模板新建文件。 |
| 剪贴板 | ClipyEnhanced | 浏览和预览复制历史，按格式粘贴，保存常用片段，设置快捷键和排除的应用。 |
| 应用拦截 | AppBlocker | 启用后，清单中选定的应用会被强制退出。未保存的内容可能丢失。 |

菜单栏还提供 **Keep Awake**（保持唤醒）和 **Turn Off Display**（关闭显示器）。前者可以阻止 Mac 因空闲而睡眠，还可以同时阻止自动锁屏。

## 第一次使用

1. 打开 `MyMacSwissArmyknife.app`。应用默认在后台运行，点击屏幕顶部菜单栏里的扳手和螺丝刀图标，选择 **Open Settings**。
2. 切换到需要的功能页，打开 **Enabled**。菜单项旁的勾号表示该功能已启用。想在每次启动时看到设置窗口，可以在 **General** 中勾选 **Show settings when app starts**。
3. 按需开启 **Start at login**。这会同时启用该功能，并将主应用注册为登录项。关闭功能也会取消它的登录启动设置。

同一次开机期间，退出再打开应用会保留各项开关的状态。重启 Mac 后，只有勾选了 **Start at login** 的模块会自动启用。

### 常用操作

- **新建文件**　先在 RightClickMenu 设置页管理访达扩展、常用应用和模板。内置模板支持无扩展名文件、TXT、DOCX、XLSX、PPTX 和 Markdown。
- **查看剪贴板历史**　将指针移到已启用的 ClipyEnhanced 菜单项上即可展开子菜单。设置页可调整历史条数、保存的数据类型、截图选项、修饰键行为，以及主菜单、历史、片段和清空历史的快捷键。片段编辑器支持导入、导出、排序和文件夹快捷键。

### 系统权限

滚动方向控制需要“辅助功能”和“输入监控”权限，剪贴板自动粘贴需要“辅助功能”权限。启用相关功能时，按提示前往 **系统设置 → 隐私与安全性**，为主应用授权。

## 从源码构建

需要 macOS 13.5 或更高版本、完整的 Xcode 和 [XcodeGen](https://github.com/yonaskolb/XcodeGen)。首次使用 Xcode 时，先打开它完成初始化。如果已安装 Homebrew，可以运行 `brew install xcodegen` 安装 XcodeGen。

### 构建并运行

在仓库根目录打开终端，依次运行以下命令。第一条命令会生成工程、运行测试并构建 Release 版本。确认测试通过后，再执行第二条命令打开应用。

```bash
./Scripts/test-all.sh
open Build/Release/MyMacSwissArmyknife.app
```

[验证脚本](Scripts/test-all.sh) 会测试 ClipyEnhanced、ResourceMonitor 和主应用，检查嵌入的可执行文件、应用标识符、处理器架构、访达扩展元数据及代码签名。构建结果位于 `Build/Release/MyMacSwissArmyknife.app`。

### 在 Xcode 中开发

如果要调试代码，可以在仓库根目录先生成两个工程，再打开主工程。

```bash
xcodegen generate --spec Upstream/ResourceMonitor/project.yml \
  --project Upstream/ResourceMonitor
xcodegen generate
open MyMacSwissArmyknife.xcodeproj
```

在 Xcode 中选择 `MyMacSwissArmyknife` 方案和 `My Mac` 运行目标。按 `⌘R` 运行，按 `⌘U` 测试。也可以用命令行运行主应用测试。

```bash
xcodebuild \
  -project MyMacSwissArmyknife.xcodeproj \
  -scheme MyMacSwissArmyknife \
  -destination "platform=macOS" \
  test
```

### 工程结构与签名

主应用统一管理设置、登录启动、菜单和各模块的运行状态。ScrollReverser 的事件监听逻辑直接编入主应用，RightClickMenu 作为 Finder Sync 扩展嵌入。ResourceMonitor 和 ClipyEnhanced 则作为支持 `arm64` 和 `x86_64` 的辅助应用，放在 `MyMacSwissArmyknife.app/Contents/Helpers` 中。

ClipyEnhanced 的辅助应用负责剪贴板数据库、监听、粘贴、片段和快捷键。关闭该模块后，主应用会停止辅助进程并移除子菜单。

如需在 Xcode 外使用登录启动功能，请将应用移至 `/Applications/MyMacSwissArmyknife.app`。更新时保持安装路径和应用标识符一致，有助于减少重复授权。让 macOS 持续识别同一签名身份还需要稳定的签名证书。原项目的分发说明要求使用 Developer ID 签名。

## 项目来源与许可

感谢原作者 [lwtdzh](https://github.com/lwtdzh) 和以下项目的贡献者。各组件的许可与授权分别列于下方。

- **ScrollReverser** 改编自 [pilotmoon/scroll-reverser](https://github.com/pilotmoon/scroll-reverser)，采用 Apache-2.0 许可。仓库保留了[许可证](Upstream/ScrollReverser/LICENSE)和[声明](Upstream/ScrollReverser/NOTICE)。
- **ResourceMonitor** 改编自 [lwtdzh/NetSpeedMonitor](https://github.com/lwtdzh/NetSpeedMonitor)。原项目说明，该组件的集成已获其所有者和原作者 lwtdzh 授权。
- **ClipyEnhanced** 集成自 [lwtdzh/clipy-enhanced](https://github.com/lwtdzh/clipy-enhanced)，采用 MIT 许可。仓库保留了 [ClipyEnhanced 许可证](Upstream/ClipyEnhanced/LICENSE)和 [ClipMenu 许可证](Upstream/ClipyEnhanced/LICENSE_CLIPMENU)。
