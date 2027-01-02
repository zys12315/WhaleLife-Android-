# WhaleLife Android 移植版
该项目原作者：@b站 紫杉樹
[![Android](https://img.shields.io/badge/Android-7.0%2B-brightgreen)](#安装包信息)
[![Arch](https://img.shields.io/badge/CPU-arm64--v8a-blue)](#安装包信息)
[![Version](https://img.shields.io/badge/WhaleLife-0.1.44%20r11-purple)](#版本变化)
[![License](https://img.shields.io/badge/License-AGPL--3.0--only-orange)](#许可与致谢)

在 Android 手机上运行 [WhaleLife](https://github.com/iinukami/whalelife)，与「鲸鲸」对话、切换人格、管理记忆，也可以把它接入 QQ 私聊和群聊。

APK 内置 Node.js 24、本地 Web 控制台和 **9 个插件**。日常聊天不需要电脑、root、Termux 或 Shizuku。安装后填入自己的模型 API 地址、密钥和模型名即可开始。

**[下载 APK / 查看 Releases](https://github.com/zys12315/WhaleLife-Android-/releases)** · [安装说明](#安装说明) · [内置插件](#内置插件) · [接入 QQ](#接入-qq) · [常见问题](#常见问题)

> [!NOTE]
> 这是基于 WhaleLife **v0.1.44** 的非官方 Android 移植，**r11** 是移植版的修订号。项目不提供模型密钥、QQ 账号或机器人凭据。

---

## 版本变化

### r11：修复 Shizuku，收紧脚本与触控权限

- **Shizuku 授权**：补齐 r10 安装包缺少的 8 个通信类。构建时会检查这些类是否真正打进 APK。已有真机反馈确认授权正常。
- **命令执行**：Shizuku Shell 不再尝试进入应用私有任务目录，避免因目录权限不足导致启动失败。需要传入或导出文件时，请选择 Node.js。
- **触控坐标**：设置页和触控服务改用同一套屏幕尺寸，减少显示范围与实际坐标不一致的问题。
- **权限边界**：「电脑与文件」只接受来自 Web 控制台会话的脚本执行和触控请求。QQ 消息与自主任务不能触发这两类操作。Node.js 子任务不再继承内部桥接令牌和端口。

### 从 r7 升级，还能用到这些功能

| 版本 | 主要变化 |
|---|---|
| r8 | 新增 QQ 官方机器人私聊，不再必须自备 OneBot 服务；支持在控制台更新 WhaleLife 本体源码 |
| r9 | 支持 QQ 官方机器人群内 @、人格选择、黑白名单，以及从「最近对话」管理用户、群和群成员 |
| r10 | 新增「图库」「电脑与文件」和可选的 Shizuku 集成；更换静音通知渠道，增加通知权限引导 |

> **已有用户请注意：** 控制台的「检查更新」只更新 WhaleLife 本体。要获得 r11 的 Android 修复和内置插件改动，请备份重要数据后，使用同签名 APK **直接覆盖安装，不要先卸载**。

---

## 功能一览

| 功能 | Android 版说明 |
|---|---|
| 对话与记忆 | 管理会话、人格和记忆，自行配置模型服务商 |
| 本地控制台 | 通过应用内 WebView 打开，默认只监听 `127.0.0.1` |
| QQ 接入 | 可选 QQ 开放平台官方机器人或已有的 OneBot v11 服务 |
| 图库与图片理解 | 管理表情和图片，生成 WebP 缩略图；图片理解需配置相应模型 |
| 文件与文档 | 浏览、搜索、读写文件，生成 Word、Markdown、HTML 文档 |
| 脚本与触控 | Node.js 使用应用权限；Shizuku Shell 和模拟触控需另行授权 |
| 前台服务 | 通知显示启动与运行状态，点按返回控制台，也可直接停止服务 |
| 网络与更新 | 内置 TLS 根证书和 DNS 备用解析；本体更新支持校验、试运行与失败回退 |

## 安装包信息

在 [Releases](https://github.com/zys12315/WhaleLife-Android-/releases) 中找到 **r11**，展开 **Assets**。只想使用应用，下载 APK 即可。如果下载的是 `whalelife-0.1.44-android移植版r11.zip`，先解压，再点里面的 APK。GitHub 自动生成的 `Source code (zip)` 不是安装包。

| 项目 | 内容 |
|---|---|
| APK 文件名 | `whalelife-0.1.44-android-arm64-r11.apk` |
| 大小 | 52,784,346 字节（约 50.34 MiB） |
| 应用名 / 包名 | WhaleLife 移植 / `org.whalelife.port` |
| APK 版本 | `0.1.44.11`（versionCode 11） |
| 随包本体 | WhaleLife `0.1.44` |
| 系统要求 | Android 7.0 起（minSdk 24，targetSdk 28）；实际兼容性以设备为准 |
| CPU 架构 | **仅 arm64-v8a**（64 位 ARM） |
| 签名 | APK v2 / v3 验签通过，签名证书与 r10 一致 |
| 存储空间 | 建议至少预留 350 MB；后续图库、记忆和备份另计 |

**APK 的 SHA-256**（如果下载的是 ZIP，请校验解压后的 APK）：

```text
806076acb53335c757ad8810ab9f636951d662f2a4474925476598564dd3cf18
```

<details>
<summary>查看签名证书指纹和电脑端校验命令</summary>

签名证书 SHA-256，用于核对签名身份，与上方的文件摘要不同：

```text
9fc4b3f51a9eb4246bf7845f01af53087fa5162c9d4e464e5265b98270af65cc
```

```bash
# Linux
sha256sum whalelife-0.1.44-android-arm64-r11.apk

# Windows
certutil -hashfile whalelife-0.1.44-android-arm64-r11.apk SHA256
```

</details>

---

## 安装说明

### 手机直接安装

1. 确认设备支持 `arm64-v8a`。用系统文件管理器打开 APK，核对文件来源后，按系统安装器提示操作。
2. 打开「WhaleLife 移植」，建议允许通知。首次启动需要解压运行环境和插件，请保持应用在前台，等待控制台打开。
3. 全新安装且未设置访问密码时，可留空进入。升级用户使用原密码。进入后建议先设置访问密码，保持仅本机访问。
4. 打开「模型」，填写服务商的 API 地址、API Key 和模型名。回到对话页，给默认人格「鲸鲸」发一条消息。
5. 需要 QQ、图库或文件管理时，再到「插件」页启用对应功能。**只聊天不必申请文件存储或 Shizuku 权限。**

<details>
<summary>可选：使用 ADB 覆盖安装</summary>

```bash
adb install -r whalelife-0.1.44-android-arm64-r11.apk
```

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`：可能是同包名应用的签名不一致。请先保留旧版，核对安装包来源和签名，不要直接卸载。
- `INSTALL_FAILED_NO_MATCHING_ABIS`：检查设备架构。本版不提供 32 位 ARM 或 x86 运行时。

</details>

### 通知与后台运行

Android 8 及以上使用「**WhaleLife 运行状态**」通知渠道。点通知可回到控制台，点「停止」会结束 Node 进程和前台服务。

如果下拉通知栏没有卡片，点应用内的「去开启通知」，检查系统的应用通知总开关、渠道开关和折叠设置。**顶部没有小图标，不一定表示服务已停止。** 如果锁屏后确实断开，再检查系统的后台运行和省电策略。

---

## 内置插件

以下按使用入口统计，包含 QQ 空间和 B 站两个子插件。插件随 APK 一起提供，不需要先从插件市场下载。

| 插件 | 版本 | 主要用途 |
|---|---|---|
| QQ `qq` | 0.34.0 | 选择连接方式、人格和访问名单，收发消息 |
| QQ 官方机器人 `qq-official` | 0.1.0 | 接入 QQ 开放平台，支持私聊、群内 @ 和最近对话管理 |
| QQ 空间 `qq/qzone` | 0.5.3 | 浏览、识图、发表说说；需兼容的 QQ 接入方式 |
| 网上冲浪 `surf` | 0.1.2 | 搜索、阅读网页、获取图片 |
| B 站 `surf/bilibili` | 0.2.11 | 推荐、动态、搜索、字幕等，部分功能需登录 |
| 视听理解 `vision` | 0.7.0 | 图片理解与处理；未内置 ffmpeg 音视频解码 |
| 自主性 `autonomy` | 0.7.0 | 按设定时段和概率主动发起对话 |
| 图库 `gallery` | 0.1.6 | 导入、管理表情和普通图片，查看缩略图与原图 |
| 电脑与文件 `computer` | 0.5.0 | 文件操作、文档生成、Node.js 脚本及可选的 Shizuku 功能 |

## 接入 QQ

### 方式一：QQ 官方机器人，无需电脑或 NapCat

1. 在 [QQ 开放平台](https://q.qq.com/) 创建机器人，取得自己的 `AppID` 和 `AppSecret`。
2. 在控制台打开「QQ 官方机器人」，填写凭据，按实际环境选择是否使用沙箱，勾选启用并点「保存并应用」。
3. 打开「QQ」插件，将连接方式设为「QQ 官方机器人（开放平台）」。人格可跟随网页当前选择，也可固定为指定人格。
4. 核对访问名单后保存。私聊机器人，或在群里 **@机器人** 测试。可在「最近对话」中将用户、群或群成员加入黑名单或白名单。

**黑名单模式默认放行未列出的人。** 如果只供自己或朋友使用，建议采用白名单并先添加允许的对象。官方机器人只接收群内 @ 它的消息，同一群的成员共享该群会话。主动消息受平台配额限制，官方通道不支持 QQ 空间。

### 方式二：已有 OneBot v11 服务

如果已有 NapCat、LLOneBot 等服务，可在「QQ」插件选择「连接已有 OneBot v11 服务」，填写手机可访问的正向 WebSocket 地址、机器人 QQ 号和访问名单，再保存连接。APK 不包含桌面 QQ 或 NapCat。

## 图库与文件

### 图库

在「图库」中先导入一张小图，检查缩略图和原图。支持 PNG、JPEG、WebP、GIF；单文件上限 25 MiB，单帧最多 4000 万像素。图库与视听理解共用 WebAssembly 版 `sharp`，处理大图或动图时可能占用较多内存。

### 电脑与文件

先在「授权与设置」中仅勾选需要的读写能力并保存，再使用默认工作目录。访问共享目录时，可按需申请存储权限；Android 分区存储仍可能限制部分路径。

> [!WARNING]
> Android 版没有 Windows 版的离线隔离沙箱。「仅指定工作目录」约束文件工具和文件映射，**不能限制脚本的全部行为**。Node.js 脚本可以使用应用权限访问文件和网络。不要运行来源不明的代码。

### 可选：Shizuku 授权

1. 按 [Shizuku 官方指南](https://shizuku.rikka.app/zh-hans/guide/setup/) 启动服务，可根据设备条件选择无线调试、ADB 或已有的 root 环境。
2. 在应用内打开「电脑与文件 → Android / Shizuku」，点「授权 Shizuku」，核对申请授权的应用后确认。
3. 返回插件页刷新状态。Shizuku 的系统授权和插件内的执行、触控开关分开管理，只开启你需要的能力。

触控会作用于**当前前台界面**：点击对应轻触，右键对应长按，拖动和滚动通过滑动模拟。没有独立可见的鼠标光标，也不提供 Windows 浏览器协作专窗。请勿在支付或权限确认界面测试。

---

## 更新与卸载

| 想更新什么 | 操作方式 |
|---|---|
| WhaleLife 本体 | 控制台 → 更新。下载上游源码包后校验、应用 Android 适配补丁并试运行；检查失败时保留旧版，试运行失败可回退 |
| Android 外壳、Node.js、内置插件 | 从 Releases 下载同签名新版 APK，直接覆盖安装 |

覆盖升级时，安装器按资源修订号刷新内置文件，并跳过插件的 `data/` 目录。重要配置、人格、记忆和图库请提前备份。应用未启用 Android 系统自动备份，**卸载或清除应用数据会删除应用私有目录中的资料**。

## 验证情况与已知限制

| 项目 | r11 验证结果 |
|---|---|
| 安装包 | v2/v3 签名、对齐、ZIP 完整性检查通过；4,106 个打包资源与工程逐项比对一致 |
| 离线测试 | 24 项通过，包括文件读写、Node.js 输入输出、权限限制、图片缩略图和模拟触控 |
| 真机确认 | Shizuku 能正常授权 |
| 仍待真机验证 | Shizuku Shell 执行、触控方向与旋转坐标、锁屏后台、共享存储、真实大图处理和升级数据保留 |

- 模拟测试使用了 4000 × 3000 的合成图片和模拟 Shizuku 服务，不代表全部功能已在真机跑通。本轮未实连 QQ 开放平台或上游新版本。
- 插件市场可能提示「暂无适用的发行包」，影响在线安装和更新，不代表内置插件缺失。
- `targetSdk 28` 属于旧目标版本，新系统可能提示兼容性风险或限制安装。依赖 PowerShell、Electron 等桌面环境的功能不适用于 Android。

## 常见问题

**为什么装了 r11，控制台仍显示 0.1.44？**  
`0.1.44` 是随包本体版本。到系统「应用信息」查看 APK 版本，r11 对应 `0.1.44.11`。

**打开后一直白屏或停在启动页？**  
首次解压需要时间。先检查剩余空间和通知中的状态；若长时间无响应，点通知里的「停止」再重新打开。不要把清除数据作为第一步。

**模型提示 `fetch failed` 或证书错误？**  
检查 API 地址是否包含正确的协议和路径、密钥是否有效、模型名是否匹配，再确认手机网络能访问服务商。内置根证书和备用 DNS 不能解决所有网络问题。

**QQ 私聊正常，群消息却没反应？**  
官方通道需要在群里 @机器人。再检查机器人是否具备相应群聊权限，以及群或成员是否被访问名单拦截。

**Shizuku 已授权，为什么不能给 Shell 传文件？**  
授权不代表 Shell 能访问应用私有目录。r11 不向 Shizuku Shell 提供输入输出文件映射。需要处理工作目录里的文件时，请使用文件工具或 Node.js。

## 隐私与安全

- 本地控制台默认监听 `127.0.0.1`。回环地址不等于身份验证，建议设置访问密码，不要将控制台暴露到公网。
- 配置、模型密钥、记忆和日志保存在应用私有目录。使用在线模型、QQ、搜索或更新功能时，相关数据会按配置发送给对应服务。**本地运行控制台不等于模型离线运行。**
- [反馈问题](https://github.com/zys12315/WhaleLife-Android-/issues) 时请注明机型、系统版本、安装方式、复现步骤和错误提示。截图或日志请先遮住 API Key、AppSecret、账号和聊天内容。

## 从源码构建

完整工程包为 `whalelife-android-r11-source.zip`，含运行时与插件依赖。如果使用轻量仓库，请先按工程内的 `BUILD.md` 用原版 r11 APK 恢复缺少的资源。两种源码包均不包含发布签名私钥。

构建使用 Bash、JDK 17、Android SDK Platform 35、Build Tools 35、Python 3.10+ 和 `zip`，不依赖 Gradle。准备好自己的签名文件，在工程根目录执行：

```bash
export BUILD_TOOLS="$ANDROID_SDK_ROOT/build-tools/35.0.0"
export ANDROID_JAR="$ANDROID_SDK_ROOT/platforms/android-35/android.jar"
export KEYSTORE=/path/to/your-signing.jks
export KEY_ALIAS=your_alias
bash scripts/build_apk.sh
```

产物位于 `dist/`。自行签名的 APK 不能直接覆盖签名不同的已安装版本。使用 Node.js 24 可运行 `node scripts/test-android.mjs` 复测离线项目。

## 许可与致谢

- **原项目**：[WhaleLife](https://github.com/iinukami/whalelife) · Copyright (c) 2026 iinukami and contributors。原项目采用 AGPL-3.0-only，另有第 7 条附加条款。请保留 `NOTICE.md`、`LICENSE` 和 `LICENSE-ADDITIONAL`。
- **Android 移植**：本版为社区修改版，并非原作者发布或背书。移植外壳同样按 AGPL-3.0-only 提供，修改说明见源码包内的 `NOTICE-ANDROID.md`。
- **运行时与依赖**：感谢 [Termux](https://termux.dev/)、[Shizuku](https://github.com/RikkaApps/Shizuku)、[sharp](https://sharp.pixelplumbing.com/) 及各插件作者。第三方组件遵循各自许可，详见 `THIRD_PARTY_NOTICES.md` 和随包许可文件。

---

## English Summary

**WhaleLife Android r11** is an unofficial port of WhaleLife v0.1.44 for 64-bit ARM devices running Android 7.0 or later. It bundles Node.js 24, a local web console, and nine plugins. Bring your own model API credentials. Basic chat requires no PC, root, Termux installation, or Shizuku.

r11 fixes missing Shizuku dependencies and restricts script execution and touch requests to web sessions. Shizuku authorization has been confirmed on a physical device; live shell execution and touch gestures still need testing. In-app updates cover the WhaleLife core only. Install a same-signature APK to update the Android shell and bundled plugins.
