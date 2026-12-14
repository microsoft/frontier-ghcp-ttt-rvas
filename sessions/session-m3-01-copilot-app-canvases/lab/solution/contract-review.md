# Contract review: worked answers

Answers to the Part 1 questions for `starter/canvas-contract.md`. Other answers are fine if you can point to the contract line behind them.

## 1. Which human actions have no matching agent capability?

**Add evidence** and **set or clear the review flag.** Only a person can do these.

This is deliberate for evidence. If the agent could add evidence, it could also unlock `ready` on its own, and the evidence rule would no longer require a person.

## 2. Which prepared item will the evidence rule reject?

**`DOC-101`.** Its `evidence` is empty, so a move to `ready` fails. A person must add evidence in the panel before the agent or a person can retry.

`WEB-318` and `API-204` already have evidence.

## 3. What does the contract not enforce?

**Status order.** `DOC-101` can go from `planned` straight to `ready` once it has evidence, and a `ready` item can go back to `planned`.

The lab keeps it that way so it can focus on the evidence rule. On a real board, you would probably require `review` before `ready`. That needs one more validation rule and one more planned rejection.

## 4. Which capability would you refuse to add?

Any of these is a good answer:

- **Add evidence** for the agent, for the reason in answer 1.
- **Delete item**, because a delete can't be undone from the panel.
- **Sync to an issue tracker**, because the issue tracker owns that data, not the canvas, and the contract allows no external writes.
- A broad **manage board** capability, because it hides several changes behind one call.
