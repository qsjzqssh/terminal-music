# Terminal Music

> **重要：必须先添加支持 LX Music 的音源 `.js` 文件才能正常播放！**
> 本项目**不预置任何音源**。没有添加兼容音源时，搜索/播放不会正常工作；请先在设置里添加并启用你自己的 LX Music 兼容音源。

Terminal Music 是一个本地运行的终端风音乐播放器，支持搜索歌曲、播放队列、循环、歌词、歌单和多个用户音源。

当前发布版本：**v1.10.0（build 16）· macOS Apple Silicon（arm64）**。

![Terminal Music v1.10.0 DMG 安装窗口](dmg-window.webp)

## ⚠️ 使用前请看：音源要求

- 只能添加 **支持 LX Music 的用户音源 `.js` 文件**。其他 JS、播放列表或音乐文件不能代替音源。
- 本项目及发布页**不提供任何音源**，也不对第三方音源的可用性或合法性负责。
- 请自行获取你信任的、来源合法的 LX Music 音源文件；不要运行来路不明的脚本。
- 多个音源可以同时导入；已导入的音源会作为自动故障转移候选，当前选中的音源作为当前音源。

## 安装（macOS arm64）

1. 从 [Releases](https://github.com/qsjzqssh/terminal-music/releases/latest) 页面下载 `Terminal-Music-v1.10.0-arm64.dmg`。
2. 打开 DMG，把 `Terminal Music.app` 拖到右边的 `Applications` 文件夹。
3. 本版本是免费 **ad-hoc 签名，未做 Apple Developer ID 公证**。首次打开如果被 Gatekeeper 拦截：
   - 先尝试在 Finder 中右键 `Terminal Music.app` → **打开**；
   - 如果系统没有给出“打开”选项，前往 **系统设置 → 隐私与安全性**，点击 **仍要打开**。
4. 启动后按 `,` 打开 **SETTINGS**，选择最下面的 **音源管理**。

## 添加音源（必需步骤）

1. 打开 **SETTINGS → 音源管理**（也可以输入命令 `settings sources` 或 `sources`）。
2. 点击 **＋ 添加音源（可多选）**，在文件选择器里选择一个或多个 **LX Music 兼容 `.js` 音源文件**。
3. 导入完成后，在列表中点选一个音源，点击 **启用所选**。
4. 一个音源都没有时，播放会提示去 `SETTINGS → 音源管理` 添加 `.js`。
5. 也可以命令管理：`src list`、`src info 1`、`src use 1`、`src remove 1`、`src import`。

音源管理抽屉会显示当前音源；移除所选需要再次点击 **确认移除音源**。导入、启用和移除完成后，列表会即时刷新。

## 特性

- 终端风界面，输入搜索词或命令即可操作
- 多用户音源：可一次选择多个 `.js` 文件导入，支持启用/查看能力/移除
- 搜索、队列、循环、歌词、歌单、音量与音质设置
- 新的干净安装默认不带第三方音源

## 校验与兼容性

- 只提供 macOS **Apple Silicon（arm64）** 版本。
- DMG SHA256：`c175fbbff2093c38087e6a40e4949dd078b969c4e2f5007b9e7d09b4840a0561`。
- 未签 Apple Developer ID，也未公证；其他 Mac 首次打开需要按上面的 Gatekeeper 步骤放行。

## 说明

- 本版本 v1.10.0 移除了新安装的预置第三方音源文件；已有用户自己的音源数据不会被升级覆盖。
- 第三方音源脚本和通过音源获取的音乐内容版权归各自权利人所有。
- 下载与版本以本仓库 [Releases](https://github.com/qsjzqssh/terminal-music/releases/latest) 中实际提供的文件为准。
