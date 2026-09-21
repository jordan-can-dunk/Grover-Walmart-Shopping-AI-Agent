# Grover — my grocery agent

Grover is a small AI agent I built to turn "what are we eating this week" into
a ready-to-review Walmart cart — checking my pantry first, remembering the
brands I actually like, and never buying anything or spending a cent without
my sign-off.

I built it at **KCDC 2026's "Build Your First Agent Workflow" workshop**,
guided by Heather Wilde, using Claude Code
as the agent. This repo holds Grover's actual configuration — job
description, memory, and skills.

## What Grover can do

1. **Talk through the week's meals with me** — what I want to cook, not a fixed recipe format.
2. **Check my pantry** (`pantry.md`) and subtract what I already have, asking me instead of guessing when a quantity is vague.
3. **Build a shopping list** with the brand I actually buy for each item (`brands.md`), or flag `[NO BRAND ON FILE]` / `[CHEAPEST]` when there isn't one or I asked for the cheapest option.
4. **Show me the full list and stop** — nothing happens until I approve it, and I can edit anything, including brands.
5. **Add exactly the approved items to my Walmart cart as a guest** — never logging in, never touching payment.
6. **Read the cart back and prove it** — items, quantities, prices, and total, checked against what I approved, not just claimed.

What it will **never** do: log in to Walmart, check out, place an order, or
enter payment info. Adding to the cart is the last automated step, always —
see [`JOB_DESCRIPTION.md`](JOB_DESCRIPTION.md) for the full rule set.

## How I built it

The workshop teaches five ideas, one at a time. I applied each one directly
to Grover instead of the shared generic exercise, so each lesson below left
behind a real piece of this repo:

| Lesson | What it taught | What it produced |
|---|---|---|
| A job, a boundary, a check | Define the task, the one thing the agent must never do, and a check that can visibly fail | [`JOB_DESCRIPTION.md`](JOB_DESCRIPTION.md), [`AGENT_CONTRACT.md`](AGENT_CONTRACT.md) |
| Memory | Persist facts across sessions so a fresh conversation still knows the rules | [`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md), [`memory.md`](memory.md) |
| Skills + tools | Turn a repeatable procedure into an invocable, guarded skill | [`.claude/skills/grover-grocery-list/`](.claude/skills/grover-grocery-list/SKILL.md), [`.claude/skills/grover-cart-add/`](.claude/skills/grover-cart-add/SKILL.md) |
| Bounded loops | Write the stopping rule *before* building the loop, instead of trusting the model to know when to quit | [`LOOP_CRITERION.md`](LOOP_CRITERION.md), and the "3 attempts then SKIP" rule inside `grover-cart-add` |
| Team roles | When splitting work across worker/reviewer/lead roles helps vs. adds overhead | Not used in Grover — a single agent with a mandatory human approval gate covers this job better than a multi-agent review would |

This repo is trimmed down to just Grover's own files — the workshop's
generic shared exercises, fixture graders, and curriculum docs (which I
worked through separately) aren't included here.

## How Grover works

Grover has no server, database, or scheduler — it's a set of instruction
files an agent (Claude Code) reads at the start of a conversation, plus two
skills it invokes at the right moments:

```
Conversation about this week's meals
        │
        ▼
.claude/skills/grover-grocery-list
  reads pantry.md  → what do I already have?
  reads brands.md  → what brand do I actually buy?
  builds the list, flags [NO BRAND ON FILE] / [CHEAPEST] / [UNKNOWN]
        │
        ▼
   STOP — show the full list, wait for my explicit approval
        │  (I can edit items, quantities, or brands here)
        ▼
.claude/skills/grover-cart-add
  guest cart only, never logs in
  searches for each approved item, up to 3 attempts, skips (never substitutes)
  anything it can't match with confidence
        │
        ▼
   Reads the actual cart back and reports items, prices, total
   — proof of done, or an honest report of what broke
```

**Why it's split into two skills, not one:** the boundary between "decide what
to buy" and "spend money" is exactly where I want a mandatory human check.
Each skill is scoped to one procedure with its own guard rules, and the
boundary rule (never checkout, never pay) is enforced by never giving the
cart-add skill a reason to run before I've approved a list.

**Persistent memory:** `AGENTS.md` is my project instruction file; `CLAUDE.md`
imports it plus `memory.md` so a brand-new Claude Code session — with zero
prior conversation — still knows Grover's job, its boundary, and where to
find the pantry and brand files, instead of me re-explaining it every week.

**Bounded retries:** both skills cap themselves at 3 attempts per item/task
and then stop and report, rather than looping indefinitely or guessing to
force a "done" state. See [`LOOP_CRITERION.md`](LOOP_CRITERION.md) for the
criterion I wrote before building the cart-add skill.

## Guardrails, in Grover's own words

From [`JOB_DESCRIPTION.md`](JOB_DESCRIPTION.md):

- Never place an order, check out, or enter/use payment information — ever.
- Never add anything to the cart before I've approved the list.
- Never substitute a brand/item, change a quantity, or add anything not on the approved list without asking first.
- Never assume a pantry item is fully stocked without asking, if the quantity is unclear.
- Never log in to Walmart, for any reason — always guest, always.
- Never invent facts it can't verify (price, stock, pantry amount) — flag `[UNVERIFIED]` instead.

## Repo layout

- [`AGENTS.md`](AGENTS.md) / [`CLAUDE.md`](CLAUDE.md) / [`memory.md`](memory.md) — standing instructions and remembered facts, read automatically every session
- [`JOB_DESCRIPTION.md`](JOB_DESCRIPTION.md) — Grover's job, steps, and boundary
- [`AGENT_CONTRACT.md`](AGENT_CONTRACT.md) — a one-page design contract (job, boundary, proof, memory, failure plan, budget), filled in by hand before I built the skills
- [`LOOP_CRITERION.md`](LOOP_CRITERION.md) — the stopping rule I wrote before building the cart-adding retry logic
- [`.claude/skills/grover-grocery-list/`](.claude/skills/grover-grocery-list/SKILL.md) and [`.claude/skills/grover-cart-add/`](.claude/skills/grover-cart-add/SKILL.md) — the two skills that do the actual work
- `pantry.md` / `brands.md` — my actual pantry stock and brand preferences (real data, kept intentionally — Grover reads these every run)

Note: `AGENT_CONTRACT.md` and `LOOP_CRITERION.md` aren't loaded by the agent
at runtime — they're design docs, kept here as a record of the thinking
behind the rules that *are* live, in `JOB_DESCRIPTION.md` and the two
`SKILL.md` files.

## Running Grover

Grover isn't a standalone program — it's a working agreement for an AI coding
agent. To use it:

1. Install [Claude Code](https://code.claude.com/docs/en/setup) and open this folder.
2. Start a conversation and say what you want to eat this week (or ask
   Grover to plan meals / build a grocery list). It reads `AGENTS.md`,
   `pantry.md`, and `brands.md` automatically and invokes
   `grover-grocery-list`.
3. Review the list it shows you and approve it (edit anything first if you want).
4. Ask it to add the approved list to the cart. It invokes `grover-cart-add`,
   works as a Walmart guest, and reports back the cart contents and total.
5. You log in to Walmart yourself, separately, if you want the cart to persist or to check out.

## Credits

Designed and built during Heather Wilde's "Build Your First Agent Workflow"
workshop at KCDC 2026. The workshop's methodology (job → boundary → memory →
skill → bounded loop) shaped how Grover is structured; Grover's specific job
description, memory, and skills are my own work.
