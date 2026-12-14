# Task board canvas contract

## Purpose

Track made-up work items until a reviewer can check each item's evidence and decide whether it's ready.

## Board data

| Field | Type | Rule |
| --- | --- | --- |
| `id` | string | Fixed ID; can't be changed |
| `item` | string | Short work-item name |
| `status` | enum | `planned`, `in-progress`, `review`, or `ready` |
| `reviewFlag` | boolean | Set when a reviewer must inspect the item |
| `evidence` | string | Required before status can become `ready` |

## Human actions

1. Add evidence to one named item.
2. Set the status of one named item.
3. Set or clear the review flag on one named item.

## Agent-callable capabilities

1. Read the current board.
2. Update the status of one named item.
3. List items whose review flag is set.

## Validation

- Reject an item ID that is not present.
- Reject a status outside the allowed set.
- Reject `ready` when evidence is empty.
- Change nothing when an action is rejected.
- Name the failed rule in every rejection message.
- Status order is not enforced. Any allowed status can replace any other.

## Boundary

- Data: made-up items from `prepared-items.json`.
- External systems: none.
- External writes: none.
- Dependencies: review any generated package before use.
- Lifetime: training only. Delete the canvas after the lab.
