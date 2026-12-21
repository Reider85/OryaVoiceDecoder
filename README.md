# OryaVoiceDecoder

**One Rust service that turns any Windows meeting into a live, timestamped Markdown transcript — WASAPI loopback capture, ru/en/zh ASR on CPU, zero Python, zero GPU, zero cloud.**

[![Rust](https://img.shields.io/badge/rust-workspace%20%7C%20CPU--only-dea584)](analytics/ARCHITECT.md)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-architecture%20%26%20roadmap%20%7C%20pre--implementation-FFB347)](analytics/ROADMAP.md)
[![Languages](https://img.shields.io/badge/languages-ru%20%7C%20en%20%7C%20zh-brightgreen)](analytics/ARCHITECT.md)
[![Privacy](https://img.shields.io/badge/privacy-audio%20in%20RAM%20%7C%20no%20cloud-blueviolet)](analytics/ARCHITECT.md)
[![Docs](https://img.shields.io/badge/docs-ARCHITECT%20%7C%20ROADMAP%20%7C%20BACKLOG%20%7C%204%20ADRs-success)](analytics/)
[![GitHub stars](https://img.shields.io/github/stars/Reider85/OryaVoiceDecoder?style=social)](https://github.com/Reider85/OryaVoiceDecoder/stargazers)

---

## Why you should care

- **No per-app integrations** — WASAPI loopback grabs everything Windows plays: Zoom, Teams, Telegram, browser messengers, anything. The service never needs to know where the sound comes from
- **Fully local by design** — audio stays in RAM, zero network calls during capture (invariant I4); open-source models, no cloud, no telemetry, no transcript or PCM in logs
- **ru / en / zh** — language-routed ASR: `whisper.cpp` fallback plus specialized models (GigaAM / Paraformer / distil-whisper), Silero VAD, speaker diarization
- **Live Markdown, append-only** — full stenography with timecodes, language tags and speaker labels, written line by line while the meeting is still running
- **Hard SLOs, enforced by tests** — no lost speech intervals, p95 lag ≤ 5 s (10 s gate during MVP), peak RAM ≤ 2 GiB on a plain CPU laptop
- **Crash-proof by design** — native ASR engines isolated in worker processes, WAL recovery after kill, and a builtin renderer that always remains the fallback path

## How it works

```text
Windows audio -> WASAPI loopback -> Silero VAD -> language router -> ASR workers -> WAL -> Markdown
```

Everything runs on CPU as a single background service; audio never leaves the machine. The final note is plain Markdown with YAML front-matter, ready for Obsidian or VS Code.

## Target usage (planned)

> **Design stage.** The architecture spec, roadmap, backlog and ADRs are ready; implementation starts at the MVP milestone — see [ROADMAP](analytics/ROADMAP.md). No binary is shipped yet.

```bash
orya-voice start     # capture system audio -> live notes/<meeting>.md
orya-voice status    # lag, queues, RAM, active note
orya-voice stop      # drain <= 5 s -> final Markdown
```

Windows 10/11 x64, CPU with AVX2 recommended. Models are downloaded and checksummed before the meeting starts; once capture is running, the service makes zero network calls.

## Status & roadmap

| Phase | What it adds |
|---|---|
| **MVP** | Loopback capture, Silero VAD, fallback Whisper in a worker process, builtin append-only Markdown renderer, CLI |
| **ALPHA** | WAL recovery, tray UI, microphone source, full config, device reconnect |
| **BETA** | Specialized ru/en/zh models, language routing, speaker diarization, egui status window |
| **PROD** | Optional OryaMD final renderer, WiX installer, signed 1.0 release |

## Learn more

**The full specification — pipeline, invariants I1–I8, model registry, degradation cascade, UI — lives in [`analytics/ARCHITECT.md`](analytics/ARCHITECT.md).**

[Architecture](analytics/ARCHITECT.md) · [UI Architecture](analytics/UI-ARCHITECT.md) · [Roadmap](analytics/ROADMAP.md) · [Backlog](analytics/BACKLOG.md) · [ADRs](analytics/adr) · [License](LICENSE)

**Star it · Watch it · Read the spec · Transcribe your meetings locally.**
