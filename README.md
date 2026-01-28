# duplex-speaking-practice

A lightweight web app for **IELTS Speaking** practice (MVP scope), powered by **NVIDIA PersonaPlex** — a real-time, full-duplex speech-to-speech model — delivered via **WebRTC** for low-latency conversation.

This repository is an experiment to explore how *natural, interruptible voice AI* can improve language-learning UX, especially for speaking tests where timing, turn-taking, and pressure matter.

---

## Why this exists (motivation)

Speaking practice is hard to do well alone:

- Practicing with scripts doesn’t simulate real pressure or pacing.
- Practicing with friends isn’t always available or “examiner-like.”
- Many AI speaking tools either feel “walkie-talkie” (unnatural pauses) or interrupt too much with on-the-fly corrections.

When NVIDIA published **PersonaPlex** — a full-duplex model that can **listen and speak at the same time** and maintain a persona — it clicked:

> What if we run a *mock IELTS Speaking test* that feels like a real examiner session, and then give **one consolidated coaching report after the session** (instead of per-turn corrections)?

This repo is my attempt to test that idea and iterate toward a useful practice experience.

---

## MVP scope (IELTS Speaking only)

The MVP implements **one complete mock session**:

- **Part 1**: Interview (fixed questions)
- **Part 2**: 1-minute preparation + 1–2 minute long turn (fixed task card) + rounding questions
- **Part 3**: Discussion questions connected to the Part 2 theme (fixed questions)
- **Feedback**: generated *after* the session based on ASR transcripts (no interruptions mid-test)

> The goal is realism + flow first. Content variety (question banks, adaptive difficulty) comes later.

---

## Key UX decisions

### Examiner mode during the test
- English only
- Neutral examiner tone
- No teaching, no corrections, no explanations
- Strict flow control (Part 2 timing enforced)

### Coach mode after the test
- A single **post-session feedback report**:
  - strengths
  - top priorities
  - examples + rewrites
  - 7-day practice plan

This avoids breaking the full-duplex conversation rhythm with constant corrections.

---

## Why WebRTC?

Full-duplex voice interaction is basically “call tech”:

- WebRTC provides low latency audio, jitter handling, Opus support, and common NAT traversal patterns.
- It’s a better fit than basic WebSocket audio streaming when the goal is natural turn-taking, interruptions, and backchannels.

---

## Architecture (high level)

- **Web client**
  - WebRTC audio in/out
  - Part indicator + timers
  - Part 2 task card UI
  - Session controls (start/stop)
- **Inference server (GPU)**
  - PersonaPlex / `moshi.server` (or a thin wrapper)
  - WebRTC handling + streaming audio responses
- **ASR**
  - Produces transcript from audio (candidate + optionally examiner)
- **Feedback generator**
  - Transcript → structured coaching JSON
- **Storage (optional in MVP)**
  - session transcript + feedback report

---

## Repo status

Early-stage MVP. Expect rapid iteration and breaking changes.

Planned milestones:
- [ ] WebRTC session stable (in/out audio, reconnection handling)
- [ ] IELTS session state machine (Part 1 → 2 → 3) + timers
- [ ] Post-session transcript + coaching report
- [ ] Deployment path (HTTPS + TURN) for real networks
- [ ] Expand question sets and personalized practice modes

---

## Getting started (dev)

> This repo assumes you have access to a GPU machine capable of running PersonaPlex.

### Prereqs
- Node.js + pnpm (web app)
- Python (inference services)
- A GPU environment compatible with PersonaPlex
- TLS for local dev (self-signed is fine), and TURN for production networks

### Run the inference server (PersonaPlex)
Follow NVIDIA PersonaPlex instructions to run `moshi.server` with SSL enabled.

### Run the web app
- Start the Next.js client
- Open the app, allow microphone permissions
- Start a session and complete Part 1–3
- Review the post-session report

> Exact commands depend on how you structure `apps/` and services. See `AGENTS.md` and `CONTINUITY.md` for the working set.

---

## Safety & disclaimer

- This is **not an official IELTS product** and is **not affiliated** with IELTS, British Council, IDP, or Cambridge.
- Any band estimates are **practice-oriented** and **not official scoring**.
- Do not use this for high-stakes decisions.

---

## Data & privacy (planned policy)

Audio/transcript handling may change during development. The intended direction:
- Avoid storing raw audio by default unless the user explicitly opts in.
- If transcripts are stored, provide clear retention rules and deletion options.

---

## References / inspiration

This project is motivated by NVIDIA’s PersonaPlex release:

- Project page (NVIDIA ADLR): https://research.nvidia.com/labs/adlr/personaplex/
- Model weights (Hugging Face): https://huggingface.co/nvidia/personaplex-7b-v1
- Code: https://github.com/NVIDIA/personaplex

---

## Licenses & attribution

- PersonaPlex code: MIT (per upstream repo)
- PersonaPlex weights: NVIDIA Open Model License (review and comply)
- Base components: see upstream licensing notes (e.g., Moshi / CC-BY-4.0 as referenced by NVIDIA)

This repo:
- License: (choose one — MIT is common for OSS; add a `LICENSE` file)
- Always comply with upstream model/code licenses and include required notices.

---

## Contributing

PRs are welcome, especially around:
- WebRTC reliability (TURN configs, reconnection strategies)
- Better post-session feedback quality
- UX polish for Part 2 prep/timer flow
- Deployment docs

If you contribute, keep diffs focused and add a short test plan.

---

## Roadmap ideas (post-MVP)

- Multiple question sets + randomization
- Target band goals + tailored drills
- Session history + spaced repetition for weak patterns
- iOS app (Swift) reusing the same signaling + media pipeline

---

## A note on “exploring use cases”

PersonaPlex is exciting because it shifts voice AI from “turn-based” to “conversational.”  
This repo is a sandbox for exploring how that changes language learning UX — especially where **flow** matters more than constant correction.

