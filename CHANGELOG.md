# 更新记录 · Changelog

本文件只记录当前版本的变更，每条中英对照。
This file records the changes of the current build only; every entry is given in both Chinese and English.

详细使用说明随安装包安装在程序目录（`使用说明.md` / `使用说明-EN.md`）。

---

## V1.6.24

**中文**

- 房间读取更稳：读房间楼层布局之前，先确认房间窗口没有被别的窗口挡住、也没有跑到屏幕外面。被挡住就把它提到最前，跑出屏幕就摆回可见位置，然后继续重试，直到把楼层读全，不再偶发停在「未能读取房间楼层布局」。
- 读取期间如果你的界面被收起来了，读完会自动还原。

**English**

- More dependable room reading: before the floor layout is read, the tool makes sure the room window is not covered by another window and is fully on screen. If it is covered it is brought to the front; if it has left the screen it is moved back into view; the read is then retried until every floor is captured, so it no longer stops at “could not read the room floor layout”.
- If your own window had to be put aside during the read, it is restored automatically afterwards.