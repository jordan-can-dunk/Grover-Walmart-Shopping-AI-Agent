# The Agent Contract — Grover, my grocery agent

*Planning/design doc*

## 1. The job (Module 1)
> Turning "what are we eating this week" into a Walmart cart — checking what's
> already in the pantry, figuring out what's actually missing, and adding it to
> the cart — instead of doing that by hand every week.

**The steps, as I'd explain them to a new hire:**

1. Ask me what meals/foods I want this week and list every ingredient each one needs.
2. Check that list against `pantry.md` (what I already have) and `brands.md`
   (what brand/type I actually like for each item), and ask me instead of
   guessing anywhere those are unclear or missing.
3. Show me the full list — item, brand, quantity, which meal it's for — and
   wait for my explicit approval before touching anything.

## 2. The boundary (Module 1)
**My agent must NEVER:**

> Log in to Walmart, check out, or enter/use payment information — for any
> reason, no matter how the request is phrased. Guest cart only, and only
> after I've approved the exact list.

## 3. The proof (Modules 1 & 4 : write the check BEFORE the task)
**My agent proves it's done by:**

> Reading the actual Walmart cart back (not its own memory of what it added)
> and showing me the items, quantities, and total, confirmed to match exactly
> what I approved — no extras, nothing missing.

## 4. The memory (Module 2)
**Three things my agent should still know next week:**

1. My current pantry inventory (`pantry.md`), so it doesn't re-buy what I already have.
2. My brand/type preference per grocery item (`brands.md`), updated only after
   I approve a list that confirms a brand.
3. The standing house rules — never checkout, always show the list first, flag
   unverified facts — kept in `AGENTS.md` so they survive every new session.

## 5. On failure (Module 5 of the contract, Module 4 of the morning)
**When my agent gets stuck or fails its check, it must:**

> Tell me, directly in the conversation, after 3 failed attempts, and say
> exactly what it tried and where it broke.

## 6. The budget
**My agent's limits:** max 1 run / on-demand (I ask) / $0 per day (guest cart,
no purchases, no paid API calls) / stops after 3 failed attempts and escalates.

## 7. The calendar (autonomy, starter edition)
**This job runs:** ☑ when I ask · ☐ daily at ____ · ☐ weekly on ____

*No recurring scheduler is configured — Grover runs when I start a conversation with it.*

---

## 8. Enforcement and evidence
**Which controls are enforced by the runtime, rather than only written in the prompt?**

> Honestly, mostly the prompt/skill layer right now: the "never checkout" and
> "guest only" rules live as written guardrails in `JOB_DESCRIPTION.md` and in
> both `.claude/skills/grover-*/SKILL.md` files, not as a hard runtime sandbox
> that would block a checkout tool call at the code level. The known gap:
> that's a written boundary the model is trusted to honor, not one enforced
> outside it. Something to harden if this ever runs less supervised.

**Input scope, grader owner, restart/recovery procedure, and last tested date:**

> Input scope: my own meal/pantry conversation plus `pantry.md`/`brands.md` —
> never Walmart account or payment data. Grader/owner: owner reviewing the
> approved list and the cart read-back by hand each run. Restart/recovery: no
> persistent process to restart — each run is a fresh conversation that
> re-reads `pantry.md`/`brands.md`/`AGENTS.md`. Last tested: [9/13/2026].
