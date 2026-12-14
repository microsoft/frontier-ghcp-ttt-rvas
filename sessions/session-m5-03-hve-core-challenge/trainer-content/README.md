---
description: "Trainer guide for HVE Core RPI, customization, and product delivery"
---

# Session M5-03 trainer guide: HVE from product intent to reviewed code

## Goal

Use the API challenge to teach how HVE works. Learners run Research, Plan,
Implement, and Review and read the file each phase writes. Customization and the
product agents are optional, so the 3-hour lab fits.

## Pacing

Model response time and questions change the pace. Shorten demonstrations before
you cut artifact review.

| Segment | Range | What learners should show |
|---------|-------|---------------------------|
| What HVE is, and how it compares | 10 to 12 min | They can say what problem HVE solves and when they'd pick Squad, Spec Kit, or HVE instead |
| RPI and file as interface | 12 to 15 min | They can say what R, P, I, R stand for and why phases hand off through files |
| Direct vs combined `/rpi`, Follow-up | 5 to 8 min | They can choose direct prompts or combined mode |
| Optional: customization and product agents | 8 to 12 min | They can check that an instruction is active and place BRD and PRD Builder before RPI |
| Install, fast checks, and lab handoff | 10 to 13 min | They can install HVE Core, check it loaded, and know which files to fill in |

If an agent response is slow, switch to the reference artifact and keep talking.

## Prepare

- Install Node.js 20 or later, Docker, and the HVE Core plugin (`copilot plugin marketplace add microsoft/hve-core`, then `copilot plugin install hve-core@hve-core`). Run the lab's install checks: Copilot harness in VS Code, **RPI Agent** in the picker, and `/hve-core:rpi-research` in the `/` list.
- Warn learners about the two install traps: the VS Code **Local harness** doesn't load HVE Core, and installing both the plugin and the extension shows every agent twice.
- HVE Core releases often and command names, docs, and output paths move. This session's names (`/rpi-research`, `/rpi-plan`, `/rpi-implement`, `/rpi-review`, `/rpi-refine`, Follow-up, `.copilot-tracking/reviews/logs/`) match the `main` docs checked on 14 December 2026. The plugin follows `main` and adds a `hve-core:` prefix to each skill. Install the version you teach, read its docs, and run the demo once. Adjust names in the slides and lab if they differ.
- On `main`, `Product Manager Advisor` and `Agile Coach` are no longer agents. `@PRD Builder` covers the same questioning and story coaching through its `requirements-author` skill. Optional exercise 3 uses PRD Builder.
- A clean copy of the starter.
- Reference RPI artifacts and a PRD Builder story. `lab/solution/hve-artifacts.md` has both.
- Captured test output and container-build result.
- One trainer-provided artifact per RPI phase, in case an invocation fails.

Generic agent mode doesn't replace an HVE phase. Without HVE, run an instructor
walkthrough. Learners can inspect the artifacts but can't complete the challenge.

## Teach HVE first

HVE Core is an open-source library of agents, skills, and instructions for GitHub
Copilot. It makes an agent check the facts before it writes code. **RPI** is its
core workflow: Research, Plan, Implement, Review, then Follow-up.

**Compare the frameworks (2 min).** Show *Three structured agent frameworks* and
*Which framework to use*. The same two slides appear in M5-01, M5-02, and M5-03. If
you change them, change all three decks. Ask learners which row fits a project they
work on.

Learners must distinguish four parts:

* agents own roles and protocols;
* prompts provide repeatable workflow entry points;
* instructions apply standards when file patterns match;
* `.copilot-tracking/` stores local handoff files between phases and stays
  ignored by Git.

**File as interface** means the next phase reads the previous phase's file, not the
chat. Open the file Research writes for Plan. Show how a person reads it, diffs it,
edits it, attaches it to a fresh chat, and approves it.

## Demonstrate direct RPI phases

Use the starter product intent and run the first two phases live:

```text
/rpi-research "Add POST /api/decisions using the supplied product intent and feature contract"
/rpi-plan
```

Pause on the artifacts, not the chat narration.

| Phase | Question | Output |
|-------|----------|--------|
| Research | What do we know, what limits apply, and what is uncertain? | Research findings and alternatives |
| Plan | What will change, in what order, and which checks will catch mistakes? | Plan and critique |
| Implement | Did the changes follow the approved plan? | Code, tests, and changes log |
| Review | Does the result satisfy the request and quality bar? | Findings, criterion verdicts, decision |

Expected files, with `<date>` and `<task>` filled in by HVE:

```text
.copilot-tracking/research/<date>/<task>-research.md
.copilot-tracking/plans/<date>/<task>-plan.md
.copilot-tracking/reviews/plans/<date>/<task>-plan-critique.md
.copilot-tracking/changes/<date>/<task>-changes.md
.copilot-tracking/reviews/logs/<date>/<task>-review.md
```

Then show the combined form without running a second feature:

```text
/rpi task="<one small, clear task>"
```

Combined RPI writes the same kinds of files under one task name, and the mode you
pick decides how often it stops for your approval. **RPI Agent** in the agent picker
does the same job as `/rpi`. Mention `/rpi-refine`: an optional second review that
lists what to remove or simplify. After Review, Follow-up routes
defects to Implement, decision gaps to Plan, and evidence gaps to Research. Use
direct prompts to learn and approve phase by phase. Use combined mode once the team
trusts the workflow. Check your version's docs for exact prompt syntax and modes.

## Demonstrate customization (optional)

Show these files in the reference project:

```text
.github/copilot-instructions.md
.github/instructions/javascript-api.instructions.md
.github/agents/decision-api-reviewer.agent.md
```

HVE is additive. Repository context reaches every agent. Targeted instructions
activate only for matching files. A custom agent adds a role with its own mission,
tools, protocol, and output contract.

An instruction's frontmatter has an `applyTo` glob, for example
`applyTo: "src/**/*.js"`. Copilot loads the instruction only for matching files.

Show how to check each piece is active:

- **Instruction:** edit a matching file, ask a question, and look for the instruction in the response's References. Repeat with a non-matching file.
- **Agent:** find it in the agent picker (`/agent` in Copilot CLI) and run it once.
- **Prompt:** type `/` and the name. It appears in the picker and runs.

Ask learners what changed in Research, Plan, code, or Review. Creating a file
doesn't show it was used.

## Demonstrate the product-to-engineering handoff (optional)

```text
Business idea
  → @BRD Builder or supplied product intent
  → @PRD Builder (value, assumptions, story, criteria)
  → approved HVE plan
  → Implement and Review
```

A BRD says why the business wants the thing. A PRD says what the product must do.
Learners start with supplied intent and use PRD Builder to test value and
assumptions and to write one story with Given/When/Then criteria. They don't need a
full PRD. They update the HVE plan when that output exposes a gap. The Plan artifact
cites the output. Learners don't copy it into the handoff. No live backlog writes.

## Reference demonstration

Show one valid create request, a duplicate whose title uses different case, and a
malformed JSON response. Then show the test and runtime stages in the Dockerfile.
Keep the four phase files open beside the code so learners can trace the
implementation back to product decisions.

## Coaching prompts

* Which file controls the behavior you need to change?
* Which HVE phase owns that decision?
* What check could disprove your plan fastest?
* Which acceptance criterion lacks test results?
* Does the image build test the exact source copied into the runtime stage?
* Did an instruction change the review, or did you only create the file?
* Did PRD Builder change the plan?
* If you ran the one-agent comparison, what did HVE catch that the single agent missed?
* What would make you pause rather than approve?

## Reviewing results

Look for each file at its generated path. `lab/solution/reference-notes.md` lists
where. Check that the handoff has the four paths, the learner's decision, open risks,
and the next action, not copied phase text.

The learner ends with a decision: approve, request changes, or pause. If a phase
failed and you supplied a recovery file, the learner says so in the handoff.
Self-learners use `lab/solution/hve-artifacts.md` as their recovery file.

Optional exercise 5 runs the same task with one agent and no HVE. If learners did
it, ask what the RPI files caught that the single agent missed, and what HVE cost in
time and AI credits.

## References

* [HVE Core installation](https://github.com/microsoft/hve-core/blob/main/docs/getting-started/install.md)
* [RPI workflow](https://github.com/microsoft/hve-core/blob/main/docs/rpi/README.md)
* [Using RPI together](https://github.com/microsoft/hve-core/blob/main/docs/rpi/using-together.md)
* [HVE agent catalog](https://github.com/microsoft/hve-core/blob/main/docs/agents/README.md)
