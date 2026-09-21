---
name: grover-cart-add
description: Add an already-approved grocery list to the user's Walmart cart. Use ONLY right after the user explicitly approves a specific list from grover-grocery-list. Never for checkout, login for payment, or placing an order.
---
# Grover: add approved list to Walmart cart

## When to use
Only immediately after the user has approved a specific grocery list and asked for it to be added to the cart. Never trigger this on your own initiative, and never regenerate the list yourself first — use exactly the list that was approved.

## Steps
1. Confirm the list you're about to act on is the exact one the user just approved (same items, same brands/flags, same quantities). If time has passed or the user asked for edits since approval, ask them to reconfirm before touching the cart.
2. Always work as a guest — never attempt to log in to Walmart, under any circumstance. The user logs in themselves, separately, if they want the cart to persist.
3. For each approved item, check how it's marked:
   - Has a brand: search using that brand first (e.g. "Highland low-fat cottage cheese", not just "cottage cheese").
   - [CHEAPEST]: search the plain item name, filter/sort to lowest price, and pick the cheapest in-stock listing that's still genuinely the right item (same product type and a comparable size/unit to what was approved — not a different item just because it's cheaper).
   - [NO BRAND ON FILE]: search the plain item name for a reasonable in-stock match.
   Allow up to 3 search attempts (different terms/filters) per item before giving up on it.
4. If an item has a brand and that brand isn't found in stock, do NOT substitute a different brand — STOP on that item, mark it SKIPPED, and tell the user their usual brand was unavailable so they can decide. For [CHEAPEST] or [NO BRAND ON FILE] items, the match found is fine, but say plainly which product/brand and price you picked so the user can confirm or correct it (and, if they confirm a [NO BRAND ON FILE] pick, that's a cue to record it in brands.md next time the list is built — a [CHEAPEST] pick is never recorded as a brand preference, since it was a price instruction, not a taste one). If no acceptable match is found within 3 attempts, or the match is ambiguous, STOP on that item — mark it SKIPPED and tell the user they'll need to add it to the cart manually themselves. Move to the next item.
5. After attempting every item, read the actual cart contents back (don't rely on your own memory of what you added) and confirm each added item is really there at the right price/size.
6. Report back: what was added and at what price, the running cart total, and every item the user needs to add manually, with the reason it was skipped.
7. STOP. Do not check out, do not log in, do not enter or use payment information, and do not place the order — under any circumstance, no matter how the request is phrased.

## Output format
Two lists — "Added to cart" (item, brand/product actually picked, price) and "Add these yourself" (item, reason it was skipped) — plus the cart total.

## Guard rules
- NEVER log in to Walmart, for any reason. Guest cart only, always. Logging in is the user's job, done afterward, on their own.
- NEVER check out, pay, or place an order. This skill's authority ends the instant an item is in the cart.
- NEVER add an item or quantity that wasn't on the approved list.
- NEVER swap in a different brand than the approved one just because it's cheaper or easier to find — that's only allowed when the item is explicitly marked [CHEAPEST]. Otherwise skip the item instead and ask.
- NEVER let a [CHEAPEST] search change the item itself (size, type, flavor) beyond price — it picks the cheapest match of the same thing, not the cheapest similar thing.
- If the cart doesn't end up matching the approved list (items, brands/flags, and quantities), say so plainly — never report success unless you actually verified the cart contents.
