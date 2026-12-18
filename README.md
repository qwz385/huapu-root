![HuaPu root](banner.png)

# HuaPu root

**安卓 Root 检测 · OTG 双手机刷机 · 终端工具箱**

真检测、真跑命令、如实给结论。不做空壳，不假成功：查不到就写未知，刷不了就说清原因。

| 主页 | 机型列表 | 终端 |
| --- | --- | --- |
| ![主页](home.jpg) | ![机型列表](models.jpg) | ![终端](terminal.jpg) |

| 一键检测 | Root 教程 |
| --- | --- |
| ![一键检测](detect.jpg) | ![Root 教程](tutorial.jpg) |

## 下载

- 安装包（APK）和完整源码包都在 [Releases](https://github.com/qwz385/huapu-root/releases) 下载，装最新版即可。
- App 打开会自动检查更新，首页也有「检查更新」，检测到新版可直接下载安装包。
- 仓库根目录的 `HuaPu-root-vX.Y-source-nolibs.zip` 是源码包（不含约 58MB 的内置工具环境，完整包在 Release 里）。

## 功能

### 状态检测（真检测）
- 真跑 `su -c id` 判断有没有 Root，不靠猜。
- 检测 Magisk / KernelSU / APatch 管理器、Bootloader 锁状态、SELinux、内核版本、机型指纹。
- 首页状态卡：已 Root 显示「工作中」，未 Root 如实写原因（比如荣耀/华为没给官方解锁通道，锁着就刷不进东西，别信收费一键 Root）。
- 设备信息 9 项，查不到的如实写未知。

### 超级用户中心 + 三框架模块管理
- Magisk / KernelSU / APatch 三框架原生模块管理（经 su 调用各自 CLI）。
- 超级用户中心：应用清单、检测自身 su、跳转框架授权管理；不读改框架授权数据库、不伪造授权状态。
- 内置精选 shell 模块市场：去广告私人 DNS、动画加速、改 DPI、清理缓存、保活、强制深色，一键安装真跑脚本；可导入 zip 模块包（路径安全校验、20MB 上限）。
- 说明：shell 模块改不了系统分区，不等于 Magisk 模块。

### shell 提权（不用装 Shizuku）
- 仿照 Shizuku 做自有 shell 服务：无线调试配对后，经 `app_process` 以 shell uid=2000 启动服务，App 内执行命令。
- 一键授权（pm grant 常用权限）、应用列表逐项开关运行时权限。
- 授权名单持久化，对外提供 Binder 服务接口，未授权拒绝。
- 说明：shell 不是真 Root，刷不了机；重启后服务要重新启动。

### 终端（内置完整工具环境）
- 内置 Python 3.14 + pip、curl、wget、git、openssh、jq、nano、vim、busybox、bash、coreutils、htop、make、sqlite3、tmux 等 400+ 命令，首次打开自动解压。
- 输 `python3` 进真 REPL；pip 可装纯 Python 包。
- 终端 shell 模式：服务未运行时自动启动后执行命令。
- 说明：pkg/apt 绑 Termux 目录签名跑不了；依赖原生库的包（如 Scrapling）没有安卓 arm64 wheel，pip 装不了。

### OTG 双手机刷机 / 救砖（没电脑也能弄）
- 一台手机当操作机，OTG / 双头 Type-C 线连另一台手机的 Fastboot，真刷 boot / init_boot；未解锁拒绝刷。
- 自动备份：经 ADB 把朋友手机 DCIM / Pictures / Download 拉到本机，逐文件校验、断点续备、失败清单；Fastboot 状态读不到照片会如实提示先救砖。
- 救砖顺序：记录原槽 → 换另一槽试开机 → 失败切回原槽 → `fastboot boot` 临时试启动验证镜像 → 能开机才只刷原槽。不清数据、不回锁 Bootloader、只用对应机型的包。
- 机型列表 140+ 条、多个品牌，自动 Root 向导真跑命令，教程含 OTG 双手机章节。

### 其他
- 首页「打赏支持」：微信 / 支付宝收款码。
- 首页 GitHub 图标入口，点开跳本仓库。
- 检查更新：打开自动检测 + 手动检查，有新版直接下载。

## 说明与边界

- 本工具不提供内核漏洞，不能给锁 Bootloader 且无官方解锁通道的机型变出 Root；能做的是真检测、真刷（已解锁时）、真跑命令。
- 刷机有风险：镜像必须与机型和系统版本对应，先临时启动验证再正式刷；电量够、线插稳；不清数据、不回锁。
- 包名 `com.muse.huapu.rootcheck`，targetSdk 28（Android 10+ 禁高 target App 从数据目录执行二进制，终端环境依赖此设置，不要改高）。

## 近期新功能（v10.11 重点）
- **游戏加速器（v10.11 新增）**：只加速选中游戏的流量，测速选最快节点，带延迟对比；不改游戏数据、不作弊。
- **商店图标加载修复（v10.11）**：多源镜像 + 缓存，真图标不再变字母。
- **排行榜缓存秒开（v10.11）**：排行榜缓存秒开 + 渐进加载。

- **应用商店多来源直下**：商店大扩容，中国应用 144、国际应用 79、中国手游 39、国际游戏 21，多来源直接下载。
- **游戏与 AI 专区 / 排行榜**：新增 AI 专区（含 Muse、豆包、Kimi、DeepSeek、Gemini 等）和排行榜；更新 / 已安装 / 排行榜为独立页面，带返回，商店布局已修复。
- **下载暂停 / 更新检测**：下载支持暂停；更新检测修正同版本 / 降级误报，只提示真正的更新。
- **应用防火墙**：新增应用防火墙。
- **安全护盾与清垃圾进度**：安全护盾与清垃圾带进度显示。
## 源码构建

- 工程结构：`app/src/main/java/com/muse/huapu/rootcheck/` 全部 Java 源码，纯 Java + Android SDK，无 AndroidX。
- 需要 JDK 17、Android SDK Platform 34、Build-Tools 34。
- 内置工具环境 `app/src/main/assets/usr.zip`（约 58MB）超过 GitHub 单文件限制，未放进仓库；完整源码包（Release 里）带这个文件，构建前放回即可。打包脚本 `tools/make_usr.py`。
- Shizuku API 13.1.5 本地 jar 在 `app/libs/`。
- 桌面测试在 `tests/`，跑法见源码包内 README。

## 打赏支持

工具不易，觉得有用就支持一下吧 ❤️
微信 / 支付宝扫码都可以，金额随意。

| 微信支付 | 支付宝 |
| --- | --- |
| ![微信收款码](donate_wechat.png) | ![支付宝收款码](donate_alipay.jpg) |
