# PhoneBox 中文教程 — 把抽屉里的旧安卓手机变成电脑桌面仪表盘

> 仓库：ersinkoc/phonebox（https://github.com/ersinkoc/phonebox）
> 定位：旧手机再利用小工具中文实测教程，免费开源发布
> 作者：Ersin KOÇ，开源协议：MIT（分享的是中文教程和实测经验，不是软件本身；软件请读者从官方渠道免费下载）
> 教程版本：PhoneBox v0.9.27（2026-11-21 发布），教程撰写日期：2026-11-22
> **实测状态声明（重要）：桌面端已在 Linux 真机实测通过，手机配对未验证。** 本教程的桌面 Agent 安装与设置页部分是在 Ubuntu 24.04 真机上一步步跑通的；手机 App 配对、面板实际显示效果未验证——测试机上没有安卓手机，`adb devices` 为空。凡涉及手机端点击效果、配对二维码扫码过程的内容，均来自仓库 README 与官方文档逐项核实，已在文中标注，拿到安卓真机后请按文末复核清单跑一遍再去掉本标注。

---

## 一、这是什么，适合谁

PhoneBox 把一部闲置的旧安卓手机变成电脑的桌面面板：手机全屏显示一个你自己排布的面板，上面是电脑的实时状态和触控按钮；电脑上只装一个很小的桌面 Agent 负责供数和执行操作。

| 能用来做什么 | 手机上出现什么 |
|---|---|
| **电脑监控** | CPU、GPU、内存、硬盘、网速、Ping、图表、进程控制 |
| **触控操作** | 应用/网址快捷方式、组合键、宏、音量与媒体控制、OBS 控制、系统控制 |
| **AI 编程会话** | Claude / Codex 的用量与剩余额度、Claude Code 的授权请求（手机上点允许/拒绝） |
| **其他** | 天气、倒计时、日程、Webhook、在线电台 |

适合的人：抽屉里有一部还能开机的旧安卓手机（Android 5 以上，官方推荐 6 以上），想在桌上多一块常亮小屏看电脑状态、切歌、放常用操作按钮的人。不需要买 Stream Deck 这类硬件，不需要注册账号，不经过任何云服务。

不适合的人：手头只有 iPhone（没有 iOS 版）、没有安卓手机、或者只想要一个单纯的手机投屏/远程桌面——PhoneBox 不是投屏，它只显示你自己设计的面板。

## 二、实测记录（2026-11-22，Ubuntu 24.04 x86_64 真机）

| # | 实测项 | 结果 |
|---|---|---|
| 1 | 最新版本 | **v0.9.27**，2026-11-21 发布；项目 2026-11-07 首发，半个月已发到 0.9.27，迭代极快，教程必须标版本号 |
| 2 | 热度 | 约 4.4k★，一周涨约 3.0k（2026-11-22 周榜数据）；MIT 协议 |
| 3 | 安装包 | Linux 桌面 Agent 压缩包约 45 MB，装完约 103 MB；手机 App（APK）约 1.3 MB |
| 4 | 官方中文文档 | 仓库自带中文 README（docs/README.zh.md），但中文关键词搜索未见中文第三方手把手实测教程——空白点在「中文实测+避坑」这一层 |
| 5 | 一键脚本 | 官方 `setup.sh`（Linux/macOS）与 `setup.ps1`（Windows）均可一行安装；安装时自动校验发布包的 SHA-256 |
| 6 | **setup.sh 拒绝 root** | 实测：直接以 root 跑脚本会被拒绝——「do not run setup as root or with sudo」。必须用普通用户账号运行，脚本自己在需要装包时才问你要不要 sudo |
| 7 | **adb 缺失** | 实测：测试机原本没有 adb，脚本安装前会检查；先 `apt-get install adb` 装好后脚本顺利通过。Windows 上脚本会用 winget 装，macOS 用 Homebrew |
| 8 | 下载与校验 | 实测：脚本自动找到 0.9.27（linux-x64），下载后提示「matches the release checksum」，校验通过 |
| 9 | 安装位置 | 实测：装到 `~/.local/share/PhoneBox/app`，设置保存在 `~/.config/PhoneBox`，重装/更新不丢设置 |
| 10 | Agent 启动 | 实测：安装完自动启动，进程 `PhoneBoxAgent` 常驻；设置页 http://127.0.0.1:8765 返回 HTTP 200（约 275 KB），`/api/settings` 返回 200，配置可正常读取 |
| 11 | 面板数据 | 实测：安装目录自带的 `widgets.json` 有 126 个小部件、`templates.json` 有 30 个模板，与 README 宣称一致 |
| 12 | **手机配对未验证** | 实测：`adb devices` 为空（测试机无安卓手机），USB 安装 App 与 Wi-Fi 扫码配对两条路均未跑通。以下第二章第 2–3 节的手机端步骤译自官方文档，未实测 |
| 13 | Windows 签名 | 文档确认：Windows 版 Agent 目前未做代码签名（SignPath 基金会申请 pending），首次运行 SmartScreen 可能拦截，需认准从官方 Releases 页下载、不要关杀毒 |

### 实测结论（给决策用）

- **值得做**：一键脚本是真的「一键」，Linux 上从下载到设置页打开全程约半分钟（不含下载时间），无账号、无云服务，旧手机再利用的痛点真实存在；中文实测教程目前是空白。
- **最大未验证风险是手机端**：USB 调试授权、Wi-Fi 配对二维码、面板在真机上的显示效果都没跑过，教程里这些步骤只能写「按官方文档走」，并明确标出。
- **版本保鲜期极短**：半个月 27 个小版本，截图与菜单路径可能几周内过期，教程按 v0.9.27 写死版本号，读者装到更新版时以官方文档为准。

---

## 三、安装：先装电脑上的桌面 Agent

> 以下 3.1–3.2 是真机实测步骤；3.3–3.4 译自官方文档，未实测。

### 3.1 一键安装（推荐，Windows / Linux / macOS 通用）

**Windows 10/11 x64**：打开一个普通 PowerShell 窗口（不要用管理员身份），粘贴：

```powershell
irm https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.ps1 | iex
```

**Linux 或 macOS**：打开终端，以你自己的账号运行（不要加 `sudo`）：

```bash
curl -fsSL https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.sh | bash
```

脚本会依次做四件事：检查电脑（系统、架构、包管理器）→ 找到最新 Release → 下载 Agent 压缩包并校验 SHA-256 → 装到你账号的目录并启动 Agent，最后打开设置页 http://127.0.0.1:8765。

实测补充说明：

- **不要用 root / sudo 直接跑脚本**，会被拒绝；脚本只在需要装系统包（如 adb）时才问你要不要 sudo。
- Linux 上如果提示缺 adb，脚本会问你要不要装；也可以像实测这样先自己装好：`sudo apt-get install adb`（Ubuntu/Debian）。
- 不想让脚本碰手机（只有 Wi-Fi 配对、不想走 USB）时加 `--no-phone`；不想开机自启加 `--no-autostart`；想先看它要干什么不改任何东西，用 `--dry-run`。
- 手动安装也可以：从 GitHub Releases 页下载对应系统的 `PhoneBoxAgent-<版本>-<系统>.zip`，解压后直接运行里面的 Agent；设置页同样是 http://127.0.0.1:8765。

### 3.2 确认装好了

装完后做两件事确认：

1. 浏览器打开 http://127.0.0.1:8765，能看到 **PhoneBox Settings** 设置页；
2. 设置页左侧能看到 General、Pages、Widgets 等栏目，说明 Agent 正常在跑。

如果打不开：先确认 Agent 进程在不在（Linux 上 `ps aux | grep PhoneBoxAgent`），再确认 8765 端口没被别的程序占了。Agent 默认只监听本机（127.0.0.1），局域网其他设备连不上，这是安全的默认状态。

### 3.3 连上手机：USB 线（推荐，译自官方文档，未实测）

1. 手机上打开**开发者选项 → USB 调试**（在「设置 → 关于手机」里连续点版本号 7 次可打开开发者选项）；
2. 用一根能传数据的线把手机连到电脑，手机上弹出授权提示时点允许；
3. 让安装脚本帮你装 App，或在设置页 **General → Install the phone app** 里安装；
4. 连上后插线即自动唤醒并显示面板，App 也能通过 USB 更新。

### 3.4 连上手机：Wi-Fi（不用线，译自官方文档，未实测）

1. 从 GitHub Releases 页下载 `PhoneBox-<版本>.apk` 装到手机上（App 不在任何应用商店，只能侧载；装时系统会提示未知来源，按提示允许这一次）；
2. 电脑设置页打开 **General → Wi-Fi & Tailscale → Let the phone connect without the USB cable**，点 Save，再点顶部的 **Restart to apply**；
3. 点 **Pair a phone over Wi-Fi**，用手机扫设置页上的配对二维码，核对两边显示的安全码一致后确认；
4. 注意：Wi-Fi 默认是关的；电脑开了防火墙（ufw/firewalld）时，还要在局域网方向放行 TCP 8766 端口。

---

## 四、做一块自己的面板

设置页就是面板编辑器，全部在浏览器里完成：

1. 打开 http://127.0.0.1:8765，进 **Pages**；
2. 先选一个模板起步（Home、System、Music、Automation 等 30 个），再按自己手机尺寸拖放、缩放小部件——面板是 12×6 的网格；
3. 点 **Live preview** 可以不保存先看实时效果；
4. 点 **Save** 保存后手机上即刻显示；
5. 手机上左右滑动、点页面小圆点或按音量键切换不同页面。

值得先试的几个小部件：CPU/内存/网速实时数、Claude/Codex 用量条、常用应用一键启动、音乐播放控制。编辑器里 126 个小部件都带说明，挑自己每天看的东西放上去就行，不用一次全配齐。

---

## 五、避坑清单

1. **版本写死 0.9.27**：项目半个月发了 27 个小版本，菜单名和路径随时可能变；照着教程做时先核对自己装的版本号，差太多就以仓库 README 为准。
2. **root 跑不起来**：Linux/macOS 上不要用 root 或 `sudo bash setup.sh`，脚本会直接拒绝；用普通账号跑。
3. **Windows 未签名**：Windows 版 Agent 暂时没有代码签名，SmartScreen 拦截时先确认文件来自官方 Releases 页再放行，不要从网盘、下载站拿安装包；不要关杀毒软件。
4. **手机 App 只能侧载**：App 不在任何应用商店，APK 只从官方 Releases 页下载；装完留意系统版本更新要自己手动换新包。
5. **Wi-Fi 配对前先开开关**：Wi-Fi 默认关闭，不先在设置里打开并重启 Agent，扫码配对不会出现。
6. **USB 调试只在可信电脑上授权**：调试授权弹窗出现时确认是自己的电脑；不用的旧手机也建议设锁屏密码。
7. **部分功能看电脑**：小部件能显示什么取决于电脑硬件、已装工具和权限；原生音频/显示控制目前是 Windows 专属；Claude Code 手机上点「允许/拒绝」要先装好 Claude Code，PhoneBox 会往 `~/.claude/settings.json` 里加一个授权请求钩子（会先备份原文件）。
8. **旧手机系统别太老**：官方要求 Android 5+，推荐 6+；Android 5/6 的 WebView 较旧，个别小部件显示可能不完整。
9. **这不是投屏**：手机上只显示你设计的面板，看不到电脑桌面；想远程桌面请用别的工具。

---

## 六、卸载

电脑端执行官方卸载脚本（会问你要不要连设置一起清掉）：

```bash
curl -fsSL https://raw.githubusercontent.com/ersinkoc/phonebox/main/scripts/uninstall.sh | bash
```

手机端直接卸载 App 即可。`--purge` 会同时删除设置，`--apk` 会尝试从已连的手机上卸载 App。

---

## 七、复核清单（拿到安卓真机后补做，才能去掉文首标注）

- [ ] USB 路线：开发者选项 → USB 调试授权 → 脚本装 App → 插线唤醒显示面板，全程截图；
- [ ] Wi-Fi 路线：侧载 APK → 开 Wi-Fi 开关 → 扫码配对 → 断开 USB 后面板仍实时更新；
- [ ] 编辑器实测：选模板、拖一个 CPU 小部件、保存、手机上确认显示与刷新；
- [ ] Claude Code 授权弹窗（如有 Claude Code 环境）：手机上点一次允许、一次拒绝，确认电脑端行为一致；
- [ ] 核对 v0.9.27 之后的版本号变化，菜单名如有改动同步更新教程。

---

## 附：来源与版权

- 项目：PhoneBox，作者 Ersin KOÇ，仓库 https://github.com/ersinkoc/phonebox，MIT 协议；在线演示（不用安装可先试编辑器）：https://ersinkoc.github.io/phonebox/
- 本教程的安装与设置页部分为 2026-11-22 在 Ubuntu 24.04 x86_64 真机实测；手机配对与面板显示部分译自仓库 README 与官方文档，未实测，已在文中标注。
- 教程本身免费开源；PhoneBox 软件版权归原作者所有，本教程不把该开源项目冒充为自有产品。
