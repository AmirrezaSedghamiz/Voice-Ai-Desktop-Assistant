# Voice AI Desktop Assistant ("David")

An offline Windows voice assistant built to run on 4 GB VRAM GPUs. It pairs local speech-to-text, quantized LLM inference, and neural TTS with bilingual (EN/FA) SQLite memory and strict allowlist-based tool execution.

## Problem & Motivation

Cloud assistants send your audio and desktop context off-device, while typical local agents either OOM on 4 GB GPUs or give an LLM unrestricted shell access. David keeps everything local, caps its own CPU/VRAM footprint, and restricts tool calls to an explicit allowlist.

## Architecture

```text
Mic (PTT / VAD / Wake Word)
  └─▶ faster-whisper (CPU INT8 STT)
        └─▶ SafeAgentOrchestrator
              ├─▶ LocalLlmClient ──▶ llama.cpp CUDA server (127.0.0.1:8080, Qwen3-1.7B-Q4_K_M)
              ├─▶ PolicyEngine (allowlisted actions, path & metacharacter checks)
              ├─▶ MemoryStore (SQLite + FTS5 EN/FA lexical search, secret & injection guards)
              └─▶ AuditLogger (token/secret redaction)
        └─▶ piper-tts (CPU ONNX neural TTS) ──▶ Audio Playback
```

## Key Engineering Decisions

* **OS-Level Resource Governance (`src/core/governor.py`):** Sets Windows `BELOW_NORMAL` process priority via `psutil`, monitors CPU/RAM/VRAM telemetry, caps GPU layers, and enforces an idle watchdog timeout.
* **Allowlist-First Tool Execution (`src/agent/policy_engine.py`):** Treats all LLM outputs as untrusted, restricting execution to `PERMITTED_ACTIONS` and blocking shell metacharacters and sensitive paths (`c:\windows`, `.git`, `.venv`).
* **Zero-VRAM Bilingual Memory (`src/memory/store.py`):** Schema-versioned SQLite + FTS5 store supporting English and Persian search without consuming GPU VRAM, with guards against persisting secrets or spoofed prompt delimiters.
* **Automated Evaluation (`quality_lab/` + `tests/`):** Includes `pytest` coverage for policy, memory, audit logging, governor, STT/TTS, UI, and packaging, plus a `quality_lab` evaluation runner with HTML/JSON/JUnit reporting.

## Tech Stack

* **Language & UI:** Python 3.12, PySide6, PyInstaller (`david_assistant.spec`)
* **AI / Speech:** `llama.cpp`, `faster-whisper`, `piper-tts`, `sounddevice`, `numpy`, `soundfile`
* **Data & Validation:** SQLite FTS5, `pydantic`, `httpx`, `psutil`, `pytest`

## Setup & Testing

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
# Note: install PySide6 if running the desktop GUI
pip install PySide6
pytest
```

## Known Limitations

* `PySide6` is imported in `src/ui/` but not currently pinned in `requirements.txt`.
* Local GGUF/Whisper/Piper model weights must be placed in `models/` (not tracked in git).
