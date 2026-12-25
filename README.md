<div align="center">

<img src="images/icon.png" width="140" alt="Castorice MD">

# Castorice MD

**让每一篇笔记，都有遐蝶相伴。**

[![Version](https://img.shields.io/github/v/release/CastoriceLv999/CastoriceMD-Releases?include_prereleases&filter=md-v*&label=version&color=8b6fc0)](https://github.com/CastoriceLv999/CastoriceMD-Releases/releases)

[**下载 / Download**](https://github.com/CastoriceLv999/CastoriceMD-Releases/releases) · [English](#english)

<img src="images/workspace.png" width="100%" alt="Castorice MD 主界面 / Castorice MD main window">

</div>

Castorice MD 是 Windows 上的 Markdown 工作台。文档保存为本地 `.md` 文件，写作和阅读时可以随时问遐蝶。这里提供安装包、更新清单和官方插件目录。

- **写作与整理**　富文本与源码切换，表格、公式、双链、分屏、版本历史和崩溃恢复。
- **遐蝶问答**　总结文档、就选中文字提问、双语翻译和论文阅读。支持本机 Ollama 和在线模型。
- **个性化**　四季湖景、玻璃效果、动态壁纸和会互动的遐蝶伙伴。
- **官方插件**　音乐、影院和语音，按需安装。

<img src="images/plugins.png" width="100%" alt="官方插件页 / Official plugins">

## 安装

需要 Windows x64。目前是预览版。

1. 打开[下载页](https://github.com/CastoriceLv999/CastoriceMD-Releases/releases)，在最新的 Castorice MD 版本下选择 `castorice-md-…-portable.zip`。
2. 解压整个文件夹，运行 `Castorice MD.exe`。

`.tar.gz` 和 `.json` 供软件自动更新使用，不需要手动下载。名为 `catalog` 的条目存放插件目录和更新信息，也不用下载。

程序还没有 Windows 代码签名，首次运行时系统可能弹出提醒。请只从本页下载，可用版本说明中的 SHA-256 核对文件：

```powershell
Get-FileHash .\castorice-md-*-portable.zip
```

## 更新

在软件内检查更新，重启后生效。更新包会先验证签名再安装。手动升级时，请保留原文件夹中的 `Castorice Data`，里面有你的设置、密钥和默认空间，请勿分享给他人。

## 相关项目

- [Castorice Hub](https://github.com/CastoriceLv999/CastoriceHub)：可选的本机 Agent 服务，也可在软件的「设置 → Agent 中枢」中安装。

Castorice MD 基于 MIT 许可的 [ArcMD](https://github.com/Ciao1019/ArcMD) 开发，许可证全文随安装包提供。遐蝶是游戏《崩坏：星穹铁道》中的角色，相关形象权利归原权利方所有。本项目为个人作品，与游戏官方无关。

---

## English

Castorice MD is a Markdown workspace for Windows. Documents are saved as local `.md` files, and you can ask Castorice for help while you write or read. This repository hosts the downloads, update manifests and official plugin catalog.

- **Writing**: rich text and source modes, tables, formulas, wiki links, split panes, version history and crash recovery.
- **Ask Castorice**: document summaries, questions about a selection, bilingual translation and paper reading with local Ollama or online models.
- **Appearance**: four-season lake scenery, glass effects, live wallpapers and an interactive companion.
- **Official plugins**: music, cinema and voice, installed only if you want them.

**Install.** Windows x64 is required, and this is a preview. On the [download page](https://github.com/CastoriceLv999/CastoriceMD-Releases/releases), choose `castorice-md-…-portable.zip` under the latest Castorice MD version, extract the whole folder and run `Castorice MD.exe`. The `.tar.gz`, `.json` and `catalog` items are used by the app itself.

The program has no Windows code signature yet, so Windows may show a warning the first time. Download it only from this page and compare its SHA-256 with the release notes.

**Update.** Check for updates inside the app and restart. Packages are verified before installation. For a manual upgrade, keep the `Castorice Data` folder, which holds your settings, keys and default spaces. Do not share it.

**Related.** [Castorice Hub](https://github.com/CastoriceLv999/CastoriceHub) is an optional local Agent service that can also be installed from the app's settings.

Castorice MD is based on the MIT-licensed [ArcMD](https://github.com/Ciao1019/ArcMD). The license text ships with each package. Castorice is a character from Honkai: Star Rail, and rights to the character belong to their owners. This is a personal project with no official connection to the game.
