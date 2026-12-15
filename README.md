<div align="center">

# Shravan — Hear what matters

**An on-device AI hearing companion. Any Android phone and ordinary earphones become clear, focused hearing.**

Offline · Private · Built for India's elderly

[▶ Demo video (3 min)](https://youtu.be/fHAMmZ4EDSE) · [📄 Pitch deck (PDF)](docs/Shravan_pitch_deck.pdf) · [⚙️ Technical design](docs/TECHNICAL.md)

*iQOO Builders Cup 2026 · HealthTech track · Team Eklavya*

</div>

---

## Contents

- [The problem](#the-problem)
- [Who has it](#who-has-it)
- [The solution](#the-solution)
- [Four modes](#four-modes)
- [How it works](#how-it-works)
- [Why it has to be mobile](#why-it-has-to-be-mobile)
- [Models and feasibility](#models-and-feasibility)
- [What makes it new](#what-makes-it-new)
- [Impact](#impact)
- [Privacy, safety and limits](#privacy-safety-and-limits)
- [Build plan](#build-plan)
- [Business model](#business-model)
- [How Shravan meets the judging criteria](#how-shravan-meets-the-judging-criteria)
- [Repository layout](#repository-layout)
- [Team](#team)

---

## The problem

**Over 63 million Indians live with hearing loss, and most never get help.**

- Hearing aids are **costly and visible**, and stigma keeps many elderly people from using them.
- Hearing aids and amplifier apps **make everything louder, including the noise**. In a noisy room, speech gets louder but not clearer.
- Premium earbuds with hearing features are **expensive and locked to one brand**.

So people with hearing loss can *hear* voices but can't *understand* them, and they quietly drop out of the conversation.

> **The insight:** the problem isn't volume. It's clarity.

## Who has it

Our primary user is an **older adult with age-related hearing loss**, and the family who cares for them.

Meet **Ramesh ji, 68**, a retired teacher in Pune. Hearing loss quietly takes away four things:

| Moment | What goes wrong | Result |
|---|---|---|
| 👨‍👩‍👧 **Family dinner** | Hears the voices but can't follow them in the noise. Smiles, nods, stops joining in. | Isolation |
| 🩺 **Doctor or bank** | Mishears or forgets the medicine dose, amount or date. | Medication and money errors |
| 🏠 **At home** | Doesn't hear the pressure-cooker whistle, doorbell or smoke alarm. | Safety risk |
| 🚆 **Travel** | Can't make out the Hindi platform announcement. | Lost independence |

## The solution

**Shravan removes the noise and keeps the voices that matter.**

It turns any Android phone and ordinary earphones into an AI hearing companion. Instead of amplifying everything, it:

1. **Hears clearly** – removes background noise and boosts only the voices the user chooses.
2. **Remembers** – captions conversations and saves key points and reminders, in English and Indian languages.
3. **Keeps you safe** – detects important sounds and alerts on the phone, by vibration and on a watch.

Every model runs on the phone. No internet is needed, and no audio ever leaves the device.

## Four modes

| Mode | What it does | For |
|---|---|---|
| **1 · Family** | Each family member speaks for 10 seconds once. Shravan learns their voiceprint, removes the noise and boosts only their voices. | Family dinners, conversations at home |
| **2 · Focus** | Locks on to one speaker (learns the voice in ~5 seconds), shows live captions, then pulls out medicines, amounts and dates as key points, sets reminders and can read notes aloud – in English, Hindi, Marathi and more. | Doctor and bank visits |
| **3 · Home Alerts** | Detects the pressure cooker (and counts whistles), doorbell, smoke alarm, a baby crying or the user's name, and alerts with a full-screen card, a distinct vibration pattern and the smartwatch. | Safety at home |
| **4 · Travel** | Understands Hindi station announcements, captions them, and alerts when the user's train or platform is called. | Railway stations, bus stands |

**In every mode, horns and alarms always pass through.**

<details>
<summary>Example Focus Mode output (illustrative)</summary>

```
Doctor visit → key points (Hindi)
  • मेटफॉर्मिन, 1 गोली — नाश्ते और रात के खाने के बाद
  • शुगर टेस्ट — 20 दिसंबर को दोबारा आएँ
  • रिमाइंडर सेट — रोज़ सुबह 9 और रात 9 बजे

Bank visit → key points
  Loan ₹2,00,000 at 9.5% — bring Aadhaar, PAN, bank statement — submit by 20 Dec — reminder set ✓
```
</details>

## How it works

All the AI runs on the phone, in two paths that never block each other.

```mermaid
flowchart LR
    MIC["🎤 Phone mic<br/>Oboe · 48 kHz"] --> RS["Resample<br/>48 → 16 kHz"]
    subgraph FAST["FAST PATH · C++ / Oboe · target < 60 ms"]
        RS --> DN["Denoise<br/>GTCRN"]
        DN --> VF["Voice focus<br/>voiceprint-guided"]
        VF --> SAFE["Safety + EQ<br/>alarms pass · limiter"]
    end
    SAFE --> EAR["🎧 Wired earphones<br/>≈ 41 ms"]
    VF -. "lock-free ring buffer" .-> STT
    subgraph SMART["SMART PATH · Kotlin · target < 2 s"]
        STT["Speech to text<br/>sherpa-onnx · IndicConformer"]
        SED["Sound detection<br/>YAMNet · 521 classes"]
        SID["Speaker ID<br/>voiceprint match"]
        KP["Key points<br/>Gemma · LiteRT-LM"]
        STT --> KP
    end
    RS -.-> SED
    STT --> OUT["📱 Captions · notes · reminders"]
    KP --> OUT
    SED --> ALERT["📳 Alerts · vibration · ⌚ watch"]
```

- **Fast path (hearing):** a real-time C++ audio loop on Oboe/AAudio. It removes noise and keeps the chosen voice, then passes a safety mixer that always lets alarms through and caps the volume.
- **Smart path (understanding):** reads audio from a lock-free ring buffer, so AI work can never delay what the user hears. It produces captions, key points, reminders and alerts.
- **Output:** captions, reminders and local notes – **never audio** – plus an optional family dashboard and smartwatch alerts.

### Latency: fast enough to keep voice and lips in sync

| Step | Time |
|---|---|
| Mic input buffer | 8 ms |
| Resample 48 → 16 kHz | 3 ms |
| AI noise removal frame | 16 ms |
| Voice focus | 5 ms |
| Safety mix, EQ, limiter | 1 ms |
| Earphone output buffer | 8 ms |
| **Total, wired earphones** | **≈ 41 ms** |

Bluetooth adds about 150–200 ms, so live hearing uses wired / USB-C earphones. Bluetooth still works for captions and alerts.

### Voice focus: learn a voice once, follow it live

```mermaid
flowchart LR
    subgraph ENROL["Enrol once"]
        A["Family voice<br/>10-second recording"] --> B["Speaker encoder<br/>ECAPA-style"] --> C["Voiceprint<br/>stored · audio deleted"]
    end
    subgraph LIVE["Live, every frame"]
        D["Noisy mic audio<br/>16 kHz frames"] --> E["Extraction network<br/>guided by voiceprint"] --> F["Clean target voice<br/>to the earphones"]
    end
    C -.-> E
```

**Fallback:** compare the voiceprint every 250 ms and boost only when it matches. This ships first, so the demo works even before full target-speaker extraction is tuned.

More detail: [docs/TECHNICAL.md](docs/TECHNICAL.md).

## Why it has to be mobile

The phone is the whole system, not just a screen. This can't be a website: live hearing needs on-device AI with millisecond latency.

| Phone part | Role in Shravan |
|---|---|
| **Microphone** | Hears the room. Can be placed close to the speaker as a remote mic. |
| **NPU / AI chip** | Runs every model on the device. |
| **Low-latency audio (Oboe / AAudio)** | Clean voice reaches the ear in about 41 ms. |
| **Screen** | Live captions, key points and reminders. |
| **Vibration** | A distinct pattern for each alert. |
| **Smartwatch** | Optional alerts on the wrist. |
| **Offline** | No internet needed; works on trains and in low-network areas. No audio leaves the phone. |

## Models and feasibility

Every part uses a proven, open model sized to run on a phone.

| Task | Model or library | Size | Why it fits |
|---|---|---|---|
| Real-time audio | Android Oboe (AAudio), C++ | Library | ~20 ms round trip in low-latency mode |
| Noise removal | GTCRN; DeepFilterNet3 fallback | 48K / 2.1M params | Streaming, real time |
| Voice focus | Speaker encoder + extraction network | ~2 MB class | VoiceFilter-Lite ran on-device at 2.2 MB |
| Speech to text | sherpa-onnx Zipformer; AI4Bharat IndicConformer | ~120M params | Offline; 22 Indian languages |
| Sound detection | YAMNet (MediaPipe) | 4.1 MB | 521 sound classes |
| Key points | Gemma 4 E2B via LiteRT-LM | 2.58 GB | NPU or GPU backend; Gemma 3 1B fallback |

*Sources: Android Developers; Google Research (VoiceFilter-Lite); Hugging Face model cards; Google AI Edge (LiteRT-LM); AI4Bharat. sherpa-onnx also supports the Qualcomm NPU (QNN).*

**Targets:** audio < 60 ms · captions < 1 s · alerts < 2 s · fully offline.

## What makes it new

| | Hearing aid | Shravan |
|---|---|---|
| Cost | Device + clinic visits | Uses the phone you own |
| How it looks | Visible medical device | Normal earphones |
| In noisy places | Amplifies noise too | Removes noise first |
| Choose who to hear | No | **Yes** |
| Remembers what was said | No | **Yes** |
| Indian languages | – | **Hindi, Marathi, English and more** |
| Severe hearing loss | Medically fitted | Not a replacement |

## Impact

| Who | Benefit |
|---|---|
| **Primary – elderly people** | Rejoin family talk and remember what doctors say. |
| **Secondary – their families** | Peace of mind from alerts and shared notes. |
| **Also – hearing-aid users** | Gain notes, home alerts and travel help. |

**Why it can reach millions:** no hardware to make, no cloud cost per user, Indian languages, and it works offline on the Android phones people already own.

**We will measure:** fewer "please repeat" requests · better recall of medicine instructions · critical sounds caught by alerts.

## Privacy, safety and limits

- **Private** – everything runs on the phone. Shravan saves notes, never audio. Only voiceprints are stored; enrolment recordings are deleted.
- **Consent** – the other person can see that captioning is on.
- **Safe** – danger sounds always pass through; volume is capped.
- **Honest** – Shravan is a hearing assistant, **not a medical device**, and not a replacement for medically fitted hearing aids for severe hearing loss.

## Build plan

The prototype is built in five milestones, each one usable on its own:

| Milestone | Deliverable |
|---|---|
| **M1** | Live audio from the phone mic to the earphones |
| **M2** | AI noise removal |
| **M3** | Captions and key points |
| **M4** | Home alerts and voice focus |
| **M5** | Travel mode and end-to-end demo |

**Hardest part: overlapping voices.** We ship the working fallback (voiceprint gating) first, so the demo works either way.

| Risk | How we handle it |
|---|---|
| Overlapping voices | Voiceprint-gated boost first; captions labelled by speaker |
| Low-end phones | Tiny fast-path models; degrade to denoise-only |
| Bluetooth latency | Wired / USB-C for live audio; Bluetooth for captions and alerts |
| Battery | Fast path is light; smart path runs only when needed |

## Business model

No hardware to make, no cloud cost per user.

| Channel | Model |
|---|---|
| **B2C** | Freemium app: free core, paid family plan |
| **B2B** | Clinics and hospitals: ENT referrals, help desks for elderly patients |
| **B2G / CSR** | Licences for NGOs, CSR and elderly-care programmes |
| **OEM** | Pre-installed accessibility feature for phone makers |

India's hearing-aid market was about $251.8 million in 2025 (MarketsandMarkets); most people with hearing loss are outside it.

## How Shravan meets the judging criteria

| Criterion | Evidence |
|---|---|
| **Innovation** | Chooses who you hear instead of amplifying everything · remembers what was said (key points + reminders) · built for Indian languages |
| **Mobile relevance** | Uses mic, NPU, Oboe low-latency audio, vibration and watch · ≈ 41 ms mic-to-ear · fully offline, no audio leaves the phone |
| **Feasibility** | Proven open models sized for phones · stage-by-stage latency budget · milestone-based prototype plan with a fallback for the hardest part |
| **Real-world impact** | 63M+ Indians with hearing loss · family inclusion, health and home safety · no hardware or cloud cost, so it can scale |

## Repository layout

```
.
├── README.md                  ← you are here
└── docs/
    ├── Shravan_pitch_deck.pdf ← Round 1 pitch deck
    └── TECHNICAL.md           ← technical design in depth
```


## Team

**Team Eklavya** – *Eklavya mastered his craft through self-driven practice. That is how we build.*

| Name | Role |
|---|---|
| **Prashant Karad** | Lead · ML and audio AI |
| **Om Jangam** | Android and real-time audio |

---

<div align="center">

**Shravan helps India's elderly hear their families, understand their doctors and stay safe at home.**

*Hear what matters.*

</div>
