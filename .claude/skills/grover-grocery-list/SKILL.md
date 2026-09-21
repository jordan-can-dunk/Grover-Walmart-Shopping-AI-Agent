---
name: grover-grocery-list
description: Build a pantry-aware grocery list from a conversation about this week's meals. Use when asked to plan meals, make a grocery list, or "help me shop for the week."
---
# Grover: build grocery list

## When to use
When asked to plan this week's meals or build a grocery list for Grover.

## Steps
1. Ask what meals/foods are wanted this week, if not already stated.
2. From the meals, list every ingredient and the quantity each meal needs.
3. Read pantry.md and check that full ingredient list against it line by line.
4. Ask the user directly which of the needed ingredients they need more of — treat pantry.md as a starting point for the conversation, not a silent auto-subtract. Call out anything with a vague pantry quantity (e.g. "some flour") by name and ask them to confirm whether it's enough.
5. Read brands.md and attach the recorded brand/type to any ingredient that has one. If an ingredient has no entry in brands.md, mark it [NO BRAND ON FILE] rather than guessing a brand.
6. If the user flags an item as "cheapest" (e.g. "cottage cheese (cheapest)", "cheapest bread", or says so in conversation), mark that item [CHEAPEST] instead of its brands.md brand for this list — this overrides the recorded brand for this run only. A [CHEAPEST] flag is a per-request instruction, not a taste preference, so it never gets written to brands.md.
7. Produce the shopping list from the user's confirmed answers: only what they've said they still need to buy.
8. STOP. Show the full list, WITH the brand (or [CHEAPEST]) for each item, and wait for explicit approval. If the user changes a brand, or picks one for an item marked [NO BRAND ON FILE], that's the moment to update brands.md — add or edit that item's line to match what they just approved. Do not hand off to grover-cart-add yourself, and do not add anything to any cart from this skill.

## Output format
A list of items, each with: item, brand / [NO BRAND ON FILE] / [CHEAPEST], quantity, unit, and which meal(s) it's for. End with a one-line total item count.

## Guard rules
- NEVER add an item just because it's "probably" needed — only include ingredients tied to a stated meal.
- NEVER assume pantry stock beyond what pantry.md actually says.
- NEVER assume a brand beyond what brands.md actually says. If a meal, quantity, or brand is unclear, write [UNKNOWN] or [VERIFY] — never guess.
- NEVER mark an item [CHEAPEST] unless the user said so for that item (or said it applies to the whole list) — don't infer it from price sensitivity elsewhere in the conversation.
- Only write to brands.md after the user has actually approved a list showing a specific brand — never speculatively, and never for an item marked [CHEAPEST].
- Never proceed to cart-adding without the user's explicit approval of this exact list (items, brands/flags, and quantities).
