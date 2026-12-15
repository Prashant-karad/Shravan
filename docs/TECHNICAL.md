# Shravan — Technical design

This document describes how Shravan is designed to work on an Android phone. It is the planned design for the prototype (see the [build plan](../README.md#build-plan)); numbers are design targets and budgets, not yet measurements.

- [1. Goals and constraints](#1-goals-and-constraints)
- [2. System overview](#2-system-overview)
- [3. Fast path: real-time hearing](#3-fast-path-real-time-hearing)
- [4. Voice focus](#4-voice-focus)
- [5. Smart path: understanding](#5-smart-path-understanding)
- [6. How each mode uses the pipeline](#6-how-each-mode-uses-the-pipeline)
- [7. App architecture](#7-app-architecture)
- [8. Models and runtimes](#8-models-and-runtimes)
- [9. Performance budgets](#9-performance-budgets)
- [10. Privacy and safety by design](#10-privacy-and-safety-by-design)
- [11. Risks and fallbacks](#11-risks-and-fallbacks)
- [12. Testing and evaluation](#12-testing-and-evaluation)

---

## 1. Goals and constraints

| Goal | Constraint that follows |
|---|---|
| Voice must stay in sync with the speaker's lips | Mic-to-ear latency target **< 60 ms** (budget ≈ 41 ms on wired earphones) |
| Works for anyone, anywhere | **Fully offline**; runs on mid-range Android phones |
| No new hardware | Phone mic + any wired / USB-C earphones; Bluetooth for non-live features |
| Private | **No audio leaves the phone**; no audio is stored |
| Safe | Alarms and horns are never suppressed; output volume is capped |
| Built for India | Captions and notes in English and Indian languages (Hindi, Marathi, more) |

## 2. System overview

Shravan splits work into two paths with different deadlines, connected by a lock-free ring buffer so AI work can never delay what the user hears.

```mermaid
flowchart TB
    subgraph NATIVE["Native audio engine · C++ · Oboe/AAudio · real-time thread"]
        IN["Mic input<br/>48 kHz, low-latency mode"] --> RS["Resample → 16 kHz"]
        RS --> DN["Denoise · GTCRN"]
        DN --> VF["Voice focus · voiceprint-guided"]
        VF --> MIX["Safety mixer<br/>alarm bypass · EQ · limiter"]
        MIX --> OUT["Earphones"]
        RS --> RB[("Lock-free ring buffer")]
        VF --> RB
    end
    subgraph APP["App layer · Kotlin · worker threads"]
        RB --> SED["Sound events · YAMNet"]
        RB --> STT["Speech to text · sherpa-onnx"]
        RB --> SID["Speaker ID · voiceprint match"]
        STT --> LLM["Key points · Gemma on LiteRT-LM"]
        SED --> ALR["Alert manager"]
        STT --> UI["Captions UI"]
        LLM --> NOTES["Notes + reminders<br/>(local, encrypted)"]
        ALR --> HAP["Vibration · full-screen card · watch"]
        SED -. "alarm detected" .-> MIX
    end
```

| Path | Language | Deadline | Runs |
|---|---|---|---|
| **Fast path** | C++ (NDK), Oboe | < 60 ms end-to-end | Continuously, on a real-time audio thread |
| **Smart path** | Kotlin + native runtimes | < 1 s captions, < 2 s alerts | On worker threads, only when a mode needs it |

## 3. Fast path: real-time hearing

1. **Capture** – Oboe opens the mic in `PerformanceMode::LowLatency` at 48 kHz, mono.
2. **Resample** – 48 → 16 kHz for the models (3 ms).
3. **Denoise** – GTCRN (≈48K parameters), a streaming speech-enhancement network that processes one 16 ms frame at a time. DeepFilterNet3 (≈2.1M parameters) is the higher-quality fallback on stronger phones.
4. **Voice focus** – keeps only the chosen speaker (section 4).
5. **Safety mixer** – if the smart path flags an alarm, horn or siren, it is mixed back in regardless of mode; then a speech EQ and a hard limiter cap the output level.
6. **Playback** – Oboe output stream to wired / USB-C earphones, then upsampled back to 48 kHz.

The audio callback never allocates memory, takes locks or calls into Kotlin. It only writes frames into the ring buffer for the smart path to read.

## 4. Voice focus

**Enrolment (once per person):** 10 seconds of the person speaking → ECAPA-style speaker encoder → a fixed-size voiceprint embedding. The embedding is stored; the recording is deleted immediately. Focus Mode does a quick 5-second enrolment for a new speaker such as a doctor.

**Live (every frame):** the noisy 16 kHz frames and the target voiceprint go into a small VoiceFilter-style extraction network (~2 MB class; Google's VoiceFilter-Lite ran on-device at 2.2 MB), which outputs only the target voice.

**Fallback (ships first):** every 250 ms, compute the speaker embedding of the denoised audio and compare it with enrolled voiceprints (cosine similarity). Boost the gain only when it matches. This handles turn-taking conversations well; full extraction improves the overlapping-voices case.

## 5. Smart path: understanding

| Component | Model / library | Notes |
|---|---|---|
| Speech to text | sherpa-onnx (streaming Zipformer); AI4Bharat IndicConformer | Offline, streaming captions; 22 Indian languages. sherpa-onnx can use the Qualcomm NPU (QNN). |
| Sound detection | YAMNet via MediaPipe Audio Classifier | 521 AudioSet classes (alarm, siren, doorbell, baby cry, …); 4.1 MB. Pressure-cooker whistles are counted with a whistle detector on top. |
| Speaker ID | Voiceprint match | Labels captions by speaker; reuses the enrolment embeddings. |
| Key points | Gemma 4 E2B via LiteRT-LM (NPU or GPU); Gemma 3 1B fallback | Extracts medicines, doses, amounts, dates and to-dos from the transcript; outputs structured notes and reminders in the user's language. |

Key points use a constrained prompt that asks for a fixed JSON shape (`items[]: {type, text, date?, time?}`), which the app turns into note cards and Android reminders.

## 6. How each mode uses the pipeline

| Mode | Fast path | Smart path | Output |
|---|---|---|---|
| **Family** | Denoise + voice focus on enrolled family voiceprints | Speaker ID (optional captions) | Clear chosen voices in the earphones |
| **Focus** | Denoise + voice focus on the locked speaker | STT → Gemma key points → reminders | Live captions, key-point card, reminders, read-aloud |
| **Home Alerts** | Optional (earphones not required) | YAMNet sound events, whistle counter, name detection | Full-screen alert, vibration pattern, watch notification |
| **Travel** | Denoise | Hindi / regional STT on announcements, match against the saved train number and platform | Captioned announcement, "your train" alert |

In every mode the safety mixer lets alarms and horns through.

## 7. App architecture

```
app/
├── ui/            Jetpack Compose screens: Home, Family, Focus, Home Alerts, Travel
├── modes/         Mode controllers that configure the engine and smart path
├── engine/        Kotlin wrapper around the native audio engine (JNI)
├── ml/            STT, YAMNet, speaker ID, Gemma runners
├── alerts/        Alert manager, vibration patterns, Wear OS notifications
├── notes/         Encrypted local store for notes, voiceprints and reminders
└── cpp/           Oboe audio engine, GTCRN / voice-focus inference, ring buffer
```

- **Foreground service** keeps listening while the screen is off, with a persistent notification (Android requires this for mic use).
- **Wear OS** alerts are sent as standard notifications; no custom watch app is required.
- **Family dashboard (optional):** shares text summaries and alerts – never audio – with family members who opt in.

## 8. Models and runtimes

| Task | Model | Size | Runtime |
|---|---|---|---|
| Noise removal | GTCRN · DeepFilterNet3 fallback | 48K / 2.1M params | ONNX Runtime (C++) |
| Voice focus | ECAPA-style encoder + VoiceFilter-style extractor | ~2 MB class | ONNX Runtime (C++) |
| Speech to text | Zipformer · IndicConformer | ~120M params | sherpa-onnx (CPU / QNN) |
| Sound events | YAMNet | 4.1 MB | MediaPipe Audio Classifier |
| Key points | Gemma 4 E2B · Gemma 3 1B fallback | 2.58 GB / smaller | LiteRT-LM (NPU / GPU) |

Large models (STT, Gemma) are downloaded once on Wi-Fi after install, so the base APK stays small. Everything after that runs offline.

## 9. Performance budgets

**Latency (fast path, wired earphones)**

| Step | Budget |
|---|---|
| Mic input buffer | 8 ms |
| Resample 48 → 16 kHz | 3 ms |
| AI noise removal frame | 16 ms |
| Voice focus | 5 ms |
| Safety mix, EQ, limiter | 1 ms |
| Earphone output buffer | 8 ms |
| **Total** | **≈ 41 ms** (target < 60 ms) |

Bluetooth adds about 150–200 ms, so live hearing uses wired / USB-C earphones. Bluetooth earphones still get captions and alerts.

**Other targets:** captions < 1 s · alerts < 2 s · fully offline.

**Battery:** the fast path uses very small models; the heavier smart path (STT, Gemma) runs only in Focus and Travel, and Gemma runs once per conversation rather than continuously.

## 10. Privacy and safety by design

| Principle | Implementation |
|---|---|
| No audio leaves the phone | No network calls in any audio or ML path; models run locally |
| No audio is stored | Enrolment recordings are deleted after the voiceprint is made; only text notes are saved |
| Encrypted at rest | Notes and voiceprints in an encrypted local store |
| Consent | Focus Mode shows a visible "captioning on" indicator to the other person |
| Safety | Alarm/horn bypass in every mode; output limiter caps volume |
| Honest scope | A hearing assistant, **not a medical device**; not a replacement for fitted hearing aids for severe loss |

## 11. Risks and fallbacks

| Risk | Fallback |
|---|---|
| Overlapping voices (hardest problem) | Voiceprint-gated boost ships first; captions labelled by speaker |
| Low-end phones can't keep up | Smaller frames, CPU-only GTCRN, degrade gracefully to denoise-only |
| Bluetooth latency | Wired / USB-C for live audio; Bluetooth for captions and alerts |
| Gemma too heavy on a device | Gemma 3 1B, or rule-based extraction of numbers, dates and medicine names |
| Battery drain | Smart path on demand; fast path only while a hearing mode is active |

## 12. Testing and evaluation

| What | How |
|---|---|
| Latency | Loopback test: click at the mic → measure arrival at the output |
| Speech clarity | Word accuracy of listeners in recorded noisy scenes, with vs without Shravan |
| Caption quality | Word error rate on Hindi, Marathi and English clinic-style recordings |
| Alert reliability | Hit rate and false alarms on recorded cookers, doorbells and alarms |
| Real-world value | Fewer "please repeat" requests; recall of medicine instructions after a visit, reported by users and families |
