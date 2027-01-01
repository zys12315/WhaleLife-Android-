# WhaleLife Android 移植版

[![Android](https://img.shields.io/badge/Android-7.0%2B-brightgreen)](https://www.android.com/)
[![Arch](https://img.shields.io/badge/CPU-arm64--v8a-blue)](#已知限制与不足)
[![Version](https://img.shields.io/badge/WhaleLife-0.1.44%20r7-purple)](#安装包信息)
[![License](https://img.shields.io/badge/License-AGPL--3.0--only-orange)](#许可与致谢)

把 [WhaleLife](https://github.com/iinukami/whalelife) v0.1.44 移植为可直接侧载安装的 Android APK：**内嵌 Termux 的 Node.js 24（aarch64）运行库与 WhaleLife 源码**，由纯 Java 的 WebView 外壳 + 前台服务负责释放文件、启动 Node 进程并打开本地控制台。**不需要 root、不需要 Termux、不需要电脑，自带 6 个常用插件。**

> **免责声明**：这是社区向的**非官方移植**，与原作者及官方团队无关。原项目适用 AGPL-3.0-only 及附加条款，请保留原项目的 `NOTICE.md`、`LICENSE`、`LICENSE-ADDITIONAL` 署名，不得冒认原作。本仓库不提供任何模型 API Key，也不托管任何 QQ / 机器人账号。

---

## 功能一览

| 能力 | 状态 |
|---|---|
| 核心对话、会话、人格、记忆、模型配置 | 可用（与原版一致） |
| Web 控制台（默认仅监听 `127.0.0.1`） | 可用 |
| TLS 根证书与 DNS 兜底 | 已内置，修复 Android 环境证书报错 |
| 宿主在线更新 / 官方启动器 | 已禁用（更新请替换 APK） |
| 内置插件 | QQ、QQ 空间、网上冲浪、B 站、视听理解、自主性 |
| 插件市场在线安装 / 更新 | 不可用（Android 无官方发行包） |

---

## 安装包信息

> 发布时如更换文件名或重新打包，请同步更新下表的大小与 SHA-256。

| 项目 | 内容 |
|---|---|
| 文件名 | `whalelife-0.1.44-android-arm64-r7.apk` |
| 大小 | 51,888,093 字节（约 50 MB） |
| SHA-256 | `59a2379e33e728361150cd86c29ad7ffc6e4d5c8be218dd7a7858d6fe76475d1` |
| 应用名 / 包名 | WhaleLife 移植 / `org.whalelife.port` |
| 版本 | 0.1.44.7（versionCode 7，r7 内置插件版） |
| 系统要求 | Android 7.0+（minSdk 24，targetSdk 28） |
| CPU 架构 | **仅 arm64-v8a（64 位 ARM）** |
| 签名 | 自签名（v2 + v3）；无 Google Play 上架 |
| 权限 | `INTERNET`、`FOREGROUND_SERVICE`、`WAKE_LOCK`、`POST_NOTIFICATIONS` |
| 存储占用 | APK 约 50 MB + 首次启动解压约 150 MB，建议预留 350 MB 以上 |

校验文件完整性（可选）：

```bash
sha256sum whalelife-0.1.44-android-arm64-r7.apk
# Windows: certutil -hashfile whalelife-0.1.44-android-arm64-r7.apk SHA256
```

---

## 安装说明

### 1. 手机直接安装（推荐，无需电脑）

1. 确认手机为 **arm64-v8a** 且系统 ≥ Android 7.0（2017 年后的主流安卓机基本都满足；设置 → 关于手机可查看处理器信息）。
2. 把 APK 下载 / 传到手机，用系统「文件管理」点击安装。
3. 首次侧载需允许「安装未知来源应用」；部分国产 ROM 会弹出安全检测或“推荐应用市场”，请选择**「仍要安装 / 继续安装」**。
4. 打开「WhaleLife 移植」。首次启动需从 APK 解压运行时、源码与内置插件（约 10–40 秒，低端机更久），请保持在前台并允许通知权限；完成后自动进入控制台。
5. 默认**无访问密码**，密码框留空点「进入控制台 →」。
6. 先到「模型」页添加你自己的服务商（API 地址、Key、模型名），再到对话页测试；人格「鲸鲸」会在首次启动时自动生成。

### 2. 用 ADB 安装（可选）

仅在你手边有电脑、想用命令行安装或抓日志时需要：

```bash
adb install -r whalelife-0.1.44-android-arm64-r7.apk
```

- `INSTALL_FAILED_NO_MATCHING_ABIS`：手机不是 arm64，无法运行；
- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`：已有同包名但不同签名的版本，需先 `adb uninstall org.whalelife.port`（会清空数据）。

### 3. 日常使用与后台保活

- 通知栏常驻「WhaleLife · 运行中」：点按返回应用，点「停止」结束 Node 进程与服务。
- 国产 ROM / 省电模式可能杀后台，建议将本应用加入**电池白名单、允许后台运行与自启动**，并在多任务界面加锁。
- 控制台默认只监听 `127.0.0.1` 的随机空闲端口（写入 `config/config.json` 的 `web.port`），**不向局域网暴露**；若主动开启局域网访问，务必设置强密码，且不要在公共 Wi-Fi 下开启。

---

## 内置插件（r7）

首次启动或覆盖安装后自动释放到应用私有目录的 `plugins/`，在控制台「插件」页可启停；插件网络请求继承核心的 TLS 根证书与 DNS 兜底配置。

| 插件 ID | 名称 | 版本 | Android 上的用法 |
|---|---|---|---|
| `qq` | QQ | 0.34.0 | 通过 **OneBot v11 正向 WebSocket** 连接外部机器人服务 |
| `qq/qzone` | QQ 空间 | 0.5.3 | 依赖 QQ；浏览、识图、发表说说 |
| `surf` | 网上冲浪 | 0.1.2 | 搜索、网页阅读、取图 |
| `surf/bilibili` | B 站 | 0.2.11 | 依赖 surf；设置页扫码登录，推荐、动态、搜索、字幕、历史同步 |
| `vision` | 视听理解 | 0.7.0 | 图片理解可用（WebAssembly 版 sharp）；视频/音频解码不可用 |
| `autonomy` | 自主性 | 0.7.0 | 按设定时段与概率主动发起话题，可与 QQ 配合 |

### QQ 如何接上

Android 端没有桌面 QQ 托管，**需要自备一个已登录的 OneBot v11 服务**（如 NapCat / LLOneBot，可运行在电脑或同一局域网设备上）：

1. 在该 OneBot 服务中开启正向 WebSocket，例如监听 `ws://<电脑IP>:8086/onebot`；
2. 在 WhaleLife 控制台 → QQ 插件设置页，选择「连接已有 OneBot v11 服务」；
3. 填入 `ws://` 地址、机器人 QQ 号、私聊白名单，并将对应权限设为可用；
4. 保存后插件状态变为 `online` 即可收发私聊。

### B 站如何登录

在控制台 → B 站设置页点击登录生成二维码，用手机 B 站 App 扫码确认即可。

---

## 已知限制与不足

请安装前务必阅读：

1. **仅 arm64-v8a**：不提供 32 位 / x86_64 运行时，32 位老机与 x86 模拟器无法运行。
2. **QQ 需要外部 OneBot v11**：未打包 NapCat / 桌面 QQ；插件已打补丁使 Android 强制走外部连接模式。
3. **插件市场不可用**：官方与社区发行包按 `process.platform` 匹配，只覆盖 `win32/x64`、`linux/x64`、`linux/arm64`，Android 上商店会提示「暂无适用的发行包」。这只影响在线安装与一键更新，不影响上述 6 个内置插件。
4. **缺少官方「图库」插件**：QQ / QQ 空间中依赖图库的子项会自动跳过，不影响普通聊天。
5. **视听理解仅支持图片**：`sharp` 使用官方 WebAssembly 版（无原生 arm64 绑定），性能低于原生；视频/音频解码依赖 ffmpeg，Android 端未打包。
6. **其他不兼容项**：依赖 PowerShell、Python、ffmpeg、ComfyUI、Electron、全局热键的插件功能不可用。
7. **不支持宿主自更新与官方启动器**：请勿在本体内点「检查宿主更新 / 更新本体」；升级请覆盖安装 APK，并保持**同一签名**。
8. **targetSdk 28**：为允许从应用私有目录执行 Node 二进制而设定。Android 14+ 安装时会提示「此应用为旧版 Android 构建」，属正常现象；未来系统若彻底拦截旧 targetSdk，可能无法安装。
9. **验证范围**：已在 Linux 上以 `process.platform='android'` 模拟完成完整启动、TLS、6 个插件加载、B 站二维码生成与 QQ OneBot 私聊链路测试；**尚未在真实 Android 设备上验证**，wasm sharp 在真机 arm64 上的性能未实测，欢迎反馈真机问题。

---

## 常见问题与排查

**Q：首次启动很久、卡在「正在启动」？**
A：首次需解压约 150 MB 的运行时与源码，通常 10–40 秒；保持前台、不要立即锁屏或强杀，通知栏会显示进度。低端机可能更久，请耐心等待。

**Q：控制台白屏或一直加载不出来？**
A：WebView 会在后台探测本地端口并自动重试；若长时间无响应，先下拉通知栏点「停止」，再重新打开应用。

**Q：模型显示「连接不到模型 / 证书错误 / fetch failed」？**
A：r7 已内置 TLS 根证书与 DNS 兜底。请先检查模型 API 地址是否填写完整（含 `https://` 与正确的 path）、Key 是否有效、模型名是否匹配；再确认手机网络能访问该服务商。

**Q：插件页显示「暂无适用的发行包」？**
A：这是 Android 平台没有官方发行包导致的正常提示，只影响在线安装/更新；内置的 6 个插件照常可用，会在「插件」页显示为已安装、运行中。

**Q：应用被系统杀后台？**
A：把应用加入电池白名单、允许自启动与后台运行，并在多任务界面加锁；重新打开应用会自动拉起服务。

**Q：卸载会怎样？**
A：卸载会删除应用私有目录中的全部配置、人格、记忆和日志（本应用未开启系统备份，无法恢复）；如需保留请先自行备份 `config/`、`memory/`、`logs/`、`plugins/`。

**Q：如何抓日志反馈问题？**
A：可开启 USB 调试后执行：

```bash
adb logcat -d | grep -iE "whalelife|AndroidRuntime" | tail -100
```

---

## 更新与卸载

- **升级**：直接覆盖安装新版 APK（`adb install -r` 或点 APK 安装），**必须使用同一签名**；资源版本变化时首次启动会重新解压核心程序，但保留 `config/`、`memory/`、`logs/`、`plugins/` 等用户数据。
- **停止**：下拉通知栏点「WhaleLife · 运行中」卡片里的「停止」，或系统设置 → 应用 → 强行停止。
- **卸载**：`adb uninstall org.whalelife.port` 或桌面长按卸载（会清空全部数据）。

---

## 隐私与安全

- 服务默认只监听 `127.0.0.1` 的随机空闲端口，只有本机 WebView 能访问，不向局域网或公网暴露。
- 模型 API Key、配置、聊天记忆、日志以明文保存在应用私有目录（未 root 的其他应用无法读取）；请勿在已 root 或与他人共用的设备上存放敏感 Key。
- 应用不包含任何远程控制、后门或统计 SDK，也不内置任何模型凭据；核心功能会按你的配置访问模型服务商、插件源及 GitHub，请自行评估网络策略。
- 应用未开启系统备份（`allowBackup=false`），换机不会自动迁移数据。

---

## 从源码构建

需要 JDK 17+、Android build-tools（aapt2 / d8 / zipalign / apksigner）与 `android.jar`（API 35）：

```bash
BUILD_TOOLS=/path/to/build-tools/35.0.0 \
ANDROID_JAR=/path/to/platforms/android-35/android.jar \
./scripts/build_apk.sh
```

构建脚本不依赖 Gradle，产出 `dist/whalelife-0.1.44-android-arm64-r7.apk` 并校验签名。工程结构、运行时与插件释放逻辑详见仓库内 `README.md` 与 `INSTALL.md`；更新 `assets/` 后需同步提升 `RuntimeInstaller` 中的对应修订号（`REVISION` / `SOURCE_REVISION` / `CERT_REVISION` / `PLUGIN_REVISION`）。

---

## 许可与致谢

- **WhaleLife 原项目**：AGPL-3.0-only，附加条款见原项目 `LICENSE-ADDITIONAL`，来源见 `NOTICE.md`；感谢原作者及社区的杰出工作。
- **本移植外壳代码**：同样按 AGPL-3.0-only 提供。
- **Node.js 运行时**：来自 [Termux](https://termux.dev/) 发行版；OpenSSL、ICU、SQLite 等第三方库遵循各自许可。
- **内置插件**：来自各自作者（QQ、QQ 空间、网上冲浪、B 站、视听理解、自主性），遵循随包附带的许可文件；`sharp` 使用官方 WebAssembly 版（`@img/sharp-wasm32`）。

> 使用本项目即表示你同意遵守上述所有许可证与附加条款；请勿将本移植用于任何违法违规用途。

---

## English Summary

Unofficial community port of **WhaleLife v0.1.44** to Android (arm64-v8a only, Android 7.0+). The APK bundles the Termux Node.js 24 runtime and the original source, launches a local web console on `127.0.0.1`, and ships with 6 pre-adapted plugins (QQ via OneBot v11, QZone, Surf, Bilibili, Vision, Autonomy). No root / Termux / PC required. See the sections above for install steps, plugin usage, and known limitations. This is **not** an official release and is unrelated to the original authors.

v0.1.44下载链接：
https://release-assets.githubusercontent.com/github-production-release-asset/1520538010/411002a5-4f98-4dc5-818f-bd71d7abeab0?sp=r&sv=2018-11-09&sr=b&spr=https&se=2027-01-01T15%3A17%3A20Z&rscd=attachment%3B+filename%3Dwhalelife.-0.1.44-android-arm64-.apk&rsct=application%2Fvnd.android.package-archive&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2027-01-01T14%3A17%3A11Z&ske=2027-01-01T15%3A17%3A20Z&sks=b&skv=2018-11-09&sig=wldZrquo5YSnMWb1F11xAMr9nJx1HWt7XfRRXwH8zqI%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc5ODgxNTI5MSwibmJmIjoxNzk4ODEzNDkxLCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ.O-xH2R6IZusQGwxwD_zVAQCOHnqZqZ0IZlhKgKVpXCY&response-content-disposition=attachment%3B%20filename%3Dwhalelife.-0.1.44-android-arm64-.apk&response-content-type=application%2Fvnd.android.package-archive
