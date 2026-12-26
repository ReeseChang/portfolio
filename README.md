# AI Engineering & System Architecture Case Studies

Welcome! This repository serves as a technical portfolio showcasing the architecture, system design, and engineering methodologies of my core independent projects. 

Because these systems interact with paid production APIs (Anthropic, OpenAI) or proprietary business logic, the raw source code repositories are kept private. However, full architectural specifications, design rationales, and interface walkthroughs are documented transparently below.

---

## 🛠️ The Projects

### 1. Amazon Ads AI Optimization
**A two-layer keyword and listing analysis system that combines a deterministic rules engine with a multi-step AI pipeline to drive Amazon advertising decisions.**
* **Core Highlights:** Rules engine + LLM cascade separation, scenario-mode context injection, fan-out parallel listing analysis, ClickHouse historical analytics, and full per-call audit logging.
* **Tech Stack:** TypeScript, Next.js, Supabase, ClickHouse Cloud, Anthropic API.
* 👉 **[Read the Full System Breakdown](./amazon-ads-optimization/README.md)**

### 2. Amazon Listing Analysis
**AI scoring of five Amazon listings.**
* **Core Highlights:** Title, bullets, images and reviews scored separately, plus a check of advertised keywords against the listing copy.
* 👉 **[See the Five Reports](./amazon-listing-analysis/README.md)**

### 3. Atom Process Engine
**A domain-agnostic AI pipeline engine where markdown files define processing logic and a thin infrastructure layer executes them.**
* **Core Highlights:** Dependency-graph orchestration, runtime parallel execution, strict boundary schema validation, and real-time Supabase streaming.
* **Tech Stack:** TypeScript, Next.js, Supabase, Anthropic API, OpenRouter.
* 👉 **[Read the Deep-Dive Architecture & View Screenshots](./atom-process-engine/README.md)**

### 4. NexusBrain
**A multi-tenant AI receptionist engine for web chat, SMS and phone that qualifies leads and books appointments.**
* **Core Highlights:** Real-time voice agent with interruption handling and semantic turn detection; one engine across web chat, SMS and phone; booking facts rendered by code instead of the model; 95.6% booking success in end-to-end testing.
* **Integrations:** LiveKit, Deepgram, GoHighLevel, Cal.com, Resend, Google Sheets, OpenAI, Groq.
* **Tech Stack:** Python, Modal (Serverless), Supabase (Postgres + pgvector), LiveKit, Next.js, Vercel.
* 👉 **[Read the Full System Breakdown & Watch the Demo](./nexusbrain/README.md)**
* 🌐 **[Visit the Website](https://nexusbrain-ai.vercel.app)**

### 5. Autorun
**An unattended AI development system: agents plan, build, test and review software from a written backlog.**
* **Core Highlights:** 473 work items and 500+ hours of run time across three projects; multi-agent roles by cost and risk; rules enforced by code; automatic context resets and recovery.
* **Tech Stack:** Python, Claude Code, Codex, Git hooks.
* 👉 **[Read the Full System Breakdown](./autorun/README.md)**

### 6. Funnel Engine (in development)
**A reusable commerce engine for direct-response sales: pages, checkout, one-click upsells, fulfillment, members area and ad tracking.**
* **Core Highlights:** Server-owned pricing, webhook inbox with database-level deduplication, 3D Secure and declined-card handling on upsells, and access that opens only after confirmed payment. Proven in Stripe test mode; not launched yet.
* **Tech Stack:** TypeScript, Next.js, Stripe, PostgreSQL, Drizzle, Payload CMS, Better Auth, Resend.
* 👉 **[Read the Full System Breakdown](./funnel-engine/README.md)**

### 7. Shopify listing to Medusa (in development)
**A product migration system that imports a Shopify catalog, rewrites copy with AI, and exports drafts to Medusa after human approval.**
* **Core Highlights:** Resumable import and export jobs, code-checked AI output, human edits that AI never overwrites, a review queue, and role-based access. Runs locally for now.
* **Tech Stack:** TypeScript, Next.js, Payload CMS, PostgreSQL.
* 👉 **[Read the Full System Breakdown](./shopify-listing-to-medusa/README.md)**

---

## 🔒 Code Review & Access
If you are a hiring manager or technical interviewer who wishes to inspect the raw source code or underlying database schemas for a hiring evaluation, I am happy to grant temporary GitHub read access or provide a repository walkthrough.

📧 **Contact:** via my application resume link.