# Scribely for macOS

[简体中文](#zh) · [English](#en)

<a id="zh"></a>

## 简体中文

**只想用麦克风生成实时字幕？** 安装 DMG，允许使用麦克风，在工具栏选择「麦克风」即可。两个模型 ZIP 都是可选的。

### 安装应用

1. 在搭载 Apple 芯片、运行 macOS 14 或更高版本的 Mac 上打开 `Scribely-1.0.0-arm64.dmg`。
2. 将 Scribely 拖入「应用程序」，推出磁盘映像，再从「应用程序」启动 Scribely。
3. 首次启动会自动准备 **Transcribe 2 Nano**（本地语音识别）和 **Haidass 143M**（基础离线翻译）。向导中的权限可以稍后设置。

### 哪些功能需要权限？

在 **Scribely → 设置 → 权限** 查看状态。要手动授权，打开 ** → 系统设置 → 隐私与安全性**，进入下表对应项目，为 Scribely 打开开关。只需开启你使用的功能所需的权限。

| 要做的事 | 需要开启的权限 |
| --- | --- |
| 用麦克风识别自己的声音或录音 | 麦克风 |
| 采集会议、视频或其他应用播放的声音，生成字幕或录音 | 屏幕与系统音频录制（部分系统显示为「屏幕录制」） |
| 同时采集系统声音和麦克风，例如记录会议双方的发言 | 屏幕与系统音频录制、麦克风 |
| 录制应用窗口画面 | 屏幕与系统音频录制。若同时录入自己的声音，还需麦克风 |
| 将识别结果自动输入备忘录或其他应用 | 辅助功能。语音来源仍需上面对应的采集权限 |
| 安装模型、翻译已有文本、用预设音色生成配音 | 无需以上三项权限 |

**授权后仍不可用？** 返回「权限」点「重新检查」。若仍未生效，按 ⌘Q 完全退出所有 Scribely 实例，再从「应用程序」重新打开。若系统声音仍不可用，点击「已开启仍不可用？」→「测试访问」，并确认授权的是当前应用副本。

### 应该下载哪个 ZIP？

| 发布文件 | 用途 | 安装后如何使用 |
| --- | --- | --- |
| `Scribely-1.0.0-Hy-MT3.zip` | Hy-MT3 1.8B，可选的本地文本翻译模型 | 在工具栏的 LLM 菜单中选择 Hy-MT3 |
| `Scribely-1.0.0-Qwen3-TTS.zip` | Qwen3-TTS 1.7B，将字幕文本合成为语音，用于视频配音 | 在「视频配音」中选择音色，点击「生成配音」 |

本版 TTS ZIP 同时包含 **Q4_K_M 主模型**和 **Q8_0 投影文件（mmproj）**。导入一次即可，两份文件齐全时，Qwen3-TTS 显示「已安装」。若显示「安装不完整」，展开该行即可查看缺失的文件。只做语音识别或翻译时可以跳过 TTS。

### 安装模型 ZIP

1. 将需要的 ZIP 下载到「下载」文件夹。**保留原始 ZIP，无需手动解压**。`SHA256SUMS.txt` 是校验文件，不用导入。
2. 打开 **Scribely → 设置 → 模型设置**。将一个 ZIP 拖入顶部虚线框，或点击「选择 ZIP…」选取文件。
3. 等待「模型安装完成」再导入下一个包。安装器会提取缺失的模型文件并校验 SHA-256。
4. 下方按 ASR（语音转文字）、LLM（翻译）、TTS（文字转语音）分组显示模型和目录。展开模型可查看文件大小与校验结果。点击文件夹图标可在访达中打开对应目录。「已安装」按文件大小判断，如需复查内容，点击「校验 SHA-256」。

默认模型目录为 `~/Library/Application Support/Scribely/Models/`。在访达按 ⇧⌘G 并粘贴路径即可打开。Hy-MT3 位于 `LLM/models/`，配音模型位于 `TTS/models/`。如果设置了自定义目录，请以列表显示的路径为准。

**导入失败？** 先检查目标模型是否已安装。若缺少文件，确认 ZIP 与应用版本匹配且下载完整。若提示文件大小不符，将对应旧文件移到其他目录备份，再重新导入。

---

<a id="en"></a>

## English

**Only need live captions for your own voice?** Install the app from the DMG, allow microphone access and select Microphone in the toolbar. Both model ZIPs are optional.

### Install the app

1. Open `Scribely-1.0.0-arm64.dmg` on an Apple silicon Mac running macOS 14 or later.
2. Drag Scribely into Applications, eject the disk image, then launch Scribely from Applications.
3. On first launch, Scribely sets up **Transcribe 2 Nano** for local speech recognition and **Haidass 143M** for basic offline translation. You can grant permissions later.

### Which permissions do I need?

Check access in **Scribely → Settings → Permissions**. To grant access manually, open **Apple menu → System Settings → Privacy & Security**, choose the category below and turn on Scribely. Enable only the permissions you need.

| What you want to do | Permission to enable |
| --- | --- |
| Transcribe your voice or record microphone audio | Microphone |
| Caption or record audio from meetings, videos or other apps | Screen & System Audio Recording (called Screen Recording on some versions of macOS) |
| Capture both sides of a meeting using system audio and your microphone | Screen & System Audio Recording and Microphone |
| Record an app window | Screen & System Audio Recording. Also enable Microphone to include your voice |
| Type transcripts into Notes or another app automatically | Accessibility, plus the permission for your audio source |
| Install models, translate existing text or generate speech with a preset voice | None of the three permissions above |

**Already granted access?** Return to Permissions and click **Check Again**. If needed, quit all copies of Scribely with ⌘Q and reopen it from Applications. For system audio issues, click **Already enabled but not working? → Test Access** and check that macOS has authorized the copy you are running.

### Which ZIP should I download?

| Release file | Purpose | After installation |
| --- | --- | --- |
| `Scribely-1.0.0-Hy-MT3.zip` | Hy-MT3 1.8B, an optional model for local text translation | Select Hy-MT3 from the LLM menu in the toolbar |
| `Scribely-1.0.0-Qwen3-TTS.zip` | Qwen3-TTS 1.7B, which turns subtitle text into speech for video dubbing | Choose a voice in Video Dubbing and click Generate Dub |

The TTS ZIP includes the **Q4_K_M main model** and the **Q8_0 projection file (mmproj)**. Import it once. Qwen3-TTS shows **Installed** when both files are present. If it shows **Incomplete**, expand the row to see which file is missing. You can skip TTS if you only need transcription or translation.

### Install a model ZIP

1. Download the ZIP you need to Downloads. **Keep the ZIP intact.** `SHA256SUMS.txt` lists the checksums and does not need to be imported.
2. Open **Scribely → Settings → Model Setup**. Drag one ZIP into the dashed area at the top or click **Choose ZIP…** to select it.
3. Wait for **Model installation complete** before importing another ZIP. Scribely extracts missing model files and verifies their SHA-256 checksums.
4. Models are grouped by ASR (voice to text), LLM (translation) and TTS (text to voice). Expand a model to see file sizes and verification results. Click the folder icon to open it in Finder. **Installed** is based on file size. Click **Verify SHA-256** to recheck file contents.

The default model folder is `~/Library/Application Support/Scribely/Models/`. In Finder, press ⇧⌘G and paste the path. Hy-MT3 goes in `LLM/models/` and the dubbing files go in `TTS/models/`. If you use a custom folder, follow the paths shown in Model Setup.

**Import failed?** Check whether the model is already installed. If files are missing, make sure the ZIP matches your app version and the download finished. If Scribely reports a size mismatch, move the affected file to a backup folder and import the ZIP again.
