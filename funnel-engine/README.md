# Funnel Engine

**A reusable commerce engine for direct-response sales: landing page, checkout, one-click upsells, fulfillment, members area and ad tracking. A new product is configuration and content, not new engine code.**

`TypeScript` · `Next.js` · `Stripe` · `PostgreSQL` · `Drizzle` · `Payload CMS` · `Better Auth` · `Resend`

> **Status: in development, not launched.** The payment flow has been proven in Stripe test mode. See [Current status](#current-status).

---

## What It Is

Selling a digital product online usually means stitching together a page builder, a checkout tool, an upsell plugin, a members area and a tracking script. Each one keeps its own version of the order.

Funnel Engine puts them on one database. A buyer lands on a page, pays, sees an upsell, gets access and logs in to a members area. Every step reads and writes the same order.

## The Flow

```mermaid
flowchart LR
    V["Visitor<br/>source recorded"] --> P["Funnel page<br/>Payload blocks"]
    P --> C["Checkout<br/>Stripe"]
    C --> U["One-click upsell<br/>or downsell"]
    U --> T["Thank-you page"]
    C --> W["Webhook inbox"]
    U --> W
    W --> F["Fulfillment<br/>access + email"]
    F --> M["Members area<br/>magic-link login"]
    F -.-> A["Meta Pixel +<br/>Conversions API"]
```

## Engineering Decisions

- **The server owns every price.** Amounts are calculated from stored offers, in whole cents. A price sent by the browser is never used.
- **Webhooks go to an inbox first.** Each one is signature-checked, saved, then processed. A unique constraint in the database stops a repeated webhook from being processed twice.
- **Only a confirmed payment unlocks access.** Loading the thank-you page never fulfills an order on its own.
- **A double-click charges once.** The same order and upsell step can only produce one purchase, even when requests race.
- **Upsells handle the hard cases.** If the bank asks for 3D Secure, the buyer completes it and the same purchase continues. If the card is declined or was not saved, they get another way to pay or move on.
- **Attribution is frozen at purchase.** The traffic source is copied onto the order when it is created, so later visits never rewrite it.
- **Products cannot reach into the engine.** Product folders may import only the public SDK, and a lint rule enforces it.

## Current Status

| Part | State |
|---|---|
| Pages, blocks, visitor sessions and traffic source | Built |
| Stripe checkout and webhooks | Built, proven in Stripe test mode |
| Fulfillment, access email, members area with magic-link login | Built |
| One-click upsell and downsell, 3D Secure, declined cards | Built, proven in Stripe test mode |
| Meta Pixel and Conversions API, with delivery retries | Built, live check with a Meta account pending |
| Refunds and disputes | Planned |
| A/B tests, email sequences, reporting | Planned |
| Pre-launch hardening | Planned |

## How It Was Built

Solo, since October 2026, with AI agents working from a written spec and backlog through [Autorun](../autorun/README.md). I own the product, the architecture and the rules above; agents write the code test-first, and separate agents review it.

## Code Access

The source is private. Read access or a live walkthrough is available for hiring conversations; contact details are in my application or resume.
