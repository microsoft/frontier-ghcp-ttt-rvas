# Session M3-01 lab: Review a canvas contract and build the canvas

## Objective

Check a one-page spec, the **contract**, for a small task board with three made-up work items. Then ask the Copilot app to build the board as a canvas. You and Copilot each change one item. Then try to mark an item `ready` without proof of work (the `evidence` field), in the panel and through Copilot. **Both must refuse.** Add the proof and try again.

You need the Copilot app and `/create-canvas`. Use only the made-up data supplied. Canvas extensions are new, so check the [current docs](https://docs.github.com/en/copilot/how-tos/github-copilot-app/working-with-canvas-extensions) if a step differs from what you see.

## Deliverables

1. Your answers to the four contract review questions.
2. The generated extension location and scope.
3. A record of two accepted changes, the two refusals (panel and Copilot), and the fix.
4. A final board that matches `solution/final-state.json`.

## Setup

Open `starter/canvas-contract.md` and `starter/prepared-items.json`. Copy them to a working folder if you don't want to edit the starter files.

**Optional:** the starter has hand-built JavaScript that encodes the contract rules, with tests. It doesn't test Copilot or your canvas. If you have Node.js 18 or later, run it from the repository root:

```bash
cd sessions/session-m3-01-copilot-app-canvases/lab/starter
npm test
```

Expected result: `tests 4`, `pass 4`, `fail 0`.

## Time plan

| Part | Work | Time |
| --- | --- | --- |
| 1 | Review the contract | 20 min |
| 2 | Create the canvas | 30 min |
| 3 | Make two accepted changes | 20 min |
| 4 | Test the refusal in the panel and through Copilot, then fix | 30 min |
| 5 | Swap, inspect, and clean up | 20 min |

## Part 1: Review the contract (20 minutes)

Read `canvas-contract.md` and `prepared-items.json`. Write short answers to these questions:

1. Which human actions have no matching agent capability? Why might that be deliberate?
2. Which prepared item will the evidence rule reject? What must happen before it can move to `ready`?
3. What does the contract **not** enforce? Would you add a rule for it?
4. Which capability would you refuse to add, and why?

Then pick **repository scope** (`.github/extensions`) if you can create files there. Otherwise pick **user scope** (`~/.copilot/extensions`).

**Checkpoint 1:** A peer can explain the contract from the document alone. Compare your answers with `solution/contract-review.md`.

## Part 2: Create the canvas (30 minutes)

First, see what already exists. In the app sidebar, click **Customize**, then **Browse**, and select **Canvas** in the dropdown. Note one canvas that comes with a plugin. Don't install anything for this lab.

Open a Copilot app session and run:

```text
/create-canvas

Create a task board canvas from @prepared-items.json.
Use the contract in @canvas-contract.md.
People can add evidence, set the status of one item, and set or clear its review flag.
Copilot can read the board, update the status of one named item, and list flagged items.
Copilot cannot add evidence.
Reject unknown items or statuses. Require evidence before ready, for people and for Copilot.
Do not connect external systems.
```

Choose the scope you picked in Part 1.

Find the generated directory (`.github/extensions/<name>/` or `~/.copilot/extensions/<name>/`). Expect a `package.json`, a main file such as `extension.mjs`, and maybe a JSON file with the board's saved data. **The exact layout can differ**, so write down what you see.

Read the main file. Find the board's data fields, the panel controls, and the actions Copilot can call. Check `package.json` for dependencies you didn't ask for. Ask Copilot to remove anything outside the contract.

**Checkpoint 2:** The canvas shows all three prepared items, the controls the contract lists, and no extra capability.

## Part 3: Make two accepted changes (20 minutes)

**Change A, person.** Use the panel control to move `WEB-318` from `review` to `ready`. It succeeds because the item already has evidence.

**Change B, agent.** Ask Copilot:

```text
Move API-204 from in-progress to review. Change only that item.
```

Check that:

- `WEB-318` is `ready`;
- `API-204` is `review`;
- `DOC-101` is still `planned`;
- the panel and Copilot's response agree.

**Checkpoint 3:** You and Copilot each changed one item on the same board, and nothing else moved.

## Part 4: Test the refusal in the panel and through Copilot, then fix (30 minutes)

**Through Copilot.** Ask Copilot:

```text
Move DOC-101 to ready.
```

The change must be rejected with a message that names the evidence rule, for example `Rejected: evidence is required before ready`. Your canvas may word it differently. `DOC-101` stays `planned`.

**In the panel.** Use the status control to set `DOC-101` to `ready`. The same rule must reject it.

If either one accepts the change, stop. Ask Copilot to add the evidence rule where it's missing, then repeat both tests. **A rule that works in only one place is a bug.**

**Fix.** Add this evidence to `DOC-101` in the panel:

```text
docs://operator-guide-review
```

Then ask Copilot to retry `Move DOC-101 to ready.` It succeeds.

Record, for each test, the item's status before, the rejection message, the evidence you added, and the final status. `solution/demo-evidence.md` shows one way to write it.

**Checkpoint 4:** The panel and Copilot both refused the change, a person supplied the evidence, and the rule is unchanged.

## Part 5: Swap, inspect, and clean up (20 minutes)

Swap canvases with another group. Inspect:

- extension location and scope;
- data fields and starting values;
- panel controls;
- actions Copilot can call;
- your change record;
- dependencies and saved data files.

Fix contract mismatches, then compare the final board with `solution/final-state.json`.

When you're done, **delete the extension directory** you found in Part 2. The contract makes the canvas training-only.

**Checkpoint 5:** Another person can name the scope, the contract, both accepted changes, and both refusals with the fix.

## Troubleshooting

| Issue | Response |
| --- | --- |
| Repository scope is blocked | Use user scope. |
| Generated actions exceed the contract | Remove them before testing. |
| The panel and Copilot's response disagree | Stop and open the saved data file in the extension directory. |
| `ready` is accepted without evidence | Add the rule where it's missing and rerun Part 4. |
| `npm test` fails before any edits | Restore the starter files, or skip the optional tests. |

## Optional variant: Feature Workbench

Skip it unless you finish early or your trainer assigns it. It's a paper exercise. You don't build a second canvas.

1. Open `starter/feature-workbench-contract.md`.
2. Read the made-up CI results in `starter/feature-workbench-sample.json`.
3. Decide whether `FEAT-204` is ready to merge.
4. Name the required check that blocks the decision.
5. Compare your review with `solution/feature-workbench-solution.md` and `solution/feature-workbench-final-state.json`.

In the contract, the agent may propose `pass`, `hold`, or `rerun`, but only a person records the final decision. Don't connect a live CI system, merge code, or trigger deployment.
