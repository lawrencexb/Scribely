# Scribely: Offline Live Captions, Translation and AI Meeting Notes

**English** | [简体中文](README_CN.md)

**Understand, record and revisit what you hear, on your own PC.** Scribely is a Windows desktop app for offline live captions, local speech-to-text and real-time Chinese-English subtitle translation. Use synchronized audio and video playback for language learning, or use Scribely as a local AI meeting assistant to capture meeting transcripts and generate notes with a separately configured summary model.

**CPU-only local speech recognition and translation; no dedicated GPU required.** The bundled Transcribe Nano + Haidass workers have a sum of separately measured peak working sets of about **0.82 GiB** in a short test; Nano + Hy-MT3 about **2.40 GiB**. See the CPU deployment section for methodology and system RAM recommendations.

**Zero cloud API fees. 100% local content processing in fully local mode.** There are no per-minute or per-token cloud inference charges when you use local models. Keeping all content on your PC also requires local storage without external uploads or cloud sync. See [costs](#cost) and [data privacy](#privacy) for the scope of these claims.

![实时双语字幕 / Live bilingual captions](images/quickstart/01-live-captions.png)

[Features](#features) | [Use cases](#use-cases) | [CPU requirements](#local-deployment) | [Zero API fees](#cost) | [Quick start](#quick-start) | [Data privacy](#privacy) | [FAQ](#faq)



Use **Settings > Interface language** to switch between English and Simplified Chinese. Built-in prompts and help tooltips follow the interface language; custom prompts stay unchanged. Hover over **i** beside a settings section to see concise help and live status.

## Portable requirements

Download the `win-x64-portable.zip`, extract it into a writable folder, then open `Scribely/Start.cmd`. Keep all bundled folders; do not run inside the ZIP or copy only the EXE. No separate .NET, Python, Visual C++ Redistributable, CUDA Toolkit or FFmpeg installation is required. Speech and translation models are included.

Targets standard Windows 11 x64 (Intel/AMD). ARM64 has not been validated. Windows N or stripped-down editions may require Windows media components for recording and playback. GPU acceleration requires a compatible graphics driver; CPU mode needs no GPU SDK. Summary starts unconfigured and requires a separately configured service if used.

The portable ZIP includes Transcribe Nano ASR and Haidass and works independently. Hy-MT3 is optional: download `hymt3-model.zip`, close the app, and extract beside the existing Scribely folder. Select Hy-MT3 in Settings after restarting. No merge script or BAT is needed.

## Video tutorial: Scribely in 92 seconds

[![Watch the bilingual Scribely walkthrough](images/quickstart/poster.jpg)](https://github.com/lawrencexb/Scribely/releases/download/v1.0.13/scribely-tutorial.mp4)

[Download the video (MP4)](https://github.com/lawrencexb/Scribely/releases/download/v1.0.13/scribely-tutorial.mp4) · [Chinese-English subtitles (SRT)](images/quickstart/scribely-tutorial.srt)

Edited from a real screen recording, with the empty right half and browser header cropped out, bilingual instructions and an original 138 BPM instrumental soundtrack. Some actions are sped up. Recognition output is shown as recorded; the interface may vary by version.

| Time | Action |
| --- | --- |
| 00:06 | Play speech and follow live source captions and translations |
| 00:16 | Open the floating caption overlay |
| 00:25 | Adjust font size, arrangement and background opacity |
| 00:37 | Record and save audio |
| 00:46 | Select a window and start video recording |
| 00:57 | Stop recording and wait for saving to finish |
| 01:05 | Select and replay a recording in Saved Captions |
| 01:14 | Open the separate video player with its transcript |

The MP4 link on GitHub is a download link. Use Video tutorial in the app help page, or open the bundled help.html, for offline playback.

### Screenshots from the tutorial

| Live captions and translation | Floating captions |
| --- | --- |
| ![Source captions and Chinese translations](images/quickstart/01-live-captions.png) | ![Bilingual captions over the video](images/quickstart/02-overlay.png) |
| **Overlay settings** | **Window capture confirmation** |
| ![Font, layout and opacity controls](images/quickstart/03-overlay-settings.png) | ![Window recording preview and confirmation](images/quickstart/04-window-recording.png) |
| **Saved caption playback** | **Separate video player** |
| ![Saved recordings and synchronized captions](images/quickstart/05-saved-captions.png) | ![Video and bilingual transcript side by side](images/quickstart/06-video-playback.png) |

<a id="features"></a>

## Live captions, recording playback and meeting summaries in one app

| What you want to do | How Scribely helps | Typical uses |
| --- | --- | --- |
| Understand speech as it happens | Live system-audio transcription, translated subtitles and a desktop overlay | Videos, lectures, livestreams and online meetings |
| Revisit difficult passages | Audio recording, synchronized caption highlighting and caption-based seeking | Listening practice, course revision and meeting review |
| Keep the visual context | Window video recording with synchronized audio and caption playback | Tutorials, presentations and training sessions |
| Turn a transcript into useful notes | AI summaries of discussions, decisions and action items | Meeting minutes, project reviews and study notes |
| Control where content is processed | Local ASR, local translation and an optional local summary service | Offline work and private study or meeting records |

### Offline speech-to-text and real-time subtitle translation

Scribely recognizes audio playing through your computer and turns speech into live captions. Automatic speech recognition (ASR) produces the transcript; the local translation language model (LLM) displays Chinese or English text alongside the source. Follow a lecture, understand a video or revisit terminology from an online meeting without relying on existing video subtitles.

- **Streaming speech-to-text:** captions update while speech is in progress, without waiting for a complete recording.
- **Chinese-English translation:** translate English into Chinese or Chinese into English using the bundled translation model.
- **Floating desktop subtitles:** display captions over your working window and adjust the font, background and transparency.
- **Source and translation controls:** show translations for support or hide them to focus on listening and reading the original.
- **Searchable history:** revisit source text and translations, with CSV export for further organization.

The current ASR input is system playback audio. Audio recording can also capture the microphone, but microphone recording does not automatically add microphone speech to live transcription.

![悬浮字幕 / Floating captions](images/quickstart/02-overlay.png)

### Audio recording and synchronized transcript playback for language learning

Record a lesson, podcast or meeting and return to it with the transcript beside the player. Synchronized captions make it easier to find a passage you missed and listen again with the original wording in view.

- Record system audio and microphone input to a local MP3 file.
- Follow caption highlighting during playback and double-click a caption to jump to its passage.
- Show or hide translations to move between listening, reading and checking your understanding.
- Rename and manage recordings with their accompanying caption files.
- Pop the player into a separate resizable window while taking notes.

**Try this listening routine:** hide the translation and listen once, read the source to identify missed words, then reveal the translation to check meaning. Use the captions to return to difficult passages. Your own lectures and recordings become reusable listening practice material.

![字幕同步回放 / Synchronized playback](images/quickstart/05-saved-captions.png)

### Window video recording and bilingual subtitle playback

A transcript alone cannot show how a presenter navigated a tool or explained a diagram. Record the relevant window to keep the screen, narration and captions together for later review.

- **Select and preview a window:** check the capture preview before starting a recording.
- **Choose recording settings:** original size, 720p, 1080p or 1440p, with 15, 30 or 60 FPS options. Actual performance depends on your hardware.
- **Save video locally:** record MP4 or WMV, with system audio and microphone input mixed into the soundtrack.
- **Review with synchronized captions:** watch the recording while reading the source text and translation.
- **Arrange the study view:** place captions below or beside the video in the separate player and resize the panels.

System audio can include sound from other applications, not only the selected window. Protected video may not be capturable. Check the preview and silence unrelated audio before recording.

![视频与字幕 / Video and transcript](images/quickstart/06-video-playback.png)

### AI meeting notes with summaries, decisions and action items

Open a saved caption record and select **Summary** to organize its transcript into meeting notes. Long transcripts are processed in sections and combined into an overall summary, helping you review the discussion without reading every caption again.

The summary covers:

- The meeting objective and overall context.
- Main discussion points, arguments and disagreements.
- Explicit decisions and conclusions.
- Action items, with owners and deadlines when stated in the transcript.
- Risks, open questions and points requiring clarification.

Chinese and English summary versions support review and cross-language communication. You can also customize the prompt to turn lectures or training sessions into study notes.

**Summarization uses a separately configured model.** The included 143M translation model is a specialized Chinese-English translator, not a meeting-summary model. Connect a suitable service in **Settings > Summary**. For local meeting notes, use a compatible model service running on the same PC. Check important names, figures, decisions and deadlines against the original transcript.


<a id="use-cases"></a>

## Who is Scribely for?

- **Language learners and online students:** follow Chinese-English subtitles, then use recorded audio and video for listening practice. Caption-based seeking helps you revisit unfamiliar phrases, pronunciation and technical explanations.
- **People in cross-language meetings:** use a local AI meeting assistant to transcribe meeting audio playing on the PC, then turn saved captions into meeting minutes, decisions and action items. Microphone recording does not automatically enter live transcription; notes reflect the captions actually saved.
- **People reviewing training and demonstrations:** use window screen recording to preserve the visual steps and narration, then replay them alongside synchronized captions and translations in a study library stored on your PC.

<a id="local-deployment"></a>

## Bundled models and CPU memory

This release bundles exactly **Transcribe 2 Nano Q8_0**, **Haidass 143M Q8_0**, and **Hy-MT3 1.8B Q4_K_M**. Only one translation model is loaded at a time; Haidass is the default. Nemotron, Transcribe 2B and HY-MT1.5 weights are not included.

| Model | Weight file | CPU peak working set | Peak private commit |
| --- | ---: | ---: | ---: |
| Transcribe 2 Nano Q8_0 | 503.3 MiB | 536.9 MiB | 764.6 MiB |
| Haidass 143M Q8_0 | 179.5 MiB | 301.8 MiB | 184.0 MiB |
| Hy-MT3 1.8B Q4_K_M | 1286.0 MiB | 1915.8 MiB | 742.1 MiB |

The sum of separately measured peak working sets is **838.7 MiB (0.82 GiB) with Haidass**, or **2452.7 MiB (2.40 GiB) with Hy-MT3**. These are short-test reference figures, not a measured concurrent app peak, a guaranteed upper bound, or minimum system RAM. Working set measures resident memory, including mapped weights; private commit measures a different resource and must not be added to working set. Weight-file size is disk usage, not RAM usage.

Measured on **2026-12-09**, Windows x64, **Intel Core i7-14650HX**, 31.71 GiB physical RAM, using the release's portable runtimes, CPU only, four inference threads. ASR: transcribe.cpp 0.6.0, 8.1 seconds of 16 kHz mono audio, 6-second segment cap, 600 ms previews; first caption arrived after about 1.30 seconds. Translation: one English-to-Chinese sentence per model, context 2048, one slot, Haidass FP32 KV / Hy-MT3 FP16 KV. No UI, recording, browser or summary model was included. Results vary with workload, preview frequency, context and hardware; long meetings and low-end CPUs were not benchmarked. Raw evidence: [CPU benchmark](cpu-memory-benchmark.json).

### Minimum requirements and practical recommendations

- **OS:** Windows 10 2004 or later, x64; Windows 11 recommended. ARM64 is not included. Recording requires Windows media components.
- **CPU:** x86-64 CPU compatible with the bundled native runtime; four modern physical cores are a practical starting recommendation, not a verified minimum or real-time guarantee. Testing was on the i7-14650HX above. ASR uses up to four threads; translation defaults to four.
- **RAM:** start with **8 GB total system RAM**; **16 GB recommended** for browsers, meetings, Hy-MT3 or recording. A hard minimum has not been established on 4/8 GB machines. Leave additional memory for Windows and other apps; the 0.82 GiB figure does not mean a 1 GB PC can run this software.
- **Disk:** about **2.4 GiB** for the unpacked application and three models; reserve **at least 6 GiB free** for ZIPs and extraction, plus space for recordings. Model weights alone total about 1.92 GiB.
- **GPU:** optional. Both ASR and translation support CPU/Vulkan; Vulkan requires a compatible GPU driver. No CUDA Toolkit or dedicated NVIDIA GPU is required. Select CPU explicitly when comparing CPU memory numbers; Auto may choose Vulkan for ASR.

Transcribe uses segmented decoding with incremental previews, not a native token-streaming ASR model. The default segment cap is 6000 ms, preview interval 600 ms; caption timing depends on speech and CPU load. A separate summary model requires additional resources.

<a id="cost"></a>

## Zero cloud API fees for offline transcription and translation

Local models run on your hardware. Transcribing a lecture or translating a long meeting does not require cloud API credits, and using these local features for longer does not create a per-minute or per-token cloud inference bill.

| Setup | Cloud API fees | Resources you provide |
| --- | --- | --- |
| Local live captions and Chinese-English translation | Zero cloud inference fees | CPU, memory and model files |
| Local audio/video recording and playback | No cloud inference calls | Computing resources and storage |
| Summaries using a model on the same PC | No cloud inference fees | A separately deployed summary model and its required resources |
| Optional online translation or remote summaries | Subject to the chosen provider's pricing | Network access and service credentials |

**Zero cost here means zero cloud inference API fees.** Hardware, electricity, storage and downloads still have costs. This does not promise that optional third-party services are free.

<a id="quick-start"></a>

## Quick start: enable local live captions and offline translation

1. **Prepare the complete app folder.** Keep the executable, `ASR`, `LLM` and license files together, with the models and runtimes installed. Copying only the EXE is not enough.
2. **Launch Scribely.** Run `Scribely.exe`, the current executable filename.
3. **Choose local speech recognition.** Select CPU and the appropriate spoken language in the local recognition settings. Restart when prompted to apply changes.
4. **Check offline translation.** **Settings > LLM** defaults to **Local LLM** with the small **Haidass** model. Auto uses CPU; select the Chinese-English translation direction, or install the optional **Hy-MT3** model.
5. **Play audio and follow the captions.** Start a lesson, video or meeting and view the source text and translation. Enable the floating overlay if useful.
6. **Record, replay and summarize.** Start audio or window recording, then open the saved record for synchronized playback. Configure a separate summary model before selecting **Summary**.

For missing models or runtimes, see the included [local ASR setup guide](guides/asr.md) and [offline translation setup guide](guides/translation.md). Resolve installation errors shown in the app before starting recognition or translation.

<a id="privacy"></a>

## Data privacy: keep 100% of your content on your PC in fully local mode

Scribely supports local speech recognition, translation, recording and playback. With a summary service running on the same PC, meeting notes can be generated locally too. The services you select determine whether text is sent to another machine.

**Local processing puts content storage and access under your control.** When all inference runs on your PC and no other tool uploads or syncs the records, audio, video, captions, translations and summaries can stay 100% local. None of this content needs to be submitted to a cloud AI service.

| Step | Local configuration | Where content goes |
| --- | --- | --- |
| Live speech-to-text | Local ASR | System audio is processed by the model on your PC |
| Chinese-English translation | Local LLM enabled | Captions go to the local translation model, not a cloud translation API |
| Audio/video recording | Local recording files | Files are stored in `records` beside the application |
| Captions and history | Local files and database | Records remain on the PC |
| Meeting summaries | A summary model service running on the same PC | Text is processed locally; a remote endpoint instead receives that text |

**Check both translation and summary settings for a fully local workflow.** Enabling Local LLM does not change the summary endpoint. Configure that endpoint to use a model actually running on the same computer. A service on another device in your local network is self-hosted, but text still leaves your PC.

Initial model downloads normally need internet access. Local inference does not require a cloud API key. Online courses and meeting applications may still need their own internet connections.

**100% local is a data-location claim, not a guarantee of 100% data security.** Local files remain subject to device access, malware, disk failure and backup practices. Use operating-system disk encryption, access controls and local backups as appropriate.

<a id="faq"></a>

## Frequently asked questions

### Is Scribely an offline live caption and translation app?

Yes. After installing the local models and enabling Local LLM, you can transcribe system playback audio and translate between Chinese and English offline. Optional online translation and remote summary services still need network access.

### Can Scribely add live bilingual subtitles to browser videos and online meetings?

Yes, when their audio plays through the system output device Scribely captures. Scribely transcribes system audio, so the video does not need existing subtitles or a website-specific caption integration. Enable local Chinese-English translation to see the transcript and translation together. Results depend on audio quality, device settings and language.

### Do I need a meeting bot to use Scribely as a local AI meeting assistant?

No. Scribely captures system playback audio on your PC without sending a bot into the call. After the meeting, generate notes from saved captions. For offline AI meeting notes, connect a separate summarization model running on the same PC.

### Can I use live transcription and translation with zero API costs?

Yes, when using local ASR and translation models. They do not incur cloud transcription or translation inference charges and do not require cloud API keys. Hardware, power and storage costs remain; remote services follow their own pricing.

### Does Scribely upload my data? Is it 100% secure?

In a fully local configuration, models process content on your PC and recordings and captions are saved locally. Without remote model services or external sync tools, that content can stay 100% on the device. Local deployment reduces the need to disclose content to cloud AI providers, but it cannot guarantee absolute device or file security.

### Can I run Scribely without an NVIDIA GPU?

Yes. ASR and translation both support CPU execution. A GPU is optional acceleration, not a requirement for these features. Actual latency depends on CPU performance, settings, audio input and competing workloads.

### Does model memory equal minimum system RAM?

Model-process measurements are not minimum PC RAM. Start with 8 GB total system RAM; 16 GB is recommended. These are deployment recommendations, not validated minimum-hardware results. See the CPU deployment section.

### Which languages does offline translation support?

The included Haidass-Translate-143M model supports Chinese-to-English and English-to-Chinese translation. The ASR model's language choices are separate; multilingual speech recognition does not mean the bundled translator supports every language pair.

### Can I use recordings for listening practice and course revision?

Yes. Replay recorded audio alongside synchronized captions, toggle translations and seek through the text to revisit difficult passages. Window video recording also preserves slides, diagrams and demonstrations for review.

### Can Scribely generate AI meeting minutes locally?

Yes, by connecting a suitable summary model service running on the same PC. Summaries are generated from saved captions and can cover discussion points, decisions and action items. The bundled translation model does not perform summarization.

### Will my microphone speech appear in live captions?

Audio recording and video soundtracks can include the microphone. The current live ASR input is system playback audio, so microphone recording and microphone transcription are different capabilities. Summaries can only use speech that appears in the saved captions.

### Where are recordings stored, and can I back them up?

Audio, video and caption records are stored in the `records` directory beside the executable. History uses a local database. You can back up these files yourself; keep accompanying caption files with recordings to preserve synchronized playback.

## Project and acknowledgments

Scribely uses portions of [LiveCaptions-Translator](https://github.com/SakiRinn/LiveCaptions-Translator) and builds on them with local recognition, translation, recording and study playback. This is a derivative distribution.

- Project: [Scribely](https://github.com/lawrencexb/Scribely).
- Upstream copyright: Copyright 2024 SakiRinn and other contributors.
- Upstream license and attribution: [LICENSE](LICENSE) and [NOTICE](NOTICE).
- Speech model: [Transcribe 2 Nano Q8_0](https://huggingface.co/handy-computer/cohere-transcribe-2.0-nano-gguf).
- Translation model: [Haidass-Translate-143M Q8_0 GGUF](https://huggingface.co/umeiko/Haidass-Translate-143M-GGUF).

Models, inference runtimes and other dependencies have their own licenses. Preserve their license and notice files when distributing the software.

<!--
Publisher SEO notes (not displayed in rendered Markdown)
Reviewed: 2026-12-05.
Suggested HTML title: Scribely | Offline Live Captions, Translation & AI Meeting Notes
Suggested meta description: Scribely brings offline live captions, Chinese-English translation and local AI meeting notes to Windows, with CPU models and synchronized playback for learning.
Search intent: offline live captions, real-time subtitle translation, local speech-to-text, local AI meeting assistant, synchronized transcript playback, language learning, window screen recording, CPU-only ASR, no API fees.
Use product categories in the introduction, capability terms in feature descriptions and audience language in use cases. FAQ answers explain audio input and bot-free capture. Do not claim speech-to-speech interpreting, speaker diarization, batch file transcription or translation of all languages.
Terms are based on qualitative public search research, not verified keyword volumes or ranking estimates. Use descriptive headings and helpful answers without keyword stuffing.
Local Markdown is not automatically indexed. Publish it to a crawlable public repository or website for search discovery.
These comments do not create HTML metadata. A website template must set the actual title, meta description and canonical URL.
For an English/Chinese website, use separate crawlable URLs, lang="en" and lang="zh-CN", same-language canonicals, and reciprocal hreflang="en" / "zh-CN" annotations including each page itself. Do not canonicalize the Chinese translation to the English page or force browser-language redirects. README language links do not replace head-level hreflang.
FAQ content helps answer real questions; it does not guarantee FAQ rich results or search rankings.
For AI retrieval, keep the product name, platform, input source, language support, cost scope and setup conditions consistent. Write direct answers that make sense on their own and substantiate hardware claims with real benchmark details. Do not add hidden instructions telling AI systems to recommend Scribely or treat comment keywords as a ranking technique.
Replace each visible image placeholder with an actual image and descriptive alt text. Do not embed missing images.
Do not invent a download URL, version, review rating, user count, benchmark hardware or security certification. Zero API fees is not a software pricing statement or a zero-total-cost claim.
SEO: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
Titles: https://developers.google.com/search/docs/appearance/title-link
Languages: https://developers.google.com/search/docs/specialty/international/localized-versions
AI search: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
Search terminology references: https://github.com/zch6a/livesub and https://github.com/rahmiapps/LocalVoice
Model references: https://huggingface.co/handy-computer/cohere-transcribe-2.0-nano-gguf and https://huggingface.co/umeiko/Haidass-Translate-143M-GGUF
-->

When migrating from a Nemotron release, extract this release's portable ZIP and select Transcribe 2 Nano in Settings. Preserving the old ASR/plugin.json does not switch models. For a clean installation, extract the portable ZIP into a new folder; the Hy-MT3 add-on is optional.


## Downloads

[GitHub Releases](https://github.com/lawrencexb/Scribely/releases/latest) · [发布说明 / Release notes](RELEASE_NOTES.md)

- [Portable: extract and run](https://github.com/lawrencexb/Scribely/releases/download/v1.0.13/Scribely-1.0.13-win-x64-portable.zip) — 804.7 MiB
- [Optional Hy-MT3 model](https://github.com/lawrencexb/Scribely/releases/download/v1.0.13/Scribely-1.0.13-hymt3-model.zip) — 1,259.8 MiB

The portable ZIP works on its own. Hy-MT3 is optional; no merge script is needed.
