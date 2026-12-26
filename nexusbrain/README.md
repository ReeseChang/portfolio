# NexusBrain

**An AI receptionist engine for phone, SMS and web chat. It qualifies the lead and books the appointment. Built solo.**

---

## What It Is

Local service businesses lose jobs when nobody picks up. NexusBrain is built to answer for them by phone, text and website chat. It asks the qualifying questions, answers from the business's own information, and puts a confirmed appointment on the calendar. When someone asks for a person, it hands over and goes quiet.

It is multi-tenant: one deployment serves many businesses, each with its own flow, prompts, knowledge base and encrypted credentials. Dental, HVAC and real estate templates exist today. A new industry is a new JSON template, not a new codebase.

## Demo

![A recorded bot conversation replayed in the chat widget](./docs/nexusbrain-chat.gif)

**[Watch the 65-second demo video](./docs/nexusbrain-demo.mp4)**

Chat replayed from a recorded test run.

| Landing page | Interactive demo |
|---|---|
| ![Landing page](./docs/screenshots/01-landing-page.png) | ![Try-it chat](./docs/screenshots/02-landing-try-it.png) |

## Architecture

```mermaid
flowchart LR
    V["Phone / voice<br/>LiveKit"] --> E
    S["SMS<br/>GoHighLevel"] --> E
    W["Website chat"] --> E
    M["Email<br/>(pre-release)"] -.-> E
    E["One turn engine"] <--> L["LLM<br/>wording, order, tone"]
    E --> C["Code<br/>times, booking status, opt-outs"]
    C <--> K["Calendar<br/>GoHighLevel or Cal.com"]
    E <--> D[("Supabase<br/>Postgres + pgvector")]
```

Booking bots fail when the model invents a time slot or says "you're booked" when nothing was booked. A stricter prompt does not fix that, so NexusBrain splits the work:

- **Code owns facts.** Times, booking status and read-backs of names, phones and emails are rendered by code from typed values.
- **The model owns the conversation.** Wording, order, tone and small talk are its job.
- **Booking truth comes from a ledger.** A booking is confirmed only after the calendar reads it back. An uncertain booking blocks a second one.

## Results

End-to-end test suite: 240 simulated conversations against the live LLM.

| Measure | Result | Pass bar |
|---|---|---|
| Leads who should book and did, verified on the calendar | 86 of 90 (95.6%) | 85% |
| "You're booked" said without a booking | 0 of 240 | 0 |
| Booked a time that was never offered | 0 of 240 | 0 |
| Booked someone who did not want to book | 0 of 150 | 1 in 100 |
| Opt-out requests honoured | 30 of 30 | all |
| Real times offered when asked | 53 of 54 (98%) | 80% |
| Canned fallback lines | 23 of 718 replies (3.2%) | 5% |

- Voice: 3 of 3 booking calls succeeded in the latest live test.
- Web chat: moving the server next to the database cut the median wait before the AI starts from 3.8 s to 1.2 s.
- 13,600+ automated tests, all green on the last production release.

## What's Technically Interesting

- **One engine, several channels.** Voice, SMS and web chat share the same turn engine. Only the transport differs, so a booking fix reaches all of them.
- **Immutable conversation state.** Every step returns a new versioned state. If two messages collide, the conflict is resolved without booking or sending twice.
- **Policy-gated actions.** The model can ask to book, hand off or opt someone out. A pure policy check in code decides whether it happens.
- **Heard, not sent.** On a call, an offered time counts only once the caller has heard it. An interrupted sentence is never treated as agreed.
- **Per-channel consent.** Opt-outs are stored per channel in an append-only log and still apply while staff hold the conversation.
- **Swappable vendors.** LLM, calendar, CRM and messaging sit behind typed ports. Each LLM slot has fallback providers set in config.
- **Enforced boundaries.** An automated check compares every cross-module import with the declared interfaces and fails on a shortcut.

## What Changed Since the First Version

The first version was SMS-only, with a phase-by-phase state machine that limited which tools the model could call. When voice was added, one AI wrote the reply while a second captured the data. Splitting authority that way produced a run of bugs where the two disagreed, and each fix added another guard or delay.

I froze that engine and replaced it with the current one: a single AI per turn, a single writer of conversation state, and code that renders every fact. All channels now run on it, and the old engine is deleted.

## Current Status

Deployed to production and running with demo businesses ahead of launch.

| Part | State |
|---|---|
| Phone / voice agent | Deployed, with live calls in the browser; phone-line hookup is next |
| SMS and website chat, on the same engine | Deployed |
| Client dashboard: leads, conversations, bookings, staff takeover, settings | Deployed, invite-only |
| Knowledge base from file upload or website import | Deployed |
| Email channel | Pre-release |
| Speed-to-lead (texts a new lead first) | Pre-release |
| Tap-to-pick appointment times in web chat | Pre-release |

## Stack

Python · Modal (serverless) · Supabase (Postgres + pgvector) · LiveKit + Deepgram (voice) · Next.js on Vercel (dashboard) · OpenAI / Groq / Google / Anthropic · GoHighLevel · Cal.com

## How It Was Built

**AI-native development, solo, since March 2026.** I own the product, architecture, specs and quality gates, and direct a team of AI coding agents through a test-first workflow: written spec, failing tests, implementation, independent review, then automated checks before release. That is how one person ships and maintains a voice, SMS and web platform with 13,600+ tests.

## Code Access

The source is private. Read access or a walkthrough is available for hiring conversations; contact details are in my application or resume.
