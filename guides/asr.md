# Local ASR backends

## Cohere Transcribe 2 (CPU or Vulkan GPU)

Install the recommended low-memory model from the domestic Hugging Face mirror:

```powershell
./ASR/Setup-Transcribe.ps1
# Optional larger model, downloaded only when requested:
./ASR/Setup-Transcribe.ps1 -Model 2b
# Recheck the model, cached runtime archives, and required runtime files:
./ASR/Setup-Transcribe.ps1 -VerifyOnly
```

Then select **Transcribe 2 Nano Q8_0 (segmented)** in ASR settings.
Installation preserves the current model selection. `Auto` tries Vulkan GPU
and falls back to CPU if GPU loading or warmup fails; `GPU (Vulkan)` reports an
error instead of silently falling back. Discrete GPUs are preferred over
integrated GPUs when both are available. `CPU` starts without initializing GPU
backends. NVIDIA, AMD and Intel GPUs need compatible Vulkan drivers. This build
uses Vulkan rather than CUDA for Transcribe; Nemotron retains its CUDA option.
Switching between incompatible provider-specific device choices normalizes to
CPU. Existing Nemotron models remain available.

The installer requires a local Python 3.12 runtime at `ASR/runtime` (a venv with
`Scripts/python.exe`, or the application's portable `python.exe`). For a fresh
source checkout, `uv venv ASR/runtime --python 3.12` creates a lightweight runtime;
Transcribe inference uses the standard library and the bundled binding, without
PyTorch. The optional `--smoke` file diagnostic uses `soundfile`; the paced test
uses only the standard library. Windows x64 is required for this pinned native
runtime. Retain its DLL dependencies and license directories when distributing.

`model-lock-transcribe.json` pins model revisions, SHA-256 hashes, and
transcribe.cpp 0.6.0. Weights download from `https://hf-mirror.com` by default;
`-ModelEndpoint` overrides that endpoint. Runtime/binding archives come from the
upstream GitHub release. Downloads use partial files, checksums and atomic final
renames; a model manifest is written only after successful installation. The
installer and license notices are included by the normal build/publish process.
The existing full-release packager still bundles Nemotron as its default model;
Transcribe is an optional installation rather than an extra 528 MB in every ZIP.

### Selection for 8 GB system RAM

| Variant | Downloaded weights | Recommendation |
| --- | ---: | --- |
| Nano Q8_0 (450M parameters) | 527,797,280 bytes | Recommended CPU option |
| Nano F16/BF16 GGUF | 941,902,880 bytes | Accuracy comparison; not installed by this adapter |
| 2B Q8_0 | 2,352,361,856 bytes | Optional accuracy-focused model; more CPU/memory headroom needed |

Weight size is not process RAM. Windows, browsers, the application, and local
translation models need additional memory. Do not automatically enable a large
local translation model just because Nano fits. 2B is not guaranteed to be
unusable on 8 GB, but it is a weaker default for that whole-system budget.

The conversion publisher reports FLEURS English WER of 3.27% (2B Q8_0) versus
4.05% (Nano Q8_0), and Chinese CER of 7.63% versus 10.04%. Nano's LibriSpeech
test-clean WER is 1.60% for F16 and 1.59% for Q8_0. These are publisher results,
not project benchmarks; the English quantization comparison does not establish
Chinese equivalence. Sources: the two handy-computer model cards linked in
`Transcribe-NOTICE.md`. Both original models and conversions declare Apache-2.0;
include `LICENSE-Transcribe.txt`, the notices and upstream runtime licenses.

### Segmentation and measured limits

Transcribe 2 does **not** provide native streaming. This adapter loads one model
and session, decodes growing audio prefixes for revisable original-text previews,
then decodes the complete segment at an energy endpoint or duration ceiling.
Previews start after about **1 second of audio**, plus inference time. Local LLM
translation follows these previews with one latest pending request; complete
translated revisions replace the previous display without token-by-token flashing.
Remote/API translation still waits for final ASR text. Recording/history consume
final text and final translations only. An empty final retracts its preview.
This adds inference work. Slow decodes automatically reduce preview frequency;
there is no preview queue. Advanced `plugin.json` option `previewIntervalMs` accepts
600 (default), 1000, 1500, 2000, or 0 to disable previews. The initial prefix still
contains at least one second of audio; 600 ms controls later refreshes. The next
deadline counts audio received during decoding instead of adding another wait
after decoding finishes. An endpoint reuses an in-flight decode only if its PCM
is exactly the complete segment.
Vulkan warms several audio lengths, including the selected segment ceiling,
before reporting ready. This increases model loading time but reduces first-use
shader compilation stalls during speech. Main-page source updates render at the
next 100 ms UI tick independently of the translation reading-refresh slider.
Diagnostic caption messages include `audioEndMs` and `decodeMs`; these measure
processed audio and native compute, not word alignment or hardware capture delay.
The default ceiling is **6 seconds**; the settings
slider offers **1 to 8 seconds in 0.5-second steps**. Existing saved values are
preserved. Dragging updates the displayed value; releasing saves and reloads
once. Keyboard changes apply after 400 ms without another change. Nemotron's
slider snaps only to its supported native latency ticks.
An earlier silence endpoint can produce a caption sooner; decoding
time is additional. This is repeated offline decoding, distinct from Nemotron's native streaming.
Hard cuts can split words, repeat boundary words or cause recognition errors;
the energy endpoint detector is not a learned VAD. Prefer an explicit spoken
language for short single-language clips. `autoLanguages` script restrictions
from Nemotron do not apply: Transcribe auto mode considers all 14 languages.

Local checks on 2026-12-09, Intel Core i7-14650HX, four CPU threads, Nano Q8_0:

| Check | Observation |
| --- | --- |
| English, 9.29 s, whole available clip | 0.563 s decode |
| Mandarin, 5.615 s, whole available clip | 0.360 s decode |
| Paced English, 6 s segment ceiling | First caption 5.00 s; two correct fixture sentences |
| Paced Chinese/English, 6 s ceiling | First caption 6.50 s; mixed-language text across two segments |
| English paced process peak | 526 MiB working set; 754 MiB private commit |
| Mixed-language paced process peak | 535 MiB working set; 762 MiB private commit |

The 4-second experiment produced a spurious short English tail and a repeated
mixed-language boundary word; the 6-second default removed those artifacts on
these two fixtures. This does not eliminate all segmentation errors. These are
short integration checks on a relatively powerful CPU, not an 8 GB machine
certification, a long-session soak test or a corpus accuracy evaluation. Working
set and private commit are separate Windows metrics, not numbers to add together.
No 2B or unquantized Nano local benchmark was run.

GPU follow-up on the same machine (RTX 4060 Laptop, Vulkan): after preparation,
the 9.29-second English fixture decoded in 0.122 and 0.125 seconds. The first
run of that audio shape took about 3 seconds; model loading/warmup took about
7.7 seconds. These preparation costs are distinct from steady-state throughput.
With a 2-second segment ceiling, paced speech produced its first caption at
about 2.0 seconds, but also showed a spurious tail and a repeated boundary word.
Use a known spoken language for short clips and choose a longer slider value
when context/accuracy matters. GPU accelerates computation, not the wait for
the audio endpoint; this is still not native streaming. The adapter's previous
CPU-only restriction was an integration choice, not a model limitation.

Reproduce with `ASR/runtime/Scripts/python.exe tests/run_transcribe_smoke.py
--root ASR --wav path/to/mono-16k-pcm16.wav --language en`. Use a speech fixture
longer than the segment ceiling. Add `--device vulkan --segment-ms 2000` to
exercise GPU and a shorter segment ceiling. This checks final captions, generation reset,
clean shutdown and process memory, using a temporary config without editing
`plugin.json`. Chinese fixtures used here were `test_wavs/0.wav` and
`test_wavs/6-zh-en.wav` from
https://hf-mirror.com/csukuangfj/sherpa-onnx-paraformer-zh-2023-09-14.

## Nemotron streaming backend

Place this `ASR` directory beside the application executable. The existing default recognition backend uses NVIDIA's `nemotron-3.5-asr-streaming-0.6b`, with continuous cache-aware RNNT inference, not repeated whole-window transcription.

## Installation

Run `ASR/Setup.ps1` with PowerShell and uv installed. It creates an isolated Python 3.12 environment, installs the pinned dependencies, and downloads the pinned model snapshot. The default CUDA 13.0 PyTorch build requires a compatible NVIDIA driver and also supports CPU execution. Use `-Runtime cpu` for a CPU-only installation. Use `-ModelEndpoint https://hf-mirror.com` if Hugging Face is inaccessible.

Downloads are verified against `model-lock.json` (SHA-256 for weights, Git blob hashes for small files). Only a complete installation gets `models/nemotron-3.5-asr-streaming-0.6b/download-complete.json`. Run `runtime/Scripts/python.exe download_model.py --verify-only` to recheck it.

The installed virtual environment references its base Python installation. For deployment to another computer, rerun Setup there; copying the runtime directory alone is not a portable Python distribution.

## Selection and controls

For Chinese/English mixed videos, set `"autoLanguages": ["en", "zh-CN"]` in
`ASR/plugin.json`. With `language: auto`, this masks other scripts during RNNT
decoding while retaining both Chinese and English tokens and the blank token.
An empty/omitted list keeps multilingual auto recognition. Explicit language
selection bypasses the scope. Restart the app after changing this configuration.
This limits writing systems, not semantic recognition errors or accented speech mistakes.

- On startup, the app searches **only beside its executable**, not the working directory.
- Missing, incomplete or failing ASR installations stop recognition. The Captions and Settings pages show the device or failure reason. Fix the installation and restart Scribely.
- `device: auto` tries CUDA when available, then CPU if CUDA loading/preflight fails. `cpu` and `cuda` force a candidate; failure stops recognition and shows an ASR error.
- Preflight warms and measures native streaming at the requested latency on CPU or CUDA. It tries larger supported latency values on the same device until the real-time factor is below 0.8, leaving headroom for live speech and translation. The effective latency may differ from the saved preference, which is preserved. This silent-audio check is not a speech accuracy or long-session guarantee. The host catches up missed capture ticks and retries recognition timeouts at most twice. Persistent errors stop recognition; host failures are recorded in `logs/host-latest.log` and worker details in `logs/worker-latest.log`.
- `language: auto` selects language detection; use `zh-CN` or `en-US` for a known spoken language. This is independent of the translation target language.
- `latencyMs: 320` is the balanced default. Only latency values reported by the installed processor are accepted. Model latency excludes capture, compute, text decoding, UI and translation.
- Settings derives latency choices from the installed processor and encoder configuration, for both CPU and GPU. This snapshot supports 80, 320, 560 and 1120 ms, not 160 ms. On startup, a previously saved unsupported latency is reset to the model default (320 ms for this snapshot) without changing device or other settings. Supported latency does not guarantee that a particular CPU can run it in real time; worker preflight still checks performance.
- System playback audio is captured at 16 kHz mono. Microphone capture is not enabled by this plugin.
- `silenceMs: 600`, `energyThreshold: 0.003`, and `maxUtteranceSeconds: 15` control energy-based endpointing. Weak speech/music/noise may need tuning; this is not a neural VAD. Recognition starts before the endpoint.
- Original captions stream immediately. Translation/history receive final utterances. Recordings keep partial source revisions so stopping mid-sentence does not lose already displayed text.
- Settings take effect after restart. Keep the complete ASR directory beside the executable. The app does not auto-download at runtime or repeatedly switch back to a failed local backend.
- When a complete local installation is detected, Settings shows a Local speech recognition card with device (Auto / NVIDIA CUDA / CPU), spoken language, streaming latency and end-of-speech pause. Changes save to the executable-side ASR/plugin.json and take effect after restarting the app. Language options come from the installed processor; model paths and advanced settings are preserved.

## Protocol and lifecycle

stdin: little-endian uint32 payload length, byte type (1 audio, 2 reset, 3 stop), int64 epoch, int64 Unix start milliseconds, float32 mono PCM. Maximum audio packet is one second. stdout: UTF-8 newline-delimited JSON (`ready`, `caption`, `heartbeat`, `error`). stderr: diagnostic logs, saved to `ASR/logs/worker-latest.log`.

Pause/resume and playback changes reset the input epoch and inference buffers. The host rejects late or duplicate revisions. Each utterance has its own timestamp/ID even if its words repeat. Shutdown cancels capture and terminates the owned worker process tree. Recognition stops when the ASR worker fails; no seamless replay is promised.

## Development and validation

To build a complete Windows x64 portable release, run `powershell -ExecutionPolicy Bypass -File scripts/Publish-Portable.ps1` from the repository root. It bundles a self-contained .NET application, relocatable CPython, installed ASR dependencies and verified model files, then creates a ZIP and SHA-256 sidecar under `artifacts/releases`. The source ASR installation and .NET 8 SDK must already exist; the target computer does not need .NET, Python or CUDA Toolkit installed. NVIDIA acceleration still requires a compatible installed GPU driver.

Use `-ValidateModel` to additionally load and warm up the real model, or `-SkipArchive` to produce only the unpacked directory. Optional `-OutputDirectory`, `-DotnetPath`, `-PythonHome`, `-SourceRuntime` and `-SourceModel` override detected paths. Output must be new or empty. User settings/keys, recordings, logs, PDBs and databases are excluded; history databases are created again when the application runs. Start the extracted package with `Start.cmd` to keep runtime data beside the executable.

`python -m unittest discover -s tests -p test_asr_core.py` runs buffer/protocol tests from the repository root. `dotnet run --project tests/AsrTests.csproj` covers result filtering, discovery and independent sentence persistence.

`runtime/Scripts/python.exe worker/nemotron_worker.py --root . --smoke path/to/mono-16k.wav` loads the real model, emits streaming captions and reports processing time. This feeds an already available file; use a paced input test to measure live first-caption latency.

Build/publish includes scripts and configuration, but deliberately excludes the multi-gigabyte model and environment. Install ASR inside the selected output folder, or link its runtime/models directories to an existing local installation.

The model uses the OpenMDW-1.1 license stated in the downloaded official model card. Dependency licenses remain with their packages. ASR inference is local; the independently configured translation service may still use the network.

## Validation on this installation (2026-12-04)

RTX 4060 Laptop 8GB, torch 2.10.0+cu130, Transformers 5.20.1. A 9.29-second synthesized English WAV decoded in 2.328 seconds on CUDA and 4.453 seconds on CPU. Paced streaming produced its first partial at about 0.61 seconds and completed the endpoint/reset/shutdown test. The C# source opened Windows loopback, reset its generation and shut down successfully. The sample contained recognition errors; these figures do not establish Chinese accuracy . Real-world noisy audio and long sessions still need evaluation.

The local `artifacts/nemotron-streaming` build links to this installation's model/runtime directories. Keep the workspace ASR directory in place while using that build.

Published-app startup was additionally verified after fixing single-file extraction paths and model directory junction handling. Discovery uses the actual executable directory; model configuration must remain lexically inside ASR, while installed directory junctions are supported. The running published window reported `Nemotron 3.5 ASR | CUDA | system audio` and displayed recognized system-audio text. Python path/buffer tests (9) and C# discovery/result tests (16) passed. Startup exposes its current stage and any local ASR failure reason.
## Automatic recovery

Worker exits, transport errors, heartbeat timeouts and recognition lag trigger automatic
worker cleanup and restart. Retry delays grow from 1 to 15 seconds; a healthy minute
resets the backoff. Exiting the app cancels recovery. Missing files and protocol errors
remain actionable installation errors instead of entering a restart loop.
# Nemotron GGUF Q8_0 backend

The optional `nemotron-gguf` provider uses NVIDIA's official NeMo-Speech.cpp
v0.3.1 Windows native ASR library, not a language-model GGUF loader. Its stable
C ABI supplies cache-aware incremental RNNT streaming. Audio capture, utterance
segmentation, generation resets, and NDJSON caption updates retain the existing
host protocol.

Install with `ASR/Setup-Gguf.ps1 -Runtime cuda` (or `cpu`). The default model
download endpoint is `https://hf-mirror.com`; `-ModelEndpoint` overrides it. This verifies the
runtime archives and model against `model-lock-gguf.json`, then adds a model
manifest. Select **Nemotron 3.5 ASR Q8_0** in Settings to activate it. Installation
does not delete or replace the existing Transformers checkpoint. The pinned
Q8_0 file is 742,090,464 bytes and includes the SentencePiece tokenizer.

Runtime archives live under `ASR/native/cpu` and `ASR/native/cuda`; keep all
DLL dependencies and license notices from each archive. GPU selection uses the
CUDA build, CPU uses the CPU build, and auto tries CUDA before CPU. The adapter
uses Python's standard-library ctypes, so inference does not load PyTorch.

Models are discovered through `ASR/models/**/model.json`, with `id`, `name`,
`provider`, `model` and `worker` fields. Paths are relative to ASR. Only complete
supported installations are listed. GGUF installations also require their
matching `config.json`, `processor_config.json`, and verified download marker.
Those small configuration files provide language and streaming-latency choices.
Removing the active model leaves its selection intact and allows choosing an
installed alternative in Settings.

If `autoLanguages` is set to English/Chinese, the native backend filters output
scripts and explicitly reports that native decoding is still multilingual. The
public C ABI does not expose the PyTorch decoder's per-token logit mask.

Local CPU verification (320 ms, this machine): the pinned model passed SHA-256
verification, decoded a 9.29-second English fixture in about 1.94-2.14 seconds,
and emitted its first live partial after about 0.61 seconds. Paced streaming,
utterance finalization, generation reset, and shutdown passed. A process-level
probe measured about 909 MiB peak working set and 3.88 GiB peak private commit;
these are different Windows memory metrics, not a promise of total application
memory usage. Translation models and the UI require additional memory.

The matching CUDA archive also passed its pinned SHA-256 check. On this machine,
the same fixture decoded in about 0.38 seconds on CUDA; paced streaming produced
its first partial after about 0.59 seconds and passed reset/final/shutdown checks.
These short smoke tests verify integration, not corpus-level recognition accuracy.

Upstream references:
- https://github.com/NVIDIA/NeMo-Speech.cpp/releases/tag/v0.3.1
- https://github.com/NVIDIA/NeMo-Speech.cpp/blob/v0.3.1/include/nemo_speech/asr.h
- https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b

## Model folders

Keep each speech model under `ASR/models/<package>/`. Settings rescans folders every two seconds while open; `Refresh models` also rescans immediately. Removing a package removes its catalog entry without discarding its saved selection. Re-adding the selected package restores it.

A Nemotron package contains `config.json`, `processor_config.json`, and either a GGUF file or `model.safetensors` plus `tokenizer.json`. The download marker is not required. A `model.json` manifest supplies a stable `id`, display `name`, `provider` (`nemotron` or `nemotron-gguf`), `model`, and plugin-relative `worker`. Model data resolves within its own package, so renaming the directory does not require changing a legacy manifest. Without a manifest, recognized Nemotron architecture metadata allows automatic discovery using the directory name as its ID.

The shared `ASR/runtime`, `ASR/worker`, and, for GGUF, `ASR/native/cpu` or `ASR/native/cuda` directories must remain installed. Model folders alone do not contain an inference runtime. Use a complete package; finish copying before selecting it. Other ASR architectures require a compatible worker adapter.
