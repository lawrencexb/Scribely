# Local translation

## Hy-MT3 1.8B Q4_K_M

Install with `./LLM/Setup.ps1 -ModelId hymt3-q4km`, then select
**Hy-MT3 1.8B Q4_K_M** in Settings. The official Tencent file is
1,348,432,160 bytes and uses the ordinary llama.cpp runtime with FP16 KV.
Its official user/assistant chat template matches the existing Hunyuan prompt format.

Source: https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF
Pinned revision: `02969629feae5b30a9c084179517a5de188f8862`.
The default download uses the official Tencent-Hunyuan ModelScope mirror;
both repositories report SHA256
`bae6e591103654ff43ef0de7d1492f6e6df1f955505f6bb2cc52e86fc399a942`.
License: **Apache-2.0**, retained verbatim in `LICENSE-hymt3.txt`.
Tencent explicitly states that this release adds no restrictions beyond Apache-2.0.
This license applies to Hy-MT3 and does not change the license of the older HY-MT1.5 models.

## Model selection

Settings / Translation discovers installed local models, with built-in profiles for
two model families. Existing settings continue to
select Haidass. HY-MT1.5 1.8B Q4_K_M uses its own official Chinese/English prompt
and Hunyuan chat tokens, FP16 K/V caches and the shared b12977 CPU/Vulkan runtime.
Haidass keeps FP32 K/V caches and its Vulkan FP16 activation workaround.
Only one model stays loaded; changing models cancels old work and unloads it.

Settings lists installed models discovered recursively under `LLM/models`, with each
model's corresponding CPU runtime present. While Settings is open, the list refreshes
every two seconds; **Refresh models** also updates it immediately after adding or removing files.
The four built-in filenames (Haidass Q8_0, HY-MT1.5 Q4_K_M, HY-MT1.5 SEQ 2-bit, and Hy-MT3 Q4_K_M) are recognized automatically. Additional compatible
exports require a `*.model.json` manifest beside the GGUF file, for example:

```json
{
  "id": "custom-hy",
  "name": "HY-MT custom quantization",
  "file": "custom.gguf",
  "runtime": "llama.cpp",
  "profile": "hymt15-q4km"
}
```

`file` is relative to the manifest and must remain within `LLM/models`.
Supported profiles are `haidass-q8` (FP32 KV), `hymt15-q4km` and `hymt3-q4km` (FP16 KV), and
`hymt15-seq2` (FP16 KV, requires `"runtime": "llama.cpp-seq"`).
Choose a profile only for a compatible export of that model family; this metadata
does not make arbitrary architectures or tokenizers compatible. Unknown GGUF
files, missing files, invalid headers and unsupported profiles are excluded.
Custom IDs persist across restarts, including when their model is temporarily
missing; select an installed model to recover. Changing selection unloads the
old model and loads the new one when local translation is enabled.

Install both with `./LLM/Setup.ps1`, or select one with
`./LLM/Setup.ps1 -ModelId hymt15-q4km`. The default download host is
`https://hf-mirror.com` for Haidass and the Tencent-Hunyuan ModelScope mirror for
HY-MT (identical SHA256); use `-ModelHost https://huggingface.co` for the official host.
HY-MT is pinned in `model-lock.json` (1,133,080,512 bytes, SHA256 verified).
Its license is in `LICENSE-hymt.txt`. Portable publishing includes installed models.
The settings default remains Haidass; select HY-MT explicitly after installation.
The following Haidass-specific precision and template notes still apply to Haidass.

Scribely uses Haidass-Translate-143M Q8_0 GGUF for offline English-to-Simplified-Chinese
and Chinese-to-English translation. This is a specialized translator, not a general
chat or Summary model. Other language pairs are not supported.

Run `powershell -ExecutionPolicy Bypass -File LLM/Setup.ps1` from the app directory.
If Hugging Face is unavailable, add `-ModelHost https://hf-mirror.com`.
Downloads are pinned and checked against SHA256 values in `model-lock.json`.

Layout:

- `models/haidass-translate-143m-q8_0.gguf`: 188,214,496 bytes.
- `runtime/cpu`: official llama.cpp Windows x64 CPU binaries.
- `runtime/vulkan`: official Windows x64 Vulkan binaries; requires a Vulkan GPU driver.
- `logs/latest-error.log`: local diagnostic details; never inserted into subtitles.

Enable **Local LLM** in Settings / Translation. The API fields are hidden and remain
saved for switching back. Select Auto, CPU or GPU and a translation direction.
Auto prefers GPU when available; explicit GPU selection reports failure without silently
using CPU. The model stays loaded between captions. Device/thread changes reload it; disabling
local translation or exiting Scribely stops its dedicated process. Summary stays independent.

The process listens only on a randomly assigned loopback port with a per-process API key.
Captions do not go to a cloud API in local mode. Requests are serialized and cancellable.
Missing models and failed inference do not fall back to a remote translation service.
Within the supported Chinese/English pair, text already in the target language is returned
unchanged instead of being sent through the model's opposite-language translation template.
Mixed Chinese/English text still goes through translation. This is a script-based check,
not a general-purpose language detector for other languages.
Unsupported source scripts and Unicode replacement characters are rejected before
inference, with an actionable caption warning instead of translation attempts/reloads.

English-to-Chinese translation streams into Caption and Overlay while ASR is still recognizing speech.
Chinese-to-English coalesces ASR revisions over 1500 ms and publishes each complete,
validated preview once, before ASR finalization. English never appears token by token.
Partial captions of at least 12 characters are coalesced over 650 ms for Chinese output; only the latest
pending revision is kept, and final captions take priority. An identical final caption
reuses its in-flight or completed preview instead of repeating inference.
Streaming previews are coalesced over 500 ms after the first text; completion always
publishes the full result. Partial translations are previews only; history and recordings receive the final result.
Canceled requests retain the recognized source with no translation, never partial Chinese.
Interrupted or output-limited streams produce a friendly error instead of saving partial text.
Both current `stop_type: limit` and legacy `stopped_limit` responses are rejected,
including non-streaming English completions.
Rejected completions retry as shorter clauses, up to two splitting levels. These text
failures keep the healthy model loaded; only fully successful retries are published.
Process/connection failures automatically reload and retry twice with 1/2 second backoff.
Stopping or disabling translation cancels recovery as well as queued work. Missing model
files and invalid configuration are not retried endlessly. A failed caption does not
prevent later captions from trying the service again.
Local work is processed in sentence order, including final persistence callbacks.

Settings expose CPU threads (1-16, default 4), streaming display (default on for Chinese output), and prompt
prefix caching (default on). Greedy decoding uses the author's neutral 1.0 repetition penalty,
a source-length-based output budget of 96-512 tokens, 2048 context tokens and FP32 KV caches.
Repeated long clauses (three or more copies) and short output loops are rejected before publication; failed or disconnected streams retract
their previews. Rejected text is never returned as a successful translation. These checks
detect degeneration, not semantic translation accuracy.
The former 1.1 penalty caused non-repeating invented continuations on the Chinese screenshot
regression sample; restoring 1.0 removes that continuation. ASR transcription errors and the
143M model's entity/numeric mistakes can still affect accuracy.
Caption status shows pending work, actual device and the
last request's first-text/total inference time in the tooltip (excluding ASR and model loading).
Auto tries GPU first and falls back to CPU if loading fails; it is not an automatic hardware benchmark.

Inference uses the author's exact empty-think translation template and greedy decoding.
Do not replace the model with a generic Q8 export: this release keeps embeddings in BF16.
The model has FP16 activation overflow issues. GPU FP16 is disabled and KV caches use FP32.
Its Vulkan profile also sets `GGML_VK_DISABLE_COOPMAT=1` and `GGML_VK_DISABLE_COOPMAT2=1`:
the cooperative-matrix path produced punctuation-only output, mixed-language text and empty
translations in local GPU checks despite the FP16 workaround. These flags apply only to Haidass.
The 143M model can still mistranslate meaning, especially with incomplete ASR sentences;
precision settings do not remove that model-capacity limitation.
Remote prompts and conversation context are deliberately not applied to this model.

Sources and licenses:

- [Author's Q8 model](https://huggingface.co/umeiko/Haidass-Translate-143M-GGUF), Apache-2.0.
- [Original model](https://huggingface.co/DALabCommunity/Haidass-Translate-143M).
- [llama.cpp](https://github.com/ggml-org/llama.cpp), MIT; release pinned in the lock file.

Keep the `LLM` folder beside the executable when moving the portable app.

## Model folders

Models can live in `LLM/models/<package>/` at any depth. Known Haidass and HY-MT filenames are discovered automatically. A custom compatible package can include `model.json` or `*.model.json` with, for example:

```json
{"id":"my-hymt","name":"My HY-MT","file":"weights.gguf","runtime":"llama.cpp","profile":"hymt15-q4km"}
```

`file` is relative to the manifest. The profile must match a supported prompt family (`hymt15-q4km`, `haidass-q8`, or `hymt15-seq2`); arbitrary GGUF architectures are not interchangeable. SEQ manifests must declare `"runtime":"llama.cpp-seq"`. Keep a unique stable ID for each custom package. Moving or renaming a package updates the resolved model path on the next scan. Removing it removes the catalog entry while retaining the saved selection. Settings rescans every two seconds while open; `Refresh models` also rescans immediately. Shared `LLM/runtime` files stay outside model packages.

## HY-MT1.5 SEQ 2-bit

`Setup.ps1 -ModelId hymt15-seq2` installs the pinned Tencent model through
`hf-mirror.com` and builds its dedicated Windows x64 CPU runtime. The model is
600,534,880 bytes; its SHA256 and revision are recorded in `model-lock.json`.
The build requires Visual C++ Build Tools 2019 with CMake. Existing Haidass and
Q4_K_M runtimes and the saved model selection are preserved.

This is Tencent SEQ, not STQ1_0, Q2_K or mainline Q1_0. Tencent points to
[llama.cpp PR 19357](https://github.com/ggml-org/llama.cpp/pull/19357).
`Build-SeqRuntime.ps1` pins that fork's source commit and applies
`patches/seq-legacy-type41.patch`: the published model uses tensor type 41 with
512-weight, 130-byte SEQ blocks, whereas the pinned branch assigns Q2_0C type 40.
The compatibility patch keeps the original model bytes intact. This dedicated
build must not replace the ordinary llama.cpp runtime.

The server lives at `LLM/runtime/seq/cpu/llama-server.exe`; `runtime.json` records
its source commit, compatibility-patch hash and executable hash. Settings lists
**HY-MT1.5 1.8B SEQ 2-bit (CPU)** only when both model and dedicated server exist.
Select CPU or Auto. This build does not provide a SEQ Vulkan backend. HY-MT uses
FP16 KV; Haidass continues to use FP32 KV. A switch waits for the old server to
exit before starting the selected model's runtime.

Local validation on 2026-12-06 passed English-to-Chinese and Chinese-to-English
translation, then confirmed the old SEQ process exited before Haidass loaded with
FP32 KV. With 6 CPU threads and a 2,048-token context, SEQ's measured process
working set after the two samples was about 761 MiB (Q4_K_M previously measured
about 1,993 MiB with the same harness). These are short integration checks, not
a translation-quality benchmark or a guarantee of peak/total application memory.
