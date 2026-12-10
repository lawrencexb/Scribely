# Model redistribution review

Reviewed on 2026-12-09 for this Windows x64 distribution. This inventory covers
exactly the three bundled model files; the application's Apache-2.0 license does
not replace the model or runtime licenses.

| Model | Upstream license | Included terms | Redistribution obligations |
| --- | --- | --- | --- |
| Cohere Transcribe 2 Nano, GGUF Q8_0 | Apache-2.0 | `Transcribe-Apache-2.0.txt`; beside the ASR model as `LICENSE.txt` and `Transcribe-NOTICE.md` | Retain license and Cohere/Cohere Labs/handy-computer attribution. |
| Haidass Translate 143M, GGUF Q8_0 | Apache-2.0 | `Haidass-Apache-2.0.txt`; `LLM/LICENSE-model.txt` | Supply Apache-2.0, retain applicable notices and attribution, mark modifications when made. |
| Tencent Hy-MT3 1.8B, GGUF Q4_K_M | Apache-2.0 | `Hy-MT3-Apache-2.0.txt`; `LLM/LICENSE-hymt3.txt` | Same Apache-2.0 requirements; retain Tencent's copyright and license preamble. Tencent states there are no additional restrictions beyond Apache-2.0. |

## Provenance and evidence

- Transcribe 2 Nano: <https://huggingface.co/handy-computer/cohere-transcribe-2.0-nano-gguf>,
  revision `e964315c3683c5c767418452ccce0819f455ac11`. Original: CohereLabs/cohere-transcribe-2.0-nano.
  See `ASR/Transcribe-NOTICE.md` and `ASR/model-lock-transcribe.json`.
- Haidass quantization publisher: <https://huggingface.co/umeiko/Haidass-Translate-143M-GGUF>,
  revision `0763c602a8099460a5fc767ee095abbe13f87332`.
  The upstream model is <https://huggingface.co/DALabCommunity/Haidass-Translate-143M>.
  Both upstream model pages identify Apache-2.0; the quantization card identifies
  the DALabCommunity original. This distribution preserves those attributions.
- Hy-MT3: <https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF>,
  revision `02969629feae5b30a9c084179517a5de188f8862`.
  Official terms: <https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF/blob/main/LICENSE.txt>.
  Copyright (C) 2026 Tencent. All rights reserved. Do not apply the older HY-MT1.5
  community-license text to Hy-MT3; HY-MT1.5 weights are not included here.

The three model weights are copied unchanged. Their SHA256 values, sizes, source
revisions and license identifiers are recorded in `models.json` and checked by the
distribution verifier. The project is an independent integration; names identify
upstream components and do not imply endorsement.

## Other bundled components

- transcribe.cpp 0.6.0 CPU/Vulkan runtime: retain all of `ASR/native/transcribe/licenses`
  and Python wheel license metadata under `ASR/native/transcribe/python`.
  No Nemotron weights, NeMo runtime, CUDA or PyTorch are bundled in this release.
- llama.cpp b12977: MIT, included in `llama.cpp-MIT.txt` and `LLM/LICENSE-llama.cpp.txt`.
  Preserve the Vulkan bundle's `LICENSE-LLVM-OpenMP` as well.
- CPython: preserve `ASR/runtime/LICENSE.txt`; .NET and application dependencies
  retain their own licensing obligations. Existing NAudio notice is included.
- The root LICENSE applies to Scribely's application source, not all aggregated
  dependencies. The root NOTICE retains attribution to SakiRinn's original project.

This is a distribution-license inventory and concrete remediation, not a blanket
legal certification across jurisdictions. Model licensors' disclaimers, third-party
rights, privacy, export and use-specific laws still apply. Voluntary donations do
not waive or add restrictions to any upstream license.
