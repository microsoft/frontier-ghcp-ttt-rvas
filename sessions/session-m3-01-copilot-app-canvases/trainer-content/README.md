# Session M3-01: Trainer guide

**Teaching time:** 60 minutes

**Lab handoff:** `../lab/README.md`

## Teaching goal

Teach learners to read a canvas contract critically and check generated code against it. Show one rule rejected through both the panel and the agent, then recover without changing the rule.

## Preparation

1. **A week before:** check with the customer that learners can sign in to the Copilot app and see `/create-canvas`. There is no learner fallback without it.
2. Do one full dry run of the lab on the same setup learners will use. Generated canvases vary, so note what yours looks like.
3. Decide on repository scope (`.github/extensions`) or user scope.
4. Open `../lab/starter/prepared-items.json` and `../lab/starter/canvas-contract.md`.
5. Keep `../lab/solution/demo-evidence.md` open in case the live run is slow or blocked.

## One-hour plan

| Time | Segment | What learners show |
| --- | --- | --- |
| 0:00 to 0:03 | Outcome | Deliverables understood |
| 0:03 to 0:08 | Choose the right customization | Canvas decision explained |
| 0:08 to 0:16 | Terms and boundaries | Canvas, plugin, capability defined |
| 0:16 to 0:24 | Contract and generated files | Data, actions, capabilities, validation |
| 0:24 to 0:28 | Capabilities and validation | Limits on what the agent can do |
| 0:28 to 0:40 | Prompt and live or prepared demo | Two accepted changes |
| 0:40 to 0:46 | Refusals in the panel and through Copilot, and the fix | Rule preserved through recovery |
| 0:46 to 0:50 | Generated extension review | Keep, revise, or remove |
| 0:50 to 0:56 | Pros, cons, and limits | Canvas-or-chat choice |
| 0:56 to 1:00 | Lab handoff | Roles and checkpoints clear |

## 0:00 to 0:03: Outcome

Frame the session: "We are designing one board that people and Copilot share. Judge it by its visible behavior, not by a polished chat response."

Show the deliverables and say whether you'll run the live or prepared demo.

## 0:03 to 0:08: Choose the right customization

Use the decision table from the slides:

- instructions state conventions;
- a skill describes a repeatable procedure;
- a custom agent supplies specialist behavior;
- an MCP server connects tools or data;
- a canvas gives people and an agent one panel to work in;
- a plugin can package a canvas with other customizations.

Tie back to M3-03 to M3-05: a skill gives know-how, a custom agent gives a role, an MCP server connects outside tools. A canvas gives you and the agent one panel to work in.

Use a canvas when the data must stay visible across several actions, or when someone else takes over. Stay in chat for a short answer or one draft.

**Checkpoint:** Ask, "What breaks if this stays in chat?" A good answer names lost visibility, direct control, or saved data for the next person.

## 0:08 to 0:16: Terms and boundaries

Define four terms, using the slides:

- **Canvas extension:** a shared, interactive panel in the Copilot app for one piece of work.
- **Human action:** a control in the panel.
- **Agent-callable capability:** a named action the agent can call on the canvas. Copilot generates capabilities from your prompt. You can ask it to add, remove, or revise them.
- **Plugin:** a package that can ship a canvas with skills or MCP servers. Show **Customize → Browse**, select **Canvas** in the dropdown, and point out a canvas that needs a plugin. Plugins get their own session in M3-06.

Then state the boundaries. The capabilities are everything the agent can do on that canvas, so the contract lists only what's needed. A canvas doesn't own the data; the issue tracker or other source system does. Generated code and dependencies need review.

**Checkpoint:** Ask, "Which capability would you refuse to expose, and why?"

## 0:16 to 0:24: Contract and generated files

Open `../lab/starter/canvas-contract.md`. Learners review this contract in the lab; they don't write one. Walk through it:

1. **Data:** `id`, `item`, `status`, `reviewFlag`, and `evidence`.
2. **Human actions:** add evidence, set a status, set the review flag.
3. **Agent capabilities:** read the board, update one item's status, list flagged items.
4. **Validation:** reject unknown IDs, unknown statuses, and `ready` without evidence.
5. **Boundary:** made-up data, no external systems.

Point out two gaps on purpose: **the agent can't add evidence**, and **status order isn't enforced**. Ask why each might be fine for this lab. The lab's review questions build on both, and `../lab/solution/contract-review.md` has the answers.

**Quick test:** Every action must fit in one sentence. A broad verb such as "manage" needs a smaller action.

Then explain what Copilot generates from the contract. Scope sets the location: `.github/extensions/<name>/` (project) or `~/.copilot/extensions/<name>/` (user). The docs describe a typical layout: `package.json` for metadata and dependencies, a main file such as `extension.mjs` for behavior and capabilities, and optional JSON under `artifacts/` for saved data. **Layouts vary, so check what appears.**

## 0:24 to 0:28: Capabilities, validation, and prepared inputs

The slides teach the general rules: narrow capabilities with defined inputs, and validation that names the failed rule. Then ground them in the lab data.

Open `prepared-items.json`. Point out the three starting states and that `DOC-101` has no evidence.

The starter also has optional tests (`npm test`) of hand-built code that encodes the same rules. They don't test Copilot or the canvas. Mention them once and move on.

## 0:28 to 0:40: Live or prepared demo

### Live demo

```text
/create-canvas

Create a delivery-readiness canvas from @prepared-items.json.
Use the contract in @canvas-contract.md.
People can add evidence, set the status of one item, and set or clear its review flag.
Copilot can read the board, update the status of one named item, and list flagged items.
Copilot cannot add evidence.
Reject unknown items or statuses. Require evidence before ready, for people and for Copilot.
Do not connect external systems.
```

After generation:

1. inspect the files and declared capabilities;
2. remove fields or actions outside the contract;
3. use a visible control to move `WEB-318` from `review` to `ready`;
4. ask Copilot to move `API-204` from `in-progress` to `review`;
5. compare the visible board with the agent response.

### Prepared demo

Open `../lab/solution/demo-evidence.md` and `../lab/solution/final-state.json`. Trace the same changes and tell learners it's a prepared record, not a live app call.

If the canvas isn't ready by 0:36, switch to the prepared demo. Keep the rejection, recovery, and review segments.

## 0:40 to 0:46: Refusals in the panel and through Copilot, and the fix

Ask Copilot:

```text
Move DOC-101 to ready.
```

Expected:

- the update is rejected;
- the message names the evidence rule (wording varies by canvas);
- `DOC-101` stays `planned`.

Then try the same change with the panel's status control. The same rule must reject it. **A rule that works in only one place is a bug.**

Add the evidence `docs://operator-guide-review` in the panel, since the agent can't add evidence. Then ask Copilot to retry. It succeeds, and the rule is unchanged.

If the generated canvas accepts the first request, pause and restore the rule. An accepted unsafe update is a failed demo.

## 0:46 to 0:50: Inspect the extension

Check generated files and dependencies, data fields and saved data files, panel controls, agent-callable capabilities, and validation messages. Remove generated features the contract didn't request.

## 0:50 to 0:56: Pros, cons, and limits

Use the pros and cons slide. Ask: "Would you use a canvas or chat for this task?" Check current docs before teaching: the `/create-canvas` skill, the two scopes, and the file layout come from GitHub's canvas extension docs.

## 0:56 to 1:00: Lab handoff

Pair learners: one drives the app, the other reviews against the contract. They swap for Part 4.

Point to the five lab checkpoints. The same three prepared items stay in use for the whole lab.

Close with: "Keep the contract fixed while you test the implementation. If the canvas needs to do more, change the contract first."

## Common failures

| Failure | Recovery |
| --- | --- |
| `/create-canvas` is missing | Use the prepared demo. |
| Repository scope is not allowed | Use user scope. |
| Generation takes too long | Stop and show the prepared demo record. |
| Extra capabilities appear | Remove them. |
| Copilot's response and the panel disagree | Stop and open the saved data file in the extension directory. |
| `ready` succeeds without evidence in the panel or through Copilot | Add the rule where it's missing and rerun both tests. |
| A learner proposes real work data | Use the supplied made-up data. |

## Optional: Feature Workbench

Skip this unless learners finish early or the audience is CI-focused. It reuses the same method with a narrower decision: is a made-up feature ready to merge, given its CI results?

- `../lab/starter/feature-workbench-contract.md`
- `../lab/starter/feature-workbench-sample.json`
- `../lab/solution/feature-workbench-solution.md`
- `../lab/solution/feature-workbench-final-state.json`

It's a paper review; learners don't build a second canvas. They read three made-up CI results against the contract and decide whether `FEAT-204` is ready to merge. The worked answer is `hold`, because the required `integration-tests` check failed. In the contract, the agent may propose `pass`, `hold`, or `rerun`, and only a person records the decision.
