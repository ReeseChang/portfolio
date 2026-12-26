# Autorun

**A system that lets AI agents build software from a written backlog, unattended, and prove what they did.**

You write a queue of work items, each with pass conditions. Autorun takes them one at a time. For each item it starts a fresh Claude Code session, has the work planned, built test-first and reviewed by separate agents, commits the result, and moves on. In the morning you read one page: what is done, what is blocked, what was decided without you, and what needs you.

**So far: 473 work items and 500+ hours of run time, including one run of 64 hours.**

![Finished queue: 15 items in a row](docs/queue-15-items.png)

*Right: 15 items finished back to back over 20 h 41 min, each with its start, end and context resets. Bottom: the runner's log.*

> The source is private. File names below show where each part lives in the private repo. A live walkthrough is available for hiring conversations; contact details are in my application or resume.

## Results so far

Counted from the runner's own logs, 7 October to 25 December 2026, across three projects, mainly [NexusBrain](../nexusbrain/README.md):

| | |
|---|---|
| Work items run to an end state | **473** |
| Done / blocked for a named reason | 437 / 36 |
| Total run time, added up per item | **500+ h** |
| Context resets, each followed by a resume | 215 |
| Typical (median) time per item, main project | 47 min |
| Longest run | 64 h, 60 items: 56 done, 4 blocked (about 14 h of it waiting) |
| Long waits (30+ min) in that run where the prompt cache stayed warm | 34 of 35 |
| Longest back-to-back stretch with every item done | 15 items, 20 h 41 min |
| Longest stretch with nothing typed by a person | 8 items, 11 h 14 min |

"Done" means committed with its pass conditions checked, or with an unmet one recorded. It does not mean deployed, or used by a customer.

## The idea

A good prompt helps one conversation. A clear scope, plus a system that enforces how the work is done, helps every item. So the effort goes into three things:

1. **The prompt and the backlog item do different jobs.** The prompt says *how to work* and is the same for every item. The backlog item says *what to build* and what counts as passing.
2. **Important rules are scripts, not reminders.** Agents forget instructions in long sessions. Hooks don't.
3. **"Blocked" and "not met" are valid endings.** A system that can't report failure will hide it.

## How it works

```mermaid
flowchart TD
    You["You: write items, set priorities"] --> Queue["Queue: todo.md + one file per item"]
    Queue --> Runner["Runner: plain Python, no AI, opens a fresh session per item"]
    Runner --> Orch["Orchestrator (Opus): splits the item into small phases, delegates, judges"]
    Orch <--> Split["Phase splitter (Sonnet): cuts bigger items into phases"]
    Orch <--> Build["Builder (Haiku): code and tests"]
    Orch <--> Review["Reviewer (Sonnet, or Opus when risky)"]
    Orch <--> Decide["Decider (Opus): answers in your place"]
    Orch --> Git["Git commit: the only proof of finished"]
    Git --> Report["Runner sees the commit, starts the next item, writes the morning report"]
```

- **The runner is not an AI.** Most of the job is waiting, and a script waits for free. It reads only a mark in a committed file, a status line, and the state of the terminal tab.
- **Work is cut to a size the builder can digest.** The orchestrator splits each item into small phases, or has a Sonnet helper, the phase splitter, do it. Each phase names the exact files and functions, the failing tests to turn green, and the behaviour that must not change.
- **The orchestrator never writes code or runs tests.** It hands work out and judges raw output, so its context stays small.
- **An agent saying "done" means nothing.** Only the mark in the committed to-do file counts.

## What the agent is told

Rules are split across files, so each agent loads only what it needs.

| File | Says | Loaded |
|---|---|---|
| `AGENTS.md` | The project's standing rules: who may do what, order of work, how to file bugs | Automatically, every session |
| `.autorun/prompt.md` | How to work **with nobody watching**: when to decide, when to stop, how to signal | Sent by the runner at the start of each item |
| Backlog item | What to build, pass conditions, limits | Opened by the agent at the start |
| `delegation.md` | Who does each job, and "when X happens, do Y" | Before starting any helper |
| `_CONTEXT.md` in a folder | Traps in that folder's code | Before editing or running code there |
| `session-closing` | How to finish, block, or close with a miss | Only when closing |

### The prompt

You don't write a prompt per item. You run `autorun --next 3`, and for each item the runner fills two blanks in `prompt.md` and sends it to a fresh session. It ends like this:

```
task:
implement todo {items} end to end
{spend}
```

`{items}` becomes the item number. `{spend}` says whether paid test runs are allowed. Everything above those lines is the unattended rules, for example:

- A question with a safe default: take the default, log it, keep going.
- Stop only for a step that can't be undone, spending that isn't approved, or something only you can do. Finish everything else first.
- Never end a turn without an alarm set, so a waiting agent always wakes up.
- Commit only the files changed for this item. The finish commit is the last action.

For a one-time instruction, use `autorun NB-12 --override "..."`. After a context reset, the runner sends the same prompt again and adds where to resume.

## What's in the box

| Part | What it solves | Where |
|---|---|---|
| **Start prompt** | An agent that stops to ask when nobody is there | `prompt.md` |
| **Project rules** | Explaining the project again every session | `AGENTS.md` |
| **Runner** | Runs the queue, follows dependencies, sends alerts, writes the report | `runner/` |
| **Midlog** | Losing the thread after a reset or crash | [How it works](#the-midlog-the-agents-memory-on-disk) |
| **Context cap** | Long sessions get dearer and worse | `hooks/context_guard.py` |
| **Cache warmth** | Waiting an hour makes the next turn cost full price | `hooks/wake_guard.py`, rules |
| **Usage limits** | A limit kills the run halfway | `runner/hooks/quota_guard.py`, `runner/aiquota.py` |
| **Done guard** | "Done" while a job or helper is still running | `hooks/done_guard.py` |
| **Heavy job launcher** | Parallel test runs freeze the Mac | `heavy_job.py` |
| **Agent roles** | The builder grading its own work | `agents/` |
| **Claude and Codex** | Two subscriptions, one workflow | `codex-workers.md` |
| **Bug filing** | One item growing into five | `bugs.md` |
| **Decision rules** | Stopping at 3 a.m. for a small question | `delegation.md` |
| **Closing process** | Quietly skipping an unmet condition | `session-closing`, `close_item.py` |
| **Secret checks** | Keys in logs or commits | `hooks/secret_mask.py`, `pre-commit` |
| **Steering** | A long queue drifting away from the goal | `steer.md`, `milestones.md` |
| **Lessons** | Repeating a mistake from an earlier session | `docs/memory/` |
| **Setup kit** | Starting a new project with all of this | `project-init/` |
| **Real examples** | What it looks like in use | `examples/nexusbrain/` |

## The parts, briefly

### Backlog items

Each item is one file: why, decision rules, pass conditions, dependencies, spending limit, files it may touch (five at most), and notes on what was surprising. Pass conditions are fixed before building, and an item may never edit the test that judges it.

### The to-do file

`todo.md` is the queue, in priority order. The runner reads the marks:

| Mark | Meaning |
|---|---|
| `[ ]` | Ready to start |
| `[~]` | In progress |
| `[x]` | Done |
| `[-]` | Blocked, with the reason |
| `[?]` | Waiting on you; the runner skips it |
| `[->]` | Deferred |

### Phase splitter, builder, reviewer, decider

The cheapest model that can do a job does it. Stronger models are kept for judgement and risk.

| Role | Claude | Codex | Limits |
|---|---|---|---|
| Orchestrator | Opus | Sol | No code edits, no tests |
| Phase splitter (`planner` in the rule files) | Sonnet, Opus if needed | Sol | Cuts one item into small phases, each with failing tests. Does not decide what to build |
| Builder | Haiku | Luna | One phase, only the files named |
| Reviewer | Sonnet | Sol | One pass, no fixing, must cite raw output |
| High-risk reviewer | Opus | Opus | Money, user data, sign-in, real-world actions |
| Decider | Opus | Opus | One question, one answer |

For high-risk work, an Opus reviewer lists the ways a reasonable fix could cause harm *before* anything is built, and each credible one becomes a failing test. One such list rejected the plan: one speed-up would have let the bot reply after staff pressed Pause.

### When something fails

Agents left alone tend to retry the same thing. These limits stop that:

- **Tests come first.** They are written from the pass conditions and must fail before any code is written.
- **Never retry an unchanged spec.** Each retry is cut smaller or made more exact.
- **Help goes up in steps.** After three failed tries a Sonnet reviewer finds the cause. If the builder still fails, Sonnet builds that one phase, then Opus.
- **Three review rounds at most.** A re-review checks only the earlier findings and the fix.
- **Two paid reruns per check at most,** and the fix must first pass offline on the failed run's saved files.
- **Raw output only.** The orchestrator accepts test output and diffs, never a helper's summary. A reviewer must end with what it was missing, and that is logged so the next request includes it.

### Claude and Codex together

One line in the project's `AGENTS.md` switches it:

```
codex: on
```

- **Off:** Claude fills every role.
- **On:** Codex plans, builds and does the first review. Claude keeps the high-risk review, the judging and the decider, so risky work is checked by a different company's model from the one that wrote it.
- `aiquota` shows what is left on both subscriptions.

### The midlog: the agent's memory on disk

Each item has one working log, `temp/<date> - <ID>-midlog.md`. A session can end at any moment: a context reset, a usage limit, a crash. The midlog is how the next session continues without redoing work.

- **Top: the `## Now` block.** Always current, and read first after any restart:
  - the current step and the next step
  - each running job: its ID, where its output goes, what to do with the result
  - each alarm: when it fires and what it is for
- **Below: the history.** Progress notes, read only when needed.
- **Updated as work happens:** at every job start, job finish and alarm change, not only before a reset. A crash loses little.
- **One writer.** Only the orchestrator writes it. A builder writes its own handover file, and the orchestrator copies its running jobs into the midlog.
- **Temporary.** The closing script deletes it. Anything worth keeping goes into the backlog item's notes first.

### Context cap and clearing

Every turn re-sends the whole conversation, so long sessions cost more and get less accurate. Each agent has a limit, counted in tokens, not percent. Main sessions have been cleared and resumed 215 times this way.

**Orchestrator: cleared at 150k tokens**

| Step | Who | What happens |
|---|---|---|
| 1 | Hook | Reads the real token count after every tool call. Over 150k, it tells the agent to wrap up |
| 2 | Agent | Finishes the current step and starts nothing new |
| 3 | Agent | Checks that the midlog's `## Now` block is current |
| 4 | Agent | Notes when each alarm would fire, then cancels them |
| 5 | Agent | Writes `ready-clear: alarms 22:10:00` in its status file and ends its turn |
| 6 | Runner | Waits until the turn has really ended, then sends `/clear` |
| 7 | Runner | Checks that the session ID changed, so it knows the clear worked |
| 8 | Runner | Sends the start prompt again, plus: read `## Now` first, don't redo finished work, set these alarms again |
| 9 | New session | Checks each background job itself, because a job may have finished during the clear |

**When clearing goes wrong**

- **Full again within 20 minutes:** the runner doesn't clear. It pauses the item and alerts you, because the work is too big and clearing again won't help.
- **The turn never ends, or the session doesn't reset:** the item is paused and you get an alert.
- **The agent was also waiting for your answer:** the question is put back after the clear, so it isn't lost.

**Builder: replaced at 90k tokens**

A builder is not cleared. It is replaced:

1. The hook tells it to finish the current edit and start no new job.
2. It writes a handover file: what is done, what is next, which functions to read, the last test result, and every running job.
3. It ends with `HANDOFF: <path>`. The orchestrator stops it and starts a new builder from that file. Running jobs carry on.
4. If the new builder fills up within 15 turns, it ends with `HANDOFF-CHURN` instead, and the orchestrator must split the work smaller.

### Keeping the cache warm

A warm cache makes re-reading the conversation cheap. It lasts 1 hour for the main agent and 5 minutes for helpers.

- The main agent sets a 50-minute alarm while it waits. Helpers wait in 3-minute steps.
- A hook blocks the end of a turn once if a job is running and no alarm is set.
- Measured after 55 minutes of waiting: 170,366 tokens read from cache, 156 rewritten.
- In the 64-hour run, the cache was still warm after 34 of 35 long waits. One item waited overnight, waking about every 50 minutes.

### Bugs: urgent or not

An agent that finds a bug outside its item **files it with evidence and does not fix it**.

| Class | Meaning | Rule |
|---|---|---|
| **A** | Real harm, such as a false "you're booked" | Urgent. Zero tolerance |
| **B** | The user didn't get the result they came for | Urgent only above a set rate, twice in a row |
| **C** | Clumsy, but recovered | Counted |
| **T** | Fault in a test tool | Doesn't block the product |

Every bug goes in `bugs.md`. Only urgent ones also get a line in `todo.md`.

### Steering

Finishing items is not the same as getting closer to the goal. In a separate session, `steer.md` checks how many of the last 10 closed items moved a milestone, then proposes up to seven queue changes, each with its reason, cost and how to undo it. Nothing changes until you say "apply". It has been used for one cycle so far.

### Decide, or ask?

The test is whether it can be undone.

| Situation | What happens |
|---|---|
| Can be undone, sensible default exists | The agent decides and logs it in `decisions.md`, **with how to reverse it** |
| Would otherwise wait for you | The decider agent picks an option |
| Deletes data, deploys, spends unapproved money, needs your account | Only you: `needs-user:` or `decision:`, after everything else is finished |

The runner rejects a `decision:` that has no proof the decider was asked.

## Try it

These commands need access to the private repo.

**Preview only.** No AI starts and nothing is spent. Needs Python 3.11+ from Homebrew and [Herdr](https://herdr.dev):

```sh
examples/make-demo.sh      # makes ./demo with two linked items and shows what a run would do
```

**For real.** Also needs macOS, Claude Code on a subscription, `jq`, and optionally Codex:

```sh
./install.sh --dry-run     # see what it links
./install.sh               # links only; skips anything that already exists
```

Then add the hooks to your settings (hooks/README.md, steps 2 to 4) and run this in a Herdr pane inside a project made with the kit:

```sh
autorun --next 3 --dry-run # preview
autorun --next 3           # go; paid test runs stay off unless you add --spend-ok
autorun --watch            # live queue
autorun --report           # morning report
```

Agents run in Claude Code's auto mode, commit to the current branch, and use your subscription. Start with a throwaway project.

**Tests:** `python3 -m pytest` runs 847 tests in about 2.5 minutes.

## Limits

- **One item at a time per project, by design.** It keeps changes from colliding and suits a single laptop. If an item stops to wait for you, the next one starts.
- **Some rules are still only instructions.** Spending limits and "the orchestrator doesn't write code" rely on the agent following them.
- **With Codex off, reviewers and builders share a model family,** so they can share blind spots.
- **A stuck permission prompt goes cold.** The runner alerts you after 5 minutes, but the agent can't set an alarm while the prompt is open, so its cache expires after an hour.
- **Guards fail open.** A broken hook stays silent instead of stopping work.
- **It depends on other tools.** A change to Claude Code's screens or log format can break a guard.
- **Built for one person on one Mac.** A team would need a branch per item, pull requests and shared reporting.
