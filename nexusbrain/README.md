# NexusBrain

**An AI receptionist engine for phone, SMS and web chat. It qualifies the lead and books the appointment. Built solo.**

`Voice AI` · `LiveKit` · `Deepgram` · `LLM orchestration` · `RAG` · `Multi-tenant SaaS` · `Python` · `Next.js`

---

![A lead books a repair in the chat widget](./docs/nexusbrain-chat.gif)

**[▶ Watch the 65-second demo](https://cdn.jsdelivr.net/gh/ReeseChang/portfolio@867a1ae37091131f3fbd8a76742aa377fb2429a0/nexusbrain/docs/nexusbrain-demo.mp4)** · **[🎧 Hear the voice agent](#the-voice-agent)**

**[🌐 Visit the website](https://nexusbrain-preview-7k3q.vercel.app)** · [How it is built](https://nexusbrain-preview-7k3q.vercel.app/tech.html) · [Test results](https://nexusbrain-preview-7k3q.vercel.app/tests.html) · [Speed report](https://nexusbrain-preview-7k3q.vercel.app/benchmark.html)

## What It Is

Local service businesses lose jobs when nobody picks up. NexusBrain is built to answer for them by phone, text and website chat. It asks the qualifying questions, answers from the business's own information, and puts a confirmed appointment on the calendar. When someone asks for a person, it hands over and goes quiet.

One deployment serves many businesses, each with its own flow, prompts, knowledge base and encrypted credentials. Dental, HVAC and real estate templates exist today. A new industry is a new JSON template, not a new codebase.

| Landing page | Interactive demo |
|---|---|
| ![Landing page](./docs/screenshots/01-landing-page.png) | ![Interactive demo](./docs/screenshots/02-landing-try-it.png) |

## Highlights

- **95.6% booking success** in end-to-end testing, with **zero** false "you're booked" messages
- **Real-time voice agent** with interruption handling, semantic turn detection and streaming speech
- **One engine for every channel**, so a fix to booking logic reaches phone, SMS and web chat together
- **13,600+ automated tests**, plus secret scanning and type checks in CI

## Architecture

```mermaid
flowchart LR
    V["Phone / voice<br/>LiveKit + Deepgram"] --> E
    S["SMS<br/>GoHighLevel"] --> E
    W["Website chat<br/>embeddable widget"] --> E
    M["Email<br/>Resend (pre-release)"] -.-> E
    E["One turn engine"] <--> L["LLM<br/>wording, order, tone"]
    E --> C["Code<br/>times, booking status, opt-outs"]
    C <--> K["Calendar<br/>GoHighLevel or Cal.com"]
    E <--> D[("Supabase<br/>Postgres + pgvector")]
```

Booking bots fail when the model invents a time slot or says "you're booked" when nothing was booked. A stricter prompt does not fix that, so NexusBrain splits the work:

- **Code owns facts.** Times, booking status and read-backs of names, phones and emails are rendered by code from typed values.
- **The model owns the conversation.** Wording, order, tone and small talk are its job.
- **Booking truth comes from a ledger.** A booking is confirmed only after the calendar reads it back. An uncertain booking blocks a second one.

## The Voice Agent

### Hear it

Recorded live test calls. Click to play.

| | | | |
|---|---|---|---|
| [![Books a consultation](./docs/voice/1-books-a-consultation.jpg)](https://cdn.jsdelivr.net/gh/ReeseChang/portfolio@main/nexusbrain/docs/voice/1-books-a-consultation.mp4) | [![Answers honestly, still books](./docs/voice/2-answers-honestly.jpg)](https://cdn.jsdelivr.net/gh/ReeseChang/portfolio@main/nexusbrain/docs/voice/2-answers-honestly.mp4) | [![Everything in one breath](./docs/voice/3-everything-in-one-breath.jpg)](https://cdn.jsdelivr.net/gh/ReeseChang/portfolio@main/nexusbrain/docs/voice/3-everything-in-one-breath.mp4) | [![Dental: from hello to booked](./docs/voice/4-dental-booking.jpg)](https://cdn.jsdelivr.net/gh/ReeseChang/portfolio@main/nexusbrain/docs/voice/4-dental-booking.mp4) |
| [![Follows the caller's lead](./docs/voice/5-follows-the-caller.jpg)](https://cdn.jsdelivr.net/gh/ReeseChang/portfolio@main/nexusbrain/docs/voice/5-follows-the-caller.mp4) | [![Never pushy](./docs/voice/6-never-pushy.jpg)](https://cdn.jsdelivr.net/gh/ReeseChang/portfolio@main/nexusbrain/docs/voice/6-never-pushy.mp4) | [![Respects a stop request](./docs/voice/7-respects-stop.jpg)](https://cdn.jsdelivr.net/gh/ReeseChang/portfolio@main/nexusbrain/docs/voice/7-respects-stop.mp4) |  |

### How it works

```mermaid
flowchart LR
    A["Caller audio"] --> B["LiveKit<br/>WebRTC"]
    B --> C["Deepgram Nova-3<br/>speech to text"]
    C --> D["Turn detection<br/>Silero VAD + semantic model"]
    D --> E["Turn engine<br/>streaming LLM"]
    E --> F["Fact check<br/>before speech"]
    F --> G["Deepgram Aura-2<br/>text to speech"]
    G --> B
```

- **Streaming end to end.** Speech, model output and audio all stream, so the caller hears the first sentence while the rest is still being written.
- **Natural interruptions.** Callers can cut in. The agent stops, records exactly what was heard, and carries on from there.
- **Heard, not sent.** An offered time counts only once the caller has actually heard it. An interrupted sentence is never treated as agreed.
- **Knows when you have finished.** Voice activity detection and a semantic end-of-turn model run on the worker, with no extra API call.
- **Reads details back.** Names, numbers and emails are confirmed out loud, because speech-to-text mishears them.
- **Survives provider trouble.** The reply model runs on OpenAI with a Groq fallback.

**Latency engineering.** Every turn records timing per stage, from end of speech to first audio. That data drove the fixes:

| Bottleneck found | Before | After |
|---|---|---|
| Worker event-loop stalls during a reply (p90) | 626 ms | 142 ms |
| Wait before the engine starts a turn (p90) | 508 ms | 75 ms |
| Prompt size per voice turn (median tokens) | 6,806 | 5,243 |
| Web chat wait before the AI starts (median) | 3.8 s | 1.2 s |

## Integrations

| Area | Service | What it does here |
|---|---|---|
| Voice | **LiveKit** | Real-time audio and voice agent hosting |
| Voice | **Deepgram** | Speech to text (Nova-3) and text to speech (Aura-2) |
| CRM and SMS | **GoHighLevel** | Texting, contacts, calendar, staff handover tags |
| Calendar | **Cal.com** | Live availability and booking; connects to Google, Outlook and Apple calendars |
| Email | **Resend** | Owner notifications; two-way email conversations in pre-release |
| Leads | **Google Sheets** | Qualified leads delivered to a sheet, no CRM needed |
| LLMs | **OpenAI, Groq, Google, Anthropic** | Swappable per client, with fallbacks set in config |
| Data | **Supabase** | Postgres, pgvector knowledge search, user login |
| Hosting | **Modal, Vercel** | Serverless backend and client dashboard |

Each LLM, calendar, CRM and messaging service sits behind a typed port, so swapping a vendor does not touch the conversation engine.

## Results

End-to-end test suite: 240 simulated conversations against the live LLM.

| Measure | Result | Pass bar |
|---|---|---|
| Leads who should book and did | 86 of 90 (95.6%) | 85% |
| "You're booked" said without a booking | 0 of 240 | 0 |
| Booked a time that was never offered | 0 of 240 | 0 |
| Booked someone who did not want to book | 0 of 150 | 1 in 100 |
| Opt-out requests honoured | 30 of 30 | all |
| Real times offered when asked | 53 of 54 (98%) | 80% |

Voice: 3 of 3 booking calls succeeded in the latest live test.

## Engineering Decisions

- **Immutable conversation state.** Every step returns a new versioned state. If two messages collide, the conflict is resolved without booking or sending twice.
- **Policy-gated actions.** The model can ask to book, hand off or opt someone out. A pure policy check in code decides whether it happens.
- **Per-channel consent.** Opt-outs are stored per channel in an append-only log and still apply while staff hold the conversation.
- **Industry baseline plus client overrides.** They live in separate tables, so an improvement found with one client can be promoted to the whole industry.
- **Template pinned per conversation.** A settings change never disrupts a conversation already in progress.
- **Enforced module boundaries.** An automated check compares every cross-module import with the declared interfaces and fails on a shortcut.

**The biggest call: replacing the engine.** An earlier version used one AI to reply and a second to capture data, and the two could disagree. Instead of patching symptoms, I froze it and rebuilt around a single AI per turn, a single writer of state, and code-rendered facts. Every channel moved over and the old engine was deleted.

## Current Status

Deployed to production and running with demo businesses ahead of launch.

| Part | State |
|---|---|
| Phone / voice agent | Deployed, with live calls in the browser; phone-line hookup is next |
| SMS and website chat, on the same engine | Deployed |
| Client dashboard: leads, conversations, bookings, staff takeover, settings | Deployed, invite-only |
| Knowledge base from file upload or website import | Deployed |
| Email conversations, instant text to new leads, tap-to-pick times | Pre-release |

## How It Was Built

**AI-native development, solo, since March 2026.** I own the product, architecture, specs and quality gates, and direct a team of AI coding agents through a test-first workflow: written spec, failing tests, implementation, independent review, then automated checks before release. That is how one person ships and maintains a voice, SMS and web platform with 13,600+ tests.

## Code Access

The source is private. Read access or a live walkthrough is available for hiring conversations; contact details are in my application or resume.
