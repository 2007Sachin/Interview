# Asha: AI Mock-Interview Practice

A confidence-building practice tool for college students who dread interviews. Asha, the AI interviewer, runs a short spoken interview (8 questions, about 7 minutes) and then gives a coaching-style report. The student controls the pace; the tone is an encouraging coach, never a judge.

The app lives in [`v2/`](v2/README.md). New to running code? Start with [`v2/GETTING_STARTED.md`](v2/GETTING_STARTED.md).

## How a session works

```mermaid
flowchart LR
    S[Pick a skill + level] --> B[Interview brief<br/>smart model]
    B --> Q[Question shown<br/>and spoken - Kokoro TTS in browser]
    Q --> A[Student records answer]
    A --> W[Groq Whisper STT]
    W --> T[Turn model<br/>acknowledge, follow up or move on]
    T --> Q
    T --> R[Coaching report<br/>smart model]
```

## Design choices

- **Turn-based, not streaming:** every step is a plain HTTP request and response. No websockets, no Python service, no paid voice provider.
- **One secret to run:** `GROQ_API_KEY` powers speech-to-text and both models in development.
- **Two model tiers:** a fast model (`llama-3.1-8b-instant`) handles each turn; a larger model (`llama-3.3-70b-versatile`) writes the brief and the final report only.
- **Free voice:** text-to-speech runs in the browser with Kokoro, cached after the first download.
- **Cost visibility:** a per-session cost estimate (audio seconds plus tokens per model) is logged after every interview.
- **Swappable storage:** a `SessionStore` interface backs onto a JSON file (default) or Supabase.
- **Admin view:** a roster, dashboard and per-student pages for whoever runs the programme.

## Tech stack

React, Vite, TypeScript · Node, Express · Groq (Whisper and Llama models) · Kokoro TTS (browser) · Supabase (optional) · Vitest

## Quick start

```bash
cd v2
cp .env.example .env      # paste your GROQ_API_KEY
npm run install:all
npm run dev --prefix server   # http://localhost:3001
npm run dev --prefix web      # http://localhost:5173, in a second terminal
```

Checks: `npm run lint`, `npm test`, `npm run build` from `v2/`. Full configuration, stage-by-stage verification and deployment notes are in [`v2/README.md`](v2/README.md).
