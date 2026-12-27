# 更新记录 · Changelog

本文件只记录当前版本的变更，每条中英对照。
This file records the changes of the current build only; every entry is given in both Chinese and English.

详细使用说明随安装包安装在程序目录（`使用说明.md` / `使用说明-EN.md`）。

---

## V1.6.25

**中文**

- 新增「窗口置顶」：主界面顶部多了一个勾选框，勾上之后本软件窗口始终显示在最前面，再点一下取消；这个选择会记住，下次打开还是上次那样。
- 游戏指令更可靠：以前是固定等 15 秒就发指令，地图加载慢的时候指令打在载入画面上就丢了。现在改成等到魔兽真的能接受打字（聊天输入框出现）才发，最多等 3 分钟；实在等不到会如实提示“指令没有发出去”，不会假装发过。
- 真机验证：DOTA AI 6.83d 个人最终版，指令 `-ar` 已正确生效（开局全员随机选择英雄）。

**English**

- New *On top* option: a checkbox at the top of the main window keeps the app above other windows; clear it to turn the option off. The choice is remembered between runs.
- More reliable commands: they used to be sent after a fixed 15-second wait, so a slow map load swallowed them. The tool now waits until the game really accepts chat input (its chat box appears) and sends then, for up to three minutes; if it never gets there it says so instead of pretending the commands were sent.
- Verified on a real machine with DOTA AI 6.83d (personal final build): `-ar` took effect and every player was given a random hero.