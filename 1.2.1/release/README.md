# Mini Games 1.2.1

基线：`mini-games-main-addon-v1.1.8.html`（1.1.8 原版页面，画面、配色、按钮、排版一行未改）
引擎：Mini Games Engine V2

## 这次到底改了什么

只改 4 处，全部可回退：

1. 标题、顶栏版本徽标、`window.__MG_VER__` → `1.2.1`（`__MG_OLDVER__` → `1.1.8`）
2. 更新日志最前面加一条 1.2.1 说明，原 1.1.8 条目整条保留
3. 新增 2027 模块：顶栏 `2027` 小标识 + 新年弹窗（每天第一次打开弹一次，点掉当天不再弹）
4. 页面里没有任何其他视觉改动

## 删除 2027 就完全回到 1.1.8

打开 `minigames-1.2.1.html`，把

```
<!-- MG2027-START ... -->
...
<!-- MG2027-END -->
```

这一整段（一个 `<style id="mg2027css">` + 一个 `<script id="mg2027js">`）删掉，
再把上面第 1、2 项的版本串改回 1.1.8，得到的文件与 `mini-games-main-addon-v1.1.8.html`
逐字节相同（已用 difflib 验证：`identical after strip = True`）。

## 产物

| 文件 | 说明 |
| --- | --- |
| `minigames-1.2.1.html` | 单文件网页版，286 KB，离线可玩 |
| `mini-games-1.2.1.apk` | 安卓原生版，versionCode 10 / versionName 1.2.1，已签名（CN=Mini Games） |
| `minigames_1.2.1-1_all.deb` | Debian 包，装完 `/usr/share/minigames/mini-games.html`，命令 `minigames` 启动 |
| `mini-games-1.2.1-source.zip` | 源码：网页构建脚本 + 网页 + Kotlin 工程 + deb 树 |

## 重新编译

```bash
# 网页（读 ../mini-games-main-addon-v1.1.8.html，输出 minigames-1.2.1.html）
python3 build_html_121.py

# APK（脚本内写死 SDK / kotlinc / JDK / keystore 绝对路径）
bash android-native-main121/build_kotlin_apk.sh "$PWD/android-native-main121" "$PWD/mini-games-1.2.1.apk"

# deb
dpkg-deb --root-owner-group -b deb minigames_1.2.1-1_all.deb
```

## 已验证

- `title / #ver / __MG_VER__` 全部是 1.2.1；`__MG_OLDVER__` = 1.1.8
- 顶栏 v1.2.1 + 2027 两枚徽标并排，不换行、不压字、不遮卡片
- 2027 弹窗正常弹出、按钮能关、`window.MG2027` 可用
- 17 张游戏卡全部在，点开游戏 iframe 正常加载（srcdoc 6.6 KB），返回键正常
- more 面板 10 个页签正常
- APK：`aapt2 dump badging` 读到 `versionCode='10' versionName='1.2.1'`，签名校验通过
- deb：`dpkg -s` 为 `1.2.1-1`，装完的文件与本地 HTML sha256 一致 `1ece46b9…32660a`

## 没动的

- 1.1.8 的配色、按钮、卡片、字标、动画、全部图标（一个像素没改）
- 备份到 txt / 从 txt 恢复、导出、成就、任务、挑战、快照等原有逻辑
- 搜索框占位符仍是 1.1.8 原文 `Search 13 games`（1.1.8 就有，本次未改）

## 待你确认

联机（VS）和「隐藏页」在 1.1.8 里具体表现是什么，你描述一句我就能定向修：
现在的 1.1.8 联机是「APK 才能开房，网页只能当客人连 ws://房主IP:8099」，
如果没有 APK 当房主，网页端两边都只能当客人，所以就出现「都提示加入房间、房主没反应」。
