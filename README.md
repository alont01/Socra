<div align="center">

# Σ Socra

**An AI scribe for live math tutoring.**
Tutors teach over video. When the session ends, Socra writes the recap, finds the gaps, builds targeted homework, and tracks each student's mastery over time.

![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Claude](https://img.shields.io/badge/Anthropic_Claude-D97757?logo=anthropic&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)

<img src="docs/assets/demo.gif" alt="Socra demo: tutor dashboard, AI session review, student homework and mastery tracking" width="820" />

</div>

---

## Why Socra

Great tutoring sessions produce a lot of signal: what clicked, what didn't, what to practice next. Most of it is lost the moment the call ends. Socra captures it automatically, so tutors spend their time teaching instead of writing notes, students get practice aimed at exactly what they missed, and parents see real progress.

## What it does

| | |
|---|---|
| 🎥 **Live sessions** | Daily.co video with live transcription, a shared whiteboard (real-time sync), tutor notes, and in-session practice problems. |
| 🧠 **AI session analysis** | When the session ends, Claude reads the transcript (and whiteboard image) and produces a summary, concepts covered, strengths, gaps, and coaching tips for the tutor. |
| 📝 **Targeted homework** | Practice sets are generated from the student's gaps. The tutor reviews, edits and assigns them; answers are checked with signed tokens to prevent cheating. |
| 📈 **Mastery tracking** | Per-topic mastery updates after every session and practice set (exponential moving average), with trend charts for students and parents. |
| 💬 **"Ask Socra" tutor chat** | A streaming AI helper that sees the problem the student is on and guides them toward the answer without handing it over. Renders interactive plots and geometry inline. |
| 👨‍👩‍👧 **Roles for everyone** | Student, tutor (invite-only), parent (linked to children, billed monthly via Stripe) and admin (metrics, AI spend, audit log, integration health). |

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/assets/tutor-dashboard.png" alt="Tutor dashboard" /><p align="center"><b>Tutor dashboard</b> — roster, sessions and status at a glance</p></td>
    <td width="50%"><img src="docs/assets/session-review.png" alt="AI session review" /><p align="center"><b>AI session review</b> — transcript, summary, strengths, gaps and editable homework</p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/practice-workspace.png" alt="Student practice workspace" /><p align="center"><b>Practice workspace</b> — instant answer checking plus a guided AI helper</p></td>
    <td width="50%"><img src="docs/assets/student-progress.png" alt="Student progress" /><p align="center"><b>Progress</b> — mastery over time and by topic</p></td>
  </tr>
</table>

<p align="center"><img src="docs/assets/landing.png" alt="Socra landing page" width="820" /></p>

> Screenshots and the demo use seeded sample data (`scripts/_seed-local-dev.mjs`), not real students.

## How it works

```mermaid
flowchart LR
    A[Tutor starts session] --> B[Daily.co room<br/>video + transcription]
    B --> C[Session ends]
    C --> D[Fetch transcript<br/>with retries]
    D --> E[Claude: session analysis<br/>summary · concepts · strengths · gaps]
    E --> F[Claude: practice set<br/>from the gaps]
    F --> G[Tutor reviews & assigns]
    G --> H[Student practices<br/>answers checked]
    E --> I[Mastery update<br/>EMA α = 0.3]
    H --> I
    I --> J[Student & parent<br/>progress charts]
```

**AI layer (`lib/ai/`)**
- `session-analyzer.ts` — transcript (+ whiteboard image) → structured analysis
- `practice-set-generator.ts` / `live-problem-generator.ts` — gap-targeted problems
- `note-extractor.ts` — OCR for handwritten student notes
- `visual-prompt.ts` — lets the model emit plot and geometry specs that render as interactive visuals
- `parse-json.ts` — robust JSON extraction (code fences, stray prose, repair), plus guards against empty responses and an "insufficient content" check so the model never invents a recap for a session that didn't happen

**Reliability**
- Every API route goes through one `route()` wrapper for auth, validation, logging and error handling
- Rate limiting, SVG sanitization, signed answer tokens
- Admin metrics for AI calls, latency and spend; audit log and system events

## Tech stack

| Layer | Tools |
|---|---|
| App | Next.js 15 (App Router), React 19, TypeScript (strict), Tailwind CSS |
| AI | Anthropic Claude (analysis, practice generation, streaming chat) |
| Data | PostgreSQL + Prisma |
| Real-time | Daily.co (video, transcription, app-message whiteboard sync) |
| Auth | JWT (jose) + NextAuth v5 (Google / GitHub OAuth) |
| Payments & email | Stripe (monthly parent invoicing), Resend |
| Math | KaTeX, Fabric.js whiteboard, custom function plotter |
| Testing & CI | Jest + React Testing Library, Playwright E2E, GitHub Actions (lint, type check, tests, scheduled smoke tests) |
| Deploy | Render (migrations on start) |
| Mobile | Expo / React Native parent app (in progress) |

## Run it locally

**Prerequisites:** Node 20+, PostgreSQL

```bash
git clone https://github.com/alont01/Socra.git
cd Socra
npm install
cp .env.local.example .env.local   # then fill in the values below
```

Minimum `.env.local` for local development:

```bash
DATABASE_URL=postgresql://<user>@localhost:5432/socra_dev
JWT_SECRET=<any long random string>
AUTH_SECRET=<any long random string>
ANTHROPIC_API_KEY=<your key>         # needed for AI analysis and chat
```

```bash
npx prisma migrate deploy            # create the schema
node scripts/_seed-local-dev.mjs     # optional: sample tutor, student, parent and sessions
npm run dev                          # http://localhost:3000
```

The seed script prints sample logins (tutor, student and parent) and refuses to run against anything other than a localhost database.

**Useful commands**

```bash
npm test              # Jest unit tests
npm run e2e           # Playwright end-to-end tests
npx tsc --noEmit      # type check
npm run lint
```

## Roadmap

- **Live in-session visualizations** — tutor pushes an interactive graph to the student mid-session
- **Animated explainers** — Manim-style step-by-step animations so students can watch a concept unfold
- **Mobile app** for parents
- Dark mode

See [`docs/FEATURES.md`](docs/FEATURES.md) for the full feature registry and [`docs/roadmap.md`](docs/roadmap.md) for details.

## Author

Built by **Alon Trogan** · [LinkedIn](https://www.linkedin.com/in/alontrogan)
