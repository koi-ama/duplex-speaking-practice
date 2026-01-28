# AGENTS.md

## Continuity Ledger (compaction-safe)
Maintain a single Continuity Ledger for this workspace in `CONTINUITY.md`.
The ledger is the canonical briefing designed to survive context compaction; do not rely on earlier chat text unless it is reflected in the ledger.

### How it works
- At the start of every assistant turn: read `CONTINUITY.md`, update it to reflect the latest goal/constraints/decisions/state, then proceed.
- Update `CONTINUITY.md` whenever any of these change: goal, constraints/assumptions, key decisions, progress state (Done/Now/Next), important tool outcomes.
- Keep it short and stable: facts only, no transcripts. Prefer bullets. Mark uncertainty as `UNCONFIRMED`.

### `functions.update_plan` vs the Ledger
- `functions.update_plan` is short-term execution scaffolding (3–7 steps with pending/in_progress/completed).
- `CONTINUITY.md` is long-running continuity (what/why/current state), not a task list.
- Keep them consistent.

### In replies
- Begin with a brief "Ledger Snapshot" (Goal + Now/Next + Open Questions).
- Print the full ledger only when it materially changes or when the user asks.

### `CONTINUITY.md` format (keep headings)
- Goal (incl. success criteria):
- Constraints/Assumptions:
- Key decisions:
- State:
- Done:
- Now:
- Next:
- Open questions (UNCONFIRMED if needed):
- Working set (files/ids/commands):

---

## Project Summary (IELTS Speaking MVP)
- Product: Web MVP for IELTS Speaking practice (English only).
- Real-time: PersonaPlex full-duplex voice conversation over WebRTC.
- Flow: `idle → part1 → prep2 → speak2 → part3 → feedback → ended`
- Feedback: Post-session only (no corrections during test).

---

## Repository Layout (expected)
- `apps/web/` : Next.js web client (UI, timers, state machine, session controls)
- `apps/server/` : signaling API (offer/answer), session orchestration, auth/rate-limit (if any)
- `services/inference/` : PersonaPlex/moshi server wrapper (GPU)
- `services/asr/` : ASR pipeline (Whisper etc.) to produce transcript
- `prompts/` : prompts used by the system
  - `prompts/examiner.system.txt`
  - `prompts/feedback.system.txt`
- `docs/` : architecture + ops notes (TURN, SSL, deployment)
- `CONTINUITY.md` : single source of truth for current project state

(If actual layout differs, update this section first.)

---

## Prompts & Control Events (critical)
- The examiner prompt must enforce:
  - English only
  - No teaching/corrections during test
  - Fixed question order for the MVP set
  - Do not speak internal control tokens
- Control events are sent as internal messages and MUST NOT be read aloud:
  - `[CONTROL:START_PART1]`
  - `[CONTROL:START_PART2_PREP]`
  - `[CONTROL:START_PART2_SPEAK]`
  - `[CONTROL:TIME_UP]`
  - `[CONTROL:START_PART3]`
  - `[CONTROL:END_TEST]`

---

## Common Commands (update to match package.json)
- `pnpm install`
- `pnpm dev`              # web + server
- `pnpm dev:web`          # web only
- `pnpm dev:server`       # signaling API only
- `pnpm lint`
- `pnpm test`
- `pnpm build`

Inference / ASR (examples):
- `python -m moshi.server --ssl <dir>`   # PersonaPlex reference server
- `pnpm dev:inference`                   # if wrapped
- `pnpm dev:asr`                         # if separate

---

## WebRTC Debugging Playbook
- Chrome:
  - `chrome://webrtc-internals` to inspect ICE, bitrate, packet loss, jitter.
- Common failure modes:
  - mic permission denied
  - no audio output device
  - ICE fails on restrictive networks → TURN required
- Production readiness:
  - use HTTPS on 443
  - configure STUN/TURN (coturn)
  - log ICE connection state changes and round-trip time metrics

---

## Data Handling & Privacy (must follow)
- Decide explicitly in `CONTINUITY.md`:
  - whether audio is stored or ephemeral
  - whether transcripts are stored and for how long
- Never store user audio by default without clear user consent (for product).
- Do not include raw transcripts in the continuity ledger (facts only).

---

## Licensing / Compliance (must follow)
- PersonaPlex weights: NVIDIA Open Model License (commercial use allowed under terms).
- Code: MIT (for PersonaPlex repo components).
- Do not attempt to bypass safety/guardrails or violate license terms.
- Add required notices if redistributing any model artifacts (prefer server-side hosting of weights).

---

## Engineering Conventions
- Keep diffs small and focused; avoid reformat-only changes.
- Add basic error handling for:
  - mic permission
  - connection drop
  - ASR failure
  - feedback generation failure
- Prefer deterministic state machine transitions and explicit timers.

---

## Pull Request Template
- Title: [Concise summary]
- Description: What does this PR do? Link to ticket.
- Changes: Bullet list of key changes.
- Testing: Commands run or manual checks.
- Screenshots: Required for UI changes.

