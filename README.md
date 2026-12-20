# OryaVoiceDecoder

**Local, cloud-free meeting transcription to Markdown — WASAPI loopback capture, ru/en/zh ASR on CPU, zero Python, zero GPU. A background Rust service for Windows laptops that turns any meeting into a live, timestamped transcript.**

[![Rust](https://img.shields.io/badge/rust-2021%20edition-dea584)](Cargo.toml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-design%20spec%20%7C%20MVP%20in%20progress-FFB347)](analytics/ARCHITECT.md)
[![Privacy](https://img.shields.io/badge/privacy-100%25%20local%20%7C%20zero%20network-blueviolet)](analytics/ARCHITECT.md)
[![GitHub stars](https://img.shields.io/github/stars/Reider85/OryaVoiceDecoder?style=social)](https://github.com/Reider85/OryaVoiceDecoder/stargazers)

---

## Why you should care

- **No per-app integrations** — WASAPI loopback grabs everything Windows plays: Zoom, Teams, Telegram, browser messengers, anything. The service never needs to know where the sound comes from
- **Fully local** — audio stays in RAM, zero network calls during capture (invariant I4); open-source models, no cloud, no telemetry
- **ru / en / zh** — language-routed ASR: `whisper.cpp` fallback + specialized models (GigaAM / Paraformer / distil-whisper), Silero VAD, speaker diarization
- **Live Markdown, append-only** — full stenography with timecodes, language tags and speaker labels, written line by line while the meeting is still running
- **Hard SLOs, enforced by tests** — no lost speech intervals, p95 lag ≤ 5 s, peak RAM ≤ 2 GiB on a plain CPU laptop
- **Crash-proof by design** — native ASR engines isolated in worker processes, WAL recovery after kill, builtin renderer that can never fail

## Quick start

```bash
git clone https://github.com/Reider85/OryaVoiceDecoder.git
cd OryaVoiceDecoder
cargo build --release          # single binary: orya-voice.exe, no Python runtime
./target/release/orya-voice start   # capture loopback -> live notes/*.md
```

Windows 10/11 x64. CPU with AVX2 recommended; models are downloaded and checksummed before the meeting starts.

## Learn more

**The full specification — pipeline, invariants I1–I8, model registry, degradation cascade, UI — lives in [`analytics/ARCHITECT.md`](analytics/ARCHITECT.md).**

[Architecture](analytics/ARCHITECT.md) · [UI Architecture](analytics/UI-ARCHITECT.md) · [Roadmap](analytics/ROADMAP.md) · [Backlog](analytics/BACKLOG.md) · [ADRs](analytics/adr) · [License](LICENSE)

> **Early stage.** Spec first, MVP in progress; the config/API surface is not stable yet.

**Star it · Watch it · Read the spec · Transcribe your meetings locally.**
