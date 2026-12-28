<div align="center">

<img src="images/icon.png" width="132" alt="Castorice Studio">

# Castorice Studio

**和遐蝶一起，写作、研究、创作。**

[下载 Windows x64 便携版](https://github.com/CastoriceLv999/CastoriceStudio-Releases/releases/tag/studio-v1.0.34-preview.31) · [查看所有版本](https://github.com/CastoriceLv999/CastoriceStudio-Releases/releases) · [English](#english)

<img src="images/workspace.png" width="100%" alt="Castorice Studio 工作台与遐蝶对话">

</div>

Castorice Studio 是一款 Windows 本地创作与知识工作台。你可以在同一个空间里查资料、读论文、写笔记、画白板，也可以接入音乐、影院、语音和真实的摄像头开发板。文档保存在本机，Markdown 文件可直接交给其他编辑器使用。

## 第一次使用

1. 打开[当前预览版](https://github.com/CastoriceLv999/CastoriceStudio-Releases/releases/tag/studio-v1.0.34-preview.31)，下载文件名以 `-portable.zip` 结尾的压缩包。
2. 解压到一个可写的独立文件夹，保留其中的 `extensions` 和 `Castorice.portable`，运行 **Castorice Studio.exe**。
3. 按 `Ctrl+K` 搜索操作，按 `Ctrl+J` 打开遐蝶。基础写作和阅读可以独立使用。想让多个应用共用模型与审批，可从「设置 → Agent 中枢」连接 [Castorice Hub](https://github.com/CastoriceLv999/CastoriceHub)。

**从旧版迁移**　先退出旧程序并备份 `Castorice Data`。把备份的副本放在新程序旁，保留新版 `extensions`。旧版本的更新地址已变，首次请手动迁移。请勿公开上传数据文件夹。换电脑或 Windows 账户后，可能需要重新配对和配置密钥。

## 从资料库添加能力

打开「资料库 → 插件 → 发现」，按需启用。只有你授权的插件才能访问对应设备或服务。

| 插件 | 可以做什么 |
| --- | --- |
| Castorice Music | 在阅读时控制网易云音乐、QQ 音乐或酷狗音乐，显示歌词与频谱 |
| Castorice Cinema | 在正文、影院和沉浸模式间切换，搜索节目、选集和查看播放进度 |
| Castorice Voice | 本机语音输入与朗读，支持系统语音或另行配置 BreezeTTS |
| Castorice Camera | 通过 USB 连接装有 DoOnce 的松果 CAM，查看镜头与板端、自动标定、语音陪伴及回放拼图进度 |

<img src="images/plugins.png" width="100%" alt="Castorice Studio 官方插件">

音乐与视频的可用范围由对应平台、地区和账户权益决定。相机插件需要自备开发板和板端程序。使用云端问答可能产生费用。DoOnce 的取片区看图需单独开启，录音在本地转写。

## 更新与核验

Studio 会检查已签名的预览更新，安装后需重启。发行页中的 `.tar.gz`、`.json` 以及 `catalog` 由程序使用。便携 ZIP 的 SHA-256 可与发行说明比对。更新签名与 Windows 代码签名用途不同，本预览的 EXE 尚无 Authenticode 签名。

```powershell
Get-FileHash .\castorice-studio-*-portable.zip -Algorithm SHA256
```

## English

**Castorice Studio** is a local workspace for writing, research, media and connected devices. Read papers beside your notes, work on whiteboards and databases, or talk to Castorice. Your Markdown files stay on your computer.

[Download the Windows x64 preview](https://github.com/CastoriceLv999/CastoriceStudio-Releases/releases/tag/studio-v1.0.34-preview.31). Extract the entire `-portable.zip` and launch **Castorice Studio.exe**. When moving from a previous build, quit it first and copy a backup of `Castorice Data` next to the new executable. Keep the new `extensions` folder. Old builds may not find this channel.

Choose Music, Cinema, Voice or Camera under **Library → Plugins → Discover**. Camera requires a PineaCAM with DoOnce. [Castorice Hub](https://github.com/CastoriceLv999/CastoriceHub) is optional. Service availability and charges depend on your providers. Updates use signed manifests. The executable is not yet Authenticode-signed.

---

Castorice Studio 的 Markdown 编辑器中，部分功能基于 [ArcMD](https://github.com/Ciao1019/ArcMD) 0.8.4 开发，后续也同步了 [1.0.0 的文档功能](https://github.com/Ciao1019/ArcMD/releases/tag/v1.0.0)。原项目的 MIT 许可证随包附带。遐蝶的角色权益归《崩坏：星穹铁道》相关权利人所有。本项目为个人创作，与游戏官方无隶属关系。

Some features of the Markdown editor in Castorice Studio are based on [ArcMD](https://github.com/Ciao1019/ArcMD) 0.8.4 and incorporate [Markdown updates from version 1.0.0](https://github.com/Ciao1019/ArcMD/releases/tag/v1.0.0). The distribution includes the original MIT license. Castorice belongs to the rights holders of Honkai: Star Rail. This is an independent project.
