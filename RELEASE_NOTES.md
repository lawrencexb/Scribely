# Scribely v1.0.13

Windows 11 x64 绿色版 / Portable for Intel and AMD Windows 11 PCs.

## 下载 / Downloads

| 文件 / File | 大小 / Size | 内容 / Contents |
| --- | ---: | --- |
| [Scribely-1.0.13-win-x64-portable.zip](https://github.com/lawrencexb/Scribely/releases/download/v1.0.13/Scribely-1.0.13-win-x64-portable.zip) | 804.7 MiB | 必需：程序、全部运行库、Transcribe Nano ASR、Haidass 翻译模型 |
| [Scribely-1.0.13-hymt3-model.zip](https://github.com/lawrencexb/Scribely/releases/download/v1.0.13/Scribely-1.0.13-hymt3-model.zip) | 1,259.8 MiB | 可选：Hy-MT3 1.8B 翻译模型；不影响基础包独立运行 |

## 首次使用：只下载基础绿色包

1. 下载 `win-x64-portable.zip`，解压到可写目录。
2. 双击 `Scribely/Start.cmd`；也可以运行同目录下的 `Scribely.exe`。
3. 程序、.NET、Python、VC++ 运行库、ASR 和 Haidass 模型均已包含，无需另装环境或合并包。

Download only the portable ZIP, extract it, and run `Scribely/Start.cmd`.
The base package already supports local speech recognition and translation.

## 可选 Hy-MT3 模型

需要 Hy-MT3 时再下载 `hymt3-model.zip`。关闭 Scribely，将该 ZIP 解压到基础包所在的父目录，
使两个 ZIP 中的 `Scribely` 文件夹合并。最终模型应位于：
`Scribely/LLM/models/Hy-MT3-1.8B-Q4_K_M.gguf`。
也可只将 GGUF 文件复制到现有 `Scribely/LLM/models`，保留随包许可证。
重新打开程序，在 Settings / LLM 中选择 Hy-MT3。
不用 PowerShell、合并脚本或 BAT；不需要此模型的用户无需下载。

The optional ZIP adds Hy-MT3 only. Extract beside the base folder and select the model in Settings.
It contains no personal settings and does not replace application files.

## 更新内容

- 两个普通 ZIP：独立可用的基础绿色包 + 可选 Hy-MT3 模型，均小于 GitHub 2 GiB 附件上限。
- 补齐各原生程序旁的 VC++ DLL，并自动检查本地依赖；保留 CPU/Vulkan 运行库。
- 取消首次启动说明弹窗；新安装的 Summary 地址、密钥、模型为空，仅保留内置提示词。
- 新增 92 秒双语教程、离线帮助及截图；帮助链接和 GitHub 图片显示已修正。
- 不包含个人设置、API 密钥、历史数据库、录音、日志和缓存。

## 教程 / Tutorial

[下载 MP4 教程](https://github.com/lawrencexb/Scribely/releases/download/v1.0.13/scribely-tutorial.mp4)
· [图文与视频说明](https://github.com/lawrencexb/Scribely/blob/main/README_CN.md)

包内打开 `help.html` 可直接播放离线教程；GitHub 的下载链接不等于 README 内嵌播放器。

## 升级与兼容性

退出程序和工作进程并备份原目录。基础包先解压到新目录；升级复制时保留旧 `setting.json`、
`ASR/plugin.json`、历史、录音和自行增加的模型。不要先删除原安装目录。
从 Nemotron 迁移时推荐全新解压，再在设置中选择 Transcribe 2 Nano。
ARM64 尚未验证；Windows N/精简版可能需要系统媒体组件；GPU 加速需兼容显卡驱动。

## 校验、许可与支持

附件 `SHA256SUMS.txt` 列出 ZIP 和视频哈希；`release.json` 记录真实大小与模型要求。
[模型许可](https://github.com/lawrencexb/Scribely/blob/main/thirdpart-licenses/MODEL-LICENSES.md)
· [自愿支持项目](https://github.com/lawrencexb/Scribely/blob/main/.github/SUPPORT_CN.md)。
GitHub 自动生成的 Source code ZIP 是仓库快照，不是可运行的软件包。
