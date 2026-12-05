# Transcription backend notes

Moved unchanged from CLAUDE.md (2026-12-05).

- **Local (GPU) backend requirement:** only the `local` backend needs the CUDA DLLs
  from the `nvidia-*-cu12` pip packages **including `nvidia-cuda-runtime-cu12`** (the
  `cudart64_12.dll` package — easy to miss). `transcribe-hebrew.py`'s
  `add_nvidia_dll_dirs()` now both adds the dirs *and* **preloads** the DLLs by full
  path — ctranslate2 loads cuBLAS lazily at encode time and ignores
  `add_dll_directory`, so preloading is required or the GPU dies mid-transcribe with
  `Library cublas64_12.dll ... cannot be loaded` *after* the 3 GB model loaded. The
  default `vps` backend needs none of this (VPS does the work). Long footage is slow
  on either (GPU minutes / VPS queue+credits).
- **VPS backend & long files:** OpenAI's Whisper API caps a request at 25 MB, but
  the whisper-agent handles this itself — `transcriber/whisper_client.py` auto-splits
  audio >24 MB into 10-min chunks and stitches the result. So even multi-hour Osmo
  recordings transcribe fine via `vps` (verified: the 2h46m file's full transcript
  came back). No local size handling needed.
- **Local backend teardown crash (handled since 2026-09-29):** on long footage
  `transcribe-hebrew.py` finishes and writes its outputs correctly, then the process
  can crash on CUDA/interpreter teardown with exit `0xC0000409` — a *false negative*.
  `transcribe_auto.py` keeps a complete, non-empty SRT whatever the exit code, so
  through it such a run counts as success.
