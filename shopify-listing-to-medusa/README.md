# Shopify listing to Medusa

**A product migration system: import a Shopify catalog, improve the copy with AI, have a person approve it, then export drafts to a Medusa store.**

`TypeScript` · `Next.js` · `Payload CMS` · `PostgreSQL` · `Shopify` · `Medusa` · `Claude`

> **Status: in development.** It runs locally, with a local Medusa store as the first export target. See [Current status](#current-status).

---

## What It Is

Moving hundreds of products between stores and rewriting their copy is slow, repetitive work, and mistakes in prices or specs are easy to miss.

This system keeps every product in one database and moves it through clear stages. Software does the volume, AI does the wording, and a person decides what leaves.

## The Pipeline

```mermaid
flowchart LR
    S["Shopify catalog"] --> I["Import<br/>exact copy"]
    I --> P["Process<br/>currency rules"]
    P --> R{"Problem<br/>found?"}
    R -- yes --> Q["Review queue"]
    Q --> AI["AI copy rewrite<br/>(optional)"]
    R -- no --> AI
    AI --> H["Human approval"]
    H --> E["Export<br/>as drafts"]
```

## Engineering Decisions

- **The original is never changed.** Original, processed, AI and final copy are stored separately and shown side by side.
- **Human edits always win.** Neither a new AI rewrite nor a re-import can overwrite a field a person has edited.
- **AI output is checked by code.** A rewrite is rejected if the title is empty, the HTML structure changes or the language switches.
- **Nothing leaves without approval.** Export accepts only approved products with no open flags, and explains each refusal.
- **Problems go to a queue.** Duplicates, products missing at the source and missing exchange rates are flagged for a person to resolve.
- **Long jobs survive a restart.** Import and export save their progress and continue where they stopped. Exporting again updates a product instead of duplicating it.
- **Exports are drafts.** Publishing stays a manual step in the destination store.
- **Roles limit access.** Assistants can edit and export; only the owner manages sources, destinations and prompts.

## Results So Far

| Check | Result |
|---|---|
| Full catalog import from a real store | 322 of 322 products |
| Field-by-field accuracy check on a second store | 61 of 61 products, 0 mismatches |

## Current Status

| Part | State |
|---|---|
| Shopify import, resumable, with live progress | Built |
| Currency processing and review queue | Built |
| AI copy rewrite, single and bulk | Built |
| Side-by-side review and approval | Built |
| Export to Medusa | Built, checked on a local store |
| Export to Shopify | Planned |
| Hosting and assistant access | Planned |

## How It Was Built

Solo, since November 2026, with AI agents working from a written spec and backlog through [Autorun](../autorun/README.md). I own the product, the architecture and the rules above; agents write the code test-first, and separate agents review it.

## Code Access

The source is private. Read access or a live walkthrough is available for hiring conversations; contact details are in my application or resume.
