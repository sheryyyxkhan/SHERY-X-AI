# Custom model compatibility

## Requested model

- Model page: <https://huggingface.co/UnfilteredAI/DAN-L3-R1-8B>
- Model repository license shown on the page: Apache-2.0.
- The repository is tagged for GGUF and Transformers use.
- Its GGUF file is `DAN-L3-R1-8B.f16.gguf`, listed at 16,068,892,480 bytes (about 16.1 GB decimal).
- The repository also contains sharded Safetensors files.

The model page documents `llama.cpp` use. The F16 GGUF file is large for an Android phone; the required memory is higher than the file size because inference also needs runtime memory and a context/KV cache. Device support depends on the phone's available RAM, runtime build, and thermal limits.

## Current app status

The current SHERY X AI APK does not have a user-facing custom-model picker or a Hugging Face downloader. A model-card URL alone is not enough to load every model. The app needs a compatible weight format, tokenizer and chat template, model metadata, download/resume logic, storage checks, and a runtime that supports the model architecture.

The original Android source project was not supplied, so the custom-model UI and download logic have not been added to this binary-only release. Add that feature after the source and its model-runtime integration are available, then test it on representative Android devices.

## Future acceptance checks

- Accept a Hugging Face model ID or a direct supported model-file URL.
- Show file format, approximate size, license/source link, and device requirements before download.
- Resume or cancel large downloads and verify files before loading.
- Reject unsupported formats or architectures with a clear error.
- Let users select and remove downloaded models without deleting chats.
- Test load time, memory use, generation speed, heat, and battery on supported devices.
