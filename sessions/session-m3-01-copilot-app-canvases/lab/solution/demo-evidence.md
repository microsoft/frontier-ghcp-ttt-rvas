# Prepared demo record

A worked record of the lab's changes on the lab board. Use it when the live canvas isn't available, and say that it's prepared.

Data: `starter/prepared-items.json`. External systems: none.

## Accepted change 1: person, panel control

- Item: `WEB-318`
- Before: `review`
- After: `ready`
- Evidence already present: `preview://empty-state`

## Accepted change 2: agent capability

- Request: "Move API-204 from in-progress to review. Change only that item."
- Item: `API-204`
- Before: `in-progress`
- After: `review`
- Other items changed: none

## Rejection through the agent

- Request: "Move DOC-101 to ready."
- Result: `Rejected: evidence is required before ready`
- `DOC-101` after: `planned`

## Rejection through the panel

- Action: set `DOC-101` to `ready` with the status control
- Result: the same evidence rule rejects the change
- `DOC-101` after: `planned`

## Recovery

1. A person adds `docs://operator-guide-review` to `DOC-101` in the panel. The agent has no capability to add evidence.
2. The agent retries "Move DOC-101 to ready."
3. Result: accepted. `DOC-101` is `ready`.

The evidence rule is unchanged. The final board matches `final-state.json`.
