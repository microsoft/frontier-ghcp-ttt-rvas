# Optional Feature Workbench contract

## Purpose

Review made-up CI results for one feature and help a person decide whether it's
ready to merge. This variant does not connect to a repository or CI service.

## Workbench data

| Field | Rule |
| --- | --- |
| `featureId` | Fixed to `FEAT-204` |
| `checks` | Read from `feature-workbench-sample.json` |
| `proposal` | `pass`, `hold`, or `rerun` |
| `reviewerDecision` | Set only by a person |
| `evidence` | Names the required checks and their observed results |

## Human actions

- Acknowledge a check result.
- Ask the agent for a merge recommendation.
- Record the final decision and rationale.

## Agent-callable capabilities

- Read the CI check list.
- List failed or missing required checks.
- Propose `pass`, `hold`, or `rerun`.

## Validation

- Every required check must be present.
- A `pass` proposal requires every required check to have status `passed`.
- A failed required check produces `hold`.
- The agent cannot set `reviewerDecision`.

## Boundary

Use only the supplied JSON. The workbench cannot merge code, trigger a
workflow, deploy software, or call an external system.
