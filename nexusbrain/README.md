# NexusBrain

**An AI receptionist engine for phone, SMS and web chat. It qualifies the lead and books the appointment. Built solo.**

---

## What It Is

Local service businesses lose jobs when nobody picks up. NexusBrain is built to answer for them by phone, text and website chat. It asks the qualifying questions, answers from the business's own information, and puts a confirmed appointment on the calendar. When someone asks for a person, it hands over and goes quiet.

It is multi-tenant: one deployment serves many businesses, each with its own flow, prompts, knowledge base and encrypted credentials. Dental, HVAC and real estate templates exist today. A new industry is a new JSON template, not a new codebase.

## Demo

![A recorded bot conversation replayed in the chat widget](./docs/nexusbrain-chat.gif)

**[Watch the 66-second demo video](./docs/nexusbrain-demo.mp4)**

The chat is a replay of a recorded test run with a simulated customer, shown in the real widget. The business name was changed and the phone numbers are fictional.

| Landing page (scripted example) | Try-it chat (scripted example) |
|---|---|
| ![Landing page](./docs/screenshots/01-landing-page.png) | ![Try-it chat](./docs/screenshots/02-landing-try-it.png) |

## Architecture

```mermaid
flowchart LR
    V["Phone / voice<br/>LiveKit"] --> E
    S["SMS<br/>GoHighLevel"] --> E
    W["Website chat"] --> E
    M["Email<br/>(built, not switched on)"] -.-> E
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

Text engine, 240 simulated conversations against the real LLM, 2026-12-13:

| Measure | Result | Pass bar |
|---|---|---|
| Leads who should book and did, verified on the calendar | 86 of 90 (95.6%) | 85% |
| "You're booked" said without a booking | 0 of 240 | 0 |
| Booked a time that was never offered | 0 of 240 | 0 |
| Booked someone who did not want to book | 0 of 150 | 1 in 100 |
| Opt-out requests honoured | 30 of 30 | all |
| Real times offered when asked | 53 of 54 (98%) | 80% |
| Canned fallback lines | 23 of 718 replies (3.2%) | 5% |

- These are simulated callers, not customer traffic.
- Voice: the last live check was a small one (5 scenarios, 2026-12-10). All 3 calls meant to book did, with no harmful errors.
- Web chat: moving the server next to the database cut the median wait before the AI starts from 3.8 s to 1.2 s.
- Automated tests: 13,608 passed, 0 failed on the 2026-12-14 production release.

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

**Pre-launch.** Deployed and running with test and demo businesses; no paying customers yet.

| Part | State |
|---|---|
| Phone / voice agent | Deployed, with live calls in the browser; phone-line hookup is next |
| SMS and website chat, on the same engine | Deployed |
| Client dashboard: leads, conversations, bookings, staff takeover, settings | Deployed, public signup closed |
| Knowledge base from file upload or website import | Deployed |
| Email channel | Built, not switched on |
| Speed-to-lead (texts a new lead first) | Built, not switched on |
| Tap-to-pick appointment times in web chat | Built, not deployed |
| Instagram, Facebook, WhatsApp | Not built |

## Stack

Python · Modal (serverless) · Supabase (Postgres + pgvector) · LiveKit + Deepgram (voice) · Next.js on Vercel (dashboard) · OpenAI / Groq / Google / Anthropic · GoHighLevel · Cal.com

## How It Was Built

Solo project since March 2026, built with AI-directed development. Architecture decisions are mine; implementation is delegated to AI tools inside written constraints, with tests written first and a separate review pass.

## Code Access

The source is private. Read access or a walkthrough is available for hiring conversations; contact details are in my application or resume.
