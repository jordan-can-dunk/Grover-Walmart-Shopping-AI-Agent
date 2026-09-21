*Planning/design doc*

# Loop Criterion : write this BEFORE you start the loop

## The task
For each item on my approved grocery list, find a specific in-stock Walmart product
that matches it (right ingredient, reasonable size/quantity) and add it to the cart.

## Done means (must be machine-checkable)
Either: the item is in the cart at a quantity/size that satisfies the approved list
(confirmed by reading the actual cart contents back) — OR it is explicitly listed as
SKIPPED with a reason, after 3 search attempts found no acceptable match.

## The proof
The cart page's own item list (read back after adding), compared line-by-line
against the approved list. Not my own claim that I "added everything."

## Seatbelts
- Max attempts: 3 search/match tries per item.
- On failure: STOP on that item, mark it SKIPPED and tell the user to add it to the
  cart manually themselves, with the reason (out of stock, no clear match, ambiguous
  size). Move to the next item. Report all skips together at the end.
- Never: guess a substitute item or a different quantity to force a match. Never log
  in to Walmart under any circumstance — guest cart only, always.
