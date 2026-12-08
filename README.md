# stt-models

Speech models used by the STT app (offline speech-to-text, speaker diarization), repacked as one
`archives/<model id>-<first 12 hex of sha256>.tar.zst` per model and stored with
[Git LFS](https://git-lfs.com). Files are never replaced: the app manifest of each build names
the exact file and sha256 it uses.

These are **third-party models**, redistributed under their own licenses; only the files the app
needs are kept. Each archive holds `MODEL-LICENSE.txt` (source URL, attribution, full license
text) plus the LICENSE/NOTICE/README files of the upstream release when it has them. License
texts: [`MIT`](licenses/MIT.txt), [`Apache-2.0`](licenses/Apache-2.0.txt), [`CC-BY-4.0`](licenses/CC-BY-4.0.txt).

| Model id | File | Size | sha256 | Source | License | Attribution |
|---|---|---|---|---|---|---|
| silero-vad | [`archives/silero-vad-9feb4fe2c50e.tar.zst`](archives/silero-vad-9feb4fe2c50e.tar.zst) | 0.4 MB | `9feb4fe2c50e1509488cc8e84fd830c5d307cfcbb9f1b1c9f10965158dd15008` | https://github.com/snakers4/silero-vad (LICENSE: MIT) | MIT | Copyright (c) 2020-present Silero Team |
| zipformer-vi | [`archives/zipformer-vi-aed53f33c0e8.tar.zst`](archives/zipformer-vi-aed53f33c0e8.tar.zst) | 55.6 MB | `aed53f33c0e8ecddd715289e70c4f986e83b1f48b3ac8cd02053329b9d81d59f` | https://huggingface.co/zzasdf/viet_iter3_pseudo_label (license: apache-2.0) | Apache-2.0 | Model by zzasdf (Hugging Face zzasdf/viet_iter3_pseudo_label); ONNX export and int8 quantization by the k2-fsa/sherpa-onnx project |
| zipformer-en | [`archives/zipformer-en-e40ef81d17d9.tar.zst`](archives/zipformer-en-e40ef81d17d9.tar.zst) | 56.5 MB | `e40ef81d17d96a7d0d5af7ea321cd543fdf72aa8a588aca48f5df82a94bd6a39` | https://huggingface.co/csukuangfj/sherpa-onnx-streaming-zipformer-en-2023-06-26 (license: apache-2.0) | Apache-2.0 | The k2-fsa/icefall authors (model trained with icefall and exported by k2-fsa/sherpa-onnx) |
| pyannote-seg-3 | [`archives/pyannote-seg-3-16f04bb82ff6.tar.zst`](archives/pyannote-seg-3-16f04bb82ff6.tar.zst) | 6.7 MB | `16f04bb82ff6e7868a239e684cede41b34c996b995bd19c209459aa9741a54a5` | https://huggingface.co/pyannote/segmentation-3.0 (license: mit; downloading it from Hugging Face asks for contact details, the license itself has no such condition) | MIT | Copyright (c) 2022 CNRS |
| campp | [`archives/campp-d749e06a828d.tar.zst`](archives/campp-d749e06a828d.tar.zst) | 25.6 MB | `d749e06a828d4dcffe9b95be932ea2fc3389fd787f311b8b438e7ecb8fd8c3a8` | https://www.modelscope.cn/models/iic/speech_campplus_sv_zh_en_16k-common_advanced (License: Apache License 2.0); https://github.com/modelscope/3D-Speaker | Apache-2.0 | The 3D-Speaker authors (Alibaba, ModelScope iic) |
| qwen3-asr | [`archives/qwen3-asr-da1493ede13a.tar.zst`](archives/qwen3-asr-da1493ede13a.tar.zst) | 839.3 MB | `da1493ede13a5bcc4ee20db80de083f0235fbc899442c6a421c59e02bba687b8` | https://huggingface.co/Qwen/Qwen3-ASR-0.6B (license: apache-2.0) | Apache-2.0 | The Qwen team, Alibaba Cloud |
| whisper-turbo | [`archives/whisper-turbo-2c6111fe4a5d.tar.zst`](archives/whisper-turbo-2c6111fe4a5d.tar.zst) | 553.8 MB | `2c6111fe4a5dcb92a81f6b68dae599fd7ed7e158c3d9e48d1dca08a8a73d7518` | https://huggingface.co/openai/whisper-large-v3-turbo (license: mit); https://github.com/openai/whisper | MIT | Copyright (c) 2022 OpenAI |
| parakeet-110m | [`archives/parakeet-110m-0a747ba245f9.tar.zst`](archives/parakeet-110m-0a747ba245f9.tar.zst) | 98.7 MB | `0a747ba245f9868734d05c782f62dda621b45a516e789c9421f2f3e5b747150f` | https://huggingface.co/nvidia/parakeet-tdt_ctc-110m (license: cc-by-4.0, checked 2026-12-08) | CC-BY-4.0 | NVIDIA Corporation (model parakeet-tdt_ctc-110m, trained and released by NVIDIA NeMo) |
| parakeet-tdt-v2 | [`archives/parakeet-tdt-v2-04c9a34d8ca1.tar.zst`](archives/parakeet-tdt-v2-04c9a34d8ca1.tar.zst) | 455.6 MB | `04c9a34d8ca16d9c02a1d2b24706323390feea929cdb76b4f9f94aa27b6a838b` | https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2 (license: cc-by-4.0, checked 2026-12-08) | CC-BY-4.0 | NVIDIA Corporation (model parakeet-tdt-0.6b-v2, trained and released by NVIDIA NeMo) |

Download without Git: `https://media.githubusercontent.com/media/hungcaovu/stt-models/main/archives/<file>`
(or clone with `git lfs`). Unpack with `zstd -dc <file>.tar.zst | tar -xf -`.
