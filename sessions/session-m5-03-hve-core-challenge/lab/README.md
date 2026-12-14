---
description: "HVE Core challenge covering RPI, optional customization and product agents, and reviewed delivery"
---

# Session M5-03 lab: HVE from product intent to reviewed code

**Duration:** 3 hours

**Difficulty:** Advanced

**Prerequisites:** Sessions M1-01 to M1-03, M2-01 to M2-04 and M3-03 to M3-04, or equivalent experience

## Objective

Use HVE Core to take one Engineering Decision API feature through the four RPI
phases: Research, Plan, Implement, Review. Customizing HVE for the repository,
using the product agents, and comparing with a single agent are **optional**. Do
them only if you finish the core exercises early.

The handoff is an index of the HVE artifacts and your decision.

## Terms

- **RPI:** Research, Plan, Implement, Review. Four phases, each run by its own prompt. A fifth step, Follow-up, sends defects, decision gaps, and evidence gaps back to the phase that owns them.
- **File as interface:** each phase writes a Markdown file under `.copilot-tracking/`. The next phase reads that file, not the chat. You can read it, diff it, edit it, and attach it to a fresh chat.
- **BRD / PRD:** business requirements document (why the business wants this) and product requirements document (what the product must do). `@BRD Builder` and `@PRD Builder` write them. You use them when you start from a business idea. This lab starts from `challenge/product-intent.md`.
- **`applyTo` glob:** a frontmatter line in an `.instructions.md` file, such as `applyTo: "src/**/*.js"`. The instruction loads only when Copilot works on a file that matches the pattern.

## Before you start

You need:

- GitHub Copilot, with VS Code or the Copilot CLI;
- Git and Node.js 20 or later;
- Docker or another container engine for the container checks. Without one, record
  those checks as `not run`;
- HVE Core, installed in the next step.

Use synthetic decision records only.

### Install HVE Core

HVE Core is a Copilot plugin. Install it **one way only**. If you install it twice,
for example as the plugin and as the VS Code extension, every agent shows up twice.

In the Copilot CLI:

```bash
copilot plugin marketplace add microsoft/hve-core
copilot plugin install hve-core@hve-core
```

VS Code picks up plugins that the Copilot CLI installs. To install from VS Code
instead, type these two commands in Copilot Chat:

```text
/plugin marketplace add microsoft/hve-core
/plugin install hve-core@hve-core
```

The first install asks you to trust the marketplace. Then run **Developer: Reload
Window** in VS Code.

**In VS Code, use the Copilot harness.** HVE Core doesn't run in the Local harness.
The chat title starts with the harness name. If it says Local, start a new chat and
select **Copilot** in the **Session Target** control before your first prompt.

Check that HVE Core loaded:

- **VS Code:** **RPI Agent** is in the agent picker, and typing `/` shows skills such
  as `/hve-core:rpi-research`.
- **Copilot CLI:** `/help` lists `hve-core:rpi-agent`.

**Command names.** The plugin adds a `hve-core:` prefix. This lab writes the short
names, such as `/rpi-research`. With the plugin, type `/hve-core:rpi-research`.

Other install routes (VS Code extension, a copy in your repository, a clone) are in
the [HVE Core install guide](https://github.com/microsoft/hve-core/blob/main/docs/getting-started/install.md).
HVE Core changes often. If a name in this lab doesn't match your install, use the
one your install shows and check the
[RPI docs](https://github.com/microsoft/hve-core/blob/main/docs/rpi/README.md).

### Set up the project

Copy the starter API into a scratch folder, and put the challenge files inside it so
Copilot can read them:

```bash
mkdir -p ~/copilot-labs/session-m5-03
cp -R sessions/session-m5-03-hve-core-challenge/lab/starter/decision-api \
  ~/copilot-labs/session-m5-03/
mkdir ~/copilot-labs/session-m5-03/decision-api/challenge
cp sessions/session-m5-03-hve-core-challenge/lab/starter/*.md \
  ~/copilot-labs/session-m5-03/decision-api/challenge/
cd ~/copilot-labs/session-m5-03/decision-api
printf 'node_modules/\n.copilot-tracking/\n' > .gitignore
git init -q && git add -A && git commit -qm "Start" && git branch -M main
npm ci && npm test
```

Open this `decision-api` folder in VS Code, or start `copilot` in it.

Then:

1. Check that `/rpi-research`, `/rpi-plan`, `/rpi-implement`, `/rpi-review`, and `/rpi`
   appear when you type `/` (with the `hve-core:` prefix for the plugin). For optional
   exercise 3, also check that `@PRD Builder` is in the agent picker.
2. Check that `git status` doesn't list `.copilot-tracking/`. HVE writes its working
   files there.
3. Read `challenge/product-intent.md`, `challenge/challenge-brief.md`, and the
   artifact index in `challenge/challenge-handoff.md`.
4. Reserve the last 20 to 30 minutes for Review, your decision, and the handoff.

The baseline is one passing health test and no `POST /api/decisions`. If one HVE
invocation fails, follow `challenge/hve-phase-recovery.md` and continue with the next
phase. Working without a trainer? Use the matching section of
[`solution/hve-artifacts.md`](solution/hve-artifacts.md) as the recovered file.

## Pacing

Agent latency varies. Move on when the stage's files exist.

| Stage | Range | Done when |
|-------|-------|-----------|
| Install and set up | 15 to 20 min | HVE Core loads, tests pass, and you can name the four tracking paths |
| Research and Plan | 30 to 40 min | Research, plan, critique, and your approval exist |
| Implement and validate | 35 to 45 min | Changes log, code, and test and container results exist |
| Review and combined-RPI comparison | 20 to 30 min | Review file, your decision, and the comparison note exist |
| Optional: customization | 20 to 25 min | You can name one change a repository file caused |
| Optional: PRD Builder | 20 to 25 min | You have a story, criteria, and exclusions |
| Optional: one agent, no HVE | 15 to 20 min | Your comparison note has a one-agent column |

The required stages take about 1 hour 40 minutes to 2 hours 15 minutes. Do optional
exercises 2 and 3 between Plan and Implement. Do exercise 5 last.

## Exercise 1: Run Research and Plan

Four kinds of file drive HVE: agents (roles), prompts (slash-command entry points),
instructions (standards by file pattern), and `.copilot-tracking/` files (state
between phases).

Run:

```text
/rpi-research "Add POST /api/decisions to the starter API using the product intent and feature contract in challenge/"
```

Expect a file like `.copilot-tracking/research/<date>/<task>-research.md`. Open it.
It should record the scope, a rejected alternative, a constraint, and the next phase.

In real work, HVE runs Research only when what you already know isn't enough to plan.
Run it here anyway so you see every phase.

Clear the chat, attach the research file, then run `/rpi-plan`. Expect a plan under
`.copilot-tracking/plans/<date>/` and a plan critique under
`.copilot-tracking/reviews/plans/<date>/`. Read both. Approve the plan only when every
acceptance criterion maps to an owning file and a focused check.

## Optional exercise 2: Customize HVE for the repository

Create three repository-owned files:

1. `.github/copilot-instructions.md` with the service context, architecture, data
   boundary, and dependency rule. Copilot loads it for every request in the repository.
2. `.github/instructions/javascript-api.instructions.md` with `description` and
   `applyTo` frontmatter for `src/**/*.js` and `tests/**/*.test.js`. Require stable
   envelopes, app-instance state, and HTTP-level tests.
3. `.github/agents/decision-api-reviewer.agent.md` with a narrow review mission,
   read/search tools only, and a response format that maps findings to criteria.

Check that each one is active:

| File | How to check |
|------|--------------|
| `copilot-instructions.md` | Ask "What rules does this repository give you?" The answer should quote it. In VS Code, the response's References list shows the file. |
| `*.instructions.md` | Open or edit a file that matches `applyTo`, then ask a question about it. The instruction should appear in References. A file outside the glob should not load it. |
| `*.agent.md` | The agent appears in the agent picker (`/agent` in Copilot CLI). Run it once and check its answer uses your response format. |

Then re-run `/rpi-plan` or review the plan again, and note one concrete change caused
by one of the files. Creating a file alone doesn't show HVE used it.

In VS Code, run **Developer: Reload Window** after you add or change an instruction
file. VS Code reads the list of instruction files once per window.

## Optional exercise 3: Test the product intent with PRD Builder

Older HVE Core versions had separate `@Product Manager Advisor` and `@Agile Coach`
agents. Current versions fold that questioning and story coaching into
`@PRD Builder`, through its `requirements-author` skill. If your install still has
the older agents, you can use them for the same steps.

Select `@PRD Builder` and give it `challenge/product-intent.md` and
`challenge/challenge-brief.md`. Ask it to:

1. test the feature's value, users, assumptions, priority, and non-goals;
2. write one outcome-oriented user story with Given/When/Then acceptance criteria
   and named exclusions.

You don't need a full PRD. Stop once you have the story and criteria. Compare the
criteria with the plan. If they expose a gap, update the plan and say so in it.
Don't create live work items.

Write one sentence on when you'd start with `@BRD Builder` or a full PRD instead of
`product-intent.md`.

## Exercise 4: Implement and review

Attach the approved plan (and any PRD Builder output), then run `/rpi-implement`.
The finished behavior must:

* require non-empty string values for `title`, `context`, and `decision`;
* accept `proposed`, `accepted`, or `superseded` as status;
* default status to `proposed`;
* reject a stored title after trimmed, case-insensitive comparison;
* generate a unique string ID and UTC `createdAt` value;
* return stable success and error envelopes;
* keep the health route test passing;
* run tests in a container build stage;
* ship only production dependencies and tested source in the runtime stage;
* run as a non-root user with a health check for `GET /health`.

Expect a changes log under `.copilot-tracking/changes/<date>/`. Then run
`/rpi-review` and expect a review file under `.copilot-tracking/reviews/logs/<date>/`.
Review every criterion as `pass`, `fail`, `deferred`, or `not run`. Check that errors reveal no
stack traces, app instances do not share records, and the runtime image excludes
development dependencies and root execution.

Optional: run `/rpi-refine`. It looks for code, tests, and docs you could remove or
simplify, and writes `<task>-refinement.md` next to the review file. It doesn't
change the code.

If the platform produces commit or pull-request text, leave it in the platform
output. Don't commit, push, merge, or create a remote pull request.

## Compare direct and combined RPI

You just ran the phases one at a time. Don't start a second feature. Write a short
note in `challenge/comparison.md`, using the table:

| | Direct prompts (what you ran) | Combined `/rpi task="..."` or **RPI Agent** |
|-|-------------------------------|----------------------------|
| You type | One prompt per phase | One prompt for the task |
| Approval | You approve between phases | Depends on the mode you pick. Some modes check in; some run end to end |
| Files you get | One file per phase, at the paths above | The same kinds of files, tied to one task name. The plugin also opens the RPI Workflow canvas |
| After Review | You decide where defects go | Follow-up routes defects to Implement, decision gaps to Plan, and evidence gaps to Research |
| Use it when | Learning, demos, approvals at each phase | You trust the handoffs |

`/rpi` and **RPI Agent** (in the agent picker) do the same job. Pick whichever you
prefer.

In your note, say which defect or gap from your own Review Follow-up would send back,
and to which phase.

## Optional exercise 5: Same task, one agent, no HVE

This shows what HVE added. From the course repository root, set up a second copy of
the starter:

```bash
cp -R sessions/session-m5-03-hve-core-challenge/lab/starter/decision-api \
  ~/copilot-labs/session-m5-03/one-agent
mkdir ~/copilot-labs/session-m5-03/one-agent/challenge
cp sessions/session-m5-03-hve-core-challenge/lab/starter/challenge-brief.md \
  sessions/session-m5-03-hve-core-challenge/lab/starter/product-intent.md \
  ~/copilot-labs/session-m5-03/one-agent/challenge/
cd ~/copilot-labs/session-m5-03/one-agent && npm ci
```

Open `one-agent` in a new window or Copilot CLI session. Use agent mode with no HVE
agent or skill, and paste:

```text
Implement challenge/challenge-brief.md. Add tests and the Dockerfile.
```

Add a column to `challenge/comparison.md`:

| | HVE (direct RPI) | One agent |
|-|------------------|-----------|
| Time to finish | | |
| Usage (`/usage` in the Copilot CLI, or request count) | | |
| Criteria with a passing test | | |
| Container criteria met | | |
| Defects you found yourself | | |
| Could someone else see why each choice was made? | | |

Answer in two sentences: on this task, what did HVE's phase files give you that the
single agent didn't? What size or kind of task would change your answer?

## Final deliverable

Fill in `challenge/challenge-handoff.md`:

* the paths of the four phase files;
* your decision (approve, request changes, or pause);
* open risks and the next action.

If you did the optional exercises, add the paths of the repository files, the PRD
Builder output, and `challenge/comparison.md`. Keep test and container results in the
Implement or Review file.

## References

* [HVE Core installation](https://github.com/microsoft/hve-core/blob/main/docs/getting-started/install.md)
* [RPI workflow](https://github.com/microsoft/hve-core/blob/main/docs/rpi/README.md)
* [Using RPI together](https://github.com/microsoft/hve-core/blob/main/docs/rpi/using-together.md)
* [BRD and PRD Builders](https://github.com/microsoft/hve-core/blob/main/docs/agents/project-planning/brd-prd-builders.md)

## Solution reference

Trainers can compare the result with `solution/decision-api` and
`solution/reference-notes.md` after the learner records a review decision.
