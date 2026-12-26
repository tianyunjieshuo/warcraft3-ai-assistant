# 更新记录 · Changelog

本文件记录「魔兽争霸3｜AI地图助手（Warcraft III AI Assistant）」的版本变更，每条均为中英对照。
This file records the changes of Warcraft III AI Assistant; every entry is given in both Chinese and English.

详细使用说明随安装包安装在程序目录（`使用说明.md` / `使用说明-EN.md`）。

---

## V1.6.23

**中文**

- DOTA 进门流程按真实走法重做：首页左侧点「War3」展开，再点二级列表里的「DOTA」，进到四列的房型页后滚轮往下翻到底，看到「DotA AI」才点进去，最后到地图版本页。
- 首页列表里另有一个同名的顶层「DotA」条目，它不是这个类目；现在按位置关系区分，不会再点错；二级项只认紧贴 War3 表头下方的那一行。
- 点到侧栏条目画面没变（说明其实已经在类目页里）时，立刻改为在内容区往下翻找房型入口，不再先按 Esc 绕一圈白等。
- 真机验证：从首页一路点到建房、设置 10 层 AI、点「开始游戏」，魔兽正常启动进入选人；真三与其他类目行为不变。

**English**

- DOTA entry flow rebuilt around the real route: click *War3* in the left list to expand it, click *DOTA* in the second-level list, and on the four-column room-type page scroll down to the bottom until *DotA AI* is visible, then open it and land on the map-version page.
- The home list also has a separate top-level *DotA* entry that is not this category; it is told apart by position now, and a second-level item is only accepted when it sits directly under the *War3* header.
- When a sidebar click leaves the page unchanged (meaning the category page is already open), the tool immediately scrolls the content area to find the room-type entry instead of pressing Esc and waiting a round.
- Verified on a real machine from the home page through room creation, ten floors of AI and *Start Game*; Warcraft launched normally. All other categories are unchanged.
## V1.6.22

**中文**

- 适配 DOTA 类目改版后的房间列表：平台把 DOTA 的房间类型换成多列长列表，「DotA AI」经常排在下面看不到。现在先进入大厅，再一屏一屏往下翻着找，找到「DotA AI」才点进去。
- 翻到列表到底仍然没有「DotA AI」就如实停下报错，不会乱点；翻页查找只对 DOTA 生效，真三与其他类目的流程保持不变。
- DOTA 全流程真机验证：进大厅 → 翻页找到「DotA AI」→ 切到 `DotA AI 6.83d 个人最终版` → 创建房间 → 设置 10 层 AI → 点击「开始游戏」→ 魔兽正常启动进入。

**English**

- DOTA room list after the platform redesign is supported: the platform now lists DOTA room types in a multi-column long list, so *DotA AI* often sits below the fold. The tool opens the lobby first, then scrolls the list one screen at a time until it finds *DotA AI*.
- If the list reaches the end without a match it stops and reports honestly instead of clicking blindly. The new scrolling is enabled for DOTA only; Real San and the other categories are unchanged.
- Verified on a real machine end to end for DOTA: lobby → scroll to *DotA AI* → switch to `DotA AI 6.83d 个人最终版` → create the room → set 10 floors of AI → click *Start Game* → Warcraft launches normally.
## V1.6.21

**中文**

- 「开始游戏」再加固：每次点完只等 5 秒，魔兽没起来立刻再点，最长持续 10 分钟，不再中途放弃。
- 点之前先关掉挡在房间上的平台提示（缺少玩家、正在结算、请稍后等），点击不会再被提示框吃掉。
- 状态栏每次重试刷新为“重试中：已点 N 次‘开始游戏’”，不会停在“等待 war3.exe 启动”看起来像卡住。

**English**

- *Start Game* hardened further: each click waits only five seconds, and if Warcraft is still not up it clicks again, for up to ten minutes.
- Any platform prompt sitting on top of the room (missing players, results settling, please wait) is dismissed before clicking, so the click is no longer swallowed.
- The status line refreshes to *Retrying: clicked N times* on every retry instead of sitting on *waiting for war3.exe* as if it had frozen.
## V1.6.20

**中文**

- 「开始游戏」按钮是灰色时（平台还在结算战绩）不再直接失败：识别到灰色就等，等它变绿立刻点。
- 点击后 8 秒内没检测到 war3.exe，自动重新定位按钮并再点一次，最多持续 5 分钟，中途自动关掉平台弹窗。
- 新增按钮状态识别：绿色=可点，灰色=等待；按钮变灰时用文字识别定位，不依赖按钮底色。

**English**

- A greyed-out *Start Game* button (platform still settling results) no longer ends in failure: the program recognises the grey state, waits, and clicks the moment it turns available.
- If war3.exe is not detected within eight seconds of a click, it locates the button again and clicks once more, for up to five minutes, dismissing platform pop-ups on the way.
- New button-state check: green means clickable, grey means wait; while grey, the button is located by its text, independent of its fill colour.
## V1.6.19

**中文**

- 修复用户反馈的“软件运行后屏幕上多一圈发黑”：原因是「隐藏」的遮挡块按整个窗口（含边框）摆放、且固定用深底色。
- 遮挡块改为只落在客户端内容区，并往里缩 1 像素，不会压到窗口边缘。
- 遮挡块底色改为实时取自周围背景，盖在空背景上几乎看不出来。
- 客户端不在前台（用户切到别的程序）时遮挡块自动收起，不再浮在别人的窗口上。

**English**

- Fixed the “dark band appears on screen while the program runs” report: the cover blocks used by *Hide* were laid out against the whole window including its frame and always painted in a fixed dark colour.
- Blocks now sit strictly inside the client content area, one pixel in from every edge.
- Their colour is taken from the surrounding background, so they blend in when the area behind them is empty.
- They are put away automatically as soon as another program comes to the front.
## V1.6.18

**中文**

- 主界面顶部第二行号码右侧新增「隐藏 / 显示」小按钮，同一个按钮来回切：点「隐藏」把微信 zhensan688、QQ 1660106432 连同「微信」「QQ」字样整段收起，只留“by 天光云影解说”。
- 按钮位置固定，隐藏与显示两种状态都在同一处；简体、繁體、English 三种语言都不会压到右侧那行说明。
- 隐藏状态本地保存，下次启动保持上次选择；与「支持我」窗口里的「隐藏」共用同一个开关。
- 版本号升至 V1.6.18，加固构建与安装包 `魔兽争霸3AI地图助手_安装包_V1.6.18.exe` 同步产出。

**English**

- Added a small *Hide* / *Show* pill on the second line of the main banner, right after the QQ number. *Hide* removes the whole “WeChat zhensan688 · QQ 1660106432” segment together with its labels, leaving only *by 天光云影解说*.
- The pill never moves between the two states, and it is kept clear of the right-hand note in Simplified Chinese, Traditional Chinese and English.
- The choice is saved locally and shared with the *Hide* button in the Support window.
- Version bumped to V1.6.18 with a matching hardened installer.
## V1.6.17

**中文**

- 「支持我」窗口的「隐藏」现在真的把联系方式收干净：微信号、QQ 号、两个复制按钮、提示里带 QQ 的那句、两个二维码与图注、底部带微信号的一句，全部隐藏；主界面顶部横幅只剩“by 天光云影解说”。
- 隐藏时窗口同步收短，下方内容整体上移，不留大片空白；点「显示」原样还原，状态本地保存。
- 版本号升至 V1.6.17，加固构建与安装包 `魔兽争霸3AI地图助手_安装包_V1.6.17.exe` 同步产出。

**English**

- *Hide* in the Support window now really removes the contact details: WeChat ID, QQ number, both copy buttons, the QQ note line, both QR codes with captions and the closing line carrying the WeChat ID; the main banner keeps only *by 天光云影解说*.
- The window shrinks while hidden so no blank space is left, and *Show* restores the original layout; the state is saved locally.
- Version bumped to V1.6.17 with a matching hardened installer.
## V1.6.16

**中文**

- 新增单开限制：同一台电脑同一登录会话只允许运行一个窗口；重复打开不会开第二个，而是把已在运行的窗口还原并切到前台（避免两个实例抢同一套快捷键、抢同一个客户端窗口）。
- 版本号升至 V1.6.16，加固构建与安装包 `魔兽争霸3AI地图助手_安装包_V1.6.16.exe` 同步产出。

**English**

- Single instance: one Windows logon session runs one copy only; launching again restores and foregrounds the running window instead of starting a second one.
- Version bumped to V1.6.16 with a matching hardened installer.
## V1.6.15

**中文**

- 更新设置里的提示语精简：只写“下载完成后自动打开安装包并退出本程序，设置与锁定状态都保留。”
- 仓库不再随附独立的详细使用说明文档，详细说明只随安装包安装到程序目录。

**English**

- The tip in *Update settings* now reads “After the download the installer opens and this app exits; settings and lock state are kept.”
- The repository no longer carries the standalone full user guide; the guide ships with the installer only.
## V1.6.14

**中文**

- 自动更新搬到主界面顶部状态条：启动 6 秒后静默检查；检测到新版本只显示文字、不弹窗（「检测到软件有更新，最新版本为：V1.6.x」），按钮变成「立即更新」，进度显示在同一条提示上；下载完成比对 SHA-256 一致才打开安装包并退出。
- 「支持我」窗口重排：复制按钮与二维码不再互相压住；开关只写「隐藏 / 显示」；去掉平台入口区块；作品区块说明与按钮改写，并新增一键安装口令（复制给豆包 / WorkBuddy 等智能体自动安装）。
- 更新设置：代理格式示例改为可选中只读框 + 「复制示例」。
- 设置保存节流：5 秒最多写一次，退出前强制落盘。
- 版本号升至 V1.6.14，加固构建与安装包 `魔兽争霸3AI地图助手_安装包_V1.6.14.exe` 同步产出。

**English**

- Auto-update moved to a status bar at the top of the main window: a quiet check six seconds after start-up, a text-only notice when a newer build exists (no popup), the button turning into *Update now*, progress shown in the same bar, and SHA-256 verification before the installer opens and the app exits.
- Support window rebuilt: copy buttons no longer overlap the QR codes, the toggle reads just *Hide / Show*, the platform-entrance block was removed, the second-project text and buttons were rewritten, and a one-click AI install prompt was added.
- Update settings: the proxy example is now a selectable, read-only field with a *Copy example* button.
- Settings are written at most once every five seconds and flushed on exit.
- Version bumped to V1.6.14 with a matching hardened installer `魔兽争霸3AI地图助手_安装包_V1.6.14.exe`.
## V1.6.13

**中文**

- 新增**自动更新**：「支持我」窗口可查看当前版本、GitHub / Gitee 两个更新源与更新代理地址；点「检查更新」先连 Gitee 再连 GitHub，发现新版本后下载安装包，比对官方 SHA-256 一致才自动打开安装包并退出本程序，设置、锁定状态与功勋值全部保留；校验不一致立即停止并提示重试。
- 新增**我的其他作品**：一键直达作者的《魔兽工具箱火速版》（单机 / 局域网打 AI 用的版本切换与地图工具箱），GitHub / Gitee 双渠道，并可「复制介绍」。
- 新增**一键隐藏广告**：挡住客户端首页的活动大横幅、底部滚动广告条与右上角推广块，再点一次立即恢复；遮板鼠标穿透、不进截图，自动建房运行期间自动收起，开关状态本地保存。
- 修正隐藏广告遮板的定位基准：改为按客户端窗口实际宽度等比换算，100% / 150% 缩放下都能对准广告位。
- 版本号升至 V1.6.13，加固构建与安装包 `魔兽争霸3AI地图助手_安装包_V1.6.13.exe` 同步产出。

**English**

- Added **auto update**: the Support window shows the current version, direct links to both update sources and an update-proxy field. *Check for updates* asks Gitee first, then GitHub; a newer build is downloaded, verified against the published SHA-256, and only then the installer is opened and this app exits — settings, lock state and merit values are kept. A checksum mismatch stops the update and asks you to retry.
- Added **My other projects**: one-click links to the author's *Warcraft Toolbox (Speed Edition)* on GitHub and Gitee, plus *Copy intro*.
- Added **Hide ads**: covers the client's promo banner, scrolling ad strip and top-right promo block, and restores them with one click. Panels are click-through, never appear in screenshots, hide themselves while automation runs, and the setting is stored locally.
- Fixed how the ad panels are positioned: they now scale with the client window width, so they line up at both 100% and 150% display scaling.
- Version bumped to V1.6.13; the hardened build and the installer `魔兽争霸3AI地图助手_安装包_V1.6.13.exe` are produced together.
## V1.6.12

**中文**

- 全量校正作者名称为 **天光云影解说**（软件内、安装目录、仓库文档、源码注释一致）。
- 各文档补充中英对照：使用条款与声明、授权协议、更新记录、给 AI 智能体的告知全部做到中英双语，不再只有英文摘要。
- 说明与声明统一改为“作者保留本软件的全部权利”，不再涉及版权登记类表述；法律依据为《计算机软件保护条例》《反不正当竞争法》《民法典》与《刑法》第 285、286 条。
- 版本号升至 V1.6.12，加固构建与安装包 `魔兽争霸3AI地图助手_安装包_V1.6.12.exe` 同步产出，安装目录内声明文件同步更新。

**English**

- Corrected the author name to **天光云影解说** everywhere: in-app, install folder, repository documents and source headers.
- Made every document bilingual (Chinese + English): Terms of Use & Legal Notice, Licence, Changelog and the notice to AI agents are now fully paired instead of English summaries only.
- Reworked the wording: ownership is now stated as “the author reserves all rights”, with no reference to copyright registration; the legal basis is the Regulations on the Protection of Computer Software, the Anti-Unfair Competition Law, the Civil Code and Articles 285/286 of the Criminal Law.
- Version raised to V1.6.12; hardened build and installer `魔兽争霸3AI地图助手_安装包_V1.6.12.exe` produced, with the updated notice shipped inside.

## V1.6.11

**中文**

- 安装目录内置 `使用条款与声明.txt`（权利保留、允许的用法、禁止行为、法律后果、给 AI 智能体的告知），开始菜单增加对应入口。
- 每个源文件头部加入中英双语的反逆向告知。
- 发布到 GitHub / Gitee，仓库提供中文与英文详细使用说明、更新记录与 SHA-256 校验值。

**English**

- Shipped `使用条款与声明.txt` inside the installation folder (reserved rights, permitted use, prohibited acts, legal consequences, notice to AI agents) and added a matching Start-menu entry.
- Added a bilingual anti-reverse-engineering header to every source file.
- Published to GitHub / Gitee with detailed Chinese and English user guides, changelog and SHA-256 checksums.

## V1.6.10

**中文**

- 修复：标准窗口下客户端左侧列表只露出一部分，`魔兽对战` 入口排在列表下方看不见，被误判成“其他页面”后反复返回直至失败。现在认不出页面时会自动滚动左侧列表逐档查找入口，找到即点；翻到底仍没有才走原来的返回流程。

**English**

- Fixed: in a normal window the client's left sidebar was only partly visible and the `魔兽对战` entry sat below the fold, so it was misread as “another page” and the run kept backing out until it failed. The app now scrolls the sidebar step by step to find the entry and clicks it; only after reaching the bottom does it fall back to the previous logic.

## V1.6.9

**中文**

- 新增“旧版 / 新版”通道选择入口（默认旧版），可自由切换，也可勾选“锁定”固定选择。
- 严格按所选通道执行：实际运行版本与所选不一致时提示并停止。
- 修复旧版客户端窗口被最大化后识别错位；排除“名将等级 / 名将点数”状态文字被误判为入口。

**English**

- Added a “Legacy / New” channel selector (legacy by default) that can be switched freely and locked with a checkbox.
- The chosen channel is enforced strictly: a mismatch between the selected and the running client stops the run with a message.
- Fixed misalignment when the legacy client window is maximised; excluded “hero level / hero points” status text from being read as an entry.

## V1.6.8

**中文**

- 修复客户端全屏时整屏识别耗时过长导致的卡顿、停止按钮长时间无响应。
- 缩放校准改为快速锚点判定（校准耗时从约 1 分钟降到 1 秒内），停止可立即生效。

**English**

- Fixed freezes and a long-unresponsive stop button caused by full-screen analysis time when the client is maximised.
- Scale calibration now uses fast anchor detection (about one minute down to under one second), so stopping takes effect immediately.

## V1.6.7

**中文**

- 修复客户端重启后 3840×2160@150% 下的登录判定、缩放校准与“我的游戏”库页导航。
- 修复客户端全屏驻留时窗口还原不正确的问题。

**English**

- Fixed login detection, scale calibration and My Games library navigation at 3840×2160 with 150% scaling after a client restart.
- Fixed incorrect window restore when the client was left full-screen.

## V1.6.6

**中文**

- 适配 3840×2160@150% 缩放下新版客户端的主界面与房间界面。
- 关键 API 名称改为运行期解码，不留在字符串表；清单中性化。

**English**

- Adapted the main and room screens of the new client to 3840×2160 at 150% scaling.
- Critical API names are decoded at runtime instead of sitting in the string table; manifest neutralised.

## V1.6.5

**中文**

- 适配新版客户端全流程：新增“游戏库”入口、类目与地图对应关系、任意弹窗一律选择“退出”。
- 未登录时先等登录完成再继续。

**English**

- Adapted the whole flow to the new client: added the Game Library entry, the category-to-map mapping, and always choose Exit on any dialog.
- When not logged in, wait for the login to finish before continuing.

## V1.6.4

**中文**

- 未登录时识别登录框并等待登录（旧版 / 新版登录框均支持）。
- 兼容新版客户端的启动入口与快捷方式。

**English**

- Detects the login window and waits for login when not signed in (both legacy and new login windows supported).
- Compatible with the launch entry points and shortcuts of the new client.

## V1.6.2

**中文**

- 日志全面净化：只写“执行到哪一步 / 为什么没成功”，不再出现识别方式与实现原理的描述。
- 每行时间前缀改为带日期的 `2026年12月23日11:06:40：` 格式。

**English**

- Log output fully sanitised: it records only “which step is running / why it failed”, with no description of detection methods or internal logic.
- Each log line is prefixed with a dated stamp such as `2026年12月23日11:06:40：`.

## V1.6.0

**中文**

- 发布正式安装包：主程序、随附组件、`ocr` 识别组件、使用说明一并安装。
- 主程序升级为加固版本：内嵌加密载荷在内存中加载（明文不落盘）、`.text` 双层自校验、多层反调试、随附组件与 `ocr` 目录按摘要绑定并在运行期复核。

**English**

- First official installer: main program, bundled components, `ocr` recognition components and the user guide install together.
- The main program became a hardened build: the embedded encrypted payload is loaded in memory (no plaintext on disk), `.text` has two-layer self-verification, multiple anti-debug layers are present, and bundled components plus the `ocr` folder are digest-bound and re-checked at runtime.

## V1.5.8

**中文**

- “支持我”窗口的作者主页区改为平台徽标胶囊（GitHub / Gitee / 抖音 / 微信 / X），点左段打开主页、点右段复制链接。

**English**

- The author-links block in the Support window became platform badge pills (GitHub / Gitee / Douyin / WeChat / X); click the left half to open the page, the right half to copy the link.

## V1.5.7

**中文**

- 适配 1920×1080@100%；弹窗关闭改为按进程枚举独立弹窗窗口并在其标题栏定位关闭键。

**English**

- Adapted to 1920×1080 at 100%; dialog closing now enumerates the client's own popup windows and locates the close button in that window's title bar.

## V1.5.6

**中文**

- 支持 3840×2160 与 150% 系统缩放；新增“检测分辨率”按钮，如实告知本机分辨率 / 缩放 / DPI 与支持范围。

**English**

- Supports 3840×2160 and 150% system scaling; added a Detect Resolution button that reports the local resolution, scaling and DPI against the supported list.

## V1.5.5 / V1.5.4 / V1.5.3

**中文**

- 顶部品牌横幅改版：两行层级排版，微信号与 QQ 号支持点击复制；窗口标题与快捷方式统一为「魔兽争霸3｜AI地图助手」。

**English**

- Reworked the top brand banner into a two-line hierarchy with click-to-copy WeChat and QQ numbers; window title and shortcut unified as 魔兽争霸3｜AI地图助手.

## V1.5.2

**中文**

- “开始游戏 & 魔兽指令”新增勾选项：发送完指令后 3 秒内快速连按 2 次 F1。

**English**

- Added an option in Start Game & Warcraft Commands: press F1 twice within three seconds after the commands are sent.

## V1.5.1

**中文**

- 修复在首页反复误点推广入口、侧栏文字读不出的问题；每次点击后校验画面是否变化，没变则记黑名单不再重复点。
- 识别不到页面时按“关弹窗 → 点返回 / 关闭 / 取消 → 按 Esc”逐步退回；仍不行则明确报错停止。

**English**

- Fixed repeated mis-clicks on promotional entries and unreadable sidebar text; every click is now verified by checking whether the screen changed, and unchanged targets are blacklisted.
- When the page cannot be recognised, it backs out step by step (close dialog → Back / Close / Cancel → Esc) and stops with a clear error if that fails.

## V1.5.0

**中文**

- 引入文字识别引擎（随包放在 `ocr` 目录）：楼层改为按座位行文字识别，页面导航改为按界面文字定位，按钮找不到时也用文字定位。
- 模板与像素校验保留作兜底，两者交叉验证后才点击。

**English**

- Introduced a text-recognition engine (shipped in the `ocr` folder): floor rows are read by their text, navigation is located by interface text, and buttons fall back to text lookup.
- Template and pixel checks remain as fallback; a click happens only after both agree.

## V1.4.x

**中文**

- V1.4.1：识别并剔除平台固定的 AI 假行，真三 0.877 房间按 10 层处理；兼容座位列表自动滚动。
- V1.4.0：修复末尾楼层被底部面板遮半导致漏设；鼠标保护新增 3 秒缓冲；新增一键种族；界面改版；新增可自定义全局快捷键；“支持我”窗口加入作者主页。

**English**

- V1.4.1: detects and excludes the client's fixed dummy AI row, so 0.877 rooms are handled as 10 floors; supports automatic seat-list scrolling.
- V1.4.0: fixed the last floor being half-covered by the bottom panel and therefore skipped; added a 3-second buffer to mouse protection; added one-click races; redesigned the interface; added configurable global hotkeys; added author links to the Support window.

## V1.3.x

**中文**

- V1.3.2：桌面快捷方式自动跟随当前版本；修复旧房间残留导致的房间标题不一致、末尾楼层漏行。
- V1.3.1：修复魔兽对战房间（带“对战玩家 / 对战AI”分区条）识别走错布局导致种族设置被跳过。
- V1.3.0：新增「War3-魔兽对战」类目（31 张图）、页面循环检测导航、未下载地图自动下载、房间种族设置。

**English**

- V1.3.2: the desktop shortcut follows the current version automatically; fixed room-title mismatch and a skipped last floor caused by a leftover room.
- V1.3.1: fixed the race setting being skipped in Warcraft versus rooms (the layout with “players / AI” divider bars).
- V1.3.0: added the War3 versus category (31 maps), cyclic page navigation, automatic map download and race selection in rooms.

## V1.2.0

**中文**

- 新增系统托盘、开机自动就绪、“一键锁定”及分项锁定（本地保存、重启保持）。

**English**

- Added the system tray, auto-ready on startup, one-click locking and per-item locking (saved locally and kept after restart).

## V1.1.x

**中文**

- V1.1.1：启动前拦截正在运行的魔兽争霸3。
- V1.1.0：自动点“开始游戏”，检测魔兽进程后自动发送预设指令。

**English**

- V1.1.1: blocks a running Warcraft III before starting.
- V1.1.0: clicks Start Game automatically and sends the preset commands once the Warcraft process is detected.

## V1.0.0

**中文**

- 首个版本：类目 / 地图 / 楼层 / AI 难度自动化设置。

**English**

- First release: automated category, map, floor and AI-difficulty setup.